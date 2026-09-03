<img width="900" height="607" alt="image" src="https://github.com/user-attachments/assets/8ae61938-f4f6-4d01-b57f-a418734c6963" />

*圖10.14 is the object graph that IPv6 code walks. Every labelled arrow is one pointer hop: a `struct net_device` reaches its network namespace through `nd_net` (`dev_net(dev)`), a `struct net` reaches its per-protocol state (the `ipv4` box shown — for us the sibling `net->ipv6`) and its `loopback_dev`, and a socket reaches the same `struct net` through `skc_net`. Under HAKC, whenever RED-instrumented IPv6 code dereferences one of these arrows it must hold a pointer that authenticates under the **RED** clique, or the `autia` faults (FEAT\_FPAC). **Commits 3 and 4 add exactly those re-signs**, at two kinds of place in this graph: commit 4 signs a **node** (`net_device`), commit 3 signs an **arrow** (`nd_net → struct net`).*

## In net_device cases, why only PAC signing, no MTE coloring?

A `struct net_device` is shared by the IPv6, IPv4, and generic (core) subsystems; it therefore cannot be MTE-recolored and claimed as the exclusive property of the IPv6 compartment. In HAKC, an object's clique membership is encoded as an MTE tag stored in the object's own memory, and `hakc_transfer_to_clique()` rewrites that tag to move the object into the caller's clique—an operation whose semantics are those of exclusive ownership transfer. A network device, however, has no single owner: it is referenced and dereferenced from many contexts outside IPv6. For instance, a `net_device` pointer is embedded in every `dst_entry` as `dst->dev`, through which the generic and IPv4 forwarding paths reach the device. Recoloring such an object would assert an ownership that contradicts its inherently shared nature, violating the one-owner-per-object assumption on which the clique model rests.

What the IPv6 compartment actually requires is not ownership of the device but a valid, authenticable handle to it. `hakc_sign_pointer_with_color()` provides exactly this: it reads the device's existing color via `get_hakc_address_color()` and returns a pointer signed against that color, leaving the object's memory—and thus its ownership—untouched. IPv6's own data-access checks then authenticate successfully, while every other holder continues to see the device unchanged.

This treatment sits deliberately between two incorrect alternatives. `hakc_transfer_to_clique()` is too strong, asserting exclusive ownership of a shared object. Reducing the pointer to a canonical "safe pointer" is too weak, bypassing authentication altogether and thus failing open. Signing against the existing color is the precise middle ground—authentication is enforced, yet ownership is never transferred—making it the correct primitive for any core-owned object that a compartment must reach but must not claim.

---

## Commit 4 — signing the `net_device` node

