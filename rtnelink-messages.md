<img width="782" height="537" alt="image" src="https://github.com/user-attachments/assets/efabd23c-5a31-47d4-9730-5c9802f79011" />
<br></br>
You can create a netlink socket from userspace in a very similar way to ordinary BSD-style sockets, like this, for
example: socket(AF_NETLINK, SOCK_RAW, NETLINK_ROUTE). Then you should create a sockaddr_nl object (instance
of the netlink socket address structure), initialize it, and use the standard BSD sockets API (such as bind(), sendmsg(),
recvmsg(), and so on). The sockaddr_nl structure represents a netlink socket address in userspace or in the kernel.
<br></br>
Following is a user c program, 

<br></br>

```c
/* nlmon.c — listen for rtnetlink notifications (like a tiny `ip monitor`)
 * build: gcc -O2 -o nlmon nlmon.c ; run: ./nlmon  (另一個終端跑 ip link set eth0 up) */
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <linux/netlink.h>
#include <linux/rtnetlink.h>

int main(void)
{
    /* ① 建 netlink socket:AF_NETLINK + NETLINK_ROUTE(rtnetlink bus) */
    int fd = socket(AF_NETLINK, SOCK_RAW, NETLINK_ROUTE);

    /* ② 位址:nl_groups 打開想訂閱的多播群組 */
    struct sockaddr_nl sa;
    memset(&sa, 0, sizeof(sa));
    sa.nl_family = AF_NETLINK;
    sa.nl_groups = RTMGRP_LINK | RTMGRP_IPV6_IFADDR | RTMGRP_IPV6_ROUTE; /* 訂閱:介面/位址/路由 */

    /* ③ bind = 訂閱這些群組 */
    bind(fd, (struct sockaddr *)&sa, sizeof(sa));

    /* ④ 迴圈收 kernel 廣播來的 rtnetlink 訊息 */
    char buf[8192];
    for (;;) {
        int len = recv(fd, buf, sizeof(buf), 0);
        for (struct nlmsghdr *nh = (struct nlmsghdr *)buf;
             NLMSG_OK(nh, len); nh = NLMSG_NEXT(nh, len)) {
            if (nh->nlmsg_type == NLMSG_DONE) break;
            /* RTM_NEWLINK=16, RTM_NEWADDR=22(v6), RTM_NEWROUTE=24 … */
            printf("got rtnetlink msg: type=%u len=%u\n",
                   nh->nlmsg_type, nh->nlmsg_len);
        }
    }
    return 0;
}

```