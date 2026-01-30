# Sink-driven CHECK_BUT_OLD_BASE report (ipv6-ll.tgz)

- Generated: 2026-01-30 (Asia/Taipei)

- Input IR bundle: ipv6-ll.tgz

- Method: **sink-driven** (only keep cases where the *old base actually reaches a deref sink*, and transfer cases only when a pointer loaded from shared memory reaches `check_hakc_data_access` without any prior transfer/sign on that value).

- Output: **only 'true culprit' candidates**


---

## A) 應改成用 safe typed base（rewriting 問題）

### A-1. addrconf.ir.ll :: addrconf_verify_rtnl

- check @ line **317**; sink @ line **323**

- old base: `%26` ; safe: `%204`


**Context @ check (±10 lines)**

```llvm
   307: %struct.linux_binfmt = type opaque
   308: %struct.mm_context_t = type { %struct.atomic64_t, i8*, %struct.refcount_struct, i8*, i64 }
   309: %struct.core_state = type { %struct.atomic_t, %struct.core_thread, %struct.completion }
   310: %struct.core_thread = type { %struct.task_struct*, %struct.core_thread* }
   311: %struct.kioctx_table = type opaque
   312: %struct.mmu_notifier_subscriptions = type opaque
   313: %struct.uprobes_state = type { %struct.xol_area* }
   314: %struct.xol_area = type opaque
   315: %struct.vmacache = type { i64, [4 x %struct.vm_area_struct*] }
   316: %struct.task_rss_stat = type { i32, [4 x i32] }
   317: %struct.restart_block = type { i64 (%struct.restart_block*)*, %union.anon.26 }
   318: %union.anon.26 = type { %struct.anon.27 }
   319: %struct.anon.27 = type { i32*, i32, i32, i32, i64, i32* }
   320: %struct.pid = type { %struct.refcount_struct, i32, %struct.spinlock, [4 x %struct.hlist_head], %struct.hlist_head, %struct.wait_queue_head, %struct.callback_head, [1 x %struct.upid] }
   321: %struct.upid = type { i32, %struct.pid_namespace* }
   322: %struct.pid_namespace = type { %struct.kref, %struct.idr, %struct.callback_head, i32, %struct.task_struct*, %struct.kmem_cache*, i32, %struct.pid_namespace*, %struct.fs_pin*, %struct.user_namespace*, %struct.ucounts*, i32, %struct.ns_common }
   323: %struct.kmem_cache = type opaque
   324: %struct.fs_pin = type opaque
   325: %struct.posix_cputimers = type { [3 x %struct.posix_cputimer_base], i32, i32 }
   326: %struct.posix_cputimer_base = type { i64, %struct.timerqueue_head }
   327: %struct.nameidata = type opaque
```


**Context @ sink (±10 lines)**

```llvm
   313: %struct.uprobes_state = type { %struct.xol_area* }
   314: %struct.xol_area = type opaque
   315: %struct.vmacache = type { i64, [4 x %struct.vm_area_struct*] }
   316: %struct.task_rss_stat = type { i32, [4 x i32] }
   317: %struct.restart_block = type { i64 (%struct.restart_block*)*, %union.anon.26 }
   318: %union.anon.26 = type { %struct.anon.27 }
   319: %struct.anon.27 = type { i32*, i32, i32, i32, i64, i32* }
   320: %struct.pid = type { %struct.refcount_struct, i32, %struct.spinlock, [4 x %struct.hlist_head], %struct.hlist_head, %struct.wait_queue_head, %struct.callback_head, [1 x %struct.upid] }
   321: %struct.upid = type { i32, %struct.pid_namespace* }
   322: %struct.pid_namespace = type { %struct.kref, %struct.idr, %struct.callback_head, i32, %struct.task_struct*, %struct.kmem_cache*, i32, %struct.pid_namespace*, %struct.fs_pin*, %struct.user_namespace*, %struct.ucounts*, i32, %struct.ns_common }
   323: %struct.kmem_cache = type opaque
   324: %struct.fs_pin = type opaque
   325: %struct.posix_cputimers = type { [3 x %struct.posix_cputimer_base], i32, i32 }
   326: %struct.posix_cputimer_base = type { i64, %struct.timerqueue_head }
   327: %struct.nameidata = type opaque
   328: %struct.sysv_sem = type { %struct.sem_undo_list* }
   329: %struct.sem_undo_list = type opaque
   330: %struct.sysv_shm = type { %struct.list_head }
   331: %struct.fs_struct = type opaque
   332: %struct.files_struct = type opaque
   333: %struct.io_uring_task = type opaque
```


**Why this is rewriting (solid)**: the sink’s address/value depends on the pre-check typed base, but does **not** depend on the `check_hakc_data_access` return value (safe base).


---

### A-2. anycast.ir.ll :: ipv6_sock_ac_drop

- check @ line **91**; sink @ line **100**

- old base: `%37` ; safe: `%70`


**Context @ check (±10 lines)**

```llvm
    81: %struct.timerqueue_node = type { %struct.rb_node, i64 }
    82: %struct.hrtimer_clock_base = type { %struct.hrtimer_cpu_base*, i32, i32, %struct.seqcount_raw_spinlock, %struct.hrtimer*, %struct.timerqueue_head, i64 ()*, i64 }
    83: %struct.hrtimer_cpu_base = type { %struct.raw_spinlock, i32, i32, i32, i8, i32, i16, i16, i32, i64, %struct.hrtimer*, i64, %struct.hrtimer*, [8 x %struct.hrtimer_clock_base] }
    84: %struct.seqcount_raw_spinlock = type { %struct.seqcount }
    85: %struct.timerqueue_head = type { %struct.rb_root_cached }
    86: %struct.cpumask = type { [4 x i64] }
    87: %union.rcu_special = type { i32 }
    88: %struct.rcu_node = type opaque
    89: %struct.sched_info = type { i64, i64, i64, i64 }
    90: %struct.plist_node = type { i32, %struct.list_head, %struct.list_head }
    91: %struct.vmacache = type { i64, [4 x %struct.vm_area_struct*] }
    92: %struct.task_rss_stat = type { i32, [4 x i32] }
    93: %struct.restart_block = type { i64 (%struct.restart_block*)*, %union.anon.21 }
    94: %union.anon.21 = type { %struct.anon.22 }
    95: %struct.anon.22 = type { i32*, i32, i32, i32, i64, i32* }
    96: %struct.pid = type { %struct.refcount_struct, i32, %struct.spinlock, [4 x %struct.hlist_head], %struct.hlist_head, %struct.wait_queue_head, %struct.callback_head, [1 x %struct.upid] }
    97: %struct.wait_queue_head = type { %struct.spinlock, %struct.list_head }
    98: %struct.upid = type { i32, %struct.pid_namespace* }
    99: %struct.pid_namespace = type { %struct.kref, %struct.idr, %struct.callback_head, i32, %struct.task_struct*, %struct.kmem_cache*, i32, %struct.pid_namespace*, %struct.fs_pin*, %struct.user_namespace*, %struct.ucounts*, i32, %struct.ns_common }
   100: %struct.idr = type { %struct.xarray, i32, i32 }
   101: %struct.xarray = type { %struct.spinlock, i32, i8* }
```


**Context @ sink (±10 lines)**

```llvm
    90: %struct.plist_node = type { i32, %struct.list_head, %struct.list_head }
    91: %struct.vmacache = type { i64, [4 x %struct.vm_area_struct*] }
    92: %struct.task_rss_stat = type { i32, [4 x i32] }
    93: %struct.restart_block = type { i64 (%struct.restart_block*)*, %union.anon.21 }
    94: %union.anon.21 = type { %struct.anon.22 }
    95: %struct.anon.22 = type { i32*, i32, i32, i32, i64, i32* }
    96: %struct.pid = type { %struct.refcount_struct, i32, %struct.spinlock, [4 x %struct.hlist_head], %struct.hlist_head, %struct.wait_queue_head, %struct.callback_head, [1 x %struct.upid] }
    97: %struct.wait_queue_head = type { %struct.spinlock, %struct.list_head }
    98: %struct.upid = type { i32, %struct.pid_namespace* }
    99: %struct.pid_namespace = type { %struct.kref, %struct.idr, %struct.callback_head, i32, %struct.task_struct*, %struct.kmem_cache*, i32, %struct.pid_namespace*, %struct.fs_pin*, %struct.user_namespace*, %struct.ucounts*, i32, %struct.ns_common }
   100: %struct.idr = type { %struct.xarray, i32, i32 }
   101: %struct.xarray = type { %struct.spinlock, i32, i8* }
   102: %struct.kmem_cache = type opaque
   103: %struct.fs_pin = type opaque
   104: %struct.ucounts = type { %struct.hlist_node, %struct.user_namespace*, %struct.kuid_t, i32, [10 x %struct.atomic_t] }
   105: %struct.ns_common = type { %struct.atomic64_t, %struct.proc_ns_operations*, i32 }
   106: %struct.proc_ns_operations = type opaque
   107: %struct.prev_cputime = type { i64, i64, %struct.raw_spinlock }
   108: %struct.posix_cputimers = type { [3 x %struct.posix_cputimer_base], i32, i32 }
   109: %struct.posix_cputimer_base = type { i64, %struct.timerqueue_head }
   110: %struct.key = type { %struct.refcount_struct, i32, %union.anon.28, %struct.rw_semaphore, %struct.key_user*, i8*, %union.anon.29, i64, %struct.kuid_t, %struct.kgid_t, i32, i16, i16, i16, i64, %union.anon.30, %union.anon.34, %struct.key_restriction* }
```


**Why this is rewriting (solid)**: the sink’s address/value depends on the pre-check typed base, but does **not** depend on the `check_hakc_data_access` return value (safe base).


---

### A-3. ip6_fib.ir.ll :: fib6_add_rt2node

- check @ line **412**; sink @ line **433**

- old base: `%282` ; safe: `%307`


**Context @ check (±10 lines)**

