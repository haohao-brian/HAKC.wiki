## Brief
This is a c program to tell if this net_device is gro on or off and set a net_device to gro on or off.
<br></br>
PS. You can use ethtool instead.

## Compile
```c
gcc -O2 -o gro gro.c
```
## How to run?
```python
# tell a net_device is gro status (on or off)
sudo ./gro enp0s2
# set a net_device to gro off
sudo ./gro enp0s2 off
# set a net_device to gro on
sudo ./gro enp0s2 on

# quick turn off all the net_device gro
for i in $(ls /sys/class/net); do sudo ./gro "$i" off; done
```

## C source code
```c
#include <stdio.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/socket.h>
#include <linux/sockios.h>
#include <linux/ethtool.h>
#include <net/if.h>

int main(int argc, char **argv)
{
	struct ethtool_value ev = { .cmd = ETHTOOL_SGRO };
	struct ifreq ifr = { .ifr_data = (char *)&ev };
	int fd;

	if (argc < 2)
		return fprintf(stderr, "usage: %s <iface> [on|off]\n", argv[0]), 1;

	fd = socket(AF_INET, SOCK_DGRAM, 0);
	strncpy(ifr.ifr_name, argv[1], IFNAMSIZ - 1);

	if (argc > 2) {
		ev.data = !strcmp(argv[2], "on");
		if (ioctl(fd, SIOCETHTOOL, &ifr))
			return perror("SGRO"), 1;
	}

	ev.cmd = ETHTOOL_GGRO;
	if (ioctl(fd, SIOCETHTOOL, &ifr))
		return perror("GGRO"), 1;

	printf("%s: GRO %s\n", argv[1], ev.data ? "on" : "off");
	return 0;
}
```
## Code Explaination
Total Byte copy_from_user
```c
struct ifreq          40 bytes
struct ethtool_value   8 bytes
─────────────────────────────
                      48 bytes
```

Byte layout copy_from_user
```c
struct ifreq irq
       ifr.ifr_name   16 bytes
       ifr.ifr_data    8 bytes
       (union remains 16 bytes)
struct ethtool_value ev
       ev.cmd          4 bytes
       ev.data         4 bytes
─────────────────────────────
Total                 48 bytes
```

To set(turn on/off) or check the status of GRO of a net_device, you can assign `.cmd` with different values like below:
```c
ETHTOOL_GGRO  // get GRO status of a net_device
ETHTOOL_SGRO  // set GRO status of a net_device; moreover, ifr.data is int 0 or 1 can decide whether turn on or off GRO of a net_device.
```
