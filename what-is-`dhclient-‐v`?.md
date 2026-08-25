```bash
ip link set enp0s2 up
ip addr add 10.0.2.15/24 dev enp0s2
ip route add default via 10.0.2.2
echo "nameserver 10.0.2.3" > /etc/resolv.conf
```