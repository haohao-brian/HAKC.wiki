
# inline
因為inliner 總是在 PMCPass 之前，而 wrapper HAKC_TRANSFER_* 是不會被插樁 check_hakc_data_access 的，所以wrapper裡面的function都要變成 noinline
```python
noinline int inet6_release(struct socket *sock)
{
	...
}
EXPORT_SYMBOL(inet6_release);

HAKC_TRANSFER_inet6_release, int, struct socket *sock) {
	...
	ret = inet6_release(sock);
	...
}
EXPORT_SYMBOL(HAKC_TRANSFER_inet6_release);
```