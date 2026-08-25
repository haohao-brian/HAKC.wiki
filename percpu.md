## Zero, Introduction
`percpu pointer` can be classified into three types: **(I)module-static**, **(II)kernel-static**, **(III)dynamic**.
Note that module-static and kernel-static used the same macro `DEFINE_PER_CPU_ALIGNED` in c. The difference is that c file is set to `obj-y`(in vmlinux) or `obj-m`(in *.ko). Same macro but in different file can be loaded into different section. 

HAKC skip protecting **(II)kernel-static** cases. HAKC protects percpu pointer **(I)module-static** and **(III)dynamic**. For **(I)module-static** cases, HAKC  modified module-loader to detect all module-static percpu and do mte color at module-load time (note: only mte color, no `pacia` to the pointer, further `pacia` to the pointer is needed at module-runtime) and for **(III)dynamic** cases, HAKC supports an API function called `hakc_transfer_percpu_to_clique` but this API function needs to be instrumented by human.

## I, module-static percpu
For example.
```c
// net/ipv6/route.c:139
static DEFINE_PER_CPU_ALIGNED(struct uncached_list, rt6_uncached_list);
  
// 存取(route.c:143)
struct uncached_list *ul = raw_cpu_ptr(&rt6_uncached_list);
```

## II, kernel-static percpu

For example. 
```c
// net/core/dev.c:404   (net/core 是核心網路,永遠 built-in)
DEFINE_PER_CPU_ALIGNED(struct softnet_data, softnet_data);
  
// 存取(dev.c:3120)
sd = this_cpu_ptr(&softnet_data);
```

## III, dynamic percpu

For example. 
```c
// net/ipv6/addrconf.c:341  (snmp6_alloc_dev,一個網卡建 inet6_dev 時)
idev->stats.ipv6 = alloc_percpu(struct ipstats_mib);
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART_IPV6)
    idev->stats.ipv6 = hakc_transfer_percpu_to_clique(idev->stats.ipv6,
                          sizeof(struct ipstats_mib), __claque_id, __color);
#endif
```


## IV, module-static percpu and moduleloader
module 載入時 → RED 那輪 → 把 mod->percpus[RED](即 ipv6 模組 RED percpu section,含 rt6_uncached_list)的每個 CPU 副本,用 mte_set_mem_tag_range 上色成 RED。 所以 memory 確實被 loader 上色了,存取端只差一個簽名(PMCPass 漏的那塊,發現 C)—— 這跟我 sign-only 補簽後崩點前進的 runtime 結果一致。

```c
// kernel/module.c:700-712(percpu_modalloc)
  
for_each_hakc_color(idx, color)
{
     result = percpu_modalloc_shdr(mod, &info->sechdrs[info->index.hakc_pcpu[idx]],
                                   &mod->percpu_sizes[idx], &mod->percpus[idx]);
     ...                           
     if (mod->percpu_sizes[idx] > 0) {
           int cpu;
           for_each_possible_cpu (cpu) {
               hakc_color_address(                       // ← 707: 對每個 CPU 的副本上色
                   per_cpu_ptr(mod->percpus[idx], cpu),  
                  color, mod->percpu_sizes[idx]);
          }       
     }   
}

#define for_each_hakc_color(idx, color) \
    for (idx = 0, color = START_CLIQUE; idx < HAKC_COLOR_COUNT; idx++, color++)
```

Dynamic percpu is not like static percpu, you get to know the address range at compile time and booting time(in dmesg). 
```c
bool is_dynamic_percpu_address(unsigned long addr) {
	struct pcpu_chunk *chunk, *next;
	int slot;
	enum pcpu_chunk_type type;
	struct list_head *pcpu_slot;

	void __percpu *base = __pcpu_ptr_to_addr(addr);

	/* is it in the dynamic region (first chunk)? */
	if (pcpu_addr_in_chunk(pcpu_first_chunk, base)) {
		return true;
	}

	for (type = 0; type < PCPU_NR_CHUNK_TYPES; type++) {
		pcpu_slot = pcpu_chunk_list(type);
		for (slot = 0; slot < pcpu_nr_slots; slot++) {
			list_for_each_entry_safe (chunk, next, &pcpu_slot[slot],
						  list) {
				if (pcpu_addr_in_chunk(chunk, base)) {
					return true;
				}
			}
		}
	}
	return false;
}
EXPORT_SYMBOL(is_dynamic_percpu_address);
```

## 0. Background

| Field | static | dynamic |
| --- | --- | --- |
| Memory Address Allocation | decided at compile time <br> DEFINE_PER_CPU | decided at runtime <br> alloc_percpu |
| section | alloc_percpu | percpu chunk(執行期 allocator 配,可能在 vmalloc) |
| lifecycle | 永遠存在,不會 free  | 可 free_percpu() 釋放  |
| Detection | is_kernel_percpu_address(核心) <br> is_module_percpu_address(模組) |  is_dynamic_percpu_address  |

 → 真正「需要分」的理由,一句話:static 的 void __percpu * 已經是可直接定址的 VA;dynamic 的是
  offset,得先翻成真位址再翻回。

dynamic percpu: 
void __percpu * 是 raw offset,不是可直接用的位址,得先 pcpu_ptr_to_addr 翻成真位址、處理完再 addr_to_pcpu_ptr 翻回 offset 形式。
翻譯公式(mm/percpu.c,SMP):
  pcpu_ptr_to_addr(p)  = p + pcpu_base_addr - __per_cpu_start
  addr_to_pcpu_ptr(a)  = a - pcpu_base_addr + __per_cpu_start

static percpu: 
static 路徑用 raw_cpu_ptr 繞過它

  ▎ 「HAKC 用 get_percpu_info 先把那個 void __percpu * 洗乾淨(static top16=0xffff、dynamic 
  ▎ top16=0,兩者都不算 signed,不剝)並分類。處理上作者本想分兩條:static 的 void __percpu * 是真 
  ▎ VA,raw_cpu_ptr 直接上色;dynamic 的是 offset,得 pcpu_ptr_to_addr↔addr_to_pcpu_ptr 
  ▎ 來回翻。pcpu_ptr_to_addr = p + pcpu_base_addr − __per_cpu_start,兩者共用同一公式。但那條 
  ▎ static early-return 在這版是註解掉的,實際上兩種都走 dynamic 那條 flat 上色路 —— 這就是 bug 
  ▎ 的所在。」


## 1. Introduction
HAKC 自訂的小 struct(arch/arm64/kernel/hakc/hakc.c:34。它就是一張**「percpu 指標的描述卡」:
```c
struct percpu_info {
    void *signed_addr;              // ① 傳進來的原始指標(可能帶 HAKC 簽章)
    bool  is_percpu, is_dynamic;    // ③ 分類結果
    void *percpu_addr;              // ② 剝掉簽章後的「乾淨 token」
};
```

| Field | Meanings | Examples |
| --- | --- | --- |
| signed_addr |  | `net->ipv6.icmp_sk = alloc_percpu()` |
| percpu_addr | strip PAC off signed_addr <br> (clean signed_addr upper 16 bit to 0xffff)  | |
| is_percpu   | Is this pointer __percpu?                   |                              |
| is_dynamic  | DEFINE_PER_CPU(statically) or alloc_percpu(dynamically) | is_dynamic_percpu_address 1  |


## 2. `get_percpu_info()` 做兩件事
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
