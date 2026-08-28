```bash
# 重建(你的 CONFIG_BNXT=n build 會含全部修正)+ deploy Image+ipv6.ko,開機後:
lsmod | grep -E "conntrack|ip6_table|defrag_ipv6"    # 看有沒有
modprobe -r ip6_tables iptable_nat nf_nat nf_conntrack nf_defrag_ipv6 2>/dev/null  # 卸掉
sudo insmod .../ipv6.ko
# 然後跑你的 udplisten + udp_send

如果卸不乾淨或還崩在 nf_hook_slow/check_hakc。
```


```bash
mount -t 9p -o trans=virtio shared /mnt/shared
insmod /mnt/shared/ipv6.ko
echo 0 > /proc/sys/net/ipv6/auto_flowlabels
echo 0 > /proc/sys/net/ipv6/flowlabel_state_ranges
(/mnt/shared/udplisten 9999 &) ; sleep 1 ; /mnt/shared/udp 9999 ; echo RC=$?
```
```bash
sysctl -w net.ipv6.conf.all.dad_transmits=0 \
          net.ipv6.conf.default.dad_transmits=0 \
          net.ipv6.conf.enp0s2.dad_transmits=0 \
          net.ipv6.conf.all.router_solicitations=0 \
          net.ipv6.conf.default.router_solicitations=0 \
          net.ipv6.conf.enp0s2.router_solicitations=0

ip link set enp0s2 up
ip addr add 10.0.2.15/24 dev enp0s2
ip route add default via 10.0.2.2
```
## II, Server
```c
// /home/alice/udplisten.c
/* udplisten.c -- bind a UDP6 socket to [::]:<port> and block for ONE datagram.
 * Must be started (backgrounded) BEFORE ./udp so the looped-back datagram has a
 * matching socket; otherwise the kernel takes the ICMPv6 port-unreachable path.
 *
 * build:
 *   aarch64-linux-gnu-gcc -static -O2 -o udplisten udplisten.c
 */
#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <stdlib.h>
#include <sys/socket.h>
#include <netinet/in.h>

int main(int argc, char **argv)
{
	int port = (argc > 1) ? atoi(argv[1]) : 9999;
	struct sockaddr_in6 a;
	char buf[128];
	int fd, n;

	fd = socket(AF_INET6, SOCK_DGRAM, 0);
	if (fd < 0) {
		printf("listen socket errno=%d(%s)\n", errno, strerror(errno));
		return 2;
	}
	memset(&a, 0, sizeof(a));
	a.sin6_family = AF_INET6;
	a.sin6_port = htons(port);
	a.sin6_addr = in6addr_any;               /* :: -- receives ::1 too */
	if (bind(fd, (struct sockaddr *)&a, sizeof(a)) < 0) {
		printf("bind errno=%d(%s)\n", errno, strerror(errno));
		return 2;
	}
	printf("LISTEN_OK port=%d\n", port);
	fflush(stdout);

	n = recvfrom(fd, buf, sizeof(buf), 0, NULL, NULL);
	printf("LISTEN_GOT n=%d\n", n);
	return 0;
}
```

## III, Client UDP packet sending
提供兩種測試腳本 c 和 python3，兩者syscall是一樣的。如果socket被create以後沒有close，python有ResourceWarning會自動插入socket close，但是 c 不會。

C 語言 測試腳本：
```c
// /home/alice/udp.c
/* udp.c -- send ONE UDP datagram to [::1]:<port>.
 * Rebuilds the behavior of the /mnt/sh/udp binary used in the FPAC send-path
 * tests: dest is loopback (::1), so with no listener the datagram loops back
 * in-syscall and the kernel replies ICMPv6 port-unreachable (the path that
 * FPAC-panics). With a listener bound to the port, it is delivered instead.
 *
 * build (on the QEMU host, GNU cross toolchain -- NOT clang):
 *   aarch64-linux-gnu-gcc -static -O2 -o udp udp.c
 */
#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <stdlib.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <netinet/in.h>

int main(int argc, char **argv)
{
	int port = (argc > 1) ? atoi(argv[1]) : 9999;
	struct sockaddr_in6 d;
	const char *msg = "hello";
	int fd, n;

	fd = socket(AF_INET6, SOCK_DGRAM, 0);
	if (fd < 0) {
		printf("UDP socket errno=%d(%s)\n", errno, strerror(errno));
		return 2;
	}
	memset(&d, 0, sizeof(d));
	d.sin6_family = AF_INET6;
	d.sin6_port = htons(port);
	inet_pton(AF_INET6, "::1", &d.sin6_addr);   /* loopback */

	n = sendto(fd, msg, 5, 0, (struct sockaddr *)&d, sizeof(d));
	printf("UDP sendto=%d errno=%d(%s)\n", n, errno, strerror(errno));
	return (n < 0) ? 1 : 0;
}
```

Python測試腳本：

```python
# strace -f -e trace=network python3 -c 'import socket;s=socket.socket(10,2);s.sendto(b"hello",("::1",9999));s.close()'
python3 -c 'import socket;s=socket.socket(10,2);s.sendto(b"hello",("::1",9999));s.close()'
```