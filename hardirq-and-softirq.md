## I, hardirq
<img width="900" height="437" alt="image" src="https://github.com/user-attachments/assets/d5594218-bc2d-4be5-8c34-7037353fe163" />
首先，當data frame從網路線到達網卡的時候，第一站是網卡的接收隊列。網卡在分配給自己的 RingBuffer 中尋找可用的內存位置，找到以後 DMA 引擎會把數據 DMA 到 網卡之前關聯的內存裡。

<img width="900" height="432" alt="image" src="https://github.com/user-attachments/assets/a48bd6ed-8d71-4f3e-a232-e7103df5cc0a" />