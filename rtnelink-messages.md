<img width="782" height="537" alt="image" src="https://github.com/user-attachments/assets/efabd23c-5a31-47d4-9730-5c9802f79011" />
<br></br>
You can create a netlink socket from userspace in a very similar way to ordinary BSD-style sockets, like this, for
example: socket(AF_NETLINK, SOCK_RAW, NETLINK_ROUTE). Then you should create a sockaddr_nl object (instance
of the netlink socket address structure), initialize it, and use the standard BSD sockets API (such as bind(), sendmsg(),
recvmsg(), and so on). The sockaddr_nl structure represents a netlink socket address in userspace or in the kernel.
<br></br>
Following is a user c program, 

<br></br>

```c
/* nlmon.c — listen for rtnetlink notifications (like a tiny `ip monitor`)
 * build: gcc -O2 -o nlmon nlmon.c ; run: ./nlmon  (另一個終端跑 ip link set eth0 up) */
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <linux/netlink.h>
#include <linux/rtnetlink.h>

int main(void)
{
    /* ① 建 netlink socket:AF_NETLINK + NETLINK_ROUTE(rtnetlink bus) */
    int fd = socket(AF_NETLINK, SOCK_RAW, NETLINK_ROUTE);

    /* ② 位址:nl_groups 打開想訂閱的多播群組 */
    struct sockaddr_nl sa;
    memset(&sa, 0, sizeof(sa));
    sa.nl_family = AF_NETLINK;
    sa.nl_groups = RTMGRP_LINK | RTMGRP_IPV6_IFADDR | RTMGRP_IPV6_ROUTE; /* 訂閱:介面/位址/路由 */

    /* ③ bind = 訂閱這些群組 */
    bind(fd, (struct sockaddr *)&sa, sizeof(sa));

    /* ④ 迴圈收 kernel 廣播來的 rtnetlink 訊息 */
    char buf[8192];
    for (;;) {
        int len = recv(fd, buf, sizeof(buf), 0);
        for (struct nlmsghdr *nh = (struct nlmsghdr *)buf;
             NLMSG_OK(nh, len); nh = NLMSG_NEXT(nh, len)) {
            if (nh->nlmsg_type == NLMSG_DONE) break;
            /* RTM_NEWLINK=16, RTM_NEWADDR=22(v6), RTM_NEWROUTE=24 … */
            printf("got rtnetlink msg: type=%u len=%u\n",
                   nh->nlmsg_type, nh->nlmsg_len);
        }
    }
    return 0;
}

```
<br></br>

---

# rtnl_notify：核心怎麼把「我改了什麼」廣播出去

## 一、rtnl_notify 是什麼、在哪一層

```c
/* net/core/rtnetlink.c:728 —— 注意路徑是 net/core，不是 net/ipv6 */
void rtnl_notify(struct sk_buff *skb, struct net *net, u32 pid, u32 group,
                 struct nlmsghdr *nlh, gfp_t flags)
{
	struct sock *rtnl = net->rtnl;              /* 該 netns 的 rtnetlink socket */
	int report = 0;
	if (nlh) report = nlmsg_report(nlh);        /* 回應請求才 echo；自發通知 nlh=NULL */
	nlmsg_notify(rtnl, skb, pid, group, report, flags);
}
```

- **層**：控制面／設定通知，**不是資料面**。
- **子系統**：rtnetlink，在 `net/core/`，**協定無關、ipv4/ipv6 共用同一個函式**，只差傳進去的 `RTNLGRP_*` group。
- **跟 udp/tcp 完全無關**：它送的是 `RTM_*` 設定訊息，不是 transport 資料。

---

## 二、觸發源：多源匯流 → 單一出口 → 扇出訂閱者

**「會寫入的 netlink sendmsg」只是其中一個觸發源，不是唯一。** 很多 notify 是核心自發的，跟任何 sendmsg 無關：

![rtnl_notify 的觸發源](rtnl-notify-triggers.png)

| # | 觸發源 | 鏈（本樹實際行號） | 執行脈絡 |
|---|---|---|---|
| ① | 使用者寫入請求 | `sendmsg(AF_NETLINK)` → `rtnetlink_rcv_msg` → doit handler 改狀態 → notify | `ip` 的 process context（可睡眠） |
| ② | 模組載入／註冊 | `inet6_init → addrconf_init`（af_inet6.c:1373）→ `for_each_netdev → ipv6_add_dev`（addrconf.c:524） | insmod 的行程・**完全沒有 sendmsg** |
| ③ | 定時器／工作佇列 | `INIT_DELAYED_WORK(dad_work)`（addrconf.c:1185）→ `addrconf_dad_work`（:4188）→ `addrconf_dad_completed`（:4316）→ `ipv6_ifa_notify(RTM_NEWADDR)` | **kworker 核心執行緒**・沒有任何使用者行程 |
| ④ | 收到封包觸發 | 收到 RA → `ndisc_rcv`（ndisc.c:1989）→ `ndisc_router_discovery` → `addrconf_prefix_rcv`（ndisc.c:1700）→ `inet6_prefix_notify`（addrconf.c:2926） | **軟中斷 softirq**・不能睡眠 → 只能 `GFP_ATOMIC` |

