```python
cd /var/www/bench
python3 -m http.server 8080 --bind ::

ss -lntp | grep ':8080'
```

```python
GUEST=2400:8905:e001:110::2
PORT=8080

nc -6 -vz 2400:8905:e001:110::2 8080
curl -g -6 -v -I "http://[$GUEST]:$PORT/"
```

```
python3 -m http.server 8000 --bind ::1
curl -6 -v http://[::1]:8000/
```