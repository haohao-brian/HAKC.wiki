## 0. What is `icmpv6_sk_init`?

icmpv6_sk_init 的目標就是:為每一顆 possible cpu 各建一個 ICMPv6 控制 socket,存進那顆 cpu 的 percpu 槽。

```c  
  net->ipv6.icmp_sk = alloc_percpu(struct sock *);   // ① 一個 percpu 陣列:每顆 cpu 一格,格子裡放「struct sock *」
  
  for_each_possible_cpu(i) {
      inet_ctl_sock_create(&sk, PF_INET6, SOCK_RAW, IPPROTO_ICMPV6, net);  // ② 造一個 raw ICMPv6 socket
      *per_cpu_ptr(net->ipv6.icmp_sk, i) = sk;                             // ③ 把它的指標存進第 i 顆的槽
      sk->sk_sndbuf = ...; 
  }   
```
## 1. 為什麼要「每顆 cpu 一個」
  
  效能 / 免鎖。 核心要送 ICMPv6(錯誤回應、icmp6_send、ping reply 等)時,每顆 cpu 直接抓自己那顆 socket(送的時候用
  this_cpu_ptr(net->ipv6.icmp_sk) 拿當前 cpu 的)→ 不用搶一個全域 socket、不用鎖、不會 cache 在核之間彈。這是 Linux
  網路的標準做法(ipv4 的 icmp_sk 也是同理)。
