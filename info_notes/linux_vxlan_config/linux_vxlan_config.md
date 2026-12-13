# Linux - VxLAN Configuration

- [Linux - VxLAN Configuration](#linux---vxlan-configuration)
  - [Топология](#топология)
  - [Базовая конфигурация](#базовая-конфигурация)
  - [Service Configuration](#service-configuration)
    - [Service Configuration - Static VxLAN](#service-configuration---static-vxlan)
      - [Service Configuration - Static VxLAN - iproute2](#service-configuration---static-vxlan---iproute2)
      - [Service Configuration - Static VxLAN - ifupdown](#service-configuration---static-vxlan---ifupdown)

## Топология

![FRR EVPN VxLAN Topology](./diagrams/frr_vxlan.png)

## Базовая конфигурация

**FRR-R1:**

```bash
[2026-11-29 13:36:45] root@FRR-R1:~# tree /etc/network/interfaces.d/
/etc/network/interfaces.d/
├── 00_underlay.conf
└── 01_bridges.conf

1 directory, 2 files
[2026-11-29 13:36:58] root@FRR-R1:~# cat /etc/network/interfaces.d/00_underlay.conf
auto eth1
iface eth1 inet static
        address 10.1.5.1/24

auto eth2
iface eth2 inet static
        address 10.1.6.1/24

auto Loopback0
iface Loopback0 inet static
        pre-up ip link add Loopback0 type dummy
        address 10.0.0.1/32

[2026-11-29 13:37:44] root@FRR-R1:~# cat /etc/network/interfaces.d/01_bridges.conf
auto eth3.10
iface eth3.10 inet manual

auto eth3.20
iface eth3.20 inet manual

auto eth3.30
iface eth3.30 inet manual

auto Bridge10
iface Bridge10 inet manual
        bridge_ports eth3.10
        bridge_hw 00:00:00:10:00:01

auto Bridge20
iface Bridge20 inet manual
        bridge_ports eth3.20
        bridge_hw 00:00:00:20:00:01

auto Bridge30
iface Bridge30 inet manual
        bridge_ports eth3.30
        bridge_hw 00:00:00:30:00:01

[2026-11-29 13:37:59] root@FRR-R1:~# cat /etc/frr/frr.conf
frr version 10.7.1
frr defaults traditional
hostname FRR-R1
log syslog informational
service integrated-vtysh-config
!
interface Loopback0
 ip ospf area 0
 ip ospf passive
exit
!
interface eth1
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth2
 ip ospf area 0
 ip ospf network point-to-point
exit
!
router ospf
 ospf router-id 10.0.0.1
exit
!
router pim
 no autorp discovery
exit
!
[2026-11-29 13:38:06] root@FRR-R1:~#
```

**FRR-R2:**

```bash
[2026-11-29 13:36:45] root@FRR-R2:~# tree /etc/network/interfaces.d/
/etc/network/interfaces.d/
├── 00_underlay.conf
└── 01_bridges.conf

1 directory, 2 files
[2026-11-29 13:36:58] root@FRR-R2:~# cat /etc/network/interfaces.d/00_underlay.conf
auto eth1
iface eth1 inet static
        address 10.2.5.2/24

auto eth2
iface eth2 inet static
        address 10.2.6.2/24

auto Loopback0
iface Loopback0 inet static
        pre-up ip link add Loopback0 type dummy
        address 10.0.0.2/32

[2026-11-29 13:37:44] root@FRR-R2:~# cat /etc/network/interfaces.d/01_bridges.conf
auto eth3.10
iface eth3.10 inet manual

auto eth3.20
iface eth3.20 inet manual

auto eth3.30
iface eth3.30 inet manual

auto Bridge10
iface Bridge10 inet manual
        bridge_ports eth3.10
        bridge_hw 00:00:00:10:00:02

auto Bridge20
iface Bridge20 inet manual
        bridge_ports eth3.20
        bridge_hw 00:00:00:20:00:02

auto Bridge30
iface Bridge30 inet manual
        bridge_ports eth3.30
        bridge_hw 00:00:00:30:00:02

[2026-11-29 13:37:59] root@FRR-R2:~# cat /etc/frr/frr.conf
frr version 10.7.1
frr defaults traditional
hostname FRR-R2
log syslog informational
service integrated-vtysh-config
!
interface Loopback0
 ip ospf area 0
 ip ospf passive
exit
!
interface eth1
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth2
 ip ospf area 0
 ip ospf network point-to-point
exit
!
router ospf
 ospf router-id 10.0.0.2
exit
!
router pim
 no autorp discovery
exit
!
[2026-11-29 13:38:06] root@FRR-R2:~#
```

**FRR-R3:**

```bash
[2026-11-29 13:36:45] root@FRR-R3:~# tree /etc/network/interfaces.d/
/etc/network/interfaces.d/
├── 00_underlay.conf
└── 01_bridges.conf

1 directory, 2 files
[2026-11-29 13:36:58] root@FRR-R3:~# cat /etc/network/interfaces.d/00_underlay.conf
auto eth1
iface eth1 inet static
        address 10.3.5.3/24

auto eth2
iface eth2 inet static
        address 10.3.6.3/24

auto Loopback0
iface Loopback0 inet static
        pre-up ip link add Loopback0 type dummy
        address 10.0.0.3/32

[2026-11-29 13:37:44] root@FRR-R3:~# cat /etc/network/interfaces.d/01_bridges.conf
auto eth3.10
iface eth3.10 inet manual

auto eth3.20
iface eth3.20 inet manual

auto eth3.30
iface eth3.30 inet manual

auto Bridge10
iface Bridge10 inet manual
        bridge_ports eth3.10
        bridge_hw 00:00:00:10:00:03

auto Bridge20
iface Bridge20 inet manual
        bridge_ports eth3.20
        bridge_hw 00:00:00:20:00:03

auto Bridge30
iface Bridge30 inet manual
        bridge_ports eth3.30
        bridge_hw 00:00:00:30:00:03

[2026-11-29 13:37:59] root@FRR-R3:~# cat /etc/frr/frr.conf
frr version 10.7.1
frr defaults traditional
hostname FRR-R3
log syslog informational
service integrated-vtysh-config
!
interface Loopback0
 ip ospf area 0
 ip ospf passive
exit
!
interface eth1
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth2
 ip ospf area 0
 ip ospf network point-to-point
exit
!
router ospf
 ospf router-id 10.0.0.3
exit
!
router pim
 no autorp discovery
exit
!
[2026-11-29 13:38:06] root@FRR-R3:~#
```

**FRR-R4:**

```bash
[2026-11-29 13:36:45] root@FRR-R4:~# tree /etc/network/interfaces.d/
/etc/network/interfaces.d/
├── 00_underlay.conf
└── 01_bridges.conf

1 directory, 2 files
[2026-11-29 13:36:58] root@FRR-R4:~# cat /etc/network/interfaces.d/00_underlay.conf
auto eth1
iface eth1 inet static
        address 10.4.5.4/24

auto eth2
iface eth2 inet static
        address 10.4.6.4/24

auto Loopback0
iface Loopback0 inet static
        pre-up ip link add Loopback0 type dummy
        address 10.0.0.4/32

[2026-11-29 13:37:44] root@FRR-R4:~# cat /etc/network/interfaces.d/01_bridges.conf
auto eth3.10
iface eth3.10 inet manual

auto eth3.20
iface eth3.20 inet manual

auto eth3.30
iface eth3.30 inet manual

auto Bridge10
iface Bridge10 inet manual
        bridge_ports eth3.10
        bridge_hw 00:00:00:10:00:04

auto Bridge20
iface Bridge20 inet manual
        bridge_ports eth3.20
        bridge_hw 00:00:00:20:00:04

auto Bridge30
iface Bridge30 inet manual
        bridge_ports eth3.30
        bridge_hw 00:00:00:30:00:04

[2026-11-29 13:37:59] root@FRR-R4:~# cat /etc/frr/frr.conf
frr version 10.7.1
frr defaults traditional
hostname FRR-R4
log syslog informational
service integrated-vtysh-config
!
interface Loopback0
 ip ospf area 0
 ip ospf passive
exit
!
interface eth1
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth2
 ip ospf area 0
 ip ospf network point-to-point
exit
!
router ospf
 ospf router-id 10.0.0.4
exit
!
router pim
 no autorp discovery
exit
!
[2026-11-29 13:38:06] root@FRR-R4:~#
```

**FRR-R5:**

```bash
[2026-11-29 13:36:45] root@FRR-R5:~# tree /etc/network/interfaces.d/
/etc/network/interfaces.d/
└── 00_underlay.conf

1 directory, 1 file
[2026-11-29 13:36:58] root@FRR-R5:~# cat /etc/network/interfaces.d/00_underlay.conf
auto eth1
iface eth1 inet static
        address 10.1.5.5/24

auto eth2
iface eth2 inet static
        address 10.2.5.5/24

auto eth3
iface eth3 inet static
        address 10.3.5.5/24

auto eth4
iface eth4 inet static
        address 10.4.5.5/24

auto Loopback0
iface Loopback0 inet static
        pre-up ip link add Loopback0 type dummy
        address 10.0.0.5/32

[2026-11-29 13:37:13] root@FRR-R5:~# cat /etc/frr/frr.conf
frr version 10.7.1
frr defaults traditional
hostname FRR-R5
log syslog informational
service integrated-vtysh-config
!
interface Loopback0
 ip ospf area 0
 ip ospf passive
exit
!
interface eth1
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth2
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth3
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth4
 ip ospf area 0
 ip ospf network point-to-point
exit
!
router ospf
 ospf router-id 10.0.0.5
exit
!
router pim
 no autorp discovery
exit
!
[2026-11-29 13:38:06] root@FRR-R5:~#
```

**FRR-R6:**

```bash
[2026-11-29 13:36:45] root@FRR-R6:~# tree /etc/network/interfaces.d/
/etc/network/interfaces.d/
└── 00_underlay.conf

1 directory, 1 file
[2026-11-29 13:36:58] root@FRR-R6:~# cat /etc/network/interfaces.d/00_underlay.conf
auto eth1
iface eth1 inet static
    address 10.1.6.6/24

auto eth2
iface eth2 inet static
    address 10.2.6.6/24

auto eth3
iface eth3 inet static
    address 10.3.6.6/24

auto eth4
iface eth4 inet static
    address 10.4.6.6/24

auto Loopback0
iface Loopback0 inet static
    pre-up ip link add Loopback0 type dummy
    address 10.0.0.6/32
[2026-11-29 13:37:13] root@FRR-R6:~# cat /etc/frr/frr.conf
frr version 10.7.1
frr defaults traditional
hostname FRR-R6
log syslog informational
service integrated-vtysh-config
!
interface Loopback0
 ip ospf area 0
 ip ospf passive
exit
!
interface eth1
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth2
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth3
 ip ospf area 0
 ip ospf network point-to-point
exit
!
interface eth4
 ip ospf area 0
 ip ospf network point-to-point
exit
!
router ospf
 ospf router-id 10.0.0.6
exit
!
router pim
 no autorp discovery
exit
!
[2026-11-29 13:38:06] root@FRR-R6:~#
```

**IOL-SW7:**

```bash
no spanning-tree vlan 1-4094
!
vlan 10,20,30
!
interface Loopback10
 ip address 10.255.10.7 255.255.255.255
!
interface Loopback20
 ip address 10.255.20.7 255.255.255.255
!
interface Loopback30
 ip address 10.255.30.7 255.255.255.255
!
interface Ethernet0/0
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30
 switchport mode trunk
 switchport nonegotiate
 mac-address 0000.0000.0007
!
interface Vlan10
 mac-address 0000.0010.0007
 ip address 172.16.10.7 255.255.255.0
!
interface Vlan20
 mac-address 0000.0020.0007
 ip address 172.16.20.7 255.255.255.0
!
interface Vlan30
 mac-address 0000.0030.0007
 ip address 172.16.30.7 255.255.255.0
!
```

**IOL-SW8:**

```bash
no spanning-tree vlan 1-4094
!
vlan 10,20,30
!
interface Loopback10
 ip address 10.255.10.8 255.255.255.255
!
interface Loopback20
 ip address 10.255.20.8 255.255.255.255
!
interface Loopback30
 ip address 10.255.30.8 255.255.255.255
!
interface Ethernet0/0
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30
 switchport mode trunk
 switchport nonegotiate
 mac-address 0000.0000.0008
!
interface Vlan10
 mac-address 0000.0010.0008
 ip address 172.16.10.8 255.255.255.0
!
interface Vlan20
 mac-address 0000.0020.0008
 ip address 172.16.20.8 255.255.255.0
!
interface Vlan30
 mac-address 0000.0030.0008
 ip address 172.16.30.8 255.255.255.0
!
```

**IOL-SW9:**

```bash
no spanning-tree vlan 1-4094
!
vlan 10,20,30
!
interface Loopback10
 ip address 10.255.10.9 255.255.255.255
!
interface Loopback20
 ip address 10.255.20.9 255.255.255.255
!
interface Loopback30
 ip address 10.255.30.9 255.255.255.255
!
interface Ethernet0/0
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30
 switchport mode trunk
 switchport nonegotiate
 mac-address 0000.0000.0009
!
interface Vlan10
 mac-address 0000.0010.0009
 ip address 172.16.10.9 255.255.255.0
!
interface Vlan20
 mac-address 0000.0020.0009
 ip address 172.16.20.9 255.255.255.0
!
interface Vlan30
 mac-address 0000.0030.0009
 ip address 172.16.30.9 255.255.255.0
!
```

**IOL-SW10:**

```bash
no spanning-tree vlan 1-4094
!
vlan 10,20,30
!
interface Loopback10
 ip address 10.255.10.10 255.255.255.255
!
interface Loopback20
 ip address 10.255.20.10 255.255.255.255
!
interface Loopback30
 ip address 10.255.30.10 255.255.255.255
!
interface Ethernet0/0
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30
 switchport mode trunk
 switchport nonegotiate
 mac-address 0000.0000.0010
!
interface Vlan10
 mac-address 0000.0010.0010
 ip address 172.16.10.10 255.255.255.0
!
interface Vlan20
 mac-address 0000.0020.0010
 ip address 172.16.20.10 255.255.255.0
!
interface Vlan30
 mac-address 0000.0030.0010
 ip address 172.16.30.10 255.255.255.0
!
```

## Service Configuration

### Service Configuration - Static VxLAN

**Static VxLAN** - метод построения VxLAN-туннеля, в котором все параметры задаются вручную, в т.ч. и адреса remote VTEP.

Все bridge-интерфейсы у нас уже созданы через дополнительные файлы в `/etc/network/interfaces.d/`:

**FRR-R1:**

```bash
[2026-11-29 13:41:59] root@FRR-R1:~# ip -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eth0             UP             50:da:be:00:46:00 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth1             UP             50:da:be:00:46:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth2             UP             50:da:be:00:46:02 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3             UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth4             DOWN           50:da:be:00:46:04 <NO-CARRIER,BROADCAST,MULTICAST,UP>
Loopback0        UNKNOWN        a2:2a:cc:b1:98:69 <BROADCAST,NOARP,UP,LOWER_UP>
eth3.10@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3.20@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3.30@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
Bridge10         UP             00:00:00:10:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
pimreg@NONE      UNKNOWN        <NOARP,UP,LOWER_UP>
pim6reg@NONE     UNKNOWN        <NOARP,UP,LOWER_UP>
Bridge20         UP             00:00:00:20:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
Bridge30         UP             00:00:00:30:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
[2026-11-29 13:42:12] root@FRR-R1:~# man ip-link
```

#### Service Configuration - Static VxLAN - iproute2

Прежде чем начать настройку, можно посмотреть необходимые параметры для создания интерфейса vxlan в помощи по `iproute2` через `man ip-link`.

**FRR-R1:**

```bash
[2026-11-29 13:46:54] root@FRR-R1:~# man ip-link
...
       VXLAN Type Support
              For a link of type VXLAN the following additional arguments are supported:

              ip  link  add DEVICE type vxlan id VNI [ dev PHYS_DEV  ] [ { group | remote } IPADDR ] [ local { IPADDR | any } ] [ ttl TTL ] [ tos TOS ] [
              df DF ] [ flowlabel FLOWLABEL ] [ dstport PORT ] [ srcport MIN MAX ] [ reserved_bits VALUE ] [ [no]learning ] [ [no]proxy ] [ [no]rsc  ]  [
              [no]l2miss  ]  [ [no]l3miss ] [ [no]udpcsum ] [ [no]udp6zerocsumtx ] [ [no]udp6zerocsumrx ] [ [no]localbypass ] [ ageing SECONDS ] [ maxad‐
              dress NUMBER ] [ [no]external ] [ gbp ] [ gpe ] [ [no]vnifilter ]
...
[2026-11-29 13:48:56] root@FRR-R1:~#
```

Из всего этого набора нам понадобятся следующие:

- `id` - номер VNI.
- `dstport` - UDP-порт, на который будут отправляться VxLAN-пакеты.
- `local` - IP-адрес, с которого будет идти отправка VxLAN-пакетов.
- `remote` - IP-адрес, на который будет идти отправка VxLAN-пакетов.

В качестве номеров VNI будут использоваться 20010, 20020 и 20030.

Сначала настроим туннель между первыми двумя устройствами для влана 10.

**FRR-R1:**

```bash
ip link add vxlan20010 type vxlan id 20010 dstport 4789 local 10.0.0.1 remote 10.0.0.2
ip link set dev vxlan20010 master Bridge10
ip link set dev vxlan20010 up
```

**FRR-R2:**

```bash
ip link add vxlan20010 type vxlan id 20010 dstport 4789 local 10.0.0.2 remote 10.0.0.1
ip link set dev vxlan20010 master Bridge10
ip link set dev vxlan20010 up
```

Проверим состояние:

**FRR-R1:**

```bash
[2026-12-12 20:44:31] root@FRR-R1:~# ip -br link show | grep -E "Bridge10|vxlan20010|eth[0-9]\.10"
eth3.10@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
Bridge10         UP             00:00:00:10:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
vxlan20010       UNKNOWN        72:6c:a0:89:c8:b4 <BROADCAST,MULTICAST,UP,LOWER_UP>
[2026-12-12 20:44:39] root@FRR-R1:~# bridge fdb show br Bridge10 dynamic
00:00:00:10:00:02 dev vxlan20010 master Bridge10
00:00:00:10:00:02 dev vxlan20010 dst 10.0.0.2 self
[2026-12-12 20:44:46] root@FRR-R1:~#
```

**FRR-R2:**

```bash
[2026-12-12 20:44:34] root@FRR-R2:~# ip -br link show | grep -E "Bridge10|vxlan20010|eth[0-9]\.10"
eth3.10@eth3     UP             50:4d:9c:00:47:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
Bridge10         UP             00:00:00:10:00:02 <BROADCAST,MULTICAST,UP,LOWER_UP>
vxlan20010       UNKNOWN        72:6c:a0:89:c8:b4 <BROADCAST,MULTICAST,UP,LOWER_UP>
[2026-12-12 20:44:41] root@FRR-R2:~# bridge fdb show br Bridge10 dynamic
00:00:00:10:00:01 dev vxlan20010 master Bridge10
00:00:00:10:00:01 dev vxlan20010 dst 10.0.0.1 self
[2026-12-12 20:44:48] root@FRR-R2:~#
```

Попробуем запустить пинг между SW7 и SW8.

**IOL-SW7:**

```bash
IOL-SW7#ping 172.16.10.8
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.16.10.8, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/3 ms
IOL-SW7#
```

Пинг прошел, теперь снова проверим FDB на обоих FRR-R:

**FRR-R1:**

```bash
[2026-12-12 20:45:31] root@FRR-R1:~# bridge fdb show br Bridge10 dynamic
00:00:00:10:00:07 dev eth3.10 master Bridge10
00:00:00:10:00:08 dev vxlan20010 master Bridge10
00:00:00:10:00:02 dev vxlan20010 master Bridge10
00:00:00:10:00:02 dev vxlan20010 dst 10.0.0.2 self
00:00:00:10:00:08 dev vxlan20010 dst 10.0.0.2 self
[2026-12-12 20:46:11] root@FRR-R1:~#
```

**FRR-R2:**

```bash
[2026-12-12 20:44:48] root@FRR-R2:~# bridge fdb show br Bridge10 dynamic
00:00:00:10:00:08 dev eth3.10 master Bridge10
00:00:00:10:00:07 dev vxlan20010 master Bridge10
00:00:00:10:00:01 dev vxlan20010 master Bridge10
00:00:00:10:00:01 dev vxlan20010 dst 10.0.0.1 self
00:00:00:10:00:07 dev vxlan20010 dst 10.0.0.1 self
[2026-12-12 20:46:13] root@FRR-R2:~#
```

Сейчас на R3 тоже создадим туннель.

**FRR-R3:**

```bash
ip link add vxlan20010 type vxlan id 20010 dstport 4789 local 10.0.0.3 remote 10.0.0.1
ip link set dev vxlan20010 master Bridge10
ip link set dev vxlan20010 up
```

И теперь запустим пинг с SW9 на SW7.

**IOL-SW9:**

```bash
IOL-SW9#ping 172.16.10.7
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.16.10.7, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms
IOL-SW9#
```

Пинг прошел. Проверим FDB:

**FRR-R1:**

```bash
[2026-12-12 20:54:28] root@FRR-R1:~# bridge fdb show br Bridge10 dynamic
00:00:00:10:00:07 dev eth3.10 master Bridge10
00:00:00:10:00:08 dev vxlan20010 master Bridge10
00:00:00:10:00:09 dev vxlan20010 master Bridge10
00:00:00:10:00:09 dev vxlan20010 dst 10.0.0.3 self
00:00:00:10:00:08 dev vxlan20010 dst 10.0.0.2 self
[2026-12-12 20:54:32] root@FRR-R1:~#
```

**FRR-R2:**

```bash
[2026-12-12 20:46:13] root@FRR-R2:~# bridge fdb show br Bridge10 dynamic
00:00:00:10:00:08 dev eth3.10 master Bridge10
00:00:00:10:00:07 dev vxlan20010 master Bridge10
00:00:00:10:00:07 dev vxlan20010 dst 10.0.0.1 self
[2026-12-12 20:54:35] root@FRR-R2:~#
```

**FRR-R3:**

```bash
[2026-12-12 20:51:15] root@FRR-R3:~# bridge fdb show br Bridge10bridge fdb show br Bridge10 dynamic
00:00:00:10:00:09 dev eth3.10 master Bridge10
00:00:00:10:00:07 dev vxlan20010 master Bridge10
00:00:00:10:00:07 dev vxlan20010 dst 10.0.0.1 self
[2026-12-12 20:54:54] root@FRR-R3:~#
```

А теперь попробуем отправить пинг с IOL-SW9:

**IOL-SW9:**

```bash
IOL-SW9#ping 172.16.10.8
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.16.10.8, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
IOL-SW9#c
```

Проверим FDB на IOL-SW8:

**IOL-SW8:**

```bash
IOL-SW8#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    0000.0010.0007    DYNAMIC     Et0/0
Total Mac Addresses for this criterion: 1
IOL-SW8#
```

Как видно, на SW8 ничего не попало.

А теперь перезагрузим R1 и все свичти, после чего снова создадим vxlan-туннель, но теперь с опцией nolearning.

**FRR-R1:**

```bash
ip link add vxlan20010 type vxlan id 20010 dstport 4789 local 10.0.0.1 remote 10.0.0.2 nolearning
ip link set dev vxlan20010 master Bridge10
ip link set dev vxlan20010 up
```

После настройки снова запустим пинги с SW8 и SW9 на SW7.

**IOL-SW8:**

```bash
IOL-SW8#ping 172.16.10.7
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.16.10.7, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms
IOL-SW8#
```

**IOL-SW9:**

```bash
IOL-SW9#ping 172.16.10.7
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.16.10.7, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
IOL-SW9#show mac address-table vlan 10
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
IOL-SW9#show ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  172.16.10.7             0   Incomplete      ARPA
Internet  172.16.10.9             -   0000.0010.0009  ARPA   Vlan10
Internet  172.16.20.9             -   0000.0020.0009  ARPA   Vlan20
Internet  172.16.30.9             -   0000.0030.0009  ARPA   Vlan30
IOL-SW9#
```

**FRR-R1:**

```bash
[2026-12-12 21:21:15] root@FRR-R1:~# bridge fdb show br Bridge10 dynamic
00:00:00:10:00:07 dev eth3.10 master Bridge10
00:00:00:10:00:09 dev vxlan20010 master Bridge10
00:00:00:10:00:08 dev vxlan20010 master Bridge10
[2026-12-12 21:21:25] root@FRR-R1:~#
```

**IOL-SW7:**

```bash
IOL-SW7#show ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  172.16.10.7             -   0000.0010.0007  ARPA   Vlan10
Internet  172.16.10.8             1   0000.0010.0008  ARPA   Vlan10
Internet  172.16.10.9             1   0000.0010.0009  ARPA   Vlan10
Internet  172.16.20.7             -   0000.0020.0007  ARPA   Vlan20
Internet  172.16.30.7             -   0000.0030.0007  ARPA   Vlan30
IOL-SW7#show mac address-table vlan 10
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    0000.0010.0001    DYNAMIC     Et0/0
  10    0000.0010.0008    DYNAMIC     Et0/0
  10    0000.0010.0009    DYNAMIC     Et0/0
  10    50da.be00.4603    DYNAMIC     Et0/0
Total Mac Addresses for this criterion: 4
IOL-SW7#
```

Как видно, в FDB на FRR-R1 и, соответственно, SW7 есть записи о MAC-адресе IOL-SW9, однако ответ на ARP-запрос так и не пришел. Чтобы понять в чем причина, посмотрим в дампы:

1. [`static_vxlan_without_nolearning.pcap`](./dumps/static_vxlan_without_nolearning.pcap)
2. [`static_vxlan_with_nolearning.pcap`](./dumps/static_vxlan_with_nolearning.pcap)

В первом дампе, как понятно из названия, пакеты, проходящие через туннель без включенной опции `nolearning`, а во втором, соответственно, уже с включенной опцией.

| VxLAN without nolearning                                                       | VxLAN with nolearning                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| ![VxLAN without nolearning](./diagrams/01_static_vxlan_without_nolearning.png) | ![VxLAN with nolearning](./diagrams/02_static_vxlan_with_nolearning.png) |

Как видно, при использовании nolearning ответы идут только на адрес, указанный в remote - 10.0.0.2, несмотря на то, что запрос пришел с R3.

А вот настроить Static VxLAN с несколькими RVTEP при headend replication не получится, увы :(.

#### Service Configuration - Static VxLAN - ifupdown

Теперь настроим тот же туннель, но уже сделаем его постоянным через /etc/network/interfaces.

**FRR-R1:**

```bash
[2026-12-13 19:34:54] root@FRR-R1:~# cat /etc/network/interfaces.d/02_vxlan.conf
auto vxlan20010
iface vxlan20010 inet manual
        pre-up ip link add vxlan20010 type vxlan id 20010 dstport 4789 local 10.0.0.1 remote 10.0.0.2
        up ip link set dev vxlan20010 master Bridge10

auto vxlan20020
iface vxlan20020 inet manual
        pre-up ip link add vxlan20020 type vxlan id 20020 dstport 4789 local 10.0.0.1 remote 10.0.0.2
        up ip link set dev vxlan20020 master Bridge20

auto vxlan20030
iface vxlan20030 inet manual
        pre-up ip link add vxlan20030 type vxlan id 20030 dstport 4789 local 10.0.0.1 remote 10.0.0.2
        up ip link set dev vxlan20030 master Bridge30

[2026-12-13 19:35:00] root@FRR-R1:~#
```

**FRR-R2:**

```bash
[2026-12-13 19:34:54] root@FRR-R2:~# cat /etc/network/interfaces.d/02_vxlan.conf
auto vxlan20010
iface vxlan20010 inet manual
        pre-up ip link add vxlan20010 type vxlan id 20010 dstport 4789 local 10.0.0.2 remote 10.0.0.1
        up ip link set dev vxlan20010 master Bridge10

auto vxlan20020
iface vxlan20020 inet manual
        pre-up ip link add vxlan20020 type vxlan id 20020 dstport 4789 local 10.0.0.2 remote 10.0.0.1
        up ip link set dev vxlan20020 master Bridge20

auto vxlan20030
iface vxlan20030 inet manual
        pre-up ip link add vxlan20030 type vxlan id 20030 dstport 4789 local 10.0.0.2 remote 10.0.0.1
        up ip link set dev vxlan20030 master Bridge30

[2026-12-13 19:35:00] root@FRR-R2:~#
```

**FRR-R3:**

```bash
[2026-12-13 19:34:54] root@FRR-R3:~# cat /etc/network/interfaces.d/02_vxlan.conf
auto vxlan20010
iface vxlan20010 inet manual
        pre-up ip link add vxlan20010 type vxlan id 20010 dstport 4789 local 10.0.0.3 remote 10.0.0.1
        up ip link set dev vxlan20010 master Bridge10

auto vxlan20020
iface vxlan20020 inet manual
        pre-up ip link add vxlan20020 type vxlan id 20020 dstport 4789 local 10.0.0.3 remote 10.0.0.1
        up ip link set dev vxlan20020 master Bridge20

auto vxlan20030
iface vxlan20030 inet manual
        pre-up ip link add vxlan20030 type vxlan id 20030 dstport 4789 local 10.0.0.3 remote 10.0.0.1
        up ip link set dev vxlan20030 master Bridge30

[2026-12-13 19:35:00] root@FRR-R3:~#
```

**FRR-R4:**

```bash
[2026-12-13 19:34:54] root@FRR-R4:~# cat /etc/network/interfaces.d/02_vxlan.conf
auto vxlan20010
iface vxlan20010 inet manual
        pre-up ip link add vxlan20010 type vxlan id 20010 dstport 4789 local 10.0.0.4 remote 10.0.0.1
        up ip link set dev vxlan20010 master Bridge10

auto vxlan20020
iface vxlan20020 inet manual
        pre-up ip link add vxlan20020 type vxlan id 20020 dstport 4789 local 10.0.0.4 remote 10.0.0.1
        up ip link set dev vxlan20020 master Bridge20

auto vxlan20030
iface vxlan20030 inet manual
        pre-up ip link add vxlan20030 type vxlan id 20030 dstport 4789 local 10.0.0.4 remote 10.0.0.1
        up ip link set dev vxlan20030 master Bridge30

[2026-12-13 19:35:00] root@FRR-R4:~#
```

Как видно, вся настройка сводится к применению iproute2 при поднятии интерфейсов: сначала - до поднятия (`pre-up ...`) - создается интерфейс vxlan и после поднятия (`up ...`) созданный интерфейс привязывается к соответствующему бриджу. "Встроенных" в interfaces методов, как для бриджей, для vxlan-интерфейсов нет.

После этого на всех устройствах выполним:

**FRR-R1 / FRR-R2 / FRR-R3 / FRR-R4:**

```bash
ifup vxlan20010
ifup vxlan20020
ifup vxlan20030
```

<details>
<summary>Example on FRR-R1</summary>

**FRR-R1:**

```bash
[2026-12-13 19:38:12] root@FRR-R1:~# ip -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eth0             UP             50:da:be:00:46:00 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth1             UP             50:da:be:00:46:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth2             UP             50:da:be:00:46:02 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3             UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth4             DOWN           50:da:be:00:46:04 <NO-CARRIER,BROADCAST,MULTICAST,UP>
Loopback0        UNKNOWN        a2:2a:cc:b1:98:69 <BROADCAST,NOARP,UP,LOWER_UP>
eth3.10@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3.20@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3.30@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
Bridge10         UP             00:00:00:10:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
pimreg@NONE      UNKNOWN        <NOARP,UP,LOWER_UP>
pim6reg@NONE     UNKNOWN        <NOARP,UP,LOWER_UP>
Bridge20         UP             00:00:00:20:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
Bridge30         UP             00:00:00:30:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
[2026-12-13 19:38:14] root@FRR-R1:~# mv 02_vxlan.conf /etc/network/interfaces.d/
[2026-12-13 19:38:21] root@FRR-R1:~# if
if        ifconfig  ifdown    ifquery   ifup
[2026-12-13 19:38:21] root@FRR-R1:~# ifup
Bridge10    Bridge30    eth1        eth3.10     eth3.30     Loopback0   vxlan20020
Bridge20    eth0        eth2        eth3.20     lo          vxlan20010  vxlan20030
[2026-12-13 19:38:21] root@FRR-R1:~# mv /etc/network/interfaces.d/02_vxlan.conf ./
[2026-12-13 19:38:47] root@FRR-R1:~# ifup
Bridge10   Bridge20   Bridge30   eth0       eth1       eth2       eth3.10    eth3.20    eth3.30    lo         Loopback0
[2026-12-13 19:38:47] root@FRR-R1:~# mv 02_vxlan.conf /etc/network/interfaces.d/
[2026-12-13 19:39:14] root@FRR-R1:~# ifup
Bridge10    Bridge30    eth1        eth3.10     eth3.30     Loopback0   vxlan20020
Bridge20    eth0        eth2        eth3.20     lo          vxlan20010  vxlan20030
[2026-12-13 19:39:14] root@FRR-R1:~# ifup vxlan*
ifup: unknown interface vxlan*
[2026-12-13 19:39:21] root@FRR-R1:~# ifup vxlan20010
[2026-12-13 19:39:27] root@FRR-R1:~# ifup vxlan20020
[2026-12-13 19:39:28] root@FRR-R1:~# ifup vxlan20030
[2026-12-13 19:39:30] root@FRR-R1:~# ip -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eth0             UP             50:da:be:00:46:00 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth1             UP             50:da:be:00:46:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth2             UP             50:da:be:00:46:02 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3             UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth4             DOWN           50:da:be:00:46:04 <NO-CARRIER,BROADCAST,MULTICAST,UP>
Loopback0        UNKNOWN        a2:2a:cc:b1:98:69 <BROADCAST,NOARP,UP,LOWER_UP>
eth3.10@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3.20@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth3.30@eth3     UP             50:da:be:00:46:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
Bridge10         UP             00:00:00:10:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
pimreg@NONE      UNKNOWN        <NOARP,UP,LOWER_UP>
pim6reg@NONE     UNKNOWN        <NOARP,UP,LOWER_UP>
Bridge20         UP             00:00:00:20:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
Bridge30         UP             00:00:00:30:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
vxlan20010       UNKNOWN        72:6c:a0:89:c8:b4 <BROADCAST,MULTICAST,UP,LOWER_UP>
vxlan20020       UNKNOWN        72:1d:b5:d0:8c:53 <BROADCAST,MULTICAST,UP,LOWER_UP>
vxlan20030       UNKNOWN        f2:a7:2d:b4:b8:29 <BROADCAST,MULTICAST,UP,LOWER_UP>
[2026-12-13 19:39:34] root@FRR-R1:~#
```

</details>

Проверим наличие связности между свитчами во всех трех вланах.

**SW7:**

```bash
IOL-SW7(tcl)#foreach IP {
+>172.16.10.8
+>172.16.20.8
+>172.16.30.8
+>} { ping $IP repeat 3 timeout 1 }
Type escape sequence to abort.
Sending 3, 100-byte ICMP Echos to 172.16.10.8, timeout is 1 seconds:
!!!
Success rate is 100 percent (3/3), round-trip min/avg/max = 1/1/2 ms
Type escape sequence to abort.
Sending 3, 100-byte ICMP Echos to 172.16.20.8, timeout is 1 seconds:
!!!
Success rate is 100 percent (3/3), round-trip min/avg/max = 1/1/1 ms
Type escape sequence to abort.
Sending 3, 100-byte ICMP Echos to 172.16.30.8, timeout is 1 seconds:
!!!
Success rate is 100 percent (3/3), round-trip min/avg/max = 1/1/1 ms
IOL-SW7(tcl)#
```

**SW9:**

```bash
IOL-SW9#tclsh
IOL-SW9(tcl)#foreach IP {
+>172.16.10.7
+>172.16.20.7
+>172.16.30.7
+>} { ping $IP repeat 3 timeout 1 }
Type escape sequence to abort.
Sending 3, 100-byte ICMP Echos to 172.16.10.7, timeout is 1 seconds:
.!!
Success rate is 66 percent (2/3), round-trip min/avg/max = 1/1/2 ms
Type escape sequence to abort.
Sending 3, 100-byte ICMP Echos to 172.16.20.7, timeout is 1 seconds:
.!!
Success rate is 66 percent (2/3), round-trip min/avg/max = 1/1/2 ms
Type escape sequence to abort.
Sending 3, 100-byte ICMP Echos to 172.16.30.7, timeout is 1 seconds:
.!!
Success rate is 66 percent (2/3), round-trip min/avg/max = 1/1/2 ms
IOL-SW9(tcl)#
IOL-SW9(tcl)#ping 172.16.10.8 repeat 3 timeout 1
Type escape sequence to abort.
Sending 3, 100-byte ICMP Echos to 172.16.10.8, timeout is 1 seconds:
...
Success rate is 0 percent (0/3)
IOL-SW9(tcl)#
```

Ожидаемо, связность у SW7 есть с остальными свитчами, а вот у остальных - только связность с SW7. Это ограничение, теоретически, можно обойти, если воспользоваться `ifupdown-ng`: в нем есть поддержка нужных опций, в т.ч. и поддержка нескольких remote-ip (<https://manpages.debian.org/trixie/ifupdown-ng/interfaces-vxlan.5.en.html>).
