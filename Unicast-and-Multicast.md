## I, Background

IP 地址可以 分成四種：unicast, anycast, multicast, broadcast. IPv4 支援上面四種；IPv6 僅支援前三種，不支援 boardcast。

IPv6 沒有 broadcast,它的「廣播」角色由 multicast 取代，使用者透過設定封包的目標 IPv6 地址來決定要走unicast or multicast (例如 ff02::1 就相當於「這條 link 上所有節點」)。

以我們的實驗本身來說，只會用到 unicast，送udp封包到 loopback (daddr地址是 ::1)是 unicast address。整個實驗過程包含從開機並且insmod ipv6.ko 一路到中間的init module 的 register loopback device 到最後的 user program 執行 兩個 syscall：create socket and recvfrom。

值得注意的是，雖然本身user program只有送封包到 unicast IPv6 地址上，但是 multicast IP 會強制地被一些 kernel process 用到，例如：如果有修改實驗去設定真正的網卡（非loopback的網卡）例如：介面 up 就會去走到 鄰居探索並且開始牽扯 DAD/RS/MLD/NS 並送封包到 multicast 地址上。

## II, Background

