<p align="center">
<img width="518" height="348" alt="image" src="https://github.com/user-attachments/assets/47abe183-902a-45b3-bbe7-813137cedf72" />
</p>

<br></br>

## 0. Introduction
Linux中每個進程都是用task_struct來表示的。每個task_struct都要關聯到一個命名空間對象nsproxy，而nsproxy又包含了網路命名空間(netns)。對於網卡設備和socket來說，通過自己的成員(field)來直接表明自己的歸屬，如圖所示。
拿網路設備舉例，只有歸屬到當前 Namespace 下的時候才能通過 ifconfig 看到。