```llvm
   402: %struct.tcf_proto = type { %struct.tcf_proto*, i8*, i32 (%struct.sk_buff*, %struct.tcf_proto*, %struct.tcf_result*)*, i16, i32, i8*, %struct.tcf_proto_ops*, %struct.tcf_chain*, %struct.spinlock, i8, %struct.refcount_struct, %struct.callback_head, %struct.hlist_node }
   403: %struct.tcf_result = type { %union.anon.139 }
   404: %union.anon.139 = type { %struct.anon.140 }
   405: %struct.anon.140 = type { i64, i32 }
   406: %struct.tcf_proto_ops = type { %struct.list_head, [16 x i8], i32 (%struct.sk_buff*, %struct.tcf_proto*, %struct.tcf_result*)*, i32 (%struct.tcf_proto*)*, void (%struct.tcf_proto*, i1, %struct.netlink_ext_ack*)*, i8* (%struct.tcf_proto*, i32)*, void (%struct.tcf_proto*, i8*)*, i32 (%struct.net*, %struct.sk_buff*, %struct.tcf_proto*, i64, i32, %struct.nlattr**, i8**, i1, i1, %struct.netlink_ext_ack*)*, i32 (%struct.tcf_proto*, i8*, i8*, i1, %struct.netlink_ext_ack*)*, i1 (%struct.tcf_proto*)*, void (%struct.tcf_proto*, %struct.tcf_walker*, i1)*, i32 (%struct.tcf_proto*, i1, i32 (i32, i8*, i8*)*, i8*, %struct.netlink_ext_ack*)*, void (%struct.tcf_proto*, i8*)*, void (%struct.tcf_proto*, i8*)*, void (i8*, i32, i64, i8*, i64)*, i8* (%struct.net*, %struct.tcf_chain*, %struct.nlattr**, %struct.netlink_ext_ack*)*, void (i8*)*, i32 (%struct.net*, %struct.tcf_proto*, i8*, %struct.sk_buff*, %struct.tcmsg*, i1)*, i32 (%struct.net*, %struct.tcf_proto*, i8*, %struct.sk_buff*, %struct.tcmsg*, i1)*, i32 (%struct.sk_buff*, %struct.net*, i8*)*, %struct.module*, i32 }
   407: %struct.tcf_walker = type opaque
   408: %struct.gnet_dump = type { %struct.spinlock*, %struct.sk_buff*, %struct.nlattr*, i32, i32, i32, i8*, i32, %struct.tc_stats }
   409: %struct.tc_stats = type { i64, i32, i32, i32, i32, i32, i32, i32 }
   410: %struct.qdisc_size_table = type { %struct.callback_head, %struct.list_head, %struct.tc_sizespec, i32, [0 x i16] }
   411: %struct.tc_sizespec = type { i8, i8, i16, i32, i32, i32, i32, i32 }
   412: %struct.net_rate_estimator = type opaque
   413: %struct.gnet_stats_basic_cpu = type { %struct.gnet_stats_basic_packed, %struct.u64_stats_sync }
   414: %struct.qdisc_skb_head = type { %struct.sk_buff*, %struct.sk_buff*, i32, %struct.spinlock }
   415: %struct.gnet_stats_basic_packed = type { i64, i64 }
   416: %struct.gnet_stats_queue = type { i32, i32, i32, i32, i32 }
   417: %struct.xdp_dev_bulk_queue = type opaque
   418: %struct.xps_dev_maps = type { %struct.callback_head, [0 x %struct.xps_map*] }
   419: %struct.xps_map = type { i32, i32, %struct.callback_head, [0 x i16] }
   420: %struct.mini_Qdisc = type { %struct.tcf_proto*, %struct.tcf_block*, %struct.gnet_stats_basic_cpu*, %struct.gnet_stats_queue*, %struct.callback_head }
   421: %struct.possible_net_t = type { %struct.net* }
   422: %union.anon.143 = type { i8* }
```


**Context @ sink (±10 lines)**

```llvm
   423: %struct.garp_port = type opaque
   424: %struct.mrp_port = type opaque
   425: %struct.device = type { %struct.kobject, %struct.device*, %struct.device_private*, i8*, %struct.device_type*, %struct.bus_type*, %struct.device_driver*, i8*, i8*, %struct.mutex, %struct.dev_links_info, %struct.dev_pm_info, %struct.dev_pm_domain*, %struct.em_perf_domain*, %struct.irq_domain*, %struct.dev_pin_info*, %struct.list_head, %struct.dma_map_ops*, i64*, i64, i64, %struct.bus_dma_region*, %struct.device_dma_parameters*, %struct.list_head, %struct.dma_coherent_mem*, %struct.cma*, %struct.dev_archdata, %struct.device_node*, %struct.fwnode_handle*, i32, i32, i32, %struct.spinlock, %struct.list_head, %struct.class*, %struct.attribute_group**, void (%struct.device*)*, %struct.iommu_group*, %struct.dev_iommu*, i8 }
   426: %struct.device_private = type opaque
   427: %struct.device_type = type { i8*, %struct.attribute_group**, i32 (%struct.device*, %struct.kobj_uevent_env*)*, i8* (%struct.device*, i16*, %struct.kuid_t*, %struct.kgid_t*)*, void (%struct.device*)*, %struct.dev_pm_ops* }
   428: %struct.dev_pm_ops = type { i32 (%struct.device*)*, void (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)* }
   429: %struct.bus_type = type { i8*, i8*, %struct.device*, %struct.attribute_group**, %struct.attribute_group**, %struct.attribute_group**, i32 (%struct.device*, %struct.device_driver*)*, i32 (%struct.device*, %struct.kobj_uevent_env*)*, i32 (%struct.device*)*, void (%struct.device*)*, i32 (%struct.device*)*, void (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*, i64)*, i32 (%struct.device*)*, i32 (%struct.device*)*, i32 (%struct.device*)*, %struct.dev_pm_ops*, %struct.iommu_ops*, %struct.subsys_private*, %struct.lock_class_key, i8 }
   430: %struct.iommu_ops = type opaque
   431: %struct.subsys_private = type opaque
   432: %struct.lock_class_key = type {}
   433: %struct.device_driver = type { i8*, %struct.bus_type*, %struct.module*, i8*, i8, i32, %struct.of_device_id*, %struct.acpi_device_id*, i32 (%struct.device*)*, void (%struct.device*)*, i32 (%struct.device*)*, void (%struct.device*)*, i32 (%struct.device*, i64)*, i32 (%struct.device*)*, %struct.attribute_group**, %struct.attribute_group**, %struct.dev_pm_ops*, void (%struct.device*)*, %struct.driver_private* }
   434: %struct.of_device_id = type opaque
   435: %struct.acpi_device_id = type opaque
   436: %struct.driver_private = type opaque
   437: %struct.dev_links_info = type { %struct.list_head, %struct.list_head, %struct.list_head, %struct.list_head, i8, i32 }
   438: %struct.dev_pm_info = type { %struct.pm_message, i16, i32, %struct.spinlock, %struct.list_head, %struct.completion, %struct.wakeup_source*, i8, %struct.hrtimer, i64, %struct.work_struct, %struct.wait_queue_head, %struct.wake_irq*, %struct.atomic_t, %struct.atomic_t, i16, i32, i32, i32, i32, i32, i64, i64, i64, i64, %struct.pm_subsys_data*, void (%struct.device*, i32)*, %struct.dev_pm_qos* }
   439: %struct.pm_message = type { i32 }
   440: %struct.wakeup_source = type { i8*, i32, %struct.list_head, %struct.spinlock, %struct.wake_irq*, %struct.timer_list, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, %struct.device*, i8 }
   441: %struct.wake_irq = type opaque
   442: %struct.pm_subsys_data = type { %struct.spinlock, i32, %struct.list_head, %struct.pm_domain_data* }
   443: %struct.pm_domain_data = type opaque
```


**Why this is rewriting (solid)**: the sink’s address/value depends on the pre-check typed base, but does **not** depend on the `check_hakc_data_access` return value (safe base).


---

### A-4. ip6_fib.ir.ll :: fib6_node_lookup

- check @ line **12**; sink @ line **34**

- old base: `%8` ; safe: `%10`


**Context @ check (±10 lines)**

```llvm
     2: source_filename = "net/ipv6/ip6_fib.c"
     3: target datalayout = "e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128"
     4: target triple = "aarch64-unknown-linux-gnu"
     5: 
     6: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
     7: module asm "__kstrtab_fib6_info_destroy_rcu:\09\09\09\09\09"
     8: module asm "\09.asciz \09\22fib6_info_destroy_rcu\22\09\09\09\09\09"
     9: module asm "__kstrtabns_fib6_info_destroy_rcu:\09\09\09\09\09"
    10: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    11: module asm "\09.previous\09\09\09\09\09\09"
    12: module asm "\09.section \22___ksymtab_gpl+fib6_info_destroy_rcu\22, \22a\22\09"
    13: module asm "\09.balign\094\09\09\09\09\09"
    14: module asm "__ksymtab_fib6_info_destroy_rcu:\09\09\09\09"
    15: module asm "\09.long\09fib6_info_destroy_rcu- .\09\09\09\09"
    16: module asm "\09.long\09__kstrtab_fib6_info_destroy_rcu- .\09\09\09"
    17: module asm "\09.long\09__kstrtabns_fib6_info_destroy_rcu- .\09\09\09"
    18: module asm "\09.previous\09\09\09\09\09"
    19: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    20: module asm "__kstrtab_HAKC_TRANSFER_fib6_info_destroy_rcu:\09\09\09\09\09"
    21: module asm "\09.asciz \09\22HAKC_TRANSFER_fib6_info_destroy_rcu\22\09\09\09\09\09"
    22: module asm "__kstrtabns_HAKC_TRANSFER_fib6_info_destroy_rcu:\09\09\09\09\09"
```


**Context @ sink (±10 lines)**

