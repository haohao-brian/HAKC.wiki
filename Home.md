<div align=center>
<img width="513" height="465" alt="image" src="https://github.com/user-attachments/assets/b17d44e6-e9f5-4a6e-9e8c-6c949b633e46" />
</div>

HAKC's author use struct sock as a demo, how to make this global variables transfer between green clique and red clique, also how it allocated and freed. 

```python
HAKC_SYMBOL_CLAQUE(inet6_create, 2, GREEN_CLIQUE,
		  HAKC_MASK_COLOR(SILVER_CLIQUE) | HAKC_MASK_COLOR(RED_CLIQUE));
static int inet6_create(struct net *net, struct socket *sock, int protocol,
                        int kern) {
    sk = sk_alloc(net, PF_INET6, GFP_KERNEL, answer_prot, kern);
    if (!sk)
        goto out;
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
    TRANSFER_FUNC_NAME(sock)(sk,
            (const void*)EMBED_CLAQUE_ID(__claque_id_inet6_create, HAKC_HERE),
            answer_prot->obj_size, &sk_transfer);
    sk = HAKC_TRANSFERRED(sock, sk_transfer);
    sk->sk_prot = answer_prot;
#endif

	sock_init_data(sock, sk);
}
```

There are two typical bug class: (I) HAKCized pointers leak into vanilla kernel; (II) old and new pointer alias causing auth fail

Here we have manuals containing solutions for each class.
