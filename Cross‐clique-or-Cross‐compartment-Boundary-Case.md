### Case 1 : Callback / function pointer (Most Common Case)

只要是透過 function pointer 進來的，幾乎都要當成邊界：
	•	struct proto_ops / net_protocol / packet_type / inet_connection_sock 這類 ops table 的成員（你這條線上就很多）
	•	notifier chain callback（register_netdevice_notifier 之類）
	•	workqueue / timer / tasklet / softirq / NAPI / RCU callback（work_struct, timer_list, call_rcu…）

原因：caller 是框架/排程器，不一定在你同 clique；caller-side 很難保證「每次都已 transfer」。

👉 這類通常「應該在 call site 插 transfer/sign」，但如果你抓不到所有 call site，就要在 entry 做保底。

### Case 2 : Exported symbol / module entry

	•	EXPORT_SYMBOL* 的函式
	•	module init/exit、netns ops、sysctl handler 等「框架會呼叫」的點

原因：它們是跨檔、跨模組、跨 clique 最容易進來的點。

### Case 3：從 shared memory（你定義的 shared heap / shared struct field）load 出 pointer 後要用

這類不一定是「入口」，但常常需要在第一次使用前 transfer/sign：
	•	p = load ...（從共享結構、全域、pernet/percpu、hash table、list node field 等）
	•	然後 p->field / *p / memcpy(p,...) / GEP p, ...

原因：load 出來的 representation 可能屬於別的 clique；你必須在本 clique 使用前轉換。

注意：這類比較像「load-site sanitization」，不一定要 function entry。
