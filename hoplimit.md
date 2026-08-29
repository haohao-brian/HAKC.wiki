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


```c
@@ -139,12 +139,30 @@ int ip6_dst_hoplimit(struct dst_entry *dst)
                struct net_device *dev = dst->dev;
                struct inet6_dev *idev;
 
+#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
+               /* dst->dev is raw/other-clique on the warm cached route path; re-sign
+                * dev + idev (and dev_net in the idev==NULL branch) for the ipv6 clique
+                * so ->ip6_ptr / ->cnf authenticate. Same as hakc_ip6_ignore_linkdown. */
+               dev = (struct net_device *)hakc_sign_pointer_with_color(
+                       HAKC_GET_SAFE_PTR((void *)dev), __claque_id, false);
+#endif
                rcu_read_lock();
                idev = __in6_dev_get(dev);
+#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
+               idev = (struct inet6_dev *)hakc_sign_pointer_with_color(
+                       HAKC_GET_SAFE_PTR((void *)idev), __claque_id, false);
+               if (idev)
+                       hoplimit = idev->cnf.hop_limit;
+               else
+                       hoplimit = ((struct net *)hakc_sign_pointer_with_color(
+                               HAKC_GET_SAFE_PTR((void *)dev_net(dev)), __claque_id,
+                               false))->ipv6.devconf_all->hop_limit;
+#else
                if (idev)
                        hoplimit = idev->cnf.hop_limit;
                else
                        hoplimit = dev_net(dev)->ipv6.devconf_all->hop_limit;
+#endif
                rcu_read_unlock();
        }
        return hoplimit;
```