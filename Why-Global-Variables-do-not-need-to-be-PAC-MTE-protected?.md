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