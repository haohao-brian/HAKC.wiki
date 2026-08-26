## I, Linker

PMCPass.cpp skip checking some pointer cases. By the word `checking`, I mean exactly the HAKC function `check_hakc_data_access`, which got instrumented all around inside `net/ipv6/*.c` before `load/store` a pointer.
Under most cases, all pointers inside `net/ipv6/*.c` as an argument of `ldr/str` need to have `bl check_hakc_data_access` 
I actually found that `Global Variables` is considered should-not-be-checked pointer in HAKC.
```c
  // inside PMCPass.cpp:2666
  bool shouldBeChecked = !isStackAllocatedObject(ptr) &&
                         !isa<ConstantPointerNull>(ptr) &&
                         !isa<GlobalValue>(ptr) &&                // global variables 不插入 bl check_hakc_data_access
                         !isPHIofGlobalsOnly(ptr, nodes) &&
                         !isSelectOfAuthenticatedPointers(ptr);
```

The reason is that global variables' pointer (a 64-bit address) is constant at compiling linker stage, for example, `&init_net`. Not like an address read from memory like `sk->sk_net`. For an address like `&init_net` decided at compile time, we don't need to worry about the address being hijacked, so these pointers can skip checking.

## II, Local Variables
```c
  bool isStackAllocatedObject(Value *v) {  
      return isa<AllocaInst>(getDef(v));
  }
```
The stack object (ex: int arr[] inside a function, etc), will not be under protection of HAKC, which means there is no `pacia` and no `autia` to such pointer address and no `stg` and no `ldg` to such object. Well, there is a bug inside mit-ll's work (the repo `mit-ll/HAKC`). 

## III, findDefChain() in PMCPass.cpp
  它從指標存取往回走,會穿過這些(457 那串 dyn_cast):
  - GEP、BitCast、PtrToInt、IntToPtr、SExt、BinaryOperator(運算元是指標時)

  在編譯器(LLVM/PMCPass)眼裡,每個參數是一個 Argument 物件。當 PMCPass
  沿著一個指標往回追來源(findDefChain),如果追到根是一個 Argument,意思就是:
  
  ▎ 「這個指標是從外面(呼叫端)傳進來的,我在這個函式裡看不到它原本是怎麼來的。」
                           
  這就是 class-D 的關鍵:scores 在 __ipv6_dev_get_saddr 裡面「只是一個參數」—— PMCPass
  站在這個函式裡,看不到它其實是呼叫端一個 canonical 的堆疊陣列(那個資訊在呼叫端,不在這裡)。所以 PMCPass
  只好保守地「當它是可疑指標 → 插 autia 驗簽」→ 但它從沒簽過 → 崩。