```llvm
    24: module asm "\09.previous\09\09\09\09\09\09"
    25: module asm "\09.section \22___ksymtab_gpl+HAKC_TRANSFER_fib6_info_destroy_rcu\22, \22a\22\09"
    26: module asm "\09.balign\094\09\09\09\09\09"
    27: module asm "__ksymtab_HAKC_TRANSFER_fib6_info_destroy_rcu:\09\09\09\09"
    28: module asm "\09.long\09HAKC_TRANSFER_fib6_info_destroy_rcu- .\09\09\09\09"
    29: module asm "\09.long\09__kstrtab_HAKC_TRANSFER_fib6_info_destroy_rcu- .\09\09\09"
    30: module asm "\09.long\09__kstrtabns_HAKC_TRANSFER_fib6_info_destroy_rcu- .\09\09\09"
    31: module asm "\09.previous\09\09\09\09\09"
    32: 
    33: %struct.claque_entry_token = type { i32, i64 }
    34: %struct.dst_metrics = type { [17 x i32], %struct.refcount_struct }
    35: %struct.refcount_struct = type { %struct.atomic_t }
    36: %struct.atomic_t = type { i32 }
    37: %struct.kmem_cache = type { %struct.kmem_cache_cpu*, i32, i64, i32, i32, %struct.reciprocal_value, i32, i32, %struct.kmem_cache_order_objects, %struct.kmem_cache_order_objects, %struct.kmem_cache_order_objects, i32, i32, void (i8*)*, i32, i32, i32, i8*, %struct.list_head, %struct.kobject, i32, i32, i32, [16 x %struct.kmem_cache_node*] }
    38: %struct.kmem_cache_cpu = type { i8**, i64, %struct.page*, %struct.page* }
    39: %struct.page = type { i64, %union.anon.21, %union.anon.82, %struct.atomic_t, %union.anon.83 }
    40: %union.anon.21 = type { %struct.anon.22 }
    41: %struct.anon.22 = type { %struct.list_head, %struct.address_space*, i64, i64 }
    42: %struct.address_space = type { %struct.inode*, %struct.xarray, i32, %struct.atomic_t, %struct.rb_root_cached, %struct.rw_semaphore, i64, i64, i64, %struct.address_space_operations*, i64, i32, %struct.spinlock, %struct.list_head, i8* }
    43: %struct.inode = type { i16, i16, %struct.kuid_t, %struct.kgid_t, i32, %struct.posix_acl*, %struct.posix_acl*, %struct.inode_operations*, %struct.super_block*, %struct.address_space*, i8*, i64, %union.anon.175, i32, i64, %struct.timespec64, %struct.timespec64, %struct.timespec64, %struct.spinlock, i16, i8, i8, i64, i64, %struct.rw_semaphore, i64, i64, %struct.hlist_node, %struct.list_head, %struct.bdi_writeback*, i32, i16, i16, %struct.list_head, %struct.list_head, %struct.list_head, %union.anon.176, %struct.atomic64_t, %struct.atomic64_t, %struct.atomic_t, %struct.atomic_t, %struct.atomic_t, %struct.atomic_t, %union.anon.177, %struct.file_lock_context*, %struct.address_space, %struct.list_head, %union.anon.178, i32, i32, %struct.fsnotify_mark_connector*, i8* }
    44: %struct.kuid_t = type { i32 }
```


**Why this is rewriting (solid)**: the sink’s address/value depends on the pre-check typed base, but does **not** depend on the `check_hakc_data_access` return value (safe base).


---

### A-5. mcast.ir.ll :: ipv6_sock_mc_drop

- check @ line **93**; sink @ line **100**

- old base: `%48` ; safe: `%72`


**Context @ check (±10 lines)**

```llvm
    83: %union.anon.28 = type { %struct.rb_node }
    84: %struct.rb_node = type { i64, %struct.rb_node*, %struct.rb_node* }
    85: %struct.key_user = type opaque
    86: %union.anon.29 = type { i64 }
    87: %union.anon.30 = type { %struct.keyring_index_key }
    88: %struct.keyring_index_key = type { i64, %union.anon.31, %struct.key_type*, %struct.key_tag*, i8* }
    89: %union.anon.31 = type { i64 }
    90: %struct.key_type = type opaque
    91: %union.anon.34 = type { %union.key_payload }
    92: %union.key_payload = type { [4 x i8*] }
    93: %struct.key_restriction = type { i32 (%struct.key*, %struct.key_type*, %union.key_payload*, %struct.key*)*, %struct.key*, %struct.key_type* }
    94: %struct.rw_semaphore = type { %struct.atomic64_t, %struct.atomic64_t, %struct.optimistic_spin_queue, %struct.raw_spinlock, %struct.list_head }
    95: %struct.optimistic_spin_queue = type { %struct.atomic_t }
    96: %struct.work_struct = type { %struct.atomic64_t, %struct.list_head, void (%struct.work_struct*)* }
    97: %struct.ucounts = type { %struct.hlist_node, %struct.user_namespace*, %struct.kuid_t, i32, [10 x %struct.atomic_t] }
    98: %struct.hlist_node = type { %struct.hlist_node*, %struct.hlist_node** }
    99: %struct.idr = type { %struct.xarray, i32, i32 }
   100: %struct.xarray = type { %struct.spinlock, i32, i8* }
   101: %struct.ns_common = type { %struct.atomic64_t, %struct.proc_ns_operations*, i32 }
   102: %struct.proc_ns_operations = type opaque
   103: %struct.proc_dir_entry = type opaque
```


**Context @ sink (±10 lines)**

```llvm
    90: %struct.key_type = type opaque
    91: %union.anon.34 = type { %union.key_payload }
    92: %union.key_payload = type { [4 x i8*] }
    93: %struct.key_restriction = type { i32 (%struct.key*, %struct.key_type*, %union.key_payload*, %struct.key*)*, %struct.key*, %struct.key_type* }
    94: %struct.rw_semaphore = type { %struct.atomic64_t, %struct.atomic64_t, %struct.optimistic_spin_queue, %struct.raw_spinlock, %struct.list_head }
    95: %struct.optimistic_spin_queue = type { %struct.atomic_t }
    96: %struct.work_struct = type { %struct.atomic64_t, %struct.list_head, void (%struct.work_struct*)* }
    97: %struct.ucounts = type { %struct.hlist_node, %struct.user_namespace*, %struct.kuid_t, i32, [10 x %struct.atomic_t] }
    98: %struct.hlist_node = type { %struct.hlist_node*, %struct.hlist_node** }
    99: %struct.idr = type { %struct.xarray, i32, i32 }
   100: %struct.xarray = type { %struct.spinlock, i32, i8* }
   101: %struct.ns_common = type { %struct.atomic64_t, %struct.proc_ns_operations*, i32 }
   102: %struct.proc_ns_operations = type opaque
   103: %struct.proc_dir_entry = type opaque
   104: %struct.ctl_table_set = type { i32 (%struct.ctl_table_set*)*, %struct.ctl_dir }
   105: %struct.ctl_dir = type { %struct.ctl_table_header, %struct.rb_root }
   106: %struct.ctl_table_header = type { %union.anon.36, %struct.completion*, %struct.ctl_table*, %struct.ctl_table_root*, %struct.ctl_table_set*, %struct.ctl_dir*, %struct.ctl_node*, %struct.hlist_head }
   107: %union.anon.36 = type { %struct.anon.37 }
   108: %struct.anon.37 = type { %struct.ctl_table*, i32, i32, i32 }
   109: %struct.completion = type { i32, %struct.swait_queue_head }
   110: %struct.swait_queue_head = type { %struct.raw_spinlock, %struct.list_head }
```


**Why this is rewriting (solid)**: the sink’s address/value depends on the pre-check typed base, but does **not** depend on the `check_hakc_data_access` return value (safe base).


---


## B) 應補 transfer_to_clique（taint 來源是 shared load）

**High-confidence only**: base type ∈ {`net_device*`, `inet6_dev*`, `rt6_info*`, `dst_entry*`, `fib6_info*`, `neighbour*`, `sk_buff*`} AND the value used in `check_hakc_data_access()` originates from a pointer `load`/`phi(load)` **and** there is **no** `hakc_transfer_to_clique` / `hakc_sign_pointer_with_color` on that value before the check.


### B-1. addrconf.ir.ll :: inet6_ifa_finish_destroy

- check @ line **19**

- base (shared-load): `%12` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
     9: module asm "__kstrtabns_ipv6_dev_get_saddr:\09\09\09\09\09"
    10: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    11: module asm "\09.previous\09\09\09\09\09\09"
    12: module asm "\09.section \22___ksymtab+ipv6_dev_get_saddr\22, \22a\22\09"
    13: module asm "\09.balign\094\09\09\09\09\09"
    14: module asm "__ksymtab_ipv6_dev_get_saddr:\09\09\09\09"
    15: module asm "\09.long\09ipv6_dev_get_saddr- .\09\09\09\09"
    16: module asm "\09.long\09__kstrtab_ipv6_dev_get_saddr- .\09\09\09"
    17: module asm "\09.long\09__kstrtabns_ipv6_dev_get_saddr- .\09\09\09"
    18: module asm "\09.previous\09\09\09\09\09"
    19: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    20: module asm "__kstrtab_ipv6_chk_addr:\09\09\09\09\09"
    21: module asm "\09.asciz \09\22ipv6_chk_addr\22\09\09\09\09\09"
    22: module asm "__kstrtabns_ipv6_chk_addr:\09\09\09\09\09"
    23: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    24: module asm "\09.previous\09\09\09\09\09\09"
    25: module asm "\09.section \22___ksymtab+ipv6_chk_addr\22, \22a\22\09"
    26: module asm "\09.balign\094\09\09\09\09\09"
    27: module asm "__ksymtab_ipv6_chk_addr:\09\09\09\09"
    28: module asm "\09.long\09ipv6_chk_addr- .\09\09\09\09"
    29: module asm "\09.long\09__kstrtab_ipv6_chk_addr- .\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-2. addrconf.ir.ll :: ipv6_create_tempaddr

- check @ line **10**

- base (shared-load): `%9` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
     1: ; ModuleID = 'net/ipv6/addrconf.c'
     2: source_filename = "net/ipv6/addrconf.c"
     3: target datalayout = "e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128"
     4: target triple = "aarch64-unknown-linux-gnu"
     5: 
     6: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
     7: module asm "__kstrtab_ipv6_dev_get_saddr:\09\09\09\09\09"
     8: module asm "\09.asciz \09\22ipv6_dev_get_saddr\22\09\09\09\09\09"
     9: module asm "__kstrtabns_ipv6_dev_get_saddr:\09\09\09\09\09"
    10: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    11: module asm "\09.previous\09\09\09\09\09\09"
    12: module asm "\09.section \22___ksymtab+ipv6_dev_get_saddr\22, \22a\22\09"
    13: module asm "\09.balign\094\09\09\09\09\09"
    14: module asm "__ksymtab_ipv6_dev_get_saddr:\09\09\09\09"
    15: module asm "\09.long\09ipv6_dev_get_saddr- .\09\09\09\09"
    16: module asm "\09.long\09__kstrtab_ipv6_dev_get_saddr- .\09\09\09"
    17: module asm "\09.long\09__kstrtabns_ipv6_dev_get_saddr- .\09\09\09"
    18: module asm "\09.previous\09\09\09\09\09"
    19: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    20: module asm "__kstrtab_ipv6_chk_addr:\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-3. addrconf.ir.ll :: addrconf_sysctl_proxy_ndp

