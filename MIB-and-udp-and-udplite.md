<img width="900" height="547" alt="image" src="https://github.com/user-attachments/assets/9ee0e73b-3449-4e39-abb9-fa29c244ecaf" />
<br></br>

## I, Management Information Base(MIB)

每個協定定義自己的 MIB(它對外公開哪些統計)。Linux 就把這些每個協定的計數器表存在記憶體(那些 struct *_mib),再透過 /proc/net/snmp、/proc/net/snmp6 秀出來給 snmpd、netstat -s 之類的工具讀。

以 linux 裡面 `net/ipv6/udp.c` 的命名潛規則來說，一顆計數器叫做 mib 並且為一個整數，多顆 mib 組成計數器陣列 mibs[]，**計數器陣列**通常全部被一個 __percpu percpu 指向，命名規則為 `struct *_mib __percpu`，其中的`*`取決於網卡支援的協議名稱，計數器陣列的一些例子：struct udp_mib __percpu, struct tcp_mib __percpu, etc.，並且支援多核心同時access，所以須注意 race condition，可以參考上面的指標關係圖。

以 實驗 `start-server-ampere.sh` 來說(送一顆udp封包，實驗送的封包走的協議非udplite，為普通udp)，會撞到兩個計數器（如上圖所示）。udp可以細分為： udplite 和 普通 udp，下面展開説。

## II, 為什麼 struct udp_mib __percpu 統計要再進一步細分 udp / udplite ?

普通 UDP 的 checksum:UDP 的檢查碼涵蓋整個封包(header + 全部 payload)。只要 payload 任何一個 bit 壞掉,checksum 對不上 → 整包丟掉。

UDP-Lite(RFC 3828) 改成:讓應用程式自己指定「checksum 只保護前面 N bytes」(例如只保護 header、或 header + 關鍵資料),後面的 payload 不做檢查。所以 payload 有幾個 bit 壞掉 → 照樣送給應用程式,不丟包。

udplite 給能容忍錯誤的媒體用 —— 例如即時語音/視訊 codec(VoIP、串流)。這類 codec 拿到「幾個 bit 壞掉的音框」,往往比「整包丟失」好處理(壞一點點 = 小雜訊,丟整包 = 卡頓)。在容易出錯的鏈路(無線) 上特別有用:UDP 會丟包,UDP-Lite 把「半壞的」也交出去讓 codec 自己想辦法。它是不同的協定號(IPPROTO_UDPLITE = 136,UDP 是 17)。

因為它們是兩個不同協定(不同協定號、不同 socket:SOCK_DGRAM + IPPROTO_UDPLITE)。就像 TCP 和 UDP 的統計要分開一樣,你才能在 /proc/net/snmp6 看到「UDP 走了多少 / UDP-Lite 走了多少」各自的量。

