
<img width="900" height="458" alt="image" src="https://github.com/user-attachments/assets/2b448b7d-1e67-47a2-86a9-87c4ed36353e" />
<br></br>

網路在送封包的時候使用`namespace`大致的原理就是`socket`上紀錄了其歸屬的`namespace`，需要查找路由表之前先找到該`namespace`，再找到`namespace`中的路由表，在開始做「路由查找」，呼叫「路由查找」在 網路層(IP層) 裡面由發送函數`ip_queue_xmit`調用`ip_route_output_ports`。
<br></br>

```c
//file: net/ipv4/ip_output.c
int ip_queue_xmit(struct net *net, ...){
    ...
    rt = ip_route_output_ports(sock_net(sk), fl4, sk,
                                   daddr, inet->inet_saddr,
                                   ......);
    ...
}
```

```c
//file: include/net/ip_fib.h
static inline int fib_lookup(struct net *net, ...){
    struct sib_table *table;
    table = fib_get_table(net, RT_TABLE_LOCAL);
    table = fib_get_table(net, RT_TABLE_MAIN);
    ...
}

static inline fib_table *fib_get_table(struct net *net, u32 id){
    ptr = id == RT_TABLE_LOCAL ? 
            &net->ipv4.fib_table_hash[RT_TABLE_INDEX] : 
            &net->ipv4.fib_table_hash[RT_MAIN_INDEX];
    return hlist_entry(ptr->first, struct fib_table, tb_hlist);
}
```

```c
static inline bool ip6_ignore_linkdown(const struct net_device *dev)
{
    const struct inet6_dev *idev = __in6_dev_get(dev);   // deref #1: dev->ip6_ptr
    return !!idev->cnf.ignore_routes_with_linkdown;      // deref #2: idev->cnf
} 
```  


  語意:路由查找時,對一個候選的 FIB nexthop,問「這條路由的網卡 link 掉了、要不要略過它?」——讀該網卡的
  inet6_dev->cnf.ignore_routes_with_linkdown 這個設定旗標。
  
  被誰呼叫(route.c:858,find_match)
```c
  if (hakc_ip6_ignore_linkdown(nh->fib_nh_dev) &&
      nh->fib_nh_flags & RTNH_F_LINKDOWN &&
      !(strict & RT6_LOOKUP_F_IGNORE_LINKSTATE))
          goto out;
```
  find_match 在 __find_rr_leaf(路由多路徑挑選)裡逐個 nexthop 評分,這行是其中一個過濾條件。

<br></br>

<br></br>
<img width="900" height="709" alt="image" src="https://github.com/user-attachments/assets/a529e287-58c9-43db-b0ef-d49194839dc1" />
<br></br>


<br></br>