- check @ line **90**

- base (shared-load): `%66` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
    80: module asm "\09.long\09ipv6_dev_find- .\09\09\09\09"
    81: module asm "\09.long\09__kstrtab_ipv6_dev_find- .\09\09\09"
    82: module asm "\09.long\09__kstrtabns_ipv6_dev_find- .\09\09\09"
    83: module asm "\09.previous\09\09\09\09\09"
    84: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    85: module asm "__kstrtab_addrconf_prefix_rcv_add_addr:\09\09\09\09\09"
    86: module asm "\09.asciz \09\22addrconf_prefix_rcv_add_addr\22\09\09\09\09\09"
    87: module asm "__kstrtabns_addrconf_prefix_rcv_add_addr:\09\09\09\09\09"
    88: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    89: module asm "\09.previous\09\09\09\09\09\09"
    90: module asm "\09.section \22___ksymtab_gpl+addrconf_prefix_rcv_add_addr\22, \22a\22\09"
    91: module asm "\09.balign\094\09\09\09\09\09"
    92: module asm "__ksymtab_addrconf_prefix_rcv_add_addr:\09\09\09\09"
    93: module asm "\09.long\09addrconf_prefix_rcv_add_addr- .\09\09\09\09"
    94: module asm "\09.long\09__kstrtab_addrconf_prefix_rcv_add_addr- .\09\09\09"
    95: module asm "\09.long\09__kstrtabns_addrconf_prefix_rcv_add_addr- .\09\09\09"
    96: module asm "\09.previous\09\09\09\09\09"
    97: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    98: module asm "__kstrtab_addrconf_add_linklocal:\09\09\09\09\09"
    99: module asm "\09.asciz \09\22addrconf_add_linklocal\22\09\09\09\09\09"
   100: module asm "__kstrtabns_addrconf_add_linklocal:\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-4. ip6_fib.ir.ll :: fib6_add_1

- check @ line **445**

