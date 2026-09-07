
## I, Background: address types and our experiment

An IP address falls into one of four kinds: **unicast**, **anycast**, **multicast**, **broadcast**. IPv4 supports all four; IPv6 supports only the first three — there is no broadcast in IPv6. IPv6 replaces broadcast with multicast: the sender picks unicast vs. multicast purely by the destination address it writes into the packet (e.g. `ff02::1` means "all nodes on this link").

Our experiment itself only ever uses unicast: the UDP packet is sent to the loopback address `::1`, which is a unicast address. The whole path we exercise goes from boot → `insmod ipv6.ko` → the module's init registering the loopback device → finally the user program making just two syscalls: `socket()` and `recvfrom()`.

Worth noting: even though our user program only sends to a unicast address, multicast is still forced on us by kernel-side activity. If the experiment were changed to bring up a real NIC (not loopback), interface-up would kick off neighbour discovery and pull in **DAD / RS / MLD / NS**, all of which send to multicast addresses.

## II. socket / bind / connect

Recap the three primitives:

 - `socket()` returns a **file descriptor** — an endpoint with no address yet.
 - `bind()` assigns a **local (source) address** to that descriptor
 - `connect()` sets the **remote (destination) address**

Sockets are not only for talking across machines; they are also the standard interface for a userspace program to talk to the kernel. The classic example is the ip command, which opens a netlink socket and asks the kernel to change network configuration — e.g. ip route add (edit the routing table / FIB), ip link set … up (change a net_device), or ip -6 addr add (assign an address).

On a netlink socket, bind() fills a struct sockaddr_nl and does two jobs (this is netlink-specific; on an AF_INET socket bind is just a local IP:port):

1. `nl_pid` — the socket's own netlink address. Leave it 0 and the kernel assigns one (usually the PID). This is the identity the kernel unicasts replies/echoes back to, and the source of packets you send.
2. `nl_groups` — the multicast groups to subscribe to. Setting a group bit means "also deliver to me any broadcast sent to this group."

That second job is why a process can act as a monitor: many net-related monitors run in the background of a typical OS (ip monitor, NetworkManager, systemd-networkd, routing daemons such as FRR/BIRD). Each is just a netlink socket that binds to some RTNLGRP_* groups and blocks in recvmsg waiting for the kernel to broadcast changes.

## III. Two directions over one stack

The same netlink stack is traversed in two opposite directions (see diagram):

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/0166ce0b-e1cc-47da-bd7f-13775b31f233" />


 - Left, ⬇ user → kernel — a request. sendmsg (ip route add) goes down through the layers: sock_sendmsg → netlink_sendmsg (socket layer) → netlink_unicast (netlink subsystem) → rtnetlink_rcv → rtnetlink_rcv_msg → doit handler (inet6_rtm_newroute), which writes FIB6 in the core kernel.
 - Right, ⬆ kernel → user — a notification. rtnl_notify goes up: nlmsg_notify → netlink_broadcast_filtered → sk_filter → recvmsg into every subscribed monitor.

Two things connect the sides:

 - ① doit handler and notify: after the doit handler writes the new state, it calls `rtnl_notify` to announce it.
 - ② kernel self-triggered events and notify: many changes come from the kernel itself with no user sendmsg at all — `insmod ipv6.ko`, link up/down, address change, DAD — and these fire `rtnl_notify` directly.

## IV. rtnetlink 子系統

link = rtnl_get_link(family, type);   // 動作①：查表，拿到那一格 struct rtnl_link
doit = link->doit;                    // 動作②：取出這格的函式指標
err  = doit(skb, nlh, extack);        // 動作③：呼叫它  ← 你漏掉的是這個「呼叫」

## V. rtnl_notify

`rtnl_notify` is the kernel's "announce a change" function. Its main job is to multicast the change to every socket that subscribed to the matching `RTNLGRP_*` group (in practice, the userspace monitors above). It takes a group argument (e.g. `RTNLGRP_IPV6_ROUTE`), so it reaches only sockets in that group — not all netlink sockets — and only within the same network namespace.

The actual dispatch lives in `nlmsg_notify`, which splits into two cases:

① multicast — the main path: broadcast to the group's subscribers.
② unicast back to the originator — only when `report` is true, i.e. `report = nlmsg_report(nlh)` returns the sender's `NLM_F_ECHO` flag. In that case ① uses `exclude_portid` to drop the originator from the broadcast, and ② unicasts one copy to it, so it never receives two.

Division of labour: `rtnl_notify` only reads report (the `NLM_F_ECHO` flag) from `nlh` and calls down; the generic primitive `nlmsg_notify` does the actual "multicast + optional unicast".

```c
void rtnl_notify(...)
{
        ...
        if (nlh)
                report = nlmsg_report(nlh);          /* read NLM_F_ECHO -> report */
        nlmsg_notify(rtnl, skb, pid, group, report, flags);
}
EXPORT_SYMBOL(rtnl_notify);

int nlmsg_notify(...)
{
        ...
        if (group) {                                 /* (1) broadcast to the group */
                err = nlmsg_multicast(sk, skb, exclude_portid, group, flags);
        }
        ...
        if (report) {                                /* (2) echo one copy to originator */
                err2 = nlmsg_unicast(sk, skb, portid);
        }
        return err;
}
EXPORT_SYMBOL(nlmsg_notify);
```

## VI. rtnl_notify

`rtnl_notify` is the kernel's "announce a change" function. Its main job is to multicast the change to every socket that subscribed to the matching `RTNLGRP_*` group (in practice, the userspace monitors above). It takes a group argument (e.g. `RTNLGRP_IPV6_ROUTE`), so it reaches only sockets in that group — not all netlink sockets — and only within the same network namespace.

The actual dispatch lives in `nlmsg_notify`, which splits into two cases:
