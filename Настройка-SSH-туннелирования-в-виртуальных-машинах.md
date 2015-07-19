# Настройка туннелирования
## Установка виртуальной машины роутера

Установим виртуальную машину роутер. Для этого подойдет минимальный дистрибутив Debian 8.1 без GUI

* Debian 8.1

Добавим в виртуальную машину сетевую карту в режиме NAT

Выполним команду ifconfig, чтобы узнать об активных сетевых интерфейсах.

```
root@debian:~# ifconfig eth0
eth0 Link encap:Ethernet HWaddr 08:00:27:cb:83:9d
inet addr:10.0.2.15 Bcast:10.0.2.255 Mask:255.255.255.0
inet6 addr: fe80::a00:27ff:fecb:839d/64 Scope:Link
UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1
RX packets:652 errors:0 dropped:0 overruns:0 frame:0
TX packets:506 errors:0 dropped:0 overruns:0 carrier:0
collisions:0 txqueuelen:1000
RX bytes:75474 (73.7 KiB) TX bytes:82868 (80.9 KiB)
```

Узнаем дефолтный маршрут и запишем его 

```
root@debian:~# ip ro sh
default via 10.0.2.2 dev eth0
10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.15
169.254.0.0/16 dev eth0 scope link metric 1000
```

Поменяем секцию в файле `/etc/network/interfaces`, чтобы сетевой адрес и настройки стали статичными

```
auto eth0
iface eth0 inet static
address 10.0.2.15
netmask 255.255.255.0
# route to ssh/vpn server:
post-up /sbin/ip route add 188.166.29.226/32 via 10.0.2.2 dev eth0
# route to dns server:
post-up /sbin/ip route add 8.8.8.8/32 via 10.0.2.2 dev eth0
```