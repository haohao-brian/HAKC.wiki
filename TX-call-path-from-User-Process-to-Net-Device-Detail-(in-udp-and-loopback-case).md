This introduction is written for IPv4, for IPv6 readers, please go to chapter VI.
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

# II, net_tx_action

NET_TX softirq 不是「每次送包都會叫」的,它只在「TX 工作被延後」時才 raise。會 raise NET_TX 的只有兩種情況:

1. qdisc 送不完、要之後再送:__netif_schedule() —— 例如 qdisc 佇列裡還有包但這輪 quota 用完、或驅動的 TX queue 被塞停(netif_stop_queue)後又恢復,剩下的包交給 softirq(net_tx_action → qdisc_run)補送。課本右欄畫的就是這個延後補送的情況。
2. 在硬中斷裡要釋放 skb:dev_kfree_skb_irq() —— hardirq context 不能直接 free,丟給 NET_TX softirq 代勞。

然而 loopback:
- lo 是 IFF_NO_QUEUE,沒有 qdisc → dev_queue_xmit 在你的送包行程 context 裡直接一路 dev_hard_start_xmit → loopback_xmit 送完,沒有任何延後,所以情況 1 不成立。
- 沒有硬體、沒有硬中斷 → 情況 2 也不成立。
→ TX 全程同步做完,零 NET_TX。

唯一的 softirq:NET_RX

loopback_xmit → netif_rx 把 skb 放進 per-CPU backlog,raise NET_RX_SOFTIRQ —— 這就是圖4.22 上那條虛線,也是整條路徑唯一的 softirq。

再補一個細節:raise 了 NET_RX 也不一定由 ksoftirqd 執行緒跑。softirq 通常在「離開 bh-disable 區/local_bh_enable() 的當下」就地執行 —— 也就是常常還是在你送包的那個行程 context 裡順手把 RX 鏈(net_rx_action → … → udpv6_queue_rcv_skb)跑完;只有 softirq 壓力大(一直重複 raise、超過 quota)才會踢給 ksoftirqd 執行緒。所以圖右欄的 ksoftirqd 框要理解成「NET_RX softirq 的內容」,執行者可能是 ksoftirqd、也可能就是 sender 自己。

一句話:loopback 一個封包 = 0 次 NET_TX + 1 次 NET_RX;而且那次 NET_RX 常常還是 sender 行程自己跑完的。 課本畫兩個 action 是因為它講的是實體網卡 + qdisc 延後的一般情況。



# III, Neighbour Subsystem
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

## IV, Netdevice Subsystem

<br>
<img width="800" height="587" alt="image" src="https://github.com/user-attachments/assets/6d2d9177-47ef-4c6c-b833-490c15cbfb42" />
</br>
<br>
<img width="800" height="981" alt="image" src="https://github.com/user-attachments/assets/c9b8e9f2-ac5e-454d-bb36-43b1a88ced04" />
</br>
<br></br>