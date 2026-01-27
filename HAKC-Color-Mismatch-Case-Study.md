### Case 1: Struct Transfer
When do a function call, we have to color the whole input struct data.
```python
struct sock *inet_csk_accept(struct sock *sk, int flags, int *err, bool kern)
{
	...
	req = reqsk_queue_remove(queue, sk);
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
	req = (struct request_sock *)hakc_transfer_to_clique(hakc_safe_ptr(req),
		sizeof(struct request_sock), 2, 0xf2, false);
#endif
	...
	reqsk_put(req);
	...
	req = NULL;
	...
}
EXPORT_SYMBOL(inet_csk_accept);
```

### Case 2: Indirect Pointer Transfer
When do a function call, coloring the whole input struct data is not enough, we will have to do more, color and resign all the indirect pointer.
```python
static bool reqsk_queue_unlink(struct request_sock *req)
{
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
	req = (struct request_sock *)hakc_transfer_to_clique(hakc_safe_ptr(req),
			sizeof(struct request_sock), 2, 0xf2, false);
	req_to_sk(req)->sk_prot = hakc_sign_pointer_with_color(\
			hakc_safe_ptr(req_to_sk(req)->sk_prot),\
        	        2, false);	
	req_to_sk(req)->sk_prot->h.hashinfo = hakc_sign_pointer_with_color(\
			req_to_sk(req)->sk_prot->h.hashinfo,\
	                2, false);	
#endif
	struct inet_hashinfo *hashinfo = req_to_sk(req)->sk_prot->h.hashinfo;
	...
}
```

### case 3-1: inline function - percpu
bad example:
```python
struct net_device *dev;
this_cpu_inc(*dev->pcpu_refcnt);
```
correct example:
```python
struct net_device *dev;
int __percpu *refp = dev->pcpu_refcnt;
int *cell = this_cpu_ptr(refp);
cell = hakc_sign_pointer_with_color(cell, 2, false);
				# auth added by llvm pass, PMCPass.so
(*cell)++;  
```

### case 3-2: inline function - sk_nulls_for_each_rcu
```python
hn_raw = rcu_dereference_raw(hlist_nulls_first_rcu(&head->chain));

    for (; !is_a_nulls(hn_raw); ) {

        /* 用 raw 判斷完非 nulls 後，再做 localize 來 deref */
        hn = hn_raw;
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
        hn = (struct hlist_nulls_node *)
                hakc_sign_pointer_with_color(hakc_safe_ptr(hn_raw),
                                            __claque_id, false);
#endif

        sk_raw = hlist_nulls_entry(hn, struct sock, sk_nulls_node);

#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
        sk_local = (struct sock *)hakc_sign_pointer_with_color(
                        hakc_safe_ptr(sk_raw), __claque_id, __color);
#else
        sk_local = sk_raw;
#endif

        if (sk_local->sk_hash != hash)
            goto next;
        if (!INET6_MATCH(sk_local, net, saddr, daddr, ports, dif, sdif))
            goto next;

        if (unlikely(!refcount_inc_not_zero(&sk_raw->sk_refcnt)))
            goto out;

        if (unlikely(!INET6_MATCH(sk_local, net, saddr, daddr, ports, dif, sdif))) {
            sock_gen_put(sk_raw);
            goto begin;
        }

        sk = sk_raw;          /* 回傳 raw */
        goto found;

next:
        hn_raw = rcu_dereference_raw(hlist_nulls_next_rcu(hn));
    }
```

### Case 4: Clique Entry
```python
const struct proto_ops inet6_stream_ops = {
	...
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
	.release	   = HAKC_OUTSIDE_TRANSFER_FUNC(inet6_release),
#else
	.release	   = inet6_release,
#endif
	...
```