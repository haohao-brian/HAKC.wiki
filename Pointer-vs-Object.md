# 指標 vs object — HAKC 修改的系統模型

> 目的:用**一個模型**解釋「為什麼要加一堆 helper」。讀完後,`hakc_ip6_ignore_linkdown`、`hakc_dev_net`、`hakc_sign_netdev`、`hakc_skb_to_core`… 全都變成**同一件事的不同實例**,不再是拼接的補丁。
>
> 延伸:[[route-loopup]](這頁的一個實例)。

---

## 四、為什麼 `__find_rr_leaf` 會炸(把模型套上去)

路由查找 `__find_rr_leaf → find_match` 是 **RED 的碼**,但它讀的是**別人的 object、別人標籤的指標**:

```
FIB6 路由表裡的 nexthop 物件鏈:
   nh (fib6_nh) ──讀── nh->fib_nh_dev (net_device) ──讀── dev->ip6_ptr (inet6_dev) ──讀── idev->cnf.X
                        ↑ core 建的,標籤=非RED          ↑ 一路都是非RED 標籤的指標
```

- `nh->fib_nh_dev` 這根 net_device 指標,是 **core / 別的 compartment 簽的**(標籤 ≠ RED)。
- `find_match`(RED 碼)一 deref 它 → RED autia 對不上 → **FPAC**。
- **再強調**:那個 net_device object 完全正常、link 狀態資料也對;**唯一的問題是「這根指標的標籤不是 RED」**。

這就是「指標 vs object 問題」的具體長相:**跨 compartment 拿到的指標,身分(指誰)對、標籤(屬於誰)錯。**

---

## 五、三個原語 —— 所有 helper 都是這三個的組合

| 原語 | 做什麼 | 對 object 的影響 |
|---|---|---|
| **strip**（`HAKC_GET_SAFE_PTR`） | 撕掉標籤,剩乾淨位址(身分) | **零**(object 沒動) |
| **re-sign**（`hakc_sign_pointer_with_color(…, RED)`） | 貼上 RED 標籤 | **零** |
| **SIGN** = strip + re-sign | 「把這根指標重新貼成 RED,好讓我 deref」 | **零** |

> 全部只是在**換指標的標籤**,object 一個 byte 都沒改。這是為什麼這些 helper「看起來在搬指標搬來搬去」——它們就是在 **relabel**。

**兩個方向(決定用 SIGN 還是 STRIP):**
- deref 這根指標的是 **我(RED)的碼** → **貼 RED**(SIGN)。→ `hakc_ip6_ignore_linkdown`、`hakc_dev_net`、`hakc_sign_netdev`。
- deref 這根指標的是 **core 的碼**(未插樁、不檢查,但它會拿高位當位址算) → **撕成乾淨位址**(STRIP-邊界)。→ `hakc_skb_to_core`、slub free strip。

---

## 六、`hakc_ip6_ignore_linkdown` = 模型的一個實例(原版→改後)

**原版**（`addrconf.h`,邏輯）:
```c
idev = __in6_dev_get(dev);                        // 讀 dev->ip6_ptr → 得 idev
return idev->cnf.ignore_routes_with_linkdown;     // 讀 idev->cnf
```
兩個指標 hop（`dev → idev → cnf`),每 hop 的指標都是**非RED 標籤**。

**改後**（每 hop deref 前貼 RED 標籤,邏輯完全不變）:
```c
dev  = SIGN_RED(dev);          // hop1 的指標貼 RED → dev->ip6_ptr 可讀
idev = __in6_dev_get(dev);     // 拿到的 idev 又是非RED
idev = SIGN_RED(idev);         // hop2 的指標貼 RED → idev->cnf 可讀
return idev->cnf.ignore_routes_with_linkdown;
```

**兩次 SIGN,因為兩個指標 hop。** 一次都不能少——少一個,那個 hop 的 deref 就 FPAC。

> 所以「一堆 code」= **在原版邏輯的每個 deref 前,把指標標籤換成 RED**。邏輯 0 改動,只補 relabel。

---

## 七、IPv6 loopback ::1 專屬流程圖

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

**跟課本 IPv4 送包圖的三個關鍵差異:**
1. **「查找路由項」不是一行註解** — 那是<u>整個階段①</u>,`__find_rr_leaf` 就藏在裡面(FIB6 路由表 trie 走訪)。
2. **鄰居子系統不送 NS** — IPv4 送 ARP;IPv6 loopback ::1 **不送鄰居請求(NS)**,只本地 `ndisc_constructor` 建鄰居項 → 這就是為什麼 ndisc「建構部分必留、送包部分可拿」。
3. **不走實體 NIC** — 沒有 `igb_xmit_frame`/RingBuffer/硬中斷;改 `loopback_xmit → netif_rx` **直接折返回接收堆疊**往上走。
