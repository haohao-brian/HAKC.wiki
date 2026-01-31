Step 1：判斷 F 是否是 “可能跨 clique 進來的入口”

若符合任一項，就標記 is_boundary_entry(F)=true：
	•	F 的 address 被存進 function pointer（ops table / notifier / work/timer/rcu callback）
	•	F 是 exported / module entry / framework callback
	•	F 被 indirect call 觸達（call target 不靜態已知）

Step 2：只對「會被使用成 memory base」的 pointer arg 插

對每個 pointer 參數 arg：
	•	若 arg 的 def-use 裡出現：
	•	load/store 透過它或它衍生的 GEP
	•	或傳進你們定義的「需要本 clique representation」的函式
	•	才需要在 entry 做 arg = hakc_transfer_to_clique(...) 或 arg = hakc_sign_pointer_with_color(...)（依語意）

否則不插。

Case Study:
1. static bool reqsk_queue_unlink
static direct call, PMCPass 沒把它視為跨-clique 邊界, req 的「跨 clique」性質來自 shared-origin（queue/hash/list）

為什麼 reqsk_queue_unlink 看起來像「要入口 transfer」？

因為它是 static helper，但它吃的 req 很可能是從 framework/資料結構/queue 裡拿出來的共享物件，而且進來馬上 deref 一堆欄位。
如果 PMCPass 沒有在「把 req 交給這個 helper 的那個 call site」插 transfer，那 entry 不補就會 NOT CORRECT。

所以它不是 “所有 function 都要插”，而是：
	•	它剛好落在「跨 clique 的資料流進來」但「call site 沒被你們 pass 覆蓋」的那一類。



要怎麼「把 shared-origin 找出來」？

你現在的 IR 只能告訴你：%1 被傳給 reqsk_queue_unlink。
要知道 %1 到底是不是從 shared queue 出來的，你要去找 誰呼叫 inet_csk_reqsk_queue_drop。

在 .ll 裡找 caller（如果你有其他 ipv4 的 .ll）

```
rg -n "call void @inet_csk_reqsk_queue_drop" net/ipv4/*.ll
```


