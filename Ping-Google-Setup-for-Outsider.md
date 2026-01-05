## Following below steps should just be fine to ping google

I strongly recommended you to use tmux to gain seperate terminals, one for HOST, another for QEMU. It would make things easier.

### step 1: ssh to linode
```python
ssh root@172.235.204.197
```

### step 2: inside HOST (ex: Linode Server)
```python
ip link set tap0 down
ip link set tap0 address 3e:90:90:64:70:40  
# Setting address is very important. The MAC address must be this one; I defined it in ndisc_error_report().

ip link set tap0 up
ip link show tap0
ip -6 addr add 2400:8905:e001:110::3/64 dev tap0
ip -6 addr show dev tap0
ip -6 route add 2400:8905:e001:110::/64 dev tap0
ip -6 route get 2400:8905:e001:110::4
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
ip -6 addr add 2400:8905:e001:110::4/64 dev enp0s2
ip -6 route add default via 2400:8905:e001:110::3 dev enp0s2
# You should only stick to enp0s2, I also defined them on linux kernel.

# After all you should now be able to ping google.
ping -6 2001:4860:4860::8888 -c 1

ping -6 2400:8905:e001:110::3 -c 1
```

If you still cannot ping google, here are some possible reason, you may set them right and fix it.

### (Optional)
```python
root@localhost:~/test/linux-compartment-hakc/MTE-kernel# sysctl -w net.ipv6.conf.all.forwarding=1
net.ipv6.conf.all.forwarding = 1
root@localhost:~/test/linux-compartment-hakc/MTE-kernel# sysctl -w net.ipv6.conf.tap0.forwarding=1
net.ipv6.conf.tap0.forwarding = 1
root@localhost:~/test/linux-compartment-hakc/MTE-kernel# sysctl net.ipv6.conf.eth0.forwarding
net.ipv6.conf.eth0.forwarding = 1
```