

# I, Neighbour Subsystem
<br>
<img width="490" height="350" alt="image" src="https://github.com/user-attachments/assets/b53e2e98-b008-4f73-976d-14e99e30a35a" />
</br>
<br>
<img width="800" height="626" alt="image" src="https://github.com/user-attachments/assets/6f01e27e-4bc4-425d-aaec-07278e1a699a" />
</br>
<br></br>
在上面的 ip6_finish_output2 源碼中調用了 __ipv6_neigh_lookup_noref 。他在 nd 緩存中進行查找，其第二個參數傳入的是路由下一跳 IP 信息。如果找不到則調用__neigh_create 創建一個鄰居。

## II, Netdevice Subsystem



<br>
<img width="800" height="587" alt="image" src="https://github.com/user-attachments/assets/6d2d9177-47ef-4c6c-b833-490c15cbfb42" />
</br>
<img width="800" height="981" alt="image" src="https://github.com/user-attachments/assets/c9b8e9f2-ac5e-454d-bb36-43b1a88ced04" />

</br>