> **脈絡差異直接決定 GFP flag**：①②③ 在 process context 可以 `GFP_KERNEL`；④ 在 softirq 只能 `GFP_ATOMIC`。

---

## 三、控制面全鏈（以 `ip link set enp0s2 up` 為例，逐層標示）

![控制面 rtnetlink 通知路徑](ctrl-plane-layers.png)

### 3.1 分層矩陣（七層都追過並對抗驗證）

| 層 | 走不走 | 走的是什麼 |
|---|---|---|
| socket / proto_ops 分派 | ✅ | `netlink_sendmsg`（af_netlink.c:1844），跟 `inet6_sendmsg` **同層平輩** |
| **傳輸層 L4** | ❌ | **唯一完全不碰的一層** |
| 網路層 | ✅ | `addrconf_notify`（ipv6 控制面那半） |
| 鄰居子系統 | ✅ | `ndisc_netdev_event`（notifier，不送封包） |
| 網路裝置子系統 | ✅ | **設定門** `dev_change_flags`（dev.c:8574）→ `__dev_open`（:1493）—— **不是**傳送門 `dev_queue_xmit` |
| 驅動程式 | ✅ | `ops->ndo_open`（dev.c:1525）= `virtnet_open`；**`lo` 的 `loopback_ops` 沒有 `.ndo_open`** |
| 硬中斷 | ❌ | 全程 process context |

### 3.2 為什麼 netlink 不是 L4（鐵證）

`struct proto netlink_proto`（af_netlink.c:615）**只有** `.name` / `.owner` / `.obj_size`；沒有 `.sendmsg` / `.recvmsg` / `.connect` / `.hash` / `.get_port`。對照 `udpv6_prot`（udp.c:1771）是全套 L4 op。
→ **netlink 是扁平的 protocol family，底下沒有 L4／L3 分層**，所以它「屬於 socket/proto_ops 分派層」，但不屬於「TCP/IP 協議棧」。

### 3.3 kernel socket vs user socket —— 送出的終點不同

```c
/* netlink_unicast, af_netlink.c:1314 */
if (netlink_is_kernel(sk))
    return netlink_unicast_kernel(sk, skb, ssk);   /* ← rtnetlink 走這條 */
...
return netlink_sendskb(sk, skb);                    /* ← user socket 才排隊 */
```

```c
/* netlink_unicast_kernel, af_netlink.c:1293 */
nlk->netlink_rcv(skb);   /* 直接函式呼叫・同步・不排隊 */
consume_skb(skb);
```

**含意**：`ip link set enp0s2 up` 的**整個請求處理**（改旗標、開介面、呼叫驅動、廣播通知）**全部在那一個 `sendmsg()` 的堆疊裡同步跑完**才返回。所以 `ndo_open` 失敗的 errno 能一路 return 回 userspace，`ip` 才印得出精確錯誤。

### 3.4 進 `net/core/dev.c` 有「兩道門」

| 門 | 入口 | 目的 | 誰走 |
|---|---|---|---|
| **傳送門** | `dev_queue_xmit()` | 把封包送出去 | 資料面 |
| **設定門** | `dev_change_flags()` / `dev_open()` / `dev_set_mtu()` … | 叫裝置改設定 | 控制面 |

同一個子系統、同一個 `net_device` 物件，**兩個完全不同的用途**。

---

## 四、pub/sub 的性質（錯過就沒有）

```c
/* netlink_broadcast_filtered, af_netlink.c */
sk_for_each_bound(sk, &nl_table[ssk->sk_protocol].mc_list)
    do_one_broadcast(sk, &info);      /* 只發給「此刻已 bind 訂閱」的 socket */
consume_skb(skb);
if (info.delivered) return 0;
return -ESRCH;                        /* 沒人訂 → 訊息永遠消失 */
```

- **訂閱必須在事件之前**。廣播那一刻你沒 bind，就永遠錯過（**沒有重播、沒有緩衝**）。
- 一旦 clone 進了你的 `sk_receive_queue`，才輪到「你想拿再拿」。
- 比喻：**廣播電台，不是信箱。**

