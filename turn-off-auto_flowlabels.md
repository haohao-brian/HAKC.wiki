
```bash
echo 0 > /proc/sys/net/ipv6/auto_flowlabels
```

ECMP = Equal-Cost Multi-Path(等價多路徑路由)。 
一般路由到一個目的地,只挑「一條最佳路徑」(cost/metric 最低那條)。
但很多時候到同一目的地有好幾條 cost 相同的路徑(例如一台機器接兩台上游路由器、或資料中心裡多條等價鏈路)。
只用一條 → 其他等價鏈路白白閒置。
ECMP = 把這些等價路徑「同時用」,流量分散上去做負載平衡(頻寬翻倍 + 冗餘)。

問題:同一條連線的封包必須走同一條路徑(否則封包亂序、TCP 效能爛),但不同連線要分散。所以 ECMP 路由器對每個封包的 flow 資訊做 hash 來挑路徑:
同 flow → hash 一樣 → 同一條路徑(不亂序);
不同 flow → hash 不同 → 分散到不同路徑。

= 關掉自動 flow label → ip6_make_flowlabel 會走提早 return(我們剛看到的 auto_flowlabels == OFF 那條)→ skb_get_hash_flowi6 那段 hash 路徑就不執行,出去的封包 flow label = 0