
## 1. Introduction
HAKC 自訂的小 struct(arch/arm64/kernel/hakc/hakc.c:34。它就是一張**「percpu 指標的描述卡」:
```c
struct percpu_info {
    void *signed_addr;              // ① 傳進來的原始指標(可能帶 HAKC 簽章)
    bool  is_percpu, is_dynamic;    // ③ 分類結果
    void *percpu_addr;              // ② 剝掉簽章後的「乾淨 token」
};
```
```c
  
  ┌─────────────┬─────────────────────────────────────────────┬──────────────────────────────┐
  │    field    │                    meanings                 │        examples              │
  ├─────────────┼─────────────────────────────────────────────┼──────────────────────────────┤
  │             │                                             │ net->ipv6.icmp_sk            │
  │ signed_addr │                                             │             = alloc_percpu() │
  │             │                                             │                              │
  ├─────────────┼─────────────────────────────────────────────┼──────────────────────────────┤
  │ percpu_addr │ strip PAC off signed_addr                   │                              │
  │             │ (clean signed_addr upper 16 bit to 0xffff)  │                              │
  ├─────────────┼─────────────────────────────────────────────┼──────────────────────────────┤
  │ is_percpu   │ Is this pointer __percpu?                   │                              │
  ├─────────────┼─────────────────────────────────────────────┼──────────────────────────────┤
  │             │ alloc_percpu(dynamically) or                │                              │
  │ is_dynamic  │ DEFINE_PER_CPU(statically)                  │ is_dynamic_percpu_address 1  │
  │             │                                             │                              │
  └─────────────┴─────────────────────────────────────────────┴──────────────────────────────┘
  
```

## 2. `get_percpu_info()` 做兩件事(fill in percpu_info)
```c
static inline bool get_percpu_info(struct percpu_info *info)
{
    // 【工作一】剝簽章 → 拿乾淨 token
    if (addr_is_signed(info->signed_addr))
        info->percpu_addr = HAKC_GET_SAFE_PTR(info->signed_addr);   // 有簽 → 剝掉
    else
        info->percpu_addr = info->signed_addr;                      // 本來就乾淨

    // 【工作二】分類:靜態 or 動態 percpu?
    if (is_kernel_percpu_address(percpu_addr) ||
        is_module_percpu_address(percpu_addr)) {
        info->is_percpu = true; info->is_dynamic = false;  // 靜態(DEFINE_PER_CPU)
        return true;
    }
    if (is_dynamic_percpu_address(percpu_addr)) {
        info->is_percpu = true; info->is_dynamic = true;   // 動態(alloc_percpu)← 我們這條
        ...
```
- 工作一(剝簽章)是重點:傳進來的指標可能高位帶著 claque/PAC,但 per_cpu_ptr(p, cpu) = p + offset 的算術需要乾淨的 token(bits[63:48]=0)才會對 —— 這正好呼應你上一題問的「token 不是 VA」。所以 get_percpu_info 先用 HAKC_GET_SAFE_PTR 把身分/簽章洗掉,得到 percpu_addr。
- 工作二(分類):用 is_kernel/module_percpu_address(靜態)和 is_dynamic_percpu_address(動態)判斷,填 is_percpu/is_dynamic。

兩個關鍵 helper:
- addr_is_signed(p) —— 判斷 p 高位有沒有 HAKC 簽章。
- HAKC_GET_SAFE_PTR(p) —— 把簽章剝掉,還原成乾淨位址/token。

它怎麼接進 mte_transfer_percpu
```c
// hakc_transfer_percpu_to_clique 裡:
struct percpu_info pcpu_info;
pcpu_info.signed_addr = original;        // 填①(輸入)
get_percpu_info(&pcpu_info);             // 填②③(剝簽章 + 分類)
return mte_transfer_percpu(&pcpu_info, size, claque_id, color, false);
```
所以 mte_transfer_percpu 裡你看到的 pcpu_info->percpu_addr,就是這張卡上「乾淨 token」那一格;它拿去 per_cpu_ptr(pcpu_info->percpu_addr, cpu) 逐顆上色,全都建立在「這個 token 是乾淨的、bits[63:48]=0」這個前提上。
