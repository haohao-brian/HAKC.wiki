## I, Background

IP 地址可以 分成四種：unicast, anycast, multicast, broadcast. IPv4 支援上面四種；IPv6 僅支援前三種，不支援 boardcast。

IPv6 沒有 broadcast,它的「廣播」角色由 multicast 取代，使用者透過設定封包的目標 IPv6 地址來決定要走unicast or multicast (例如 ff02::1 就相當於「這條 link 上所有節點」)。

以我們的實驗本身來說，只會用到 unicast，送udp封包到 loopback (daddr地址是 ::1)是 unicast address。整個實驗過程包含從開機並且insmod ipv6.ko 一路到中間的init module 的 register loopback device 到最後的 user program 執行 兩個 syscall：create socket and recvfrom。

值得注意的是，雖然本身user program只有送封包到 unicast IPv6 地址上，但是 multicast IP 會強制地被一些 kernel process 用到，例如：如果有修改實驗去設定真正的網卡（非loopback的網卡）例如：介面 up 就會去走到 鄰居探索並且開始牽扯 DAD/RS/MLD/NS 並送封包到 multicast 地址上。

## I, rtnl_notify

linux kernel 的函數 `rtnl_notify` 的主要目標,是把「狀態變更」用 netlink multicast 廣播給「訂閱了對應 RTNLGRP_* 群組」的所有 socket(實務上就是 user-space 訂閱者)。 `rtnl_notify` 帶一個 group 參數(例如 RTNLGRP_IPV6_ROUTE),只發給訂那個群組的 socket,不是所有 netlink socket。

rtnl_notify 和 nlmsg_notify 會分兩種情況：

① multicast:主目標,廣播給群組訂閱者。
② unicast 回發起者:只有 report 為真時才發(report = nlmsg_report(nlh),也就是發起者在請求裡設了 NLM_F_ECHO)。而且此時 ① 會用 exclude_portid 把發起者從廣播中排除,避免他收到兩份。

```c
void rtnl_notify(...)
{
        ...
        if (nlh)
                report = nlmsg_report(nlh);
        nlmsg_notify(rtnl, skb, pid, group, report, flags);
}
EXPORT_SYMBOL(rtnl_notify);


int nlmsg_notify(...)
{
        ...
        if (group) {
                err = nlmsg_multicast(sk, skb, exclude_portid, group, flags);
        }
        ...
        if (report) {
                err2 = nlmsg_unicast(sk, skb, portid);
        }
        return err;
}
EXPORT_SYMBOL(nlmsg_notify);
```