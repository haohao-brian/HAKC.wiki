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