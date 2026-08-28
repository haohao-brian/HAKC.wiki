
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

  為什麼原版會 FPAC
  
  - nh->fib_nh_dev = FIB nexthop 的 net_device = raw 核心物件(core 建的,沒簽 ipv6 RED)。
  - 原版 inline 被拉進 route.c(有插樁的 TU),PMCPass 會插樁它的兩次 deref:
    - deref #1:__in6_dev_get(dev) 讀 dev->ip6_ptr → autia raw dev → FPAC
    - deref #2:idev->cnf.X → autia raw idev → FPAC
  - 崩在:真機送 UDP → 路由查找 → find_match(do_ptrauth)。
  
  修法 = 對「兩個指標跳躍」各簽一次
  
  你貼的那段就是原版加了兩層 SIGN:
  dev  = re-sign_RED( strip(dev) );      // 修 deref #1:讓 dev->ip6_ptr 過
  idev = __in6_dev_get(dev);             // 這步回來的 idev 又是 raw
  idev = re-sign_RED( strip(idev) );     // 修 deref #2:讓 idev->cnf 過
  return !!idev->cnf.ignore_routes_with_linkdown;
  - 兩次簽是因為有兩個指標 hop:dev →(讀 ip6_ptr)→ idev →(讀 cnf),每個 hop 拿到的都是 raw,各要簽一次。
  - const → (void*) 轉型是為了過 -Werror=discarded-qualifiers(hakc_sign_pointer_with_color 吃 void*)。
  - 為什麼新開一個 route.c 的函式、不直接改 addrconf.h:header 被幾十個 TU 含入,只有 route.c 有
    __claque_id、才被插樁(同 hakc_dev_net 那個 header-vs-per-file 的坑)。 
    
  分類 & 判定
  
  - 類別 = SIGN(重簽,不減損保護——只是把 raw 核心指標簽對 clique 讓檢查通過)。
  - 判定 = 必留:find_match 在 ::1 路由查找就會跑到、會讀 raw nexthop dev。
  
  一個誠實細節(你可以主動講)
  
  route.c:4755 還有另一處 ip6_ignore_linkdown(rt->fib6_nh->fib_nh_dev) 沒改——代表那個 call site 在 ::1
  路徑上沒被踩到(否則會同樣 FPAC)。修法是「哪裡踩到修哪裡」的外科式,不是全面替換 →
  這既是優點(最小改動)也是 scope 邊界(換條路徑可能又冒出來)。
  
  你沒印象是因為它是真機 grind 那波用 python script(fix_find_match_linkdown.py)一次補的 route-lookup FPAC
  之一,SIGN 家族、routine,當時沒單獨討論。這隻已經在草稿 §2e 裡了。要我把「原版 vs
  簽章版對照」這種格式套用到其他你沒印象的 helper(例如
  hakc_dev_net、hakc_sign_netdev、hakc_skb_to_core)也逐一補進草稿嗎?這樣整份 defend
  時每隻都有「原本→改後→為何」。

<br></br>

<br></br>
<img width="900" height="709" alt="image" src="https://github.com/user-attachments/assets/a529e287-58c9-43db-b0ef-d49194839dc1" />
<br></br>


<br></br>
```mermaid
flowchart TB
  subgraph U["使用者行程"]
    A["sendto(::1)"] --> B["inet6_sendmsg"] --> C["udpv6_sendmsg<br/>建 flowi6"]
  end
  subgraph P1["階段① 路由查找（挑路）"]
    C --> D["ip6_sk_dst_lookup_flow"] --> E["ip6_route_output"] --> F["fib6_table_lookup"] --> G["__find_rr_leaf"] --> H["find_match"]
    H -.->|"讀 raw nexthop dev（非RED 指標）"| X1["hakc_ip6_ignore_linkdown<br/>【SIGN dev + idev】"]
  end
  subgraph BUILD["建 skb"]
    H --> I["ip6_make_skb → __ip6_make_skb"]
    I -.->|"繞開 flow-hash（core siphash）"| X2["auto_flowlabels=0<br/>【scope 妥協】"]
  end
  subgraph P2["階段② 輸出 + 鄰居解析"]
    I --> J["ip6_send_skb → ip6_output → ip6_finish_output2"]
    J --> K["__neigh_create → ndisc_constructor"]
    K -.->|"讀 PMCPass 簽的 nd_tbl"| X3["nd_tbl / ndisc_constructor<br/>【必留・不可拿】"]
    K --> L["neigh_output"]
  end
  subgraph LB["loopback 折返（非實體 NIC・無 arp/NS）"]
    L --> M["loopback_xmit"] --> N["netif_rx"]
  end
  subgraph RX["接收堆疊"]
    N --> O["ipv6_rcv"] --> Pp["ip6_input"]
    Pp -.->|"net 重簽；NF_HOOK 真機邊界"| X4["hakc_dev_net<br/>【SIGN net】"]
    Pp --> Q["__udp6_lib_rcv"] --> R["socket 投遞"] --> S["recvfrom(::1)"]
  end
  classDef fix fill:#fde3ef,stroke:#c0398a,color:#111;
  class X1,X2,X3,X4 fix;
```