
<img width="800" height="286" alt="image" src="https://github.com/user-attachments/assets/0e680a9b-324d-41b6-8943-1b42dd0ef70f" />


第一件事情是先克隆一個新的skb，這裡重點說明為什麼需要skb clone。因為skb後續在調用網路層，最後到達網卡發送的時候，這個skb會被釋放掉。但是因為TCP需要支援`封包丟失重傳`，在收到對方的ACK以前，這個skb不能被刪除。所以kerenl 的做法就是在每一次調用網卡發送的時候，實際上傳遞出去的是skb的一個拷貝。等收到ACK再真正刪除。
<br></br>
第二件事情是修改skb中的 `TCP header`，根據實際情況把TCP header設置好。這裡要介紹一個小技巧，skb內部其實包含了網路網路協議中所有的header。在設置TCP header的時候，只是把pointer只巷skb合適的位置。後面離開傳輸層，進入網路層有需要設置IP header的時候，那時候再把指針挪一挪就好了。
<br></br>
<img width="900" height="712" alt="image" src="https://github.com/user-attachments/assets/747ebaad-c701-40e0-aa0f-fc320f743b0e" />
