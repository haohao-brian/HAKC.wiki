## Following below steps should just be fine to ping google

I strongly recommended you to use tmux to gain seperate terminals, one for HOST, another for QEMU. It would make things easier.

### step 1: ssh to linode
```python
ssh root@172.235.218.154
```

### step 2: inside HOST (ex: Linode Server)
```python
ip link set tap0 down
ip link set tap0 address 2e:89:90:64:70:40  
# Setting address is very important. The MAC address must be this one; I defined it in ndisc_error_report().

ip link set tap0 up
ip -6 addr add 2400:8905:e001:110::1/64 dev tap0
ip addr show dev tap0
ip -6 route add 2400:8905:e001:110::/64 dev tap0
ip -6 route get 2400:8905:e001:110::2

GUEST=2400:8905:e001:110::2
PORT=8080

nc -6 -vz 2400:8905:e001:110::2 8080
curl -g -6 -v -I "http://[$GUEST]:$PORT/"
```
### step 3: Start the qemu machine
```python
cd test/linux-compartment-hakc/MTE-kernel
./run-kvm.sh
```
### step 4: inside VM (ex: QEMU)
```python
echo 2 > /proc/sys/kernel/printk
mount -t 9p -o trans=virtio shared /mnt/shared
cd /mnt/shared

insmod ipv6.ko
ip link set enp0s2 up
ip -6 addr add 2400:8905:e001:110::2/64 dev enp0s2
ip -6 route add default via 2400:8905:e001:110::1 dev enp0s2
# You should only stick to enp0s2, I also defined them on linux kernel.

# After all you should now be able to ping google.
ping -6 2001:4860:4860::8888 -c 1

cd /var/www/bench
python3 -m http.server 8080 --bind ::

ss -lntp | grep ':8080'
```