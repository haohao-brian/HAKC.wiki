# 指標 vs object — HAKC 修改的系統模型

> 目的:用**一個模型**解釋「為什麼要加一堆 helper」。讀完後,`hakc_ip6_ignore_linkdown`、`hakc_dev_net`、`hakc_sign_netdev`、`hakc_skb_to_core`… 全都變成**同一件事的不同實例**,不再是拼接的補丁。
>
> 延伸:[[route-loopup]](這頁的一個實例)。

---

## 一、模型:一根指標 = 「身分」+「標籤」

一根 64-bit 指標拆成兩半:

```
┌─────────────── 高 16 bit ───────────────┬──────── 低 48 bit ────────┐
│  PAC 簽章 + 顏色  =「標籤」              │  位址  =「身分」          │
│  (這根指標屬於哪個 compartment/clique)  │  (指向記憶體裡哪個 object)│
└──────────────────────────────────────────┴───────────────────────────┘
```

- **身分(低 48 bit)**:指向哪個 object。撕掉標籤後就剩它。
- **標籤(高位 PAC)**:這根指標「屬於誰」——用哪個 clique 的金鑰簽的。

**關鍵事實**:同一個 object,可以有很多根指向它的指標,**各自帶不同標籤**。標籤不是 object 的屬性,是**指標的屬性**。

---

## 二、保護在「指標」上,不在「object」上

- object 就是記憶體裡那個 struct(`fib6_nh`、`net_device`、`inet6_dev`…)。它**不記錄「誰能用我」**。
- 在 **codegenN**,MTE tag-check 是**關的**(TCF=NONE)→ enforcement **完全靠指標上的 PAC 標籤**,跟 object 的記憶體 tag 無關。
- 所以 HAKC 的檢查是在問**指標**:「你這根指標的標籤,是不是我這個 compartment?」

> 核心:**「指標 vs object」的問題,永遠是「指標的標籤對不對」,而不是「object 本身好不好」。** object 的資料從頭到尾都是對的,錯的只是「拿來指它的那根指標,標籤不是我要的 clique」。

---

## 三、HAKC 檢查 = `autia` 問一個是非題

ipv6 的碼屬於 **RED clique**(`HAKC_MODULE_CLAQUE(2, RED_CLIQUE, …)`)。當 ipv6 插樁碼要 deref 一根指標:

```
CPU 用 RED 的金鑰對這根指標做 autia:
   標籤 == RED   → 通過,正常 deref
   標籤 != RED   → autia 失敗 → FEAT_FPAC → 硬體 fault → 崩(do_ptrauth)
   (沒標籤/raw)  → 也失敗 → 崩
```

（FEAT_FPAC 的意義:驗**失敗就當場硬崩**,不是默默放行。）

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
