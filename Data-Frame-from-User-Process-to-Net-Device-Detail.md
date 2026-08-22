# I, Background

Belowing is a classic server program.

```c
int main(){
    int fd = socket(AF_INET6, SOCK_DGRAM, 0);
    bind(fd, ...);
    listen(fd, ...);

    cfd = accept();

    // receive user's request
    read(cfd, ...);

    // user request handling
    dosomething();

    // return response to user
    send(cfd, buf, sizeof(buf), 0);
}
```

# II, Neighbour Subsystem
<br>
<img width="490" height="350" alt="image" src="https://github.com/user-attachments/assets/b53e2e98-b008-4f73-976d-14e99e30a35a" />
</br>
<br>
<img width="800" height="626" alt="image" src="https://github.com/user-attachments/assets/6f01e27e-4bc4-425d-aaec-07278e1a699a" />
</br>
<br>
在上述 ip6_finish_output2 源碼中調用了 __ipv6_neigh_lookup_noref(dst->dev, nexthop),它在 ND 鄰居表(nd_tbl)的緩存中進行查找;其第二個參數 nexthop 為路由的下一跳位址,由 rt6_nexthop() 得出(路由有 gateway 時即 gateway 位址,否則為封包的目的位址 daddr)。若查找不到(neigh 為 NULL),則調用 __neigh_create(&nd_tbl, nexthop, dst->dev, false) 創建一個新的鄰居項。
</br>


```c
struct neighbour *__neigh_create(...){
    struct neighbour *n = neigh_alloc(tbl, dev);
    
}
```

## III, Netdevice Subsystem

<br>
<img width="800" height="587" alt="image" src="https://github.com/user-attachments/assets/6d2d9177-47ef-4c6c-b833-490c15cbfb42" />
</br>
<br>
<img width="800" height="981" alt="image" src="https://github.com/user-attachments/assets/c9b8e9f2-ac5e-454d-bb36-43b1a88ced04" />
</br>
send()