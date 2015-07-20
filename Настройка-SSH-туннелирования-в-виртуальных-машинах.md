## Настройки на стороне локального клиента 
### Установка виртуальной машины роутера 

Установим виртуальную машину роутер. Для этого подойдет минимальный дистрибутив Debian 8.1 без GUI

* Debian 8.1

**Добавим в виртуальную машину сетевую карту в режиме NAT**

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
Добавим маршруты до нашего сервера, который будет выступать в роли proxy
Добавим маршрут до DNS сервера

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

После перезагрузки виртуальная машина не должна пропускать никуда пакеты, кроме как на DNS или SSH сервер, указанный в настройках маршрута.

**Добавим в виртуальную машину сетевую карту в режиме Host-Only**

Настроим ее в `/etc/network/interfaces`

```
auto eth1
iface eth1 inet static
address 192.168.1.1
netmask 255.255.255.0
```

Далее включим форвардинг

В конце файла `/etc/sysctl.conf` добавим строку

```
net.ipv4.ip_forward=1
```

## Настройки на стороне удаленного сервера



---

Теперь можно поднять туннель (неважно, openvpn или ssh). После его поднятия нужно узнать имя устройства (tunXX) и включить nat из приватной сети с eth1 (192.168.1.0/24 в примере выше) на туннельный интерфейс, например:
-A POSTROUTING -s 192.168.1.0/24 -o tun0 -j MASQUERADE

Неважно чем сеть поднята, способ работает одинаково для любых сетевых карт.

Теперь можно настраивать гостей.
На них нужно поднять сетевую карту «внутренняя сеть» и прописать статически параметры:
адрес — 192.168.1.2+
подсеть — 255.255.255.0
шлюз — 192.168.1.1
(если всё было по примеру выше).


Полезности про ssh:
Для того, чтобы ssh-туннель сам переподнимался на роутере, можно использовать программку autossh:
autossh -w 14:14 root@ssh-server

Ещё вот здесь:
https://debian.pro/1757
Теперь на сервере нужно поднять NAT. У меня на сервере сетевуха eth2 наружу на сервере смотрит.
root@server:~# iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE


Чтобы не позволять гонять через себя лишний трафик, можно добавить опцию -s, в которой нужно указать подсеть, которая поднята на туннелях (В статье - 192.168.0.0/30)
iptables -t nat -A POSTROUTING -s 192.168.0.0/30 -o eth2 -j MASQUERADE