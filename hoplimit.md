## What is hoplimit?
  hoplimit 是 IPv6 封包標頭裡的一個欄位(一個數字,典型值 64),作用是防止封包在網路裡無限繞圈:
  - 送出時設一個初始值(如 64)。
  - 每經過一台路由器,就減 1。
  - 減到 0 → 該路由器直接把封包丟掉,並回一個 ICMPv6「Time Exceeded」給來源。
其實就是 IPv4 的 TTL(Time To Live)在 IPv6 的名字 —— 一模一樣的東西,只是改叫 hoplimit
<br></br>
## ip6_dst_hoplimit
  送包時如果程式沒指定 hoplimit,kernel 要填一個預設值。ip6_dst_hoplimit(dst) 就是去拿這個預設:
  1. 先看這條路由有沒有設定 hoplimit metric;
  2. 沒有的話,讀這張網卡的預設 idev->cnf.hop_limit(就是 /proc/sys/net/ipv6/conf/<介面>/hop_limit,通常 64)。


  這就是它為什麼要 dst->dev → idev → cnf.hop_limit —— 去讀「這張介面預設每個封包給幾跳」。跟 nexthop 的
  dev→idev(讀 ignore_routes_with_linkdown)碰巧走同樣的物件鏈,但讀的是不同欄位、為了不同目的。

由於目前 kernel 使用 MTE-kernel，目前我還沒有寫到設定hoplimit這一個值相關的功能，所以目前的就是先暫時 early return 跳過下面程式碼，永遠返回預設值 64。

```diff
diff --git a/MTE-kernel/net/ipv6/output_core.c b/MTE-kernel/net/ipv6/output_core.c
index 5f6f6ff99..bd0b9cc6a 100644
--- a/MTE-kernel/net/ipv6/output_core.c
+++ b/MTE-kernel/net/ipv6/output_core.c
@@ -134,6 +134,13 @@ EXPORT_SYMBOL(ip6_find_1stfragopt);
 #if IS_ENABLED(CONFIG_IPV6)
 int ip6_dst_hoplimit(struct dst_entry *dst)
 {
+#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
+        /* DELIBERATE BEHAVIOR DEVIATION (not a HAKC-transparent fix): return the
+         * IPv6 default hoplimit directly, skipping the dst->dev -> idev->cnf read
+         * (and the RTAX_HOPLIMIT metric). Avoids re-signing dst->dev on the warm
+         * cached-route send path. IGNORES conf/<if>/hop_limit + per-route metric. */
+        return 64; /* IPV6_DEFAULT_HOPLIMIT */
+#endif
        int hoplimit = dst_metric_raw(dst, RTAX_HOPLIMIT);
        if (hoplimit == 0) {
                struct net_device *dev = dst->dev;
```