- base (shared-load): `%317` type `%struct.fib6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
   435: %struct.acpi_device_id = type opaque
   436: %struct.driver_private = type opaque
   437: %struct.dev_links_info = type { %struct.list_head, %struct.list_head, %struct.list_head, %struct.list_head, i8, i32 }
   438: %struct.dev_pm_info = type { %struct.pm_message, i16, i32, %struct.spinlock, %struct.list_head, %struct.completion, %struct.wakeup_source*, i8, %struct.hrtimer, i64, %struct.work_struct, %struct.wait_queue_head, %struct.wake_irq*, %struct.atomic_t, %struct.atomic_t, i16, i32, i32, i32, i32, i32, i64, i64, i64, i64, %struct.pm_subsys_data*, void (%struct.device*, i32)*, %struct.dev_pm_qos* }
   439: %struct.pm_message = type { i32 }
   440: %struct.wakeup_source = type { i8*, i32, %struct.list_head, %struct.spinlock, %struct.wake_irq*, %struct.timer_list, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, %struct.device*, i8 }
   441: %struct.wake_irq = type opaque
   442: %struct.pm_subsys_data = type { %struct.spinlock, i32, %struct.list_head, %struct.pm_domain_data* }
   443: %struct.pm_domain_data = type opaque
   444: %struct.dev_pm_qos = type opaque
   445: %struct.dev_pm_domain = type { %struct.dev_pm_ops, i32 (%struct.device*)*, void (%struct.device*, i1)*, i32 (%struct.device*)*, void (%struct.device*)*, void (%struct.device*)* }
   446: %struct.em_perf_domain = type { %struct.em_perf_state*, i32, [0 x i64] }
   447: %struct.em_perf_state = type { i64, i64, i64 }
   448: %struct.irq_domain = type opaque
   449: %struct.dev_pin_info = type opaque
   450: %struct.dma_map_ops = type opaque
   451: %struct.bus_dma_region = type opaque
   452: %struct.device_dma_parameters = type { i32, i64 }
   453: %struct.dma_coherent_mem = type opaque
   454: %struct.cma = type opaque
   455: %struct.dev_archdata = type {}
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-5. mcast.ir.ll :: ip6_mc_del_src

- check @ line **198**

- base (shared-load): `%144` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
   188: %struct.hlist_bl_node = type { %struct.hlist_bl_node*, %struct.hlist_bl_node** }
   189: %struct.qstr = type { %union.anon.12, i8* }
   190: %union.anon.12 = type { i64 }
   191: %struct.lockref = type { %union.anon.14 }
   192: %union.anon.14 = type { i64 }
   193: %struct.dentry_operations = type { i32 (%struct.dentry*, i32)*, i32 (%struct.dentry*, i32)*, i32 (%struct.dentry*, %struct.qstr*)*, i32 (%struct.dentry*, i32, i8*, %struct.qstr*)*, i32 (%struct.dentry*)*, i32 (%struct.dentry*)*, void (%struct.dentry*)*, void (%struct.dentry*)*, void (%struct.dentry*, %struct.inode*)*, i8* (%struct.dentry*, i8*, i32)*, %struct.vfsmount* (%struct.path*)*, i32 (%struct.path*, i1)*, %struct.dentry* (%struct.dentry*, %struct.inode*)*, [24 x i8] }
   194: %struct.super_block = type { %struct.list_head, i32, i8, i64, i64, %struct.file_system_type*, %struct.super_operations*, %struct.dquot_operations*, %struct.quotactl_ops*, %struct.export_operations*, i64, i64, i64, %struct.dentry*, %struct.rw_semaphore, i32, %struct.atomic_t, i8*, %struct.xattr_handler**, %struct.hlist_bl_head, %struct.list_head, %struct.block_device*, %struct.backing_dev_info*, %struct.mtd_info*, %struct.hlist_node, i32, %struct.quota_info, %struct.sb_writers, i8*, i32, i64, i64, i32, %struct.fsnotify_mark_connector*, [32 x i8], %struct.uuid_t, i32, i32, %struct.mutex, i8*, %struct.dentry_operations*, i32, %struct.shrinker, %struct.atomic64_t, %struct.atomic64_t, i32, i32, %struct.workqueue_struct*, %struct.hlist_head, %struct.user_namespace*, %struct.list_lru, %struct.list_lru, %struct.callback_head, %struct.work_struct, %struct.mutex, i32, [44 x i8], %struct.spinlock, %struct.list_head, %struct.spinlock, %struct.list_head, [16 x i8] }
   195: %struct.file_system_type = type { i8*, i32, i32 (%struct.fs_context*)*, %struct.fs_parameter_spec*, %struct.dentry* (%struct.file_system_type*, i32, i8*, i8*)*, void (%struct.super_block*)*, %struct.module*, %struct.file_system_type*, %struct.hlist_head, %struct.lock_class_key, %struct.lock_class_key, %struct.lock_class_key, [3 x %struct.lock_class_key], %struct.lock_class_key, %struct.lock_class_key, %struct.lock_class_key }
   196: %struct.fs_context = type opaque
   197: %struct.fs_parameter_spec = type opaque
   198: %struct.lock_class_key = type {}
   199: %struct.super_operations = type { %struct.inode* (%struct.super_block*)*, void (%struct.inode*)*, void (%struct.inode*)*, void (%struct.inode*, i32)*, i32 (%struct.inode*, %struct.writeback_control*)*, i32 (%struct.inode*)*, void (%struct.inode*)*, void (%struct.super_block*)*, i32 (%struct.super_block*, i32)*, i32 (%struct.super_block*)*, i32 (%struct.super_block*)*, i32 (%struct.super_block*)*, i32 (%struct.super_block*)*, i32 (%struct.dentry*, %struct.kstatfs*)*, i32 (%struct.super_block*, i32*, i8*)*, void (%struct.super_block*)*, i32 (%struct.seq_file*, %struct.dentry*)*, i32 (%struct.seq_file*, %struct.dentry*)*, i32 (%struct.seq_file*, %struct.dentry*)*, i32 (%struct.seq_file*, %struct.dentry*)*, i64 (%struct.super_block*, i32, i8*, i64, i64)*, i64 (%struct.super_block*, i32, i8*, i64, i64)*, %struct.dquot** (%struct.inode*)*, i32 (%struct.super_block*, %struct.page*, i32)*, i64 (%struct.super_block*, %struct.shrink_control*)*, i64 (%struct.super_block*, %struct.shrink_control*)* }
   200: %struct.writeback_control = type { i64, i64, i64, i64, i32, i8, %struct.bdi_writeback*, %struct.inode*, i32, i32, i32, i64, i64, i64 }
   201: %struct.bdi_writeback = type { %struct.backing_dev_info*, i64, i64, %struct.list_head, %struct.list_head, %struct.list_head, %struct.list_head, %struct.spinlock, [4 x %struct.percpu_counter], i64, i64, i64, i64, i64, i64, i64, i64, %struct.fprop_local_percpu, i32, i32, %struct.spinlock, %struct.list_head, %struct.delayed_work, i64, %struct.list_head, %struct.percpu_ref, %struct.fprop_local_percpu, %struct.cgroup_subsys_state*, %struct.cgroup_subsys_state*, %struct.list_head, %struct.list_head, %union.anon.121 }
   202: %struct.percpu_counter = type { %struct.raw_spinlock, i64, %struct.list_head, i32* }
   203: %struct.percpu_ref = type { i64, %struct.percpu_ref_data* }
   204: %struct.percpu_ref_data = type { %struct.atomic64_t, void (%struct.percpu_ref*)*, void (%struct.percpu_ref*)*, i8, %struct.callback_head, %struct.percpu_ref* }
   205: %struct.fprop_local_percpu = type { %struct.percpu_counter, i32, %struct.raw_spinlock }
   206: %struct.cgroup_subsys_state = type { %struct.cgroup*, %struct.cgroup_subsys*, %struct.percpu_ref, %struct.list_head, %struct.list_head, %struct.list_head, i32, i32, i64, %struct.atomic_t, %struct.work_struct, %struct.rcu_work, %struct.cgroup_subsys_state* }
   207: %struct.cgroup = type { %struct.cgroup_subsys_state, i64, i32, i32, i32, i32, i32, i32, i32, i32, i32, %struct.kernfs_node*, %struct.cgroup_file, %struct.cgroup_file, i16, i16, i16, i16, [9 x %struct.cgroup_subsys_state*], %struct.cgroup_root*, %struct.list_head, [9 x %struct.list_head], %struct.cgroup*, %struct.cgroup*, %struct.cgroup_rstat_cpu*, %struct.list_head, %struct.cgroup_base_stat, %struct.cgroup_base_stat, %struct.prev_cputime, %struct.list_head, %struct.mutex, %struct.wait_queue_head, %struct.work_struct, %struct.psi_group, %struct.cgroup_bpf, %struct.atomic_t, %struct.cgroup_freezer_state, [0 x i64] }
   208: %struct.cgroup_file = type { %struct.kernfs_node*, i64, %struct.timer_list }
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-6. mcast.ir.ll :: ip6_mc_del_src

- check @ line **303**

- base (shared-load): `%215` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
   293: %struct.task_cputime_atomic = type { %struct.atomic64_t, %struct.atomic64_t, %struct.atomic64_t }
   294: %struct.tty_struct = type opaque
   295: %struct.autogroup = type opaque
   296: %struct.rlimit = type { i64, i64 }
   297: %struct.pacct_struct = type { i32, i64, i64, i64, i64, i64, i64 }
   298: %struct.taskstats = type { i16, i32, i8, i8, i64, i64, i64, i64, i64, i64, i64, i64, [32 x i8], i8, [3 x i8], [4 x i8], i32, i32, i32, i32, i32, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64 }
   299: %struct.tty_audit_buf = type opaque
   300: %struct.sighand_struct = type { %struct.spinlock, %struct.refcount_struct, %struct.wait_queue_head, [64 x %struct.k_sigaction] }
   301: %struct.k_sigaction = type { %struct.sigaction }
   302: %struct.sigaction = type { void (i32)*, i64, void ()*, %struct.sigset_t }
   303: %struct.sigset_t = type { [1 x i64] }
   304: %struct.sigpending = type { %struct.list_head, %struct.sigset_t }
   305: %struct.audit_context = type opaque
   306: %struct.seccomp = type { i32, %struct.atomic_t, %struct.seccomp_filter* }
   307: %struct.seccomp_filter = type opaque
   308: %struct.wake_q_node = type { %struct.wake_q_node* }
   309: %struct.rb_root_cached = type { %struct.rb_root, %struct.rb_node* }
   310: %struct.rt_mutex_waiter = type opaque
   311: %struct.irqtrace_events = type { i32, i64, i64, i32, i32, i64, i64, i32, i32 }
   312: %struct.bio_list = type { %struct.bio*, %struct.bio* }
   313: %struct.bio = type { %struct.bio*, %struct.gendisk*, i32, i16, i16, i16, i8, i8, %struct.atomic_t, %struct.bvec_iter, void (%struct.bio*)*, i8*, %struct.blkcg_gq*, %struct.bio_issue, %union.anon.158, i16, i16, %struct.atomic_t, %struct.bio_vec*, %struct.bio_set*, [0 x %struct.bio_vec] }
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-7. mcast.ir.ll :: ma_put

- check @ line **44**

- base (shared-load): `%24` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
    34: module asm "\09.asciz \09\22ipv6_dev_mc_inc\22\09\09\09\09\09"
    35: module asm "__kstrtabns_ipv6_dev_mc_inc:\09\09\09\09\09"
    36: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    37: module asm "\09.previous\09\09\09\09\09\09"
    38: module asm "\09.section \22___ksymtab+ipv6_dev_mc_inc\22, \22a\22\09"
    39: module asm "\09.balign\094\09\09\09\09\09"
    40: module asm "__ksymtab_ipv6_dev_mc_inc:\09\09\09\09"
    41: module asm "\09.long\09ipv6_dev_mc_inc- .\09\09\09\09"
    42: module asm "\09.long\09__kstrtab_ipv6_dev_mc_inc- .\09\09\09"
    43: module asm "\09.long\09__kstrtabns_ipv6_dev_mc_inc- .\09\09\09"
    44: module asm "\09.previous\09\09\09\09\09"
    45: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    46: module asm "__kstrtab_ipv6_dev_mc_dec:\09\09\09\09\09"
    47: module asm "\09.asciz \09\22ipv6_dev_mc_dec\22\09\09\09\09\09"
    48: module asm "__kstrtabns_ipv6_dev_mc_dec:\09\09\09\09\09"
    49: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    50: module asm "\09.previous\09\09\09\09\09\09"
    51: module asm "\09.section \22___ksymtab+ipv6_dev_mc_dec\22, \22a\22\09"
    52: module asm "\09.balign\094\09\09\09\09\09"
    53: module asm "__ksymtab_ipv6_dev_mc_dec:\09\09\09\09"
    54: module asm "\09.long\09ipv6_dev_mc_dec- .\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-8. mcast.ir.ll :: mld_del_delrec

- check @ line **137**

- base (shared-load): `%100` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
   127: %struct.sk_buff = type { %union.anon.42, %union.anon.45, %union.anon.46, [48 x i8], %union.anon.47, i64, i32, i32, i16, i16, i16, [0 x i8], i8, [0 x i32], [0 x i8], i16, [0 x i8], i16, i16, %union.anon.49, i32, i32, i32, i16, i16, %union.anon.51, %union.anon.52, %union.anon.53, i16, i16, i16, i16, i16, i16, i16, [0 x i32], i32, i32, i8*, i8*, i32, %struct.refcount_struct }
   128: %union.anon.42 = type { %struct.anon.43 }
   129: %struct.anon.43 = type { %struct.sk_buff*, %struct.sk_buff*, %union.anon.44 }
   130: %union.anon.44 = type { %struct.net_device* }
   131: %union.anon.45 = type { %struct.sock* }
   132: %union.anon.46 = type { i64 }
   133: %union.anon.47 = type { %struct.anon.48 }
   134: %struct.anon.48 = type { i64, void (%struct.sk_buff*)* }
   135: %union.anon.49 = type { i32 }
   136: %union.anon.51 = type { i32 }
   137: %union.anon.52 = type { i32 }
   138: %union.anon.53 = type { i16 }
   139: %struct.ifreq = type { %union.anon.160, %union.anon.161 }
   140: %union.anon.160 = type { [16 x i8] }
   141: %union.anon.161 = type { %struct.ifmap }
   142: %struct.ifmap = type { i64, i64, i16, i8, i8, i8 }
   143: %struct.neigh_parms = type { %struct.possible_net_t, %struct.net_device*, %struct.list_head, i32 (%struct.neighbour*)*, %struct.neigh_table*, i8*, i32, %struct.refcount_struct, %struct.callback_head, i32, [13 x i32], [1 x i64] }
   144: %struct.neighbour = type { %struct.neighbour*, %struct.neigh_table*, %struct.neigh_parms*, i64, i64, %struct.rwlock_t, %struct.refcount_struct, i32, %struct.sk_buff_head, %struct.timer_list, i64, %struct.atomic_t, i8, i8, i8, i8, i8, %struct.seqlock_t, [4 x i8], [32 x i8], %struct.hh_cache, i32 (%struct.neighbour*, %struct.sk_buff*)*, %struct.neigh_ops*, %struct.list_head, %struct.callback_head, %struct.net_device*, [0 x i8] }
   145: %struct.rwlock_t = type { %struct.qrwlock }
   146: %struct.qrwlock = type { %union.anon.61, %struct.qspinlock }
   147: %union.anon.61 = type { %struct.atomic_t }
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-9. mcast.ir.ll :: igmp6_group_added

- check @ line **64**

- base (shared-load): `%46` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
    54: module asm "\09.long\09ipv6_dev_mc_dec- .\09\09\09\09"
    55: module asm "\09.long\09__kstrtab_ipv6_dev_mc_dec- .\09\09\09"
    56: module asm "\09.long\09__kstrtabns_ipv6_dev_mc_dec- .\09\09\09"
    57: module asm "\09.previous\09\09\09\09\09"
    58: 
    59: %struct.claque_entry_token = type { i32, i64 }
    60: %struct.in6_addr = type { %union.anon.41 }
    61: %union.anon.41 = type { [4 x i32] }
    62: %struct.pernet_operations = type { %struct.list_head, i32 (%struct.net*)*, void (%struct.net*)*, void (%struct.net*)*, void (%struct.list_head*)*, i32*, i64 }
    63: %struct.list_head = type { %struct.list_head*, %struct.list_head* }
    64: %struct.net = type { %struct.refcount_struct, %struct.refcount_struct, %struct.spinlock, i32, i32, i32, %struct.spinlock, %struct.atomic_t, %struct.list_head, %struct.list_head, %struct.llist_node, %struct.key_tag*, %struct.user_namespace*, %struct.ucounts*, %struct.idr, %struct.ns_common, %struct.list_head, %struct.proc_dir_entry*, %struct.proc_dir_entry*, %struct.ctl_table_set, %struct.sock*, %struct.sock*, %struct.uevent_sock*, %struct.hlist_head*, %struct.hlist_head*, %struct.raw_notifier_head, i32, %struct.net_device*, %struct.list_head, %struct.netns_core, %struct.netns_mib, %struct.netns_packet, %struct.netns_unix, %struct.netns_nexthop, [24 x i8], %struct.netns_ipv4, %struct.netns_ipv6, %struct.netns_nf, %struct.netns_xt, %struct.netns_ct, %struct.netns_nf_frag, %struct.ctl_table_header*, %struct.sock*, %struct.sock*, %struct.net_generic*, %struct.netns_bpf, %struct.atomic64_t, %struct.netns_can, %struct.sock*, [32 x i8] }
    65: %struct.refcount_struct = type { %struct.atomic_t }
    66: %struct.spinlock = type { %union.anon.7 }
    67: %union.anon.7 = type { %struct.raw_spinlock }
    68: %struct.raw_spinlock = type { %struct.qspinlock }
    69: %struct.qspinlock = type { %union.anon.8 }
    70: %union.anon.8 = type { %struct.atomic_t }
    71: %struct.atomic_t = type { i32 }
    72: %struct.llist_node = type { %struct.llist_node* }
    73: %struct.key_tag = type { %struct.callback_head, %struct.refcount_struct, i8 }
    74: %struct.callback_head = type { %struct.callback_head*, void (%struct.callback_head*)* }
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-10. mcast.ir.ll :: mld_clear_delrec

- check @ line **70**

- base (shared-load): `%49` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
    60: %struct.in6_addr = type { %union.anon.41 }
    61: %union.anon.41 = type { [4 x i32] }
    62: %struct.pernet_operations = type { %struct.list_head, i32 (%struct.net*)*, void (%struct.net*)*, void (%struct.net*)*, void (%struct.list_head*)*, i32*, i64 }
    63: %struct.list_head = type { %struct.list_head*, %struct.list_head* }
    64: %struct.net = type { %struct.refcount_struct, %struct.refcount_struct, %struct.spinlock, i32, i32, i32, %struct.spinlock, %struct.atomic_t, %struct.list_head, %struct.list_head, %struct.llist_node, %struct.key_tag*, %struct.user_namespace*, %struct.ucounts*, %struct.idr, %struct.ns_common, %struct.list_head, %struct.proc_dir_entry*, %struct.proc_dir_entry*, %struct.ctl_table_set, %struct.sock*, %struct.sock*, %struct.uevent_sock*, %struct.hlist_head*, %struct.hlist_head*, %struct.raw_notifier_head, i32, %struct.net_device*, %struct.list_head, %struct.netns_core, %struct.netns_mib, %struct.netns_packet, %struct.netns_unix, %struct.netns_nexthop, [24 x i8], %struct.netns_ipv4, %struct.netns_ipv6, %struct.netns_nf, %struct.netns_xt, %struct.netns_ct, %struct.netns_nf_frag, %struct.ctl_table_header*, %struct.sock*, %struct.sock*, %struct.net_generic*, %struct.netns_bpf, %struct.atomic64_t, %struct.netns_can, %struct.sock*, [32 x i8] }
    65: %struct.refcount_struct = type { %struct.atomic_t }
    66: %struct.spinlock = type { %union.anon.7 }
    67: %union.anon.7 = type { %struct.raw_spinlock }
    68: %struct.raw_spinlock = type { %struct.qspinlock }
    69: %struct.qspinlock = type { %union.anon.8 }
    70: %union.anon.8 = type { %struct.atomic_t }
    71: %struct.atomic_t = type { i32 }
    72: %struct.llist_node = type { %struct.llist_node* }
    73: %struct.key_tag = type { %struct.callback_head, %struct.refcount_struct, i8 }
    74: %struct.callback_head = type { %struct.callback_head*, void (%struct.callback_head*)* }
    75: %struct.user_namespace = type { %struct.uid_gid_map, %struct.uid_gid_map, %struct.uid_gid_map, %struct.atomic_t, %struct.user_namespace*, i32, %struct.kuid_t, %struct.kgid_t, %struct.ns_common, i64, %struct.list_head, %struct.key*, %struct.rw_semaphore, %struct.work_struct, %struct.ctl_table_set, %struct.ctl_table_header*, %struct.ucounts*, [10 x i32] }
    76: %struct.uid_gid_map = type { i32, %union.anon.26 }
    77: %union.anon.26 = type { %struct.anon.27, [48 x i8] }
    78: %struct.anon.27 = type { %struct.uid_gid_extent*, %struct.uid_gid_extent* }
    79: %struct.uid_gid_extent = type { i32, i32, i32 }
    80: %struct.kuid_t = type { i32 }
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-11. mcast.ir.ll :: igmp6_timer_handler

- check @ line **11**

- base (shared-load): `%9` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
     1: ; ModuleID = 'net/ipv6/mcast.c'
     2: source_filename = "net/ipv6/mcast.c"
     3: target datalayout = "e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128"
     4: target triple = "aarch64-unknown-linux-gnu"
     5: 
     6: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
     7: module asm "__kstrtab_ipv6_sock_mc_join:\09\09\09\09\09"
     8: module asm "\09.asciz \09\22ipv6_sock_mc_join\22\09\09\09\09\09"
     9: module asm "__kstrtabns_ipv6_sock_mc_join:\09\09\09\09\09"
    10: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    11: module asm "\09.previous\09\09\09\09\09\09"
    12: module asm "\09.section \22___ksymtab+ipv6_sock_mc_join\22, \22a\22\09"
    13: module asm "\09.balign\094\09\09\09\09\09"
    14: module asm "__ksymtab_ipv6_sock_mc_join:\09\09\09\09"
    15: module asm "\09.long\09ipv6_sock_mc_join- .\09\09\09\09"
    16: module asm "\09.long\09__kstrtab_ipv6_sock_mc_join- .\09\09\09"
    17: module asm "\09.long\09__kstrtabns_ipv6_sock_mc_join- .\09\09\09"
    18: module asm "\09.previous\09\09\09\09\09"
    19: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    20: module asm "__kstrtab_ipv6_sock_mc_drop:\09\09\09\09\09"
    21: module asm "\09.asciz \09\22ipv6_sock_mc_drop\22\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-12. mcast.ir.ll :: igmp6_leave_group

- check @ line **5**

- base (shared-load): `%3` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
     1: ; ModuleID = 'net/ipv6/mcast.c'
     2: source_filename = "net/ipv6/mcast.c"
     3: target datalayout = "e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128"
     4: target triple = "aarch64-unknown-linux-gnu"
     5: 
     6: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
     7: module asm "__kstrtab_ipv6_sock_mc_join:\09\09\09\09\09"
     8: module asm "\09.asciz \09\22ipv6_sock_mc_join\22\09\09\09\09\09"
     9: module asm "__kstrtabns_ipv6_sock_mc_join:\09\09\09\09\09"
    10: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    11: module asm "\09.previous\09\09\09\09\09\09"
    12: module asm "\09.section \22___ksymtab+ipv6_sock_mc_join\22, \22a\22\09"
    13: module asm "\09.balign\094\09\09\09\09\09"
    14: module asm "__ksymtab_ipv6_sock_mc_join:\09\09\09\09"
    15: module asm "\09.long\09ipv6_sock_mc_join- .\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-13. mcast.ir.ll :: igmp6_leave_group

- check @ line **64**

- base (shared-load): `%47` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
    54: module asm "\09.long\09ipv6_dev_mc_dec- .\09\09\09\09"
    55: module asm "\09.long\09__kstrtab_ipv6_dev_mc_dec- .\09\09\09"
    56: module asm "\09.long\09__kstrtabns_ipv6_dev_mc_dec- .\09\09\09"
    57: module asm "\09.previous\09\09\09\09\09"
    58: 
    59: %struct.claque_entry_token = type { i32, i64 }
    60: %struct.in6_addr = type { %union.anon.41 }
    61: %union.anon.41 = type { [4 x i32] }
    62: %struct.pernet_operations = type { %struct.list_head, i32 (%struct.net*)*, void (%struct.net*)*, void (%struct.net*)*, void (%struct.list_head*)*, i32*, i64 }
    63: %struct.list_head = type { %struct.list_head*, %struct.list_head* }
    64: %struct.net = type { %struct.refcount_struct, %struct.refcount_struct, %struct.spinlock, i32, i32, i32, %struct.spinlock, %struct.atomic_t, %struct.list_head, %struct.list_head, %struct.llist_node, %struct.key_tag*, %struct.user_namespace*, %struct.ucounts*, %struct.idr, %struct.ns_common, %struct.list_head, %struct.proc_dir_entry*, %struct.proc_dir_entry*, %struct.ctl_table_set, %struct.sock*, %struct.sock*, %struct.uevent_sock*, %struct.hlist_head*, %struct.hlist_head*, %struct.raw_notifier_head, i32, %struct.net_device*, %struct.list_head, %struct.netns_core, %struct.netns_mib, %struct.netns_packet, %struct.netns_unix, %struct.netns_nexthop, [24 x i8], %struct.netns_ipv4, %struct.netns_ipv6, %struct.netns_nf, %struct.netns_xt, %struct.netns_ct, %struct.netns_nf_frag, %struct.ctl_table_header*, %struct.sock*, %struct.sock*, %struct.net_generic*, %struct.netns_bpf, %struct.atomic64_t, %struct.netns_can, %struct.sock*, [32 x i8] }
    65: %struct.refcount_struct = type { %struct.atomic_t }
    66: %struct.spinlock = type { %union.anon.7 }
    67: %union.anon.7 = type { %struct.raw_spinlock }
    68: %struct.raw_spinlock = type { %struct.qspinlock }
    69: %struct.qspinlock = type { %union.anon.8 }
    70: %union.anon.8 = type { %struct.atomic_t }
    71: %struct.atomic_t = type { i32 }
    72: %struct.llist_node = type { %struct.llist_node* }
    73: %struct.key_tag = type { %struct.callback_head, %struct.refcount_struct, i8 }
    74: %struct.callback_head = type { %struct.callback_head*, void (%struct.callback_head*)* }
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-14. mcast.ir.ll :: igmp6_join_group

- check @ line **24**

- base (shared-load): `%19` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
    14: module asm "__ksymtab_ipv6_sock_mc_join:\09\09\09\09"
    15: module asm "\09.long\09ipv6_sock_mc_join- .\09\09\09\09"
    16: module asm "\09.long\09__kstrtab_ipv6_sock_mc_join- .\09\09\09"
    17: module asm "\09.long\09__kstrtabns_ipv6_sock_mc_join- .\09\09\09"
    18: module asm "\09.previous\09\09\09\09\09"
    19: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    20: module asm "__kstrtab_ipv6_sock_mc_drop:\09\09\09\09\09"
    21: module asm "\09.asciz \09\22ipv6_sock_mc_drop\22\09\09\09\09\09"
    22: module asm "__kstrtabns_ipv6_sock_mc_drop:\09\09\09\09\09"
    23: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    24: module asm "\09.previous\09\09\09\09\09\09"
    25: module asm "\09.section \22___ksymtab+ipv6_sock_mc_drop\22, \22a\22\09"
    26: module asm "\09.balign\094\09\09\09\09\09"
    27: module asm "__ksymtab_ipv6_sock_mc_drop:\09\09\09\09"
    28: module asm "\09.long\09ipv6_sock_mc_drop- .\09\09\09\09"
    29: module asm "\09.long\09__kstrtab_ipv6_sock_mc_drop- .\09\09\09"
    30: module asm "\09.long\09__kstrtabns_ipv6_sock_mc_drop- .\09\09\09"
    31: module asm "\09.previous\09\09\09\09\09"
    32: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    33: module asm "__kstrtab_ipv6_dev_mc_inc:\09\09\09\09\09"
    34: module asm "\09.asciz \09\22ipv6_dev_mc_inc\22\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-15. mcast.ir.ll :: mld_send_cr

- check @ line **163**

- base (shared-load): `%117` type `%struct.inet6_dev*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
   153: %struct.neigh_ops = type { i32, void (%struct.neighbour*, %struct.sk_buff*)*, void (%struct.neighbour*, %struct.sk_buff*)*, i32 (%struct.neighbour*, %struct.sk_buff*)*, i32 (%struct.neighbour*, %struct.sk_buff*)* }
   154: %struct.neigh_table = type { i32, i32, i32, i16, i32 (i8*, %struct.net_device*, i32*)*, i1 (%struct.neighbour*, i8*)*, i32 (%struct.neighbour*)*, i32 (%struct.pneigh_entry*)*, void (%struct.pneigh_entry*)*, void (%struct.sk_buff*)*, i32 (i8*)*, i1 (%struct.net_device*, %struct.netlink_ext_ack*)*, i8*, %struct.neigh_parms, %struct.list_head, i32, i32, i32, i32, i64, %struct.delayed_work, %struct.timer_list, %struct.sk_buff_head, %struct.atomic_t, %struct.atomic_t, %struct.list_head, %struct.rwlock_t, i64, %struct.neigh_statistics*, %struct.neigh_hash_table*, %struct.pneigh_entry** }
   155: %struct.pneigh_entry = type { %struct.pneigh_entry*, %struct.possible_net_t, %struct.net_device*, i8, i8, [0 x i8] }
   156: %struct.netlink_ext_ack = type { i8*, %struct.nlattr*, %struct.nla_policy*, [20 x i8], i8 }
   157: %struct.nlattr = type { i16, i16 }
   158: %struct.nla_policy = type { i8, i8, i16, %union.anon.55 }
   159: %union.anon.55 = type { i8* }
   160: %struct.delayed_work = type { %struct.work_struct, %struct.timer_list, %struct.workqueue_struct*, i32 }
   161: %struct.workqueue_struct = type opaque
   162: %struct.neigh_statistics = type { i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64 }
   163: %struct.neigh_hash_table = type { %struct.neighbour**, i32, [4 x i32], %struct.callback_head }
   164: %struct.rtnl_link_stats64 = type { i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64, i64 }
   165: %struct.ifla_vf_info = type { i32, [32 x i8], i32, i32, i32, i32, i32, i32, i32, i32, i16 }
   166: %struct.ifla_vf_stats = type { i64, i64, i64, i64, i64, i64, i64, i64 }
   167: %struct.ifla_vf_guid = type { i32, i64 }
   168: %struct.ndmsg = type { i8, i8, i16, i32, i16, i8, i8 }
   169: %struct.netlink_callback = type { %struct.sk_buff*, %struct.nlmsghdr*, i32 (%struct.sk_buff*, %struct.netlink_callback*)*, i32 (%struct.netlink_callback*)*, i8*, %struct.module*, %struct.netlink_ext_ack*, i16, i16, i32, i32, i32, i8, %union.anon.163 }
   170: %struct.nlmsghdr = type { i32, i16, i16, i32, i32 }
   171: %struct.module = type { i32, %struct.list_head, [56 x i8], %struct.module_kobject, %struct.module_attribute*, i8*, i8*, %struct.kobject*, %struct.kernel_symbol*, i32*, i32, %struct.mutex, %struct.kernel_param*, i32, i32, %struct.kernel_symbol*, i32*, i8, i8, %struct.kernel_symbol*, i32*, i32, i32, %struct.exception_table_entry*, i32 ()*, [40 x i8], %struct.module_layout, %struct.module_layout, %struct.mod_arch_specific, i64, i32, %struct.list_head, %struct.bug_entry*, %struct.mod_kallsyms*, %struct.mod_kallsyms, %struct.module_sect_attrs*, %struct.module_notes_attrs*, i8*, [17 x i8*], [17 x i32], i8*, i32, i32, i32*, i32, %struct.srcu_struct**, %struct.jump_entry*, i32, i32, i8**, %struct.trace_event_call**, i32, %struct.trace_eval_map**, i32, i32, i64*, %struct.list_head, %struct.list_head, void ()*, %struct.atomic_t, i8, [51 x i8] }
   172: %struct.module_kobject = type { %struct.kobject, %struct.module*, %struct.kobject*, %struct.module_param_attrs*, %struct.completion* }
   173: %struct.kobject = type { i8*, %struct.list_head, %struct.kobject*, %struct.kset*, %struct.kobj_type*, %struct.kernfs_node*, %struct.kref, i8 }
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-16. route.ir.ll :: ip6_pol_route_lookup

