# Introdution

There are some signed pointer leaks through the border of driver and kernel.
Some function in kernel modules outside ipv6.ko driver will get HAKC-ized address, however vanilla is not scaned by PMCPass.so, the hakc_check_access won't be added here; So you will have to do some simple modifications (just add hakc_safe_ptr to those non-canonical pointer, force these pointer to be canonical) to Linux kernel, e.g. __kfree_skb_flush, 

## net/core/skbuff.c

### __kfree_skb_flush
```
...
	for (i = 0; i < nc->skb_count; i++) {
		struct sk_buff *skb = nc->skb_cache[i];

		if (!skb)
			continue;
		nc->skb_cache[i] = hakc_safe_ptr(skb); // <--- add hakc_safe_ptr here
	}
...
```

## lib/rbtree.c
### rb_erase
```
void rb_erase(struct rb_node *node, struct rb_root *root)
{
	node = hakc_safe_ptr(node);                   // <--- add hakc_safe_ptr here
	root = hakc_safe_ptr(root);                   // <--- add hakc_safe_ptr here
	struct rb_node *rebalance;
	rebalance = __rb_erase_augmented(node, root, &dummy_callbacks);
	if (rebalance)
		____rb_erase_color(rebalance, root, dummy_rotate);
```
### rb_first
```
	struct rb_node *rb_first(const struct rb_root *root)
	{
		struct rb_root *root1 = hakc_safe_ptr(root);        // <--- add hakc_safe_ptr here
		struct rb_node	*n;
		root1->rb_node = hakc_safe_ptr(root1->rb_node);     // <--- add hakc_safe_ptr here
		n = root1->rb_node;
		if (!n)
			return NULL;
		while (hakc_safe_ptr(n->rb_left)){                   // <--- add hakc_safe_ptr here
			n = hakc_safe_ptr(n->rb_left);               // <--- add hakc_safe_ptr here
		}
		return n;
	}
	EXPORT_SYMBOL(rb_first);
```

## lib/win_minmax.c
### minmax_running_min
```
u32 minmax_running_min(struct minmax *m, u32 win, u32 t, u32 meas)
{
	m = hakc_safe_ptr(m);                    // <--- add hakc_safe_ptr here
...
```

## mm/slub.c
### kmem_cache_free

```
void kmem_cache_free(struct kmem_cache *s, void *x)
{
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART)
	if(!ZERO_OR_NULL_PTR(x)) {
		x = HAKC_GET_SAFE_PTR(x);
	}
#endif
	s = cache_from_obj(hakc_safe_ptr(s), x);  // <--- add hakc_safe_ptr here
```


## net/core/skbuff.c
### kmem_cache_free

```
void __kfree_skb_flush(struct kmem_cache *s, void *x)
{
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART)
	if(!ZERO_OR_NULL_PTR(x)) {
		x = HAKC_GET_SAFE_PTR(x);
	}
#endif
	s = cache_from_obj(hakc_safe_ptr(s), x);  // <--- add hakc_safe_ptr here
```