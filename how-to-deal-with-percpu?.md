example

```c
static int noinline __net_init icmpv6_sk_init(struct net *net)
{
        net->ipv6.icmp_sk = alloc_percpu(struct sock *);
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
        net->ipv6.icmp_sk = hakc_transfer_percpu_to_clique(net->ipv6.icmp_sk, \
                                                          sizeof(struct sock*), \
                                                          __claque_id, __color);
#endif

        for_each_possible_cpu(i) {
                *per_cpu_ptr(net->ipv6.icmp_sk, i) = sk;
        }
}

```


```c
/* alloc_percpu allocates a memory region for each CPU and then returns a
* value p such that p + __cpu_offset[CPU_INDEX] computes the actual memory
* location. So color all the memory locations, and change p to p_ such that
* p_ + __cpu_offset[CPU_INDEX] = signed(p)
*/
void *hakc_transfer_percpu_to_clique(void *original, size_t size,
				     claque_id_t claque_id,
				     clique_color_t color)
```

```c
	•	__per_cpu_offset = ffff8000edc66000
	•	refp = 02af7dfed2354fa8
	•	cell = 02aefdffbffbafa8
0xffff8000edc66000 + 0x00007dfed2354fa8 = 0xfffffdffbffbafa8
```