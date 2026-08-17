  curl -6 http://[::1]:8000/ 在 socket 層 ≈:
 ```c
  #include <sys/socket.h>
  #include <netinet/in.h>
  #include <arpa/inet.h>
  #include <string.h>
  #include <unistd.h>
  int main(void){
      int fd = socket(AF_INET6, SOCK_STREAM, 0);        // ← ipv6 TCP(不是 AF_INET!)
      struct sockaddr_in6 sa = {0};
      sa.sin6_family = AF_INET6;
      sa.sin6_port   = htons(8000);
      inet_pton(AF_INET6, "::1", &sa.sin6_addr);         // ::1 loopback
      connect(fd, (struct sockaddr*)&sa, sizeof sa);     // TCP 三向交握
      const char *req = "GET / HTTP/1.0\r\n\r\n";         
      send(fd, req, strlen(req), 0);                      // 送 request
      char buf[1024];
      recv(fd, buf, sizeof buf, 0);                       // 收 response
      close(fd);
      return 0;
  }
```