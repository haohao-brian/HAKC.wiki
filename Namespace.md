<p align="center">
<img width="920" height="720" alt="image" src="https://github.com/user-attachments/assets/5ac6bb31-a3e6-49fd-a43e-33fa74da8b2a" />
</p>

<br></br>

## 0. Introduction
Linux中每個進程都是用task_struct來表示的。每個task_struct都要關聯到一個命名空間對象nsproxy，而nsproxy又包含了網路命名空間(netns)。對於網卡設備和socket來說，通過自己的成員(field)來直接表明自己的歸屬，如圖所示。
拿網路設備舉例，只有歸屬到當前 Namespace 下的時候才能通過 ifconfig 看到。