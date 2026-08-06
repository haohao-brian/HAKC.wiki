### Give a net driver card name, and this user app would print whether the gro is on or off
```c
cc -O2 -o /root/gro /root/gro.c && ./gro enp0s2
```
### C source code
```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <sys/socket.h>
#include <linux/sockios.h>
#include <linux/ethtool.h>
#include <net/if.h>

static int eth_ioctl(int fd, const char *dev, struct ethtool_value *ev)
{
	struct ifreq ifr;
	memset(&ifr, 0, sizeof(ifr));
	strncpy(ifr.ifr_name, dev, IFNAMSIZ - 1);
	ifr.ifr_data = (char *)ev;
	return ioctl(fd, SIOCETHTOOL, &ifr);
}

int main(int argc, char **argv)
{
	struct ethtool_value ev;
	int fd;

	if (argc < 2) { fprintf(stderr, "usage: %s <iface> [on|off]\n", argv[0]); return 1; }
	fd = socket(AF_INET, SOCK_DGRAM, 0);
	if (fd < 0) { perror("socket"); return 1; }

	if (argc >= 3) {
		memset(&ev, 0, sizeof(ev));
		ev.cmd = ETHTOOL_SGRO;
		ev.data = (strcmp(argv[2], "on") == 0);
		if (eth_ioctl(fd, argv[1], &ev) < 0) { perror("ETHTOOL_SGRO"); return 1; }
	}

	memset(&ev, 0, sizeof(ev));
	ev.cmd = ETHTOOL_GGRO;
	if (eth_ioctl(fd, argv[1], &ev) < 0) { perror("ETHTOOL_GGRO"); return 1; }

	printf("%s: GRO %s\n", argv[1], ev.data ? "on" : "off");
	return 0;
}
```