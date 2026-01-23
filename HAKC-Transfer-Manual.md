## include/linux/netdevice.h

### 1. dev_hold(struct net_device)
Using following 4 instruction instead of dev_hold.
```
	int __percpu *refp = dev->pcpu_refcnt;
	int *cell = this_cpu_ptr(refp);
	cell = hakc_sign_pointer_with_color(cell, 2, false);
	(*cell)++;  
```
Example Scenerio:
e.g. ipv6_add_dev

### 2. dev_net(struct net_device)
Remember to add transfer right before dev_net.
```
	struct dst_entry *dst = skb_dst(skb);
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
	dst->dev = hakc_transfer_to_clique(dst->dev,sizeof(struct net_device),__claque_id,__color,false);
#endif
	struct net *net = dev_net(dst->dev);
```

## net/ipv6/route.c

### 1. ip6_pkt_drop(struct sk_buff, ...)
Remember to add hakc_transfer_to_clique before ip6_pkt_drop.
```
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
	struct dst_entry *dst = skb_dst(skb);
	dst->dev = hakc_transfer_to_clique(dst->dev,sizeof(dst->dev),__claque_id,__color,false);
#endif
...
	return ip6_pkt_drop(skb, ...);
```
e.g. ip6_pkt_discard, ip6_pkt_discard_out, ip6_pkt_prohibit, ip6_pkt_prohibit_out
