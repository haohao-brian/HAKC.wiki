
<img width="567" height="449" alt="image" src="https://github.com/user-attachments/assets/099bebb8-2877-48bf-ab53-97c2bbca2671" />

## Global Variables(共享資料)

HAKC的世界裡面
data可以被分為兩種類型：

**第一種：borrow型資料:** caller把mte-color轉過去callee以後，callee只暫時具有data所有權，callee結束return以後，必須把data的mte-color復原回去caller的。
設計上為了方便管理，所有borrow型的struct都被alloc在silver_clique裡面。幾乎從silver借出的data都要歸還回來。
e.g. struct net, struct sock, 

**第二種：transfer型資料:** caller把mte-color轉過去callee以後，callee具有永遠的data所有權，caller不會再要求復原mte-color。
e.g. struct net_device

## Clique Function
HAKC的世界裡面 每一個function都一定會被分配到一個顏色：red,green或各種顏色，但是不可以是silver的，不存在silver的function。每一個function可以存取對應相同顏色的data。限制存取的方法，是在fucntion裡面的load, store前塞check_hakc_data_access，進行mte+pac check。function可以從global variables拿到data，拿到data的mte-color取決於上一個function使用者把它設定成什麼顏色。

## 為什麼有些function在使用Global Variables(共享資料)會發生color mismatch 進而 check_hakc_data_access fail？
執行中，目前function遇到check_hakc_data_access fail可以被分為下列兩種情況：

**case 1:** 上一個function把mte-color塗成mte-color A，但是目前的func的顏色是color B，所以目前function無法執行。

**case 2:** 上一個function把mte-color塗成silver，但是目前的func的顏色是color B，所以目前function無法執行。

## 遇到check_hakc_data_access fail的solution，要如何更新設計？
系統設計和測試過程中，會發現有一些設計缺陷：發現目前callee function裡面有check_hakc_data_access fail時，可以有以下處理方式。

**如果是case 1:** 可以在上一個fucntion的caller site去加入hakc_transfer_to_clique，讓上一個function去把global data transfer(交棒)給目前function。

**如果是case 2:** 由於上一個function把mte-color塗成silver，那就是目前function自己要去silver裡面把data borrow出來。用hakc_transfer_to_clique去把data從silver轉到目前fucntion的color。