> `ipv6: re-sign raw net_device for the ipv6 clique` — commit [`e52af01fd`](https://github.com/haohao-brian/HAKC/commit/e52af01fd)

This is the `struct net_device` box in 圖10.14. Whenever IPv6 code holds a raw or core-signed `net_device *` — a FIB nexthop's `fib_nh_dev`, a packet's `skb->dev`, or the namespace's `loopback_dev` — and then dereferences one of its fields (`dev->ip6_ptr`, `dev->addr_len`, `dev->name`, `dev->nd_net`), the pointer must first be re-signed so RED-instrumented code can authenticate it.

Note *how* it is signed — this is the whole point of `hakc_sign_pointer_with_color`. It does **not** stamp the pointer with a fixed RED color. It reads the device's **current color on the spot** — an `ldg`, via `get_hakc_address_color()` — and signs the pointer with *that* color, under the RED **clique** (`__claque_id`). The color stays the object's own (whatever core gave it); only the clique field becomes RED. RED-instrumented code can then authenticate the pointer because the RED clique's access mask covers that color (see the `HAKC_MODULE_CLAQUE(2, RED_CLIQUE, HAKC_MASK_COLOR(SILVER) | …)` declaration). "Signed for RED" is therefore shorthand for "signed under the RED clique with the object's own, on-the-spot color" — never "recolored to RED."

Commit 4 introduces one macro that does this and threads it through those call sites:

```c
/* route.c — Sign a raw core net_device for the ipv6 clique so an
 * instrumented dev->field deref authenticates instead of FPAC. */
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
#define hakc_sign_netdev(d) \
	((struct net_device *)hakc_sign_pointer_with_color( \
		HAKC_GET_SAFE_PTR((void *)(d)), __claque_id, false))
#else
#define hakc_sign_netdev(d) (d)
#endif
```

Real call sites (all just wrap the raw `net_device` the moment IPv6 obtains it):

```c
struct net_device *dev = hakc_sign_netdev(res->nh->fib_nh_dev);  /* ip6_rt_get_dev_rcu */
const struct net_device *dev = hakc_sign_netdev(nh->fib_nh_dev); /* rt6_set_from       */
dev = hakc_sign_netdev(net->loopback_dev);                       /* fib6_nh_init (::1) */
```

In `ndisc.c` the same signing is written **inline** (no macro) directly at the `skb->dev` field reads:

```c
/* ndisc_recv_ns / ip6_nd_hdr — skb->dev is a raw net_device */
struct net_device *dev = hakc_sign_pointer_with_color(skb->dev, __claque_id, false);
idev = __in6_dev_get(hakc_sign_pointer_with_color(skb->dev, __claque_id, false));
```

### The two-hop case: `hakc_ip6_ignore_linkdown`

One read is not a single hop but two: reading `ignore_routes_with_linkdown` means walking `dev → dev->ip6_ptr (idev) → idev->cnf`. In 圖10.14, `ip6_ptr` is the IPv6 sibling of the `nd_net` field on the `net_device` box (the diagram omits it). **Two arrows means two re-signs** — one for `dev`, one for the `idev` it yields:

```c
static inline bool hakc_ip6_ignore_linkdown(const struct net_device *dev)
{
	const struct inet6_dev *idev;

	/* dev (fib nexthop dev) and the idev it points to are raw core objects;
	 * re-sign each for the ipv6 clique so ->ip6_ptr / ->cnf derefs auth. */
	dev = (const struct net_device *)hakc_sign_pointer_with_color(
		HAKC_GET_SAFE_PTR((void *)dev), __claque_id, false);
	idev = __in6_dev_get(dev);
	idev = (const struct inet6_dev *)hakc_sign_pointer_with_color(
		HAKC_GET_SAFE_PTR((void *)idev), __claque_id, false);
	return !!idev->cnf.ignore_routes_with_linkdown;
}
```

The rule to remember: **one re-sign per arrow crossed.** Miss the second one and the `idev->cnf` deref FPACs even though `dev` was signed correctly.

---

## Commit 3 — signing the `nd_net → struct net` arrow

> `ipv6: re-sign dev_net(dev) for the ipv6 clique` — commit [`5c9e1b4c5`](https://github.com/haohao-brian/HAKC/commit/5c9e1b4c5)

This is the arrow in 圖10.14 from the `net_device` box's `nd_net` field to the `struct net` box. `dev_net(dev)` is exactly `dev->nd_net`; the `struct net *` it returns carries the **device's** clique (or is raw) — not the RED clique — so any following `net->ipv6.X` read (the sibling of the `ipv4` box in the diagram) would FPAC. Commit 3 defines one guarded macro — placed in `linux/hakc.h` so every IPv6 `.c` shares a single copy — that re-signs the returned namespace pointer the same way as commit 4 (`hakc_sign_pointer_with_color`: the namespace's own color is `ldg`'d on the spot and kept; only the clique becomes RED):

```c
/* linux/hakc.h — dev_net(dev) re-signed for the ipv6 (RED) clique.
 * A macro (not a static inline in the header) so it expands at the call
 * site, where the per-TU __claque_id from HAKC_MODULE_CLAQUE is in scope. */
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
#define hakc_dev_net(dev)						\
	((struct net *)hakc_sign_pointer_with_color(			\
		HAKC_GET_SAFE_PTR(dev_net(dev)), __claque_id, false))
#else
#define hakc_dev_net(dev) dev_net(dev)
#endif
```

Call site — a drop-in replacement for `dev_net()` wherever IPv6 feeds the namespace to a `net->…` deref:

```c
struct net *net = hakc_dev_net(skb->dev);   /* ipv6_rcv: then net->ipv6.* */
```

Note the two commits sign **different objects on the same walk**: commit 4 signs the `net_device` node so `dev->nd_net` can be read; commit 3 signs the `struct net` that `nd_net` points to so `net->ipv6` can be read. Cross the `net_device` box, then cross the `nd_net` arrow — each hop, its own re-sign.

---

## When to sign vs. transfer vs. strip

The choice at any core-owned object follows directly from the principle above:

| Primitive | What it does | Use when |
|---|---|---|
| `hakc_transfer_to_clique()` | rewrites the object's MTE tag → **exclusive ownership** | the object is genuinely IPv6-private (e.g. a freshly `alloc`'d skb the compartment owns) |
| `hakc_sign_pointer_with_color()` | signs the pointer against the object's **existing** color; memory untouched | **core-owned shared objects IPv6 must reach but must not claim** — `net_device`, `struct net`, `inet6_dev` |
| `HAKC_GET_SAFE_PTR()` (strip) | drops the tag to a canonical pointer, **no authentication** | handing a pointer out to core code that does not check |

`net_device` and `struct net` both land in the middle row: shared, reached from many subsystems, so signed — never transferred. Conversely, an object IPv6 genuinely allocates and owns — a freshly built `sk_buff`, an `inet6_dev`, an `ifa` — belongs in the top row and *is* transferred; the shipped `addrconf.c` init/notifier paths are full of those `hakc_transfer_to_clique()` calls.

---