### 實驗順序（要看到通知，順序不能反）

```bash
# 1) 先開監聽（先訂閱！）
ip monitor link addr route &
# 2) 再觸發事件
ip link set enp0s2 up
```

---

## 五、HAKC 在這條路上的三個介入點

| # | 位置 | 動作 | 為什麼是這個動作 |
|---|---|---|---|
| 1 | `inet6_ifinfo_notify` 剛 `nlmsg_new` 之後 | **transfer**（`hakc_transfer_to_clique` skb + `skb->data`/`head`） | skb 是 **ipv6 自己 alloc、自己擁有** → 取得所有權，改記憶體 tag |
| 2 | `inet6_fill_ifinfo` 開頭 | **sign**（`hakc_sign_pointer_with_color(idev->dev)`） | `net_device` 是 **core 共享** → 只簽指標、**不動記憶體** |
| 3 | 交給 `rtnl_notify` 前 | **strip**（`hakc_skb_to_core`） | 交給**未插樁的 core**，它會 clone/free、把 `head`·`data` 當 raw 指標算 |

> 三個原語各出現一次，構成完整生命週期：**transfer 收進來 → 用（期間 sign 借用別人的東西）→ strip 交出去**。
> 判準：**自己擁有的 → transfer；別人共享的 → sign；交出去給不檢查的人 → strip。**
> 參見 [Why struct net_device can only use hakc_sign_pointer_with_color but not hakc_transfer_to_clique?](https://github.com/haohao-brian/HAKC/wiki/Why-struct-net_device-can-only-use-hakc_sign_pointer_with_color-but-not-hakc_transfer_to_clique%3F)

---

## 六、訊息本身怎麼組出來（`inet6_ifinfo_notify` → `inet6_fill_ifinfo`）

**建構套路**：skb 配下去就不能長大，所以必須「**先算上界 → 一次配足 → 逐段 put → 失敗就 cancel**」。

```c
/* addrconf.c:6007 —— 先算「最壞情況要多大」 */
static inline size_t inet6_if_nlmsg_size(void)
{
	return NLMSG_ALIGN(sizeof(struct ifinfomsg))
	     + nla_total_size(IFNAMSIZ)           /* IFLA_IFNAME    */
	     + nla_total_size(MAX_ADDR_LEN)       /* IFLA_ADDRESS   */
	     + nla_total_size(4)                  /* IFLA_MTU       */
	     + nla_total_size(4)                  /* IFLA_LINK      */
	     + nla_total_size(1)                  /* IFLA_OPERSTATE */
	     + nla_total_size(inet6_ifla6_size());/* IFLA_PROTINFO  */
}
```

```c
/* addrconf.c:6371 —— 逐段 put */
nlh = nlmsg_put(skb, portid, seq, event, sizeof(*hdr), flags);  /* 放頭＋預留 payload */
hdr = nlmsg_data(nlh);                       /* 填 ifinfomsg 固定欄位 */
nla_put_string(skb, IFLA_IFNAME, dev->name); /* 逐個 put TLV 屬性 */
nla_put_u32(skb, IFLA_MTU, dev->mtu);
protoinfo = nla_nest_start_noflag(skb, IFLA_PROTINFO);   /* 巢狀屬性 */
inet6_fill_ifla6_attrs(skb, idev, 0);
nla_nest_end(skb, protoinfo);                /* 回填這層 nest 長度 */
nlmsg_end(skb, nlh);                         /* 定案：回填 nlmsg_len */
...
nla_put_failure:
	nlmsg_cancel(skb, nlh);                  /* 倒帶：tail 退回，當沒寫過 */
```

三個要點：
1. **`nlmsg_end` 為什麼存在**——`nlmsg_len` 要等全部 put 完才知道，所以「先放頭（長度空著）→ 一路 put → 最後回填」。
2. **TLV 的意義**——未來加新屬性時，舊的 userspace 解析器看到不認識的 type 就跳過，不會壞掉。這是 netlink 能演進二十年的原因。
3. **`nlmsg_cancel` 的優雅**——skb 只是「tail 往前推」，撤銷只需把 tail 移回原位，不用 free、不用清空。

### 配不到記憶體時怎麼辦（可靠性設計）

```c
errout:
	if (err < 0)
		rtnl_set_sk_err(net, RTNLGRP_IPV6_IFINFO, err);
```
送不出通知時**不能默默吞掉**（否則 userspace 以為什麼都沒發生），所以核心**在所有訂閱者的 socket 上設 error**——userspace 下次 `recvmsg` 拿到錯誤，就知道「我漏掉狀態了，該重新 dump 一次」。
