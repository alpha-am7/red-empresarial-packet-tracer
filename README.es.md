# Red empresarial simulada en Cisco Packet Tracer

🇬🇧 [Read in English](README.md)

Red de dos sedes (matriz y sucursal) con salida a internet simulada. La construí para practicar y demostrar los temas del CCNA: segmentación con VLANs, enrutamiento, seguridad básica y servicios de red.

![Topología de la red](img/topologia.png)

## Qué incluye

- **VLANs y troncales 802.1Q** para separar Ventas, TI y Servidores.
- **Router-on-a-stick** para enrutar entre VLANs con un solo enlace.
- **DHCP** en ambas sedes.
- **OSPF** entre la matriz y la sucursal.
- **ACL extendida** que impide a Ventas iniciar tráfico hacia TI.
- **Port security** (MAC sticky) en los switches.
- **SSH** para administrar los routers.
- **Servidor web y DNS** en una VLAN propia.
- **NAT con PAT** hacia un router ISP simulado.

## Equipo

3 routers Cisco 2911, 3 switches Cisco 2960, 6 PCs y 1 servidor.

## Direccionamiento

| Red | Segmento | Gateway | Notas |
| --- | --- | --- | --- |
| VLAN 10 Ventas | 192.168.10.0/24 | 192.168.10.1 | DHCP |
| VLAN 20 TI | 192.168.20.0/24 | 192.168.20.1 | DHCP |
| VLAN 40 Servidores | 192.168.40.0/24 | 192.168.40.1 | Servidor con IP fija 192.168.40.10 |
| Sucursal | 192.168.30.0/24 | 192.168.30.1 | DHCP desde R-SUCURSAL |
| Matriz y sucursal | 10.0.0.0/30 | n/a | Enlace entre routers (OSPF) |
| Matriz e ISP | 203.0.113.0/30 | n/a | Enlace hacia el ISP simulado |
| Internet simulado | 8.8.8.8/32 | n/a | Loopback de R-ISP |

## Cómo está configurada

### VLANs y router-on-a-stick

Los puertos de las PCs son de acceso y los enlaces entre equipos de red son troncales. R-MATRIZ tiene una subinterfaz por VLAN, y su IP es el gateway de cada red.

```
interface gigabitethernet0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
```

![VLANs en SW-A](img/vlans.png)

### OSPF

Los dos routers se anuncian sus redes entre sí. El enlace entre ellos se declara punto a punto, y R-MATRIZ reparte la ruta por defecto hacia el ISP.

```
router ospf 1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 passive-interface gigabitethernet0/0.10
```

![Vecino OSPF y ruta aprendida](img/ospf.png)

### ACL entre VLANs

Ventas no puede acceder a TI. La lista se aplica en la entrada de la subinterfaz de Ventas, lo más cerca posible del origen.

```
ip access-list extended VENTAS-A-TI
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
interface gigabitethernet0/0.10
 ip access-group VENTAS-A-TI in
```

![ACL en acción](img/acl.png)

### Port security

Cada puerto de acceso acepta una sola MAC, aprendida automáticamente. Si aparece otra, el puerto se apaga.

```
interface range fastethernet0/1 - 2
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

![Port security](img/port-security.png)

### SSH

Administración remota cifrada de los routers, con usuario local y solo SSH en las líneas remotas. Las contraseñas de la práctica son didácticas y no se publican.

![Conexión SSH](img/ssh.png)

### Servidor web y DNS

El servidor está en la VLAN 40 con IP fija. Sirve una página web y un registro DNS que traduce `www.alphasolutions.local` a su IP. Los DHCP reparten esa IP como servidor DNS.

![Página web por nombre](img/web-dns.png)

### NAT con PAT

Las direcciones privadas salen a internet con una sola IP pública, y cada conexión se distingue por su puerto. El ISP no conoce las redes privadas.

```
ip nat inside source list 1 interface gigabitethernet0/2 overload
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

![NAT y salida a internet](img/nat.png)

## Pruebas realizadas

| Prueba | Resultado |
| --- | --- |
| Ping entre VLANs (TI a Ventas) | Responde; el TTL de 127 indica un router en el camino |
| Ping de la matriz a la sucursal | Responde con TTL 126 (dos routers) |
| Ventas a TI | Bloqueado por la ACL |
| `show ip ospf neighbor` | Vecino en estado FULL |
| `show port-security address` | Una MAC SecureSticky por puerto |
| SSH a los dos routers | Conexión correcta |
| Página web por IP y por nombre | Carga correcta |
| Ping a 8.8.8.8 desde ambas sedes | Responde, con traducción NAT |

## Cómo abrirlo

1. Instala [Cisco Packet Tracer](https://www.netacad.com/) (requiere cuenta gratuita de Cisco Networking Academy).
2. Abre `red-empresarial-simulada.pkt`.

## Qué aprendí

Armar la red por fases (VLANs, enrutamiento, seguridad y servicios) y verificar cada una con pruebas antes de pasar a la siguiente. También depuré varios problemas reales: un estado OSPF atascado, claves RSA para SSH y un switch conectado en el lugar equivocado.

## Mejoras pendientes

- Redundancia entre switches con EtherChannel o spanning tree.
- SSH en los switches con una VLAN de administración.
- ACL que limite el acceso a la VLAN de servidores a HTTP y DNS.
- Automatización con Python.

---

Autor: Alan Moisés Alfaro Muñoz · [GitHub](https://github.com/alpha-am7)
