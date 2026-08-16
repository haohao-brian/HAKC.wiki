  - tcpv6_net_init 是 ipv6 的 pernet init,但它沒有 wrapper → net 沒被轉進 ipv6。
  - 對比:其他 pernet init 都有 wrapper 轉 net —— addrconf_init_net、ipv6_proc_init_net 都是
  DEFINE_HAKC_OUTSIDE_TRANSFER_FUNC(...) 包起來、在 wrapper 裡 net = hakc_transfer_to_clique(net, 
  sizeof(*net), ...)。
  
  → 所以正解是:給 tcpv6_net_init 補一個同樣的 wrapper、轉 net。這是 Bucket-A 的正當修法(補上該做卻漏做的 
  transfer),不是 workaround。