- check @ line **498**

- base (shared-load): `%371` type `%struct.rt6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
   488: %struct.dst_entry = type { %struct.net_device*, %struct.dst_ops*, i64, i64, i8*, i32 (%struct.sk_buff*)*, i32 (%struct.net*, %struct.sock*, %struct.sk_buff*)*, i16, i16, i16, i16, %struct.atomic_t, i32, i64, %struct.lwtunnel_state*, %struct.callback_head, i16, i16, i32 }
   489: %struct.dst_ops = type { i16, i32, i32 (%struct.dst_ops*)*, %struct.dst_entry* (%struct.dst_entry*, i32)*, i32 (%struct.dst_entry*)*, i32 (%struct.dst_entry*)*, i32* (%struct.dst_entry*, i64)*, void (%struct.dst_entry*)*, void (%struct.dst_entry*, %struct.net_device*, i32)*, %struct.dst_entry* (%struct.dst_entry*)*, void (%struct.sk_buff*)*, void (%struct.dst_entry*, %struct.sock*, %struct.sk_buff*, i32, i1)*, void (%struct.dst_entry*, %struct.sock*, %struct.sk_buff*)*, i32 (%struct.net*, %struct.sock*, %struct.sk_buff*)*, %struct.neighbour* (%struct.dst_entry*, %struct.sk_buff*, i8*)*, void (%struct.dst_entry*, i8*)*, %struct.kmem_cache*, %struct.percpu_counter, [24 x i8] }
   490: %struct.percpu_counter = type { %struct.raw_spinlock, i64, %struct.list_head, i32* }
   491: %union.anon.139 = type { %struct.in6_addr }
   492: %struct.uncached_list = type { %struct.spinlock, %struct.list_head }
   493: %struct.fnhe_hash_bucket = type { %struct.fib_nh_exception* }
   494: %struct.fib_nh_exception = type { %struct.fib_nh_exception*, i32, i32, i32, i8, i32, i64, %struct.rtable*, %struct.rtable*, i64, %struct.callback_head }
   495: %struct.fib_info = type { %struct.hlist_node, %struct.hlist_node, %struct.list_head, %struct.net*, i32, %struct.refcount_struct, i32, i8, i8, i8, i8, i32, i32, i32, %struct.dst_metrics*, i32, i8, i8, %struct.nexthop*, %struct.callback_head, [0 x %struct.fib_nh] }
   496: %struct.fib6_nh = type { %struct.fib_nh_common, %struct.rt6_info**, %struct.rt6_exception_bucket* }
   497: %struct.rt6_info = type { %struct.dst_entry, %struct.fib6_info*, i32, %struct.rt6key, %struct.rt6key, %struct.in6_addr, %struct.inet6_dev*, i32, %struct.list_head, %struct.uncached_list*, i16 }
   498: %struct.rt6_exception_bucket = type { %struct.hlist_head, i32 }
   499: %struct.ipv6_devconf = type { i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, %struct.ipv6_stable_secret, i32, i32, i32, i32, i32, i32, i32, i32, %struct.ctl_table_header* }
   500: %struct.ipv6_stable_secret = type { i8, %struct.in6_addr }
   501: %struct.ipv6_devstat = type { %struct.proc_dir_entry*, %struct.ipstats_mib*, %struct.icmpv6_mib_device*, %struct.icmpv6msg_mib_device* }
   502: %struct.ipstats_mib = type { [37 x i64], %struct.u64_stats_sync }
   503: %struct.u64_stats_sync = type {}
   504: %struct.icmpv6_mib_device = type { [6 x %struct.atomic64_t] }
   505: %struct.icmpv6msg_mib_device = type { [512 x %struct.atomic64_t] }
   506: %struct.wireless_dev = type opaque
   507: %struct.wpan_dev = type opaque
   508: %struct.netdev_rx_queue = type { %struct.rps_map*, %struct.rps_dev_flow_table*, %struct.kobject, %struct.net_device*, [40 x i8], %struct.xdp_rxq_info }
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-17. route.ir.ll :: fib6_table_lookup

- check @ line **169**

- base (shared-load): `%125` type `%struct.fib6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
   159: module asm "\09.section \22___ksymtab_gpl+ip6_sk_update_pmtu\22, \22a\22\09"
   160: module asm "\09.balign\094\09\09\09\09\09"
   161: module asm "__ksymtab_ip6_sk_update_pmtu:\09\09\09\09"
   162: module asm "\09.long\09ip6_sk_update_pmtu- .\09\09\09\09"
   163: module asm "\09.long\09__kstrtab_ip6_sk_update_pmtu- .\09\09\09"
   164: module asm "\09.long\09__kstrtabns_ip6_sk_update_pmtu- .\09\09\09"
   165: module asm "\09.previous\09\09\09\09\09"
   166: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
   167: module asm "__kstrtab_ip6_redirect:\09\09\09\09\09"
   168: module asm "\09.asciz \09\22ip6_redirect\22\09\09\09\09\09"
   169: module asm "__kstrtabns_ip6_redirect:\09\09\09\09\09"
   170: module asm "\09.asciz \09\22\22\09\09\09\09\09"
   171: module asm "\09.previous\09\09\09\09\09\09"
   172: module asm "\09.section \22___ksymtab_gpl+ip6_redirect\22, \22a\22\09"
   173: module asm "\09.balign\094\09\09\09\09\09"
   174: module asm "__ksymtab_ip6_redirect:\09\09\09\09"
   175: module asm "\09.long\09ip6_redirect- .\09\09\09\09"
   176: module asm "\09.long\09__kstrtab_ip6_redirect- .\09\09\09"
   177: module asm "\09.long\09__kstrtabns_ip6_redirect- .\09\09\09"
   178: module asm "\09.previous\09\09\09\09\09"
   179: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-18. route.ir.ll :: ip6_rt_cache_alloc

