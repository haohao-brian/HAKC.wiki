Case 1: All indirect pointer must be transfer to current clique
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
	bool found = false;

	if (sk_hashed(req_to_sk(req))) {
		spinlock_t *lock = inet_ehash_lockp(hashinfo, req->rsk_hash);
		spin_lock(lock);
		found = __sk_nulls_del_node_init_rcu(req_to_sk(req));
		spin_unlock(lock);
	}

	if (timer_pending(&req->rsk_timer) && del_timer_sync(&req->rsk_timer))
		reqsk_put(req);
	return found;
}
```