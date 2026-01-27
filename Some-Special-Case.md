## Case 1-1: atomic instruction: READ_ONCE
```python
READ_ONCE(hi->ehash_mask);
```
## Case 1-2: atomic instruction: WRITE_ONCE
```python
for (r = &inetsw6[0]; r < &inetsw6[SOCK_MAX]; ++r) {
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
		
		struct list_head *signed_ptr = hakc_sign_pointer_with_color
			(r, __claque_id, false);
		WRITE_ONCE(r->next, signed_ptr);
		r->prev = signed_ptr;
		
#else
		INIT_LIST_HEAD(r);
#endif
	}
```