- check @ line **5**

- base (shared-load): `%4` type `%struct.fib6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
     1: ; ModuleID = 'net/ipv6/route.c'
     2: source_filename = "net/ipv6/route.c"
     3: target datalayout = "e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128"
     4: target triple = "aarch64-unknown-linux-gnu"
     5: 
     6: module asm "\09.section \22__tracepoints_ptrs\22, \22a\22\09\09"
     7: module asm "\09.balign 4\09\09\09\09\09"
     8: module asm "\09.long \09__tracepoint_fib6_table_lookup - .\09\09"
     9: module asm "\09.previous\09\09\09\09\09"
    10: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    11: module asm "__kstrtab___tracepoint_fib6_table_lookup:\09\09\09\09\09"
    12: module asm "\09.asciz \09\22__tracepoint_fib6_table_lookup\22\09\09\09\09\09"
    13: module asm "__kstrtabns___tracepoint_fib6_table_lookup:\09\09\09\09\09"
    14: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    15: module asm "\09.previous\09\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-19. route.ir.ll :: ip6_hold_safe

- check @ line **4**

- base (shared-load): `%3` type `%struct.rt6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
     1: ; ModuleID = 'net/ipv6/route.c'
     2: source_filename = "net/ipv6/route.c"
     3: target datalayout = "e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128"
     4: target triple = "aarch64-unknown-linux-gnu"
     5: 
     6: module asm "\09.section \22__tracepoints_ptrs\22, \22a\22\09\09"
     7: module asm "\09.balign 4\09\09\09\09\09"
     8: module asm "\09.long \09__tracepoint_fib6_table_lookup - .\09\09"
     9: module asm "\09.previous\09\09\09\09\09"
    10: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    11: module asm "__kstrtab___tracepoint_fib6_table_lookup:\09\09\09\09\09"
    12: module asm "\09.asciz \09\22__tracepoint_fib6_table_lookup\22\09\09\09\09\09"
    13: module asm "__kstrtabns___tracepoint_fib6_table_lookup:\09\09\09\09\09"
    14: module asm "\09.asciz \09\22\22\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-20. route.ir.ll :: ip6_hold_safe

