Client 想要連接上server的時候，會先創建一個socket，然後瞄準 Server 調用 connect。實際的 userspace program只有兩行：
```c
int main(){
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    connect(fd, ...);
    ...
}
```
但是區區兩行代碼，背後隱藏的技術細節有很多。在kernel把socket創建完成以後會return一個fd，在kernel中創建了一整套組合，包含：file, socket, sock, etc. 多個相關kernel 對象。