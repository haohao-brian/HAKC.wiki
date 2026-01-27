### Case 1: Dequeue Ownership Transfer
```python
struct sock *inet_csk_accept(struct sock *sk, int flags, int *err, bool kern)
{
	...
	struct request_sock *req;
	...
	req = reqsk_queue_remove(queue, sk);
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)

	req = (struct request_sock *)hakc_transfer_to_clique(hakc_safe_ptr(req),
		sizeof(struct request_sock), 2, 0xf2, false);
#endif
	newsk = req->sk;
	...
	if (req)
		reqsk_put(req);
	return newsk;
out_err:
	...
	req = NULL;
	...
}
EXPORT_SYMBOL(inet_csk_accept);
```

### Case 2: All indirect pointer must be transfer to current clique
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
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
	hashinfo = (struct inet_hashinfo *)hakc_sign_pointer_with_color(
	            hakc_safe_ptr(hashinfo), 2, false);
#endif
	if (sk_hashed(req_to_sk(req))) {
		spinlock_t *lock = inet_ehash_lockp(hashinfo, req->rsk_hash);
		...
	}
	...
}
```

### case 3: inline function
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