- check @ line **52**

- base (shared-load): `%33` type `%struct.rt6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
    42: module asm "\09.section \22___ksymtab_gpl+__SCK__tp_func_fib6_table_lookup\22, \22a\22\09"
    43: module asm "\09.balign\094\09\09\09\09\09"
    44: module asm "__ksymtab___SCK__tp_func_fib6_table_lookup:\09\09\09\09"
    45: module asm "\09.long\09__SCK__tp_func_fib6_table_lookup- .\09\09\09\09"
    46: module asm "\09.long\09__kstrtab___SCK__tp_func_fib6_table_lookup- .\09\09\09"
    47: module asm "\09.long\09__kstrtabns___SCK__tp_func_fib6_table_lookup- .\09\09\09"
    48: module asm "\09.previous\09\09\09\09\09"
    49: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    50: module asm "__kstrtab_ip6_dst_alloc:\09\09\09\09\09"
    51: module asm "\09.asciz \09\22ip6_dst_alloc\22\09\09\09\09\09"
    52: module asm "__kstrtabns_ip6_dst_alloc:\09\09\09\09\09"
    53: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    54: module asm "\09.previous\09\09\09\09\09\09"
    55: module asm "\09.section \22___ksymtab+ip6_dst_alloc\22, \22a\22\09"
    56: module asm "\09.balign\094\09\09\09\09\09"
    57: module asm "__ksymtab_ip6_dst_alloc:\09\09\09\09"
    58: module asm "\09.long\09ip6_dst_alloc- .\09\09\09\09"
    59: module asm "\09.long\09__kstrtab_ip6_dst_alloc- .\09\09\09"
    60: module asm "\09.long\09__kstrtabns_ip6_dst_alloc- .\09\09\09"
    61: module asm "\09.previous\09\09\09\09\09"
    62: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-21. route.ir.ll :: ip6_route_output_flags

- check @ line **66**

- base (shared-load): `%48` type `%struct.rt6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
    56: module asm "\09.balign\094\09\09\09\09\09"
    57: module asm "__ksymtab_ip6_dst_alloc:\09\09\09\09"
    58: module asm "\09.long\09ip6_dst_alloc- .\09\09\09\09"
    59: module asm "\09.long\09__kstrtab_ip6_dst_alloc- .\09\09\09"
    60: module asm "\09.long\09__kstrtabns_ip6_dst_alloc- .\09\09\09"
    61: module asm "\09.previous\09\09\09\09\09"
    62: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    63: module asm "__kstrtab_ip6_route_lookup:\09\09\09\09\09"
    64: module asm "\09.asciz \09\22ip6_route_lookup\22\09\09\09\09\09"
    65: module asm "__kstrtabns_ip6_route_lookup:\09\09\09\09\09"
    66: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    67: module asm "\09.previous\09\09\09\09\09\09"
    68: module asm "\09.section \22___ksymtab_gpl+ip6_route_lookup\22, \22a\22\09"
    69: module asm "\09.balign\094\09\09\09\09\09"
    70: module asm "__ksymtab_ip6_route_lookup:\09\09\09\09"
    71: module asm "\09.long\09ip6_route_lookup- .\09\09\09\09"
    72: module asm "\09.long\09__kstrtab_ip6_route_lookup- .\09\09\09"
    73: module asm "\09.long\09__kstrtabns_ip6_route_lookup- .\09\09\09"
    74: module asm "\09.previous\09\09\09\09\09"
    75: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    76: module asm "__kstrtab_rt6_lookup:\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-22. route.ir.ll :: ip6_create_rt_rcu

- check @ line **12**

- base (shared-load): `%10` type `%struct.fib6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
     2: source_filename = "net/ipv6/route.c"
     3: target datalayout = "e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128"
     4: target triple = "aarch64-unknown-linux-gnu"
     5: 
     6: module asm "\09.section \22__tracepoints_ptrs\22, \22a\22\09\09"
     7: module asm "\09.balign 4\09\09\09\09\09"
     8: module asm "\09.long \09__tracepoint_fib6_table_lookup - .\09\09"
     9: module asm "\09.previous\09\09\09\09\09"
    10: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    11: module asm "__kstrtab___tracepoint_fib6_table_lookup:\09\09\09\09\09"
    12: module asm "\09.asciz \09\22__tracepoint_fib6_table_lookup\22\09\09\09\09\09"
    13: module asm "__kstrtabns___tracepoint_fib6_table_lookup:\09\09\09\09\09"
    14: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    15: module asm "\09.previous\09\09\09\09\09\09"
    16: module asm "\09.section \22___ksymtab_gpl+__tracepoint_fib6_table_lookup\22, \22a\22\09"
    17: module asm "\09.balign\094\09\09\09\09\09"
    18: module asm "__ksymtab___tracepoint_fib6_table_lookup:\09\09\09\09"
    19: module asm "\09.long\09__tracepoint_fib6_table_lookup- .\09\09\09\09"
    20: module asm "\09.long\09__kstrtab___tracepoint_fib6_table_lookup- .\09\09\09"
    21: module asm "\09.long\09__kstrtabns___tracepoint_fib6_table_lookup- .\09\09\09"
    22: module asm "\09.previous\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-23. route.ir.ll :: ip6_create_rt_rcu

- check @ line **170**

- base (shared-load): `%107` type `%struct.rt6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
   160: module asm "\09.balign\094\09\09\09\09\09"
   161: module asm "__ksymtab_ip6_sk_update_pmtu:\09\09\09\09"
   162: module asm "\09.long\09ip6_sk_update_pmtu- .\09\09\09\09"
   163: module asm "\09.long\09__kstrtab_ip6_sk_update_pmtu- .\09\09\09"
   164: module asm "\09.long\09__kstrtabns_ip6_sk_update_pmtu- .\09\09\09"
   165: module asm "\09.previous\09\09\09\09\09"
   166: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
   167: module asm "__kstrtab_ip6_redirect:\09\09\09\09\09"
   168: module asm "\09.asciz \09\22ip6_redirect\22\09\09\09\09\09"
   169: module asm "__kstrtabns_ip6_redirect:\09\09\09\09\09"
   170: module asm "\09.asciz \09\22\22\09\09\09\09\09"
   171: module asm "\09.previous\09\09\09\09\09\09"
   172: module asm "\09.section \22___ksymtab_gpl+ip6_redirect\22, \22a\22\09"
   173: module asm "\09.balign\094\09\09\09\09\09"
   174: module asm "__ksymtab_ip6_redirect:\09\09\09\09"
   175: module asm "\09.long\09ip6_redirect- .\09\09\09\09"
   176: module asm "\09.long\09__kstrtab_ip6_redirect- .\09\09\09"
   177: module asm "\09.long\09__kstrtabns_ip6_redirect- .\09\09\09"
   178: module asm "\09.previous\09\09\09\09\09"
   179: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
   180: module asm "__kstrtab_ip6_sk_redirect:\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---

### B-24. route.ir.ll :: ip6_rt_pcpu_alloc

- check @ line **5**

- base (shared-load): `%3` type `%struct.fib6_info*` (origin: **load**)


**Context @ check (±10 lines)**

```llvm
     1: ; ModuleID = 'net/ipv6/route.c'
     2: source_filename = "net/ipv6/route.c"
     3: target datalayout = "e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128"
     4: target triple = "aarch64-unknown-linux-gnu"
     5: 
     6: module asm "\09.section \22__tracepoints_ptrs\22, \22a\22\09\09"
     7: module asm "\09.balign 4\09\09\09\09\09"
     8: module asm "\09.long \09__tracepoint_fib6_table_lookup - .\09\09"
     9: module asm "\09.previous\09\09\09\09\09"
    10: module asm "\09.section \22__ksymtab_strings\22,\22aMS\22,%progbits,1\09"
    11: module asm "__kstrtab___tracepoint_fib6_table_lookup:\09\09\09\09\09"
    12: module asm "\09.asciz \09\22__tracepoint_fib6_table_lookup\22\09\09\09\09\09"
    13: module asm "__kstrtabns___tracepoint_fib6_table_lookup:\09\09\09\09\09"
    14: module asm "\09.asciz \09\22\22\09\09\09\09\09"
    15: module asm "\09.previous\09\09\09\09\09\09"
```


**Why this is transfer (solid)**: the pointer value that is being checked is *itself loaded from memory* (shared-load taint), and there is no prior transfer/sign on that SSA value on the path to the check.


---


## Appendix: medium-confidence transfer candidates (omitted from 'true culprit' main list)

- Count: 58

- These are the same pattern as (B) but on pointer types that are less obviously “warehouse / cross-clique” objects (e.g., list heads, config structs, etc.). If you want, I can dump them too in the same ±10-lines style.
