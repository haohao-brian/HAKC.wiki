<img width="900" height="360" alt="image" src="https://github.com/user-attachments/assets/a982bd46-460b-4698-9ed4-f537df64c8e9" />
<br></br>

## 協議棧（Socket）處理
netif_receive_skb 函數會根據`packet`的協議進行處理，假如是udp包，將包依次送到 ip_rcv, udp_rcv 等等協議處理函數中進行處理，如圖2.12所示。
<br></br>
<img width="900" height="441" alt="image" src="https://github.com/user-attachments/assets/e78fadb0-567d-4581-b95b-8425a11fe735" />
<br></br>

<br></br>
<img width="900" height="417" alt="image" src="https://github.com/user-attachments/assets/73748d5a-bb5e-4c3e-93fa-f976977c9ebf" />
<br></br>
