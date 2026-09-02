This introduction is written for IPv4, for IPv6 readers, please go to next chapter in below.
# I, UDP socket

Belowing is a classic server program. 

```c
int main(){
    int fd = socket(AF_INET, SOCK_DGRAM, 0);
    bind(fd, &myaddr, ...);          // 綁一個 well-known port(讓 client 知道往哪送)
    while (1) {
        n = recvfrom(fd, buf, sizeof(buf), 0, &client, &clen);  // 收 datagram + 得知誰寄的
        dosomething();
        sendto(fd, resp, rlen, 0, &client, clen);               // 回給「那個 client 的位址」
    }
}
```
Belowing is a classic send udp packet command.
```bash
# netcat
echo hello | nc -u -6 ::1 8000
# 或 python 一行
python3 -c "import socket; s=socket.socket(socket.AF_INET6,socket.SOCK_DGRAM); s.sendto(b'hi',('::1',8000))"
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