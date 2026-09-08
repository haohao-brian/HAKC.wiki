## 協議棧（Socket）處理
netif_receive_skb 函數會根據`packet`的協議進行處理，假如是udp包，將包依次送到 ip_rcv, udp_rcv 等等協議處理函數中進行處理，如圖2.12所示。
<br></br>
<img width="900" height="360" alt="image" src="https://github.com/user-attachments/assets/a982bd46-460b-4698-9ed4-f537df64c8e9" />
<br></br>
```c
//file: net/core/dev.c
int netif_reive_skb(struct sk_buff *skb){
     //RPS處理函數，先忽略
     ...
     return __netif_receive_skb(skb);
}

static int __netif_reive_skb(struct sk_buff *skb){
     ...
     ret = __netif_receive_skb_core(skb, false);
}

static int __netif_reive_skb_core(struct sk_buff *skb, bool pfmemalloc){
     ...
     // pcap 邏輯，這裡會將數據送入抓包點。tcpdump就是從這個入口獲取包的
     list_for_each_entry_rcu(){
         if (!ptype->dev || ptype->dev == skb->dev){
             if (pt_prev)
                 ret = deliever_skb(skb, pt_prev, orig_dev);
             pt_prev = ptype;
         }
     }

     ...
     list_for_each_entry_rcu(ptype, &ptype_base[pntohs(type) & PTYPE_HASH_MASK], list){
          if (ptype->type == type && (ptype->dev == null_or_dev || ptype->dev == skb->dev || ptype->dev == orign_dev))
              if (pt_prev)
                  ret = deliver_skb(skb, pt_prev, orig_dev);
              pt_prev = ptype;
     }
}

```
<br></br>
<img width="900" height="441" alt="image" src="https://github.com/user-attachments/assets/e78fadb0-567d-4581-b95b-8425a11fe735" />
<br></br>

<br></br>
<img width="900" height="417" alt="image" src="https://github.com/user-attachments/assets/73748d5a-bb5e-4c3e-93fa-f976977c9ebf" />
<br></br>
