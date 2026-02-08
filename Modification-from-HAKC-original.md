罪魁禍首：
把所有 stack variables 
```c
    void HAKCFunctionAnalysis::addStackTransfers() {
        /*
        for (auto it : stackPtrsPassedToFuncs) {
            CallInst *call = it.first;
            for (unsigned i = 0; i < call->getNumArgOperands(); i++) {
                Value *arg = call->getArgOperand(i);
                if (it.second.find(arg) != it.second.end()) {
                    irBuilder.SetInsertPoint(call);
                    arg = addCliqueTransferCall(arg, currentColor);
                    call->setArgOperand(i, arg);
                }
            }
        }
            */
    }
```

# bug1: stack data transfer to kernel core


# inline
因為inliner 總是在 PMCPass 之前，而 wrapper HAKC_TRANSFER_* 是不會被插樁 check_hakc_data_access 的，所以wrapper裡面的function都要變成 noinline。clang裡面有一些優化，會把function擅自變成inline，所以這方面有些function要注意。
```c
noinline int inet6_release(struct socket *sock)
{
	...
}
EXPORT_SYMBOL(inet6_release);

HAKC_TRANSFER_inet6_release, int, struct socket *sock) {
	...
	ret = inet6_release(sock);
	...
}
EXPORT_SYMBOL(HAKC_TRANSFER_inet6_release);
```

```c
void mem_cgroup_sk_free(struct sock *sk)
{
//      if (sk->sk_memcg)
//              css_put(&sk->sk_memcg->css);
}
```

```c
void kmem_cache_free(struct kmem_cache *s, void *x)
{
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART)
	if(!ZERO_OR_NULL_PTR(x)) {
		x = HAKC_GET_SAFE_PTR(x);
	}
#endif
	s = cache_from_obj(hakc_safe_ptr(s), x);
	if (!s)
		return;
	slab_free(s, virt_to_head_page(x), x, NULL, 1, _RET_IP_);
	trace_kmem_cache_free(_RET_IP_, x);
}
EXPORT_SYMBOL(kmem_cache_free);
```

```c
static int icmpv6_getfrag(void *from, char *to, int offset, int len, int odd, struct sk_buff *skb)
{
	struct icmpv6_msg *msg = (struct icmpv6_msg *) from;
	struct sk_buff *org_skb = msg->skb;
	__wsum csum;
#ifdef CONFIG_PAC_MTE_COMPART_IPV6
    {
        void *orig_to = to;
        to = check_hakc_data_access(to, 0x20007);
        if (orig_to != to) {
            pr_info("icmpv6_getfrag: fixed HAKC-encoded to %px -> %px\n",
                    orig_to, to);
        }

        /* 如果你擔心 msg 本身可能是 HAKC pointer，也可以順手 canonical 一下： */
        // msg = check_hakc_data_access(msg, HAKC_TOK);
        // org_skb = check_hakc_data_access(org_skb, HAKC_TOK);
    }
#endif
	csum = skb_copy_and_csum_bits(org_skb, msg->offset + offset,
				      to, len);
	skb->csum = csum_block_add(skb->csum, csum, odd);
	if (!(msg->type & ICMPV6_INFOMSG_MASK))
		nf_ct_attach(skb, org_skb);
	return 0;
}
```