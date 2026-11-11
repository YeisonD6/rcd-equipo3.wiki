# Proyecto Final — Diseño e Implementación de una Red Empresarial (Equipo 3)

**Asignatura:** Redes y Comunicación de Datos (2026-2)  
**Integrantes:** Juan David Rubio · Yeison David Niño · Miguel Medina  
**Parámetro del equipo:** X = 3 · **Dominio corporativo:** `mvydjdr.net`  
**Montaje de entrega:** [`Proyecto_RCD_Final.pkt`](https://github.com/YeisonD6/rcd-equipo3/blob/main/Proyecto_RCD_Final.pkt)  
**Fecha de la validación final:** 10 de noviembre de 2026 (zona America/Bogota, UTC−05:00)

[Configuraciones exportadas](https://github.com/YeisonD6/rcd-equipo3/tree/main/configuraciones/2026-11-10) · [Evidencias del 10 de noviembre](https://github.com/YeisonD6/rcd-equipo3/blob/main/evidencias/validacion_2026-11-10/INDICE.md) · [Actas](https://github.com/YeisonD6/rcd-equipo3/blob/main/actas/ACTA_01.md) · [Matriz de contribuciones](https://github.com/YeisonD6/rcd-equipo3/blob/main/actas/MATRIZ_CONTRIBUCIONES.md) · [Declaración de IA](https://github.com/YeisonD6/rcd-equipo3/blob/main/DECLARACION_IA.md) · [Documento Word](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/main/documentos/Resumen_y_Declaracion_IA_RCD_Equipo3_Final_Complementado.docx)

## Contenido

1. [Metodología](#1-metodología)
2. [Esquema de direccionamiento IPv4 e IPv6](#2-esquema-de-direccionamiento-ipv4-e-ipv6)
3. [Montaje y configuración](#3-montaje-y-configuración)
4. [Respuestas a las preguntas guía del procedimiento](#4-respuestas-a-las-preguntas-guía-del-procedimiento)
5. [Resultados y análisis](#5-resultados-y-análisis)
6. [Retos presentados y soluciones por capa TCP/IP](#6-retos-presentados-y-soluciones-por-capa-tcpip)
7. [Alcance y limitaciones](#7-alcance-y-limitaciones)
8. [Conclusiones y recomendaciones](#8-conclusiones-y-recomendaciones)
9. [Roles y contribuciones del equipo](#9-roles-y-contribuciones-del-equipo)
10. [Declaración de uso de inteligencia artificial](#10-declaración-de-uso-de-inteligencia-artificial)
11. [Referencias](#11-referencias)

### Correspondencia con el enunciado

| Requisito del enunciado (secciones 4.4 y 4.6) | Ubicación en la Wiki |
|---|---|
| Síntesis de la metodología de diseño, montaje, configuración y verificación | Sección 1 |
| Resultados de configuración y verificación de la topología y los servicios | Secciones 3 y 5.1 y [evidencias del 8 de noviembre](https://github.com/YeisonD6/rcd-equipo3/wiki/Evidencias-de-validacion) |
| Respuestas a las preguntas guía del Procedimiento (puntos 1 a 10) | Secciones 2 y 4 |
| Resultados y Análisis, punto 1 (direccionamiento y tablas) | Sección 2 |
| Resultados y Análisis, punto 2 (montaje, configuración y validación) | Secciones 3 y 5.1 |
| Resultados y Análisis, punto 3 (flujo del Employee Tracker) | Sección 5.2 |
| Resultados y Análisis, punto 4 (flujo SNMP get y set) | Sección 5.3 |
| Retos y cómo se resolvieron | Sección 6 |
| Conclusiones, recomendaciones y referencias IEEE | Secciones 8 y 11 |
| Rol, actividades y contribuciones verificables de cada integrante | Sección 9 y [actas](https://github.com/YeisonD6/rcd-equipo3/blob/main/actas/ACTA_01.md) |
| Declaración de uso de IA | Sección 10 y [Declaración de IA](https://github.com/YeisonD6/rcd-equipo3/wiki/Declaracion-de-IA) |
| Configuraciones exportadas (`show running-config`) | Sección 3 y carpeta [`configuraciones/2026-11-10/`](https://github.com/YeisonD6/rcd-equipo3/tree/main/configuraciones/2026-11-10) |

---

## 1. Metodología

El proyecto implementa en Cisco Packet Tracer la topología corporativa de la Figura 1 del enunciado [1]: dos intranets (Bogotá y Madrid), una DMZ con servidores, un núcleo de Internet con cuatro proveedores implementado en IPv4 y la aplicación Employee Tracker. El trabajo se evaluó frente a la rúbrica oficial [2] y se desarrolló en cinco fases.

| Fase | Actividad | Resultado |
|---|---|---|
| 1. Análisis de requisitos | Lectura del enunciado, identificación de sedes, perfiles de usuario, servicios y restricciones | Lista de requisitos y de pruebas de aceptación |
| 2. Diseño lógico | Subneteo de la WAN, plan IPv6 por VLAN, selección de protocolos y ubicación de filtros | Tablas de subredes y direccionamiento de la sección 2 |
| 3. Montaje físico | 6 routers 2811 con módulo NM-4A/S, 6 switches 2960, 1 switch multicapa 3650, 4 servidores, 8 PC, 4 impresoras y 1 beacon | Topología con 32 dispositivos y 32 enlaces. Dos de los dispositivos son las fuentes de alimentación que Packet Tracer añade al 3650 |
| 4. Configuración por capas | Acceso (VLAN, troncales, STP), red (routing, túnel, IPsec), transporte y aplicación (ACL, DNS, Web, DHCP, SNMP, Tracker) | Trece configuraciones exportadas con `show running-config` |
| 5. Verificación | Pruebas positivas y negativas, Simulation Mode con filtros de paquetes, guardado y reapertura | Evidencias de la sección 5 |

Cada afirmación funcional de esta Wiki se apoya en una captura o en una salida de consola. Las diferencias frente al enunciado se declaran en la sección 7.

### 1.1. Comparación de alternativas de diseño

| Decisión | Alternativas evaluadas | Selección y justificación |
|---|---|---|
| Inter-VLAN en Bogotá | Switch de capa 3 adicional o router-on-a-stick | Router-on-a-stick en `R1_BOG` con subinterfaces 802.1Q [9]. Conserva la topología de la Figura 1. Su desventaja es que todo el tráfico entre VLAN comparte un único enlace |
| Inter-VLAN en Madrid | Router-on-a-stick en `R2_ESP` o switch multicapa | Switch 3650 con SVI e `ip routing`, exigido por el enunciado. Separa el enrutamiento interno del borde WAN mediante un enlace enrutado /30 |
| Redundancia LAN | Árbol simple o triángulo de switches | Triángulo con Rapid PVST+. Un puerto queda bloqueado y actúa como respaldo |
| Asignación IPv6 | Estática, DHCPv6 con estado o SLAAC con DHCPv6 sin estado | SLAAC [3] para la dirección y el gateway, DHCPv6 sin estado [7] para DNS y dominio. Direcciones estáticas en infraestructura y servidores |
| Transición IPv6 | Doble pila en los ISP, GRE o túnel manual | Túnel manual `ipv6ip` [6] entre `R1_BOG` y `R2_ESP`. Los ISP solo necesitan enrutar IPv4 |
| Routing WAN | Un solo protocolo o dos con redistribución | EIGRP AS 3 y OSPFv2 proceso 3 con redistribución en un único punto, `ISP_FL` |
| Seguridad | Solo ACL o ACL con VPN | ACL para los servicios Web y SNMP, y VPN IPsec [5] para el tráfico IPv4 entre sedes |

---

## 2. Esquema de direccionamiento IPv4 e IPv6

### 2.1. Subneteo de la WAN IPv4

El bloque `86.106.79.0/24` se dividió en subredes /30 para los enlaces seriales punto a punto. Una máscara `255.255.255.252` deja 2 bits de host, es decir 4 direcciones por subred y 2 utilizables, que es lo que necesita un enlace entre dos routers. Se ocupan siete bloques consecutivos y queda libre el rango `86.106.79.28` a `86.106.79.255`.

| N.º | Subred | Extremo A | IP A | Extremo B | IP B | Protocolo |
|---|---|---|---|---|---|---|
| 1 | `86.106.79.0/30` | `R1_BOG` S1/0 | `86.106.79.1` | `ISP_BOG` S1/0 | `86.106.79.2` | EIGRP 3 |
| 2 | `86.106.79.4/30` | `ISP_BOG` S1/1 | `86.106.79.5` | `ISP_NET` S1/0 | `86.106.79.6` | EIGRP 3 |
| 3 | `86.106.79.8/30` | `ISP_NET` S1/1 | `86.106.79.9` | `ISP_ESP` S1/0 | `86.106.79.10` | EIGRP 3 |
| 4 | `86.106.79.12/30` | `ISP_ESP` S1/1 | `86.106.79.13` | `ISP_FL` S1/1 | `86.106.79.14` | OSPF 3, área 0 |
| 5 | `86.106.79.16/30` | `ISP_BOG` S1/2 | `86.106.79.17` | `ISP_FL` S1/0 | `86.106.79.18` | OSPF 3, área 0 |
| 6 | `86.106.79.20/30` | `ISP_NET` S1/2 | `86.106.79.21` | `ISP_FL` S1/2 | `86.106.79.22` | EIGRP 3 |
| 7 | `86.106.79.24/30` | `ISP_ESP` S1/2 | `86.106.79.25` | `R2_ESP` S1/0 | `86.106.79.26` | EIGRP 3 |

### 2.2. Subredes de LAN, DMZ, tránsito y túnel

Con X = 3 los prefijos IPv6 son `2001:1200:EA13::/48` para Bogotá, `2001:1200:EB23::/48` para Madrid, `2001:1200:EC13::/48` para la DMZ y `2001:1200:ED13::/48` para loopbacks y túnel. El cuarto hexteto de cada /64 se escribe igual que el número de la VLAN para facilitar la lectura. La red IPv4 de soporte es `10.3.0.0/16`.

| Sede | VLAN | Función | Prefijo IPv6 | Gateway IPv6 | Red IPv4 | Gateway IPv4 | Asignación |
|---|---|---|---|---|---|---|---|
| Bogotá | 35 | Guest | `2001:1200:EA13:35::/64` | `::1` | `10.3.35.0/24` | `10.3.35.1` | SLAAC con DHCPv6 sin estado, DHCPv4 |
| Bogotá | 40 | Services | `2001:1200:EA13:40::/64` | `::1` | `10.3.40.0/24` | `10.3.40.1` | Estática |
| Bogotá | 80 | Internal | `2001:1200:EA13:80::/64` | `::1` | `10.3.80.0/24` | `10.3.80.1` | SLAAC con DHCPv6 sin estado, DHCPv4 |
| Bogotá | 99 | Gestión y nativa | `2001:1200:EA13:99::/64` | `::1` | `10.3.99.0/24` | `10.3.99.1` | Estática |
| Madrid | 35 | Guest | `2001:1200:EB23:35::/64` | `::1` | `10.3.135.0/24` | `10.3.135.1` | SLAAC con DHCPv6 sin estado, DHCPv4 |
| Madrid | 40 | Services | `2001:1200:EB23:40::/64` | `::1` | `10.3.140.0/24` | `10.3.140.1` | Estática |
| Madrid | 80 | Internal | `2001:1200:EB23:80::/64` | `::1` | `10.3.81.0/24` | `10.3.81.1` | SLAAC con DHCPv6 sin estado, DHCPv4 |
| Madrid | 99 | Gestión y nativa | `2001:1200:EB23:99::/64` | `::1` | `10.3.199.0/24` | `10.3.199.1` | Estática |
| DMZ | — | Servidores | `2001:1200:EC13:10::/64` | `::1` | `10.3.10.0/24` | `10.3.10.1` | Estática |
| Madrid | — | Tránsito `R2_ESP`–`MLSW_MAD` | `2001:1200:EB23:200::/64` | `::1` en R2, `::2` en MLSW | `10.3.200.0/30` | `.1` en R2, `.2` en MLSW | Estática |
| WAN | — | `Tunnel0` `R1_BOG`–`R2_ESP` | `2001:1200:ED13:300::/64` | `::1` en R1, `::2` en R2 | Encapsulado sobre `86.106.79.1` y `86.106.79.26` | — | Estática |

Los routers tienen además una interfaz `Loopback0` con direcciones `2001:1200:ED13::1/128` a `::6/128`, en el orden `R1_BOG`, `ISP_BOG`, `ISP_NET`, `ISP_FL`, `ISP_ESP` y `R2_ESP`.

### 2.3. Direccionamiento de equipos finales y de gestión

| Dispositivo | Ubicación | Dirección IPv6 | Dirección IPv4 |
|---|---|---|---|
| `Web_Server` | DMZ | `2001:1200:EC13:10::80/64` | `10.3.10.80/24` |
| `DNS_Server` | DMZ | `2001:1200:EC13:10::53/64` | `10.3.10.53/24` |
| `Tracker_Server` | DMZ | `2001:1200:EC13:10::50/64` | `10.3.10.50/24` |
| `DHCP_Server` | Bogotá, VLAN 40 | `2001:1200:EA13:40::10/64` | `10.3.40.10/24` |
| `PC1` | Bogotá, VLAN 35 | `2001:1200:EA13:35::11/64` | `10.3.35.11/24` |
| `PC2` | Bogotá, VLAN 80 | `2001:1200:EA13:80::12/64` | `10.3.80.12/24` |
| `PC3` | Bogotá, VLAN 80 | `2001:1200:EA13:80::13/64` | `10.3.80.13/24` |
| `PC4` (Tracker App) | Bogotá, VLAN 80 | `2001:1200:EA13:80::14/64` | `10.3.80.14/24` |
| `PC5` | Madrid, VLAN 35 | `2001:1200:EB23:35::15/64` | `10.3.135.15/24` |
| `PC6` | Madrid, VLAN 80 | `2001:1200:EB23:80::16/64` | `10.3.81.16/24` |
| `PC7` (Tracker Dashboard) | Madrid, VLAN 80 | `2001:1200:EB23:80::17/64` | `10.3.81.17/24` |
| `PC8` | Madrid, VLAN 35 | `2001:1200:EB23:35::18/64` | `10.3.135.18/24` |
| `SW1_BOG`, `SW2_BOG`, `SW3_BOG`, `SW_DMZ` | VLAN 99 | — | `10.3.99.11` a `10.3.99.14` |
| `SW4_MAD`, `SW5_MAD` | VLAN 99 | — | `10.3.199.14` y `10.3.199.15` |

El servidor DNS de todos los clientes es `2001:1200:EC13:10::53`. Las direcciones IPv6 `::11` a `::18` de los PC son las direcciones fijas de compatibilidad documentadas por el equipo, porque Packet Tracer no siempre conserva las direcciones automáticas al reabrir el archivo.

---

## 3. Montaje y configuración

Las configuraciones completas están en [`configuraciones/2026-11-10/`](https://github.com/YeisonD6/rcd-equipo3/tree/main/configuraciones/2026-11-10). Se copiaron de las consolas con `show running-config`, verificando en los trece archivos el inicio de la salida, el marcador `end` y el retorno al prompt.

| Dispositivo | Archivo | Función principal |
|---|---|---|
| `R1_BOG` | [R1_BOG_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/R1_BOG_running.txt) | Borde de Bogotá, router-on-a-stick, DMZ, túnel, IPsec y ACL |
| `R2_ESP` | [R2_ESP_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/R2_ESP_running.txt) | Borde de Madrid, túnel, IPsec y rutas estáticas hacia el 3650 |
| `ISP_BOG` | [ISP_BOG_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/ISP_BOG_running.txt) | EIGRP 3 y OSPF 3 |
| `ISP_NET` | [ISP_NET_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/ISP_NET_running.txt) | EIGRP 3 |
| `ISP_FL` | [ISP_FL_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/ISP_FL_running.txt) | Redistribución entre EIGRP 3 y OSPF 3 |
| `ISP_ESP` | [ISP_ESP_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/ISP_ESP_running.txt) | EIGRP 3 y OSPF 3 |
| `MLSW_MAD` | [MLSW_MAD_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/MLSW_MAD_running.txt) | Switch multicapa 3650, SVI, OSPFv3 y DHCPv6 sin estado |
| `SW1_BOG` | [SW1_BOG_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/SW1_BOG_running.txt) | Raíz de STP en Bogotá, troncales |
| `SW2_BOG` | [SW2_BOG_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/SW2_BOG_running.txt) | Acceso, raíz secundaria |
| `SW3_BOG` | [SW3_BOG_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/SW3_BOG_running.txt) | Acceso |
| `SW4_MAD` | [SW4_MAD_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/SW4_MAD_running.txt) | Acceso, raíz secundaria en Madrid |
| `SW5_MAD` | [SW5_MAD_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/SW5_MAD_running.txt) | Acceso |
| `SW_DMZ` | [SW_DMZ_running.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/SW_DMZ_running.txt) | Acceso de los servidores de la DMZ |

### 3.1. Configuración básica

Todos los equipos tienen `hostname`, `banner motd`, `enable secret`, usuario local `admin`, `service password-encryption`, dominio `mvydjdr.net`, SSH versión 2 y líneas VTY con `login local` y `transport input ssh`. Los módulos seriales NM-4A/S se instalaron con los routers apagados. Los extremos DCE llevan `clock rate 64000`.

### 3.2. Capa de acceso

- VLAN 35 (Guest), 40 (Services), 80 (Internal) y 99 (gestión y nativa) en ambas sedes.
- Troncales IEEE 802.1Q [9] con VLAN nativa 99 y VLAN permitidas 35, 40, 80 y 99.
- Rapid PVST+ en todos los switches. `SW1_BOG` y `MLSW_MAD` son raíz con prioridad 24576. `SW2_BOG` y `SW4_MAD` son raíz secundaria con prioridad 28672.
- Puertos de acceso con `spanning-tree portfast` y `spanning-tree bpduguard enable`.
- Cada switch de capa 2 tiene una SVI en la VLAN 99 y `ip default-gateway` hacia su sede.

### 3.3. Inter-VLAN

En Bogotá, `R1_BOG` usa las subinterfaces `FastEthernet0/0.35`, `.40`, `.80` y `.99` con `encapsulation dot1Q`. La subinterfaz `.99` es la nativa. En Madrid, `MLSW_MAD` tiene `ip routing`, las interfaces `Vlan35`, `Vlan40`, `Vlan80` y `Vlan99`, y el puerto enrutado `GigabitEthernet1/0/1` (`no switchport`) hacia `R2_ESP`.

```ios
! MLSW_MAD
ip routing
ipv6 unicast-routing
interface GigabitEthernet1/0/1
 no switchport
 ip address 10.3.200.2 255.255.255.252
 ipv6 address 2001:1200:EB23:200::2/64
 ipv6 ospf 3 area 0
interface Vlan80
 ip address 10.3.81.1 255.255.255.0
 ip helper-address 10.3.40.10
 ipv6 address 2001:1200:EB23:80::1/64
 ipv6 nd other-config-flag
 ipv6 ospf 3 area 0
 ipv6 dhcp server RCD3-STATELESS-MAD
ip route 0.0.0.0 0.0.0.0 10.3.200.1
```

### 3.4. Enrutamiento IPv4 y redistribución

EIGRP AS 3 cubre el camino `R1_BOG`–`ISP_BOG`–`ISP_NET`–`ISP_ESP`–`R2_ESP` y el enlace `ISP_NET`–`ISP_FL`. OSPFv2 proceso 3, área 0, cubre los enlaces `ISP_BOG`–`ISP_FL` e `ISP_FL`–`ISP_ESP`. La redistribución mutua se hace solo en `ISP_FL`.

```ios
! ISP_FL
router eigrp 3
 redistribute ospf 3 metric 10000 100 255 1 1500
 network 86.106.79.20 0.0.0.3
 no auto-summary
router ospf 3
 router-id 3.3.3.4
 redistribute eigrp 3 subnets
 network 86.106.79.12 0.0.0.3 area 0
 network 86.106.79.16 0.0.0.3 area 0
 distance ospf external 175
```

`R1_BOG` anuncia en EIGRP las redes de Bogotá con `network 10.3.0.0 0.0.127.255`. `R2_ESP` alcanza las redes de Madrid con dos rutas estáticas hacia `MLSW_MAD` y las anuncia con `redistribute static`.

```ios
! R2_ESP
router eigrp 3
 redistribute static metric 10000 100 255 1 1500
 network 86.106.79.24 0.0.0.3
 no auto-summary
ip route 10.3.128.0 255.255.128.0 10.3.200.2
ip route 10.3.81.0 255.255.255.0 10.3.200.2
```

Los tres routers con OSPF (`ISP_BOG`, `ISP_FL` e `ISP_ESP`) tienen `distance ospf external 175`. Con este valor una ruta externa de EIGRP, con distancia 170, se prefiere frente a la misma ruta aprendida de vuelta por OSPF.

### 3.5. Enrutamiento IPv6, túnel e IPsec

El núcleo de Internet solo enruta IPv4. Para unir las redes IPv6 de ambas sedes se configuró `Tunnel0` en modo `ipv6ip` [6] entre las interfaces seriales de `R1_BOG` y `R2_ESP`. OSPFv3 [4] proceso 3 forma vecindad sobre el túnel y sobre el tránsito `R2_ESP`–`MLSW_MAD`, y anuncia los prefijos /64 de las LAN y de la DMZ. Como respaldo hay rutas IPv6 estáticas con distancia 200.

```ios
! R1_BOG
interface Tunnel0
 mtu 1476
 ipv6 address 2001:1200:ED13:300::1/64
 ipv6 ospf 3 area 0
 tunnel source Serial1/0
 tunnel destination 86.106.79.26
 tunnel mode ipv6ip
ipv6 route 2001:1200:EB23::/48 2001:1200:ED13:300::2 200
```

La VPN IPsec de sitio a sitio usa ISAKMP con AES-256, clave precompartida y grupo Diffie-Hellman 2, y el conjunto de transformación `esp-aes 256 esp-sha-hmac` [8]. El `crypto map RCD3-MAP` está aplicado en `Serial1/0` de ambos routers de borde. La ACL 141 selecciona el tráfico IPv4 entre las redes de Bogotá (`10.3.0.0/17`) y las de Madrid (`10.3.81.0/24` y `10.3.128.0/17`).

```ios
! R1_BOG
crypto isakmp policy 10
 encr aes 256
 authentication pre-share
 group 2
crypto ipsec transform-set RCD3-SET esp-aes 256 esp-sha-hmac
crypto map RCD3-MAP 10 ipsec-isakmp
 set peer 86.106.79.26
 set transform-set RCD3-SET
 match address 141
interface Serial1/0
 crypto map RCD3-MAP
access-list 141 permit ip 10.3.0.0 0.0.127.255 10.3.81.0 0.0.0.255
access-list 141 permit ip 10.3.0.0 0.0.127.255 10.3.128.0 0.0.127.255
```

### 3.6. Servicios y filtros

- **DNS.** `DNS_Server` resuelve `mvydjdr.net` con un registro A (`10.3.10.80`) y un registro AAAA (`2001:1200:EC13:10::80`).
- **Web.** `Web_Server` tiene HTTP y HTTPS activos con una página personalizada del equipo.
- **DHCP.** `DHCP_Server` entrega IPv4 a las VLAN de usuarios mediante `ip helper-address 10.3.40.10`. `R1_BOG` y `MLSW_MAD` entregan DNS y dominio por DHCPv6 sin estado con `ipv6 nd other-config-flag`.
- **ACL Web.** `WEB-DMZ` (IPv6) y `WEB-DMZ4` (IPv4) aplicadas en salida sobre `FastEthernet0/1` de `R1_BOG`.
- **SNMP.** Comunidades `RCD3-RO` y `RCD3-RW` en los equipos de ambas sedes y ACL `SNMP-INTERNAL` por origen. Los routers de los ISP no tienen comunidades.

---

## 4. Respuestas a las preguntas guía del procedimiento

### 4.1. Puntos 1 y 2: esquema de direccionamiento y montaje con switch de capa 3

El esquema de direccionamiento completo, con X = 3, está en la sección 2 y en el libro [`direccionamiento_y_rubrica.xlsx`](https://github.com/YeisonD6/rcd-equipo3/blob/main/direccionamiento_y_rubrica.xlsx). El montaje usa 6 routers 2811 con módulo NM-4A/S, 6 switches 2960 y un 3650 en Madrid, con la configuración básica descrita en la sección 3.1.

El 3650 conmuta en capa 2 por defecto. Para que enrute se siguió este procedimiento, visible en su [configuración exportada](https://github.com/YeisonD6/rcd-equipo3/blob/main/configuraciones/2026-11-10/MLSW_MAD_running.txt):

1. Activar el enrutamiento con `ip routing` e `ipv6 unicast-routing`.
2. Crear las VLAN 35, 40, 80 y 99 y una interfaz virtual (SVI) por cada una, con su dirección IPv4 e IPv6 como puerta de enlace de la VLAN.
3. Convertir el puerto hacia `R2_ESP` en puerto enrutado con `no switchport` (`GigabitEthernet1/0/1`, `10.3.200.2/30` y `2001:1200:EB23:200::2/64`).
4. Dejar los puertos hacia `SW4_MAD` y `SW5_MAD` como troncales 802.1Q.
5. Publicar las redes IPv6 con `ipv6 ospf 3 area 0` en las SVI, configurar la ruta por defecto IPv4 hacia `R2_ESP` y las rutas estáticas de `R2_ESP` hacia el switch.

### 4.2. ¿Qué métodos de asignación se deben configurar y en qué terminales?

Los PC de usuario (VLAN 35 y 80) usan asignación automática. En IPv6 obtienen prefijo y gateway por SLAAC a partir de los anuncios de router [3], y DNS y dominio por DHCPv6 sin estado [7]. Este servicio se configura en los gateways de cada VLAN, que son las subinterfaces de `R1_BOG` y las SVI de `MLSW_MAD`. En IPv4 reciben dirección del `DHCP_Server` central, y por eso los mismos gateways llevan el agente de retransmisión `ip helper-address`.

Los servidores, las interfaces de routers y las SVI de gestión usan direcciones estáticas. Sus direcciones aparecen en registros DNS, en ACL y en los sockets del Tracker, de modo que no deben cambiar.

### 4.3. ¿Qué servicio de red se debe configurar para los filtros Web y dónde se ubican las ACL?

Se requieren listas de control de acceso extendidas, además de los servicios HTTP, HTTPS y DNS. La política es la siguiente.

| Origen | HTTP (80) | HTTPS (443) |
|---|---|---|
| Bogotá Guest, VLAN 35 | Permitido | Denegado |
| Bogotá Internal, VLAN 80 | Denegado | Permitido |
| Madrid Guest, VLAN 35 | Permitido | Denegado |
| Madrid Internal, VLAN 80 | Denegado | Permitido |

```ios
! R1_BOG
ipv6 access-list WEB-DMZ
 permit tcp 2001:1200:EA13:35::/64 host 2001:1200:EC13:10::80 eq www
 deny tcp 2001:1200:EA13:35::/64 host 2001:1200:EC13:10::80 eq 443
 permit tcp 2001:1200:EA13:80::/64 host 2001:1200:EC13:10::80 eq 443
 deny tcp 2001:1200:EA13:80::/64 host 2001:1200:EC13:10::80 eq www
 permit tcp 2001:1200:EB23:35::/64 host 2001:1200:EC13:10::80 eq www
 deny tcp 2001:1200:EB23:35::/64 host 2001:1200:EC13:10::80 eq 443
 permit tcp 2001:1200:EB23:80::/64 host 2001:1200:EC13:10::80 eq 443
 deny tcp 2001:1200:EB23:80::/64 host 2001:1200:EC13:10::80 eq www
 permit udp any host 2001:1200:EC13:10::53 eq domain
 permit tcp any host 2001:1200:EC13:10::53 eq domain
 permit icmp any any
 permit ipv6 any any
interface FastEthernet0/1
 ip access-group WEB-DMZ4 out
 ipv6 traffic-filter WEB-DMZ out
```

Las ACL se ubican en `R1_BOG`, en la interfaz `FastEthernet0/1` y en sentido de salida hacia la DMZ. Ese es el único punto por el que pasa todo el tráfico hacia el servidor Web, tanto el local de Bogotá como el que llega de Madrid por el túnel. Una sola lista por protocolo aplica la política a las dos sedes y no afecta al tráfico entre VLAN.

El nombre de dominio `mvydjdr.net` se forma con las iniciales de los integrantes y lo gestiona `DNS_Server`.

### 4.4. ¿En qué interfaces se configuran troncales, protocolos de enrutamiento y redistribución?

- **Troncales 802.1Q.** En los enlaces entre switches de cada triángulo (`SW1_BOG`–`SW2_BOG`–`SW3_BOG` y `MLSW_MAD`–`SW4_MAD`–`SW5_MAD`) y en el enlace de `SW1_BOG` hacia `R1_BOG`.
- **EIGRP AS 3.** En `R1_BOG` (LAN y `Serial1/0`), `ISP_BOG`, `ISP_NET`, `ISP_ESP`, `R2_ESP` y en el enlace `ISP_FL`–`ISP_NET`.
- **OSPFv2 proceso 3.** En los enlaces `86.106.79.12/30` y `86.106.79.16/30`, que unen `ISP_FL` con `ISP_ESP` e `ISP_BOG`.
- **OSPFv3 proceso 3.** En `Tunnel0`, en las subinterfaces y la interfaz de DMZ de `R1_BOG`, en `FastEthernet0/0` de `R2_ESP` y en el puerto enrutado y las SVI de `MLSW_MAD`.
- **Redistribución.** Solo en `ISP_FL`, que es el router con interfaces en ambos dominios.

### 4.5. ¿Qué servicio de migración permite llegar al servidor Web IPv6 y cómo se asegura la comunicación entre intranets?

El servicio de migración es un túnel manual IPv6 sobre IPv4 (`tunnel mode ipv6ip`, protocolo IP 41) [6]. Se configura en los routers de borde `R1_BOG` y `R2_ESP`, que son los únicos con doble pila. Los paquetes IPv6 de Madrid hacia la DMZ viajan dentro de paquetes IPv4 que los ISP enrutan con normalidad.

La comunicación segura se logra con una VPN IPsec de sitio a sitio [5]. Se configura también en `R1_BOG` y `R2_ESP`, sobre la interfaz `Serial1/0` que da a Internet, porque es el punto donde el tráfico sale de la red de confianza.

### 4.6. ¿Qué servicio deniega SNMP a las demás VLAN?

Una ACL extendida por origen. `SNMP-INTERNAL` permite UDP 161 solo desde las redes Internal (`10.3.80.0/24` y `10.3.81.0/24`) y lo deniega desde cualquier otro origen.

```ios
ip access-list extended SNMP-INTERNAL
 permit udp 10.3.80.0 0.0.0.255 any eq snmp
 permit udp 10.3.81.0 0.0.0.255 any eq snmp
 deny udp any any eq snmp
 permit ip any any
```

Está aplicada en entrada en las subinterfaces `.35`, `.40` y `.99` y en `Serial1/0` de `R1_BOG`, en las SVI 35, 40 y 99 de `MLSW_MAD` y en `Serial1/0` de `R2_ESP`. En el puerto enrutado de `MLSW_MAD` se aplica `SNMP-R2-RETURN`, que añade una regla para el retorno del agente `R2_ESP` hacia `PC7`.

### 4.7. Servicios adicionales

| Servicio | Justificación |
|---|---|
| Agente de retransmisión DHCP | Las solicitudes DHCP son difusiones y no atraviesan el gateway. El relay las reenvía al servidor central de la VLAN 40 |
| SSH versión 2 y cifrado de contraseñas | Administración remota sin credenciales en texto claro |
| Rapid PVST+, PortFast y BPDU Guard | Evita bucles en el triángulo de switches y protege los puertos de acceso |
| Rutas IPv6 estáticas flotantes | Respaldo del túnel mientras OSPFv3 converge después de abrir el archivo |
| Bluetooth en `Beacon_Employee` y `PC4` | Transporte entre el beacon y la Tracker App |

### 4.8. Punto 9: solución Employee Tracker

| Componente del enunciado | Equipo | Implementación | Fuente |
|---|---|---|---|
| Beacon BLE simulado | `Beacon_Employee` | Genera cada segundo el identificador `EMP-001`, la posición (X, Y) entre 0 y 100 y la actividad, y los emite por Bluetooth | [`pt_beacon.js`](https://github.com/YeisonD6/rcd-equipo3/blob/main/tracker/pt_beacon.js) |
| Tracker App | `PC4`, Bogotá, VLAN 80 | Recibe la lectura por Bluetooth y la envía por TCP a `10.3.10.50:5000` | [`pt_pc4.js`](https://github.com/YeisonD6/rcd-equipo3/blob/main/tracker/pt_pc4.js) |
| Tracker Relay | `Tracker_Server`, DMZ | Calcula las alertas, confirma a `PC4` con `ACK` y reenvía el evento a `10.3.81.17:5001` | [`pt_server.js`](https://github.com/YeisonD6/rcd-equipo3/blob/main/tracker/pt_server.js) |
| Tracker Dashboard | `PC7`, Madrid, VLAN 80 | Muestra el último evento, un historial de diez registros y las alertas | [`pt_pc7.js`](https://github.com/YeisonD6/rcd-equipo3/blob/main/tracker/pt_pc7.js) |

Todas las aplicaciones se comunican por sockets TCP. El análisis del flujo está en la sección 5.2. El bonus de la aplicación Web en el navegador de `PC7` no se implementó (sección 6).

### 4.9. Punto 10: documentación de las configuraciones

La carpeta [`configuraciones/2026-11-10/`](https://github.com/YeisonD6/rcd-equipo3/tree/main/configuraciones/2026-11-10) contiene el `show running-config` de los 13 equipos IOS: 6 routers, 6 switches 2960 y `MLSW_MAD`. La tabla de la sección 3 enlaza cada archivo.

---

## 5. Resultados y análisis

### 5.1. Validación de la topología y los servicios

| Prueba | Resultado | Fecha y evidencia |
|---|---|---|
| Inventario | 32 dispositivos y 32 enlaces, sin enlaces caídos ni IPv4 duplicadas | 2 de noviembre, [salud](https://github.com/YeisonD6/rcd-equipo3/blob/main/evidencias/final_cierre_salud.txt) |
| WAN IPv4 `R1_BOG`–`R2_ESP` | 5 de 5 respuestas | 2 de noviembre, [pings](https://github.com/YeisonD6/rcd-equipo3/blob/main/evidencias/final_pings.txt) |
| `PC4`–`PC7` en IPv4 | 4 de 4 en ambos sentidos | 2 de noviembre, [pings](https://github.com/YeisonD6/rcd-equipo3/blob/main/evidencias/final_pings_retest.txt) |
| `PC7` a `Web_Server` en IPv6 | 4 de 4 por `Tunnel0` | 2 de noviembre, [pings](https://github.com/YeisonD6/rcd-equipo3/blob/main/evidencias/final_pings_retest.txt) |
| DNS | `nslookup mvydjdr.net` devuelve los registros A y AAAA | 2 de noviembre, [servicios](https://github.com/YeisonD6/rcd-equipo3/blob/main/evidencias/final_servicios.txt) |
| ACL Web en IPv4 e IPv6 | 16 casos conformes con la política | 8 de noviembre, [matriz](https://github.com/YeisonD6/rcd-equipo3/wiki/Evidencias-de-validacion) |
| Employee Tracker | Flujo completo con ACK y las dos alertas | 10 de noviembre, sección 5.2 |
| SNMP en Bogotá | GET y SET desde Internal, bloqueo desde Guest | 10 de noviembre, sección 5.3 |
| SNMP en Madrid | GET y SET de `PC7` a `R2_ESP`, timeout desde `PC5` | 8 de noviembre, [capturas](https://github.com/YeisonD6/rcd-equipo3/wiki/Evidencias-de-validacion) |
| IPsec | SA ESP activas, 193 paquetes cifrados y 188 descifrados | 10 de noviembre, [e1_r1_ipsec_sa.txt](https://github.com/YeisonD6/rcd-equipo3/blob/main/evidencias/validacion_2026-11-10/e1_r1_ipsec_sa.txt) |

### 5.2. Flujo bidireccional del Employee Tracker

#### Arquitectura

```text
Beacon_Employee --Bluetooth--> PC4 (Tracker App)
PC4 --TCP 5000--> Tracker_Server (Tracker Relay, DMZ)
Tracker_Server --ACK de aplicación--> PC4
Tracker_Server --TCP 5001--> PC7 (Tracker Dashboard, Madrid)
```

El beacon genera cada segundo una lectura con identificador, secuencia, marca de tiempo, coordenadas X e Y entre 0 y 100 y un estado de actividad. Las coordenadas son simuladas por software, como indica el enunciado. `PC4` recibe la lectura por Bluetooth y la envía por TCP al servidor con el formato `EMP-001|secuencia|timestamp|x|y|actividad`. El servidor responde `ACK|secuencia|RECIBIDO|alerta` por el mismo socket y reenvía el registro a `PC7` añadiendo el tiempo en zona y la alerta.

El servidor genera dos alertas. `CAMBIO_BRUSCO` aparece cuando el estado pasa de «En reposo» a «Alta actividad». `ZONA_RESTRINGIDA` aparece cuando el empleado permanece más de 60 segundos continuos en la zona X ≥ 80, Y ≥ 80.

#### Ejecución en tiempo real

![Beacon emitiendo lecturas](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/a1_beacon_emitiendo.png)

*Figura 1. `Beacon_Employee` en Realtime con secuencia, marca de tiempo, coordenadas y actividad.*

![PC4 recibe por BLE, transmite por TCP y recibe ACK](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/a2_pc4_ble_rx_tcp_tx_ack.png)

*Figura 2. `PC4` muestra la recepción Bluetooth, la transmisión TCP y los ACK de aplicación.*

![Tracker_Server con alerta CAMBIO_BRUSCO](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/a3_server_cambio_brusco.png)

*Figura 3. `Tracker_Server` genera `CAMBIO_BRUSCO` en la secuencia 4, con el dashboard conectado.*

![Tracker_Server con alerta ZONA_RESTRINGIDA](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/a4_server_zona_restringida.png)

*Figura 4. `Tracker_Server` genera `ZONA_RESTRINGIDA` tras más de 60 segundos continuos en la zona.*

![Dashboard en PC7](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/a5_pc7_dashboard_alertas.png)

*Figura 5. `PC7` muestra el último registro, el historial corto y las alertas.*

#### Análisis en Simulation Mode con filtro TCP

![Filtro TCP en el panel de simulación](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b1_filtro_tcp.png)

*Figura 6. Panel de simulación con el filtro limitado a TCP.*

**Tramo 1, de `PC4` a `Tracker_Server`.** La PDU sale de `10.3.80.14` con puerto de origen 1025 hacia `10.3.10.50`, puerto 5000. Viaja etiquetada en la VLAN 80 hasta `R1_BOG`, que la recibe por `FastEthernet0/0`, consulta su tabla de rutas y la entrega por `FastEthernet0/1` a la DMZ. Es tráfico entre dos redes conectadas a `R1_BOG`, así que no pasa por la WAN ni por IPsec.

![PDU de PC4 hacia el servidor, modelo OSI](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b2_pdu_pc4_a_server_osi.png)

*Figura 7. Modelo OSI de la PDU en `PC4`, con destino `10.3.10.50` y puerto TCP 5000.*

![PDU de PC4 hacia el servidor, detalle de salida](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b3_pdu_pc4_a_server_outbound.png)

*Figura 8. Detalle de la misma PDU: IPv4 `10.3.80.14` a `10.3.10.50`, TCP 1025 a 5000.*

![PDU en R1_BOG](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b4_pdu_en_r1_bog.png)

*Figura 9. `R1_BOG` recibe por `FastEthernet0/0` y reenvía por `FastEthernet0/1`.*

**Tramo 2, de `Tracker_Server` a `PC7`.** El servidor abre una conexión desde `10.3.10.50` hacia `10.3.81.17`, puerto 5001. En `R1_BOG` el paquete coincide con la ACL 141 del `crypto map`, por lo que se cifra y se encapsula en ESP. El paquete exterior va de `86.106.79.1` a `86.106.79.26` con protocolo IP 0x32 (50) sobre HDLC. Los ISP solo ven las direcciones públicas. `R2_ESP` descifra y entrega a `MLSW_MAD`, que enruta hacia la VLAN 80 de Madrid.

![PDU del servidor hacia PC7](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b5_pdu_server_a_pc7_osi.png)

*Figura 10. PDU en `Tracker_Server`: IPv4 `10.3.10.50` a `10.3.81.17`, TCP 1025 a 5001.*

![Encapsulación ESP en R1_BOG](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b6_pdu_en_r1_bog_esp.png)

*Figura 11. Salida de `R1_BOG` con cabecera ESP, SPI y número de secuencia.*

![Llegada a PC7](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b7_pdu_llega_pc7.png)

*Figura 12. `PC7` recibe el mensaje en el puerto TCP 5001 y lo entrega a la aplicación.*

**Retorno.** El sentido contrario se observa en dos niveles. En transporte, el servidor responde a `PC4` desde el puerto 5000 hacia el puerto 1025. En aplicación, `PC4` registra los mensajes `ACK` de la Figura 2. La lista de eventos también incluye el retorno de `PC7` hacia el servidor.

![Retorno del servidor a PC4](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b8_ack_server_a_pc4.png)

*Figura 13. Retorno de `10.3.10.50` a `10.3.80.14`, TCP 5000 a 1025.*

![Lista de eventos completa](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/b9_event_list_completa.png)

*Figura 14. Lista de eventos entre 1,602 s y 1,701 s con los cuatro sentidos del intercambio. Incluye copias de inundación hacia `Web_Server` y `DNS_Server`, que Packet Tracer muestra tal como ocurren.*

La salida de `show crypto ipsec sa` tomada después de observar el flujo confirma el análisis. El selector `10.3.0.0/17` hacia `10.3.81.0/24` tiene asociaciones ESP de entrada y salida en estado `ACTIVE`, con 193 paquetes cifrados y 188 descifrados.

### 5.3. Flujo bidireccional de mensajes SNMP

SNMP funciona con un gestor, que aquí es el MIB Browser del PC, y un agente, que es el equipo IOS. El gestor envía la solicitud al puerto UDP 161 del agente y este responde hacia el puerto de origen del gestor [10]. Se eligieron dos variables del grupo `system`: `sysName.0` (`.1.3.6.1.2.1.1.5.0`) para lectura y `sysLocation.0` (`.1.3.6.1.2.1.1.6.0`) para escritura.

#### Operaciones desde la red Internal de Bogotá

`PC4` (`10.3.80.14`) consulta al agente `R1_BOG` en `10.3.80.1`.

![GET de sysName desde PC4](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/c1_pc4_get_sysname_r1.png)

*Figura 15. GET de `sysName.0`. El agente responde `R1_BOG`, tipo OctetString.*

![SET de sysLocation desde PC4](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/c2_pc4_set_syslocation_r1.png)

*Figura 16. SET de `sysLocation.0` con el valor `RCD3_VALIDACION_2026-11-10`, aceptado por el agente.*

![GET de verificación](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/c3_pc4_get_syslocation_verificacion.png)

*Figura 17. GET posterior que devuelve el valor escrito.*

#### Intento desde la red Guest

`PC1` (`10.3.35.11`) repite el GET de `sysName.0` contra `10.3.80.1` y el MIB Browser agota el tiempo de espera.

![Timeout desde PC1](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/c4_pc1_get_timeout.png)

*Figura 18. Error `SNMP request timed out` desde la VLAN Guest.*

#### Análisis en Simulation Mode con filtro SNMP

![Filtro SNMP en el panel de simulación](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/d1_filtro_snmp.png)

*Figura 19. Filtro limitado a SNMP con la ida y la vuelta del GET.*

| Paso | Emisor | Receptor | Contenido | Figura |
|---|---|---|---|---|
| 1 | `PC4` | `R1_BOG` | Solicitud GET de `sysName.0`, UDP destino 161 | 20 |
| 2 | `R1_BOG` | `PC4` | Respuesta con el valor, UDP origen 161 | 21 |
| 3 | `PC4` | `R1_BOG` | Solicitud SET de `sysLocation.0`, UDP destino 161 | 22 |
| 4 | `R1_BOG` | `PC4` | Respuesta que confirma el valor | 23 |
| 5 | `PC1` | `R1_BOG` | Solicitud GET, descartada por la ACL | 24 |

![Solicitud GET](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/d2_get_request_pc4.png)

*Figura 20. Solicitud GET en `PC4`.*

![Respuesta al GET](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/d3_get_response_r1.png)

*Figura 21. Respuesta de `R1_BOG`: IPv4 `10.3.80.1` a `10.3.80.14`, UDP 161.*

![Solicitud SET](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/d4_set_request_pc4.png)

*Figura 22. Solicitud SET en `PC4`.*

![Respuesta al SET](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/d5_set_response_r1.png)

*Figura 23. Respuesta de `R1_BOG` al SET.*

![Descarte de la solicitud de PC1](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/d6_pc1_descartada_r1.png)

*Figura 24. En la capa 3 de `R1_BOG`, la solicitud de `10.3.35.11` se descarta por la regla `deny udp any any eq snmp` de `SNMP-INTERNAL`.*

El GET y el SET siguen el mismo patrón de solicitud y respuesta. La diferencia está en la comunidad necesaria: la lectura funciona con `RCD3-RO` y la escritura exige `RCD3-RW`. En el caso de `PC1` el paquete entra por la subinterfaz `FastEthernet0/0.35`, no coincide con ninguna de las dos reglas `permit` y se descarta antes de llegar al agente. Como SNMP usa UDP, el gestor no recibe ningún aviso y solo percibe el timeout.

Packet Tracer deja vacíos varios campos del bloque SNMP en los detalles de la PDU, entre ellos el tipo de PDU, el identificador de solicitud y las variables. Por eso la clasificación de cada mensaje se basa en la operación ejecutada en el MIB Browser y en el orden de solicitud y respuesta. El simulador muestra la comunidad `RCD3-RW` también en el intercambio del GET.

#### Madrid

El 8 de noviembre `PC7` (`10.3.81.17`) obtuvo `sysName.0` del agente `R2_ESP` (`10.3.200.1`), escribió `sysLocation.0` y verificó el valor. `PC5`, de la VLAN Guest, obtuvo timeout. La consulta directa de `PC7` a `MLSW_MAD` terminó en timeout y su causa no se determinó.

![PC7 obtiene sysName de R2_ESP](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-08/03_snmp/pc7_get_sysname_r2_esp_exitoso.png)

*Figura 25. GET de `sysName.0` desde `PC7` hacia `R2_ESP`.*

![PC7 verifica sysLocation](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-08/03_snmp/pc7_get_syslocation_verificacion.png)

*Figura 26. GET de verificación después del SET en `R2_ESP`.*

---

## 6. Retos presentados y soluciones por capa TCP/IP

| Capa | Problema | Diagnóstico | Solución |
|---|---|---|---|
| Acceso a la red | Las VLAN permitidas aparecían incompletas en una exportación previa | La exportación abreviaba la lista. `show interfaces trunk` mostró las cuatro VLAN | Se validó contra el estado vivo y se exportó de nuevo con `show running-config` |
| Internet | `PC7` no recibía respuesta desde Bogotá | `10.3.81.0/24` queda fuera del resumen `10.3.128.0/17` de `R2_ESP` | Ruta estática específica `10.3.81.0/24` y redistribución en EIGRP |
| Internet | Bucle de enrutamiento entre los ISP | La ruta externa de EIGRP volvía por OSPF con distancia 110 y se prefería | `distance ospf external 175` en los tres routers con OSPF |
| Internet | OSPFv3 perdía la vecindad al usar GRE con IPsec | Al cambiar el modo del túnel la adyacencia pasó de FULL a DOWN | Se restauró `tunnel mode ipv6ip` y se añadieron rutas estáticas de respaldo |
| Internet | Las respuestas SNMP de `R2_ESP` no volvían a `PC7` | El filtro del puerto enrutado de `MLSW_MAD` descartaba el retorno | ACL `SNMP-R2-RETURN` con una regla para ese retorno |
| Transporte | `PC7` dejó de recibir registros aunque `PC4` seguía recibiendo ACK | El servidor no completaba la conexión al puerto 5001 y el selector IPsec no tenía SA activas | Guardar, reabrir y arrancar en orden `PC7`, `Tracker_Server`, `PC4` y beacon. La causa raíz no se identificó |
| Aplicación | El servidor HTTP de Programming no arranca en un PC | El modelo PC-PT responde «HTTP server not supported on this device» | El dashboard se implementó con un servidor TCP en el puerto 5001 |
| Aplicación | El 2960 rechazaba la ACL al final de `snmp-server community` | Sintaxis no soportada por el IOS simulado | Comunidades sin ACL y filtrado por origen con `SNMP-INTERNAL` |
| Aplicación | Un GET devolvió «No such name» | El OID se escribió concatenado por error en el MIB Browser | Se repitió con el OID correcto, sin cambiar la red |
| Operación | El dashboard quedó sin registros en la primera apertura | `PC7` se detuvo y se reanudó durante el arranque | Segunda apertura sobre una copia limpia del mismo commit, con arranque único y ordenado |

Las dos incidencias de la validación del 10 de noviembre se conservan como evidencia.

![Dashboard sin registros en el primer intento](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/fallo_pc7_sin_registros.png)

*Figura 27. Primer intento, con el dashboard sin registros.*

![Error por OID mal escrito](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/ddfcaf622c1785f6bcade86f8131228e4299c253/evidencias/validacion_2026-11-10/fallo_snmp_sim_no_such_name.png)

*Figura 28. Error «No such name» por el OID concatenado.*

---

## 7. Alcance y limitaciones

| Aspecto | Estado |
|---|---|
| Cifrado del túnel IPv6 | El cifrado ESP está demostrado para el tráfico IPv4 entre sedes. El tráfico IPv6 viaja por el túnel de protocolo 41, que no está dentro de la ACL 141, y su cifrado no está demostrado |
| DMZ exclusivamente IPv6 | La DMZ tiene doble pila. El acceso Web por IPv6 funciona, pero el Tracker y el DNS conservan IPv4 |
| SNMP hacia `MLSW_MAD` | La gestión de Madrid se demostró contra `R2_ESP`. La consulta directa al switch multicapa no respondió |
| DHCPv6 | Lo sirven los gateways de cada sede. El servidor central solo entrega IPv4 |
| Persistencia de IPv6 en los PC | Se documentan direcciones fijas `::11` a `::18` porque el simulador no siempre conserva las automáticas al reabrir |
| Beacon | Las lecturas son sintéticas y se generan dentro de Packet Tracer |
| Vista Web del Tracker | El bonus no se implementó |

---

## 8. Conclusiones y recomendaciones

### Conclusiones

1. Las dos sedes usan soluciones distintas de enrutamiento entre VLAN y ambas cumplen su función. El router-on-a-stick respeta la topología con el menor número de equipos. El switch multicapa mantiene el tráfico local de Madrid fuera del router de borde.
2. La redistribución entre EIGRP y OSPF necesita control de la distancia administrativa aunque exista un solo punto de redistribución. Sin el ajuste a 175, las rutas externas regresaban por OSPF y formaban un bucle.
3. El túnel manual permite que dos islas IPv6 se comuniquen sin modificar los ISP. Las capturas muestran que el servidor Web IPv6 es accesible desde Madrid y que las ACL aplican la política por perfil en un único punto.
4. La ubicación de una ACL determina su efecto. La ACL Web en salida hacia la DMZ cubre a todos los orígenes. La ACL SNMP en entrada de cada VLAN descarta la solicitud antes de que alcance al agente, y la Figura 24 muestra la regla exacta que produce el descarte.
5. El análisis por capas del Tracker muestra dos tratamientos para una misma aplicación. El tramo de `PC4` al servidor es enrutamiento local en `R1_BOG`. El tramo del servidor a `PC7` se cifra con ESP y cruza la WAN con direcciones públicas. Los contadores de la SA coinciden con esa observación.
6. El ACK de aplicación y la respuesta de transporte son evidencias distintas. La primera prueba que el servidor procesó el registro, y la segunda solo que el segmento llegó.

### Recomendaciones

1. Usar SNMPv3 con autenticación y cifrado en un despliegue real. En SNMPv2c la comunidad viaja en texto claro.
2. Sustituir la clave precompartida por IKEv2 con certificados y extender la protección al tráfico IPv6, por ejemplo con una interfaz de túnel protegida por IPsec.
3. Añadir un segundo enlace o un protocolo de redundancia de primer salto en Bogotá, donde `R1_BOG` es un punto único de fallo.
4. Declarar pasivas en OSPFv3 las interfaces de usuario para no enviar saludos hacia las LAN.
5. Migrar el Tracker a sockets IPv6 para retirar IPv4 de la DMZ.
6. Arrancar siempre el Tracker en el orden dashboard, servidor, Tracker App y beacon.

---

## 9. Roles y contribuciones del equipo

| Integrante | Rol | Actividades | Evidencia |
|---|---|---|---|
| Juan David Rubio | Arquitectura LAN, direccionamiento, SNMP e integración | Esquema de direccionamiento IPv4 e IPv6, VLAN, troncales y STP, pruebas SNMP en MIB Browser e integración del archivo `.pkt` | `direccionamiento_y_rubrica.xlsx`, configuraciones de switches, capturas SNMP |
| Yeison David Niño | WAN, enrutamiento, túnel IPv6 e IPsec | Enlaces /30, EIGRP, OSPFv2, redistribución en `ISP_FL`, `Tunnel0`, OSPFv3 y VPN IPsec | Configuraciones de `R1_BOG`, `R2_ESP` e ISP, salida de IPsec |
| Miguel Medina | Servicios de la DMZ, ACL Web y Employee Tracker | DNS, servidor Web, ACL `WEB-DMZ` y `WEB-DMZ4`, programas JavaScript del Tracker | Carpeta `tracker/`, `web/index.html`, capturas del Tracker |
| Los tres | Documentación, video y sustentación | Redacción de la Wiki, guion y participación en el video | Wiki, actas y video |

Las reuniones del 28 de octubre, el 2 de noviembre y el 7 de noviembre están registradas en las [actas](https://github.com/YeisonD6/rcd-equipo3/blob/main/actas/ACTA_01.md). El detalle por fecha, archivo y revisor está en la [matriz de contribuciones](https://github.com/YeisonD6/rcd-equipo3/blob/main/actas/MATRIZ_CONTRIBUCIONES.md).

---

## 10. Declaración de uso de inteligencia artificial

### Herramientas consultadas

- ChatGPT y OpenAI Codex, con la integración MCP para Cisco Packet Tracer.
- Google Gemini, como asistente de programación y documentación.
- Claude (Anthropic), en dos sesiones del 10 de noviembre: una revisó la Wiki frente al enunciado y la rúbrica, y otra redactó esta versión a partir de las configuraciones exportadas y del índice de evidencias de ese día.

### Enlaces e instrucciones enviadas

- Conversación de trabajo en ChatGPT: <https://chatgpt.com/s/cx_6aee127155d48191abedc299873f795d>
- Conversación de auditoría del 8 de noviembre: <https://chatgpt.com/share/6af11005-fd58-83e9-b77f-858093f84483>

Instrucciones transcritas:

> con el mcp, plantea y realiza eso

> PLEASE IMPLEMENT THIS PLAN: # Proyecto final RCD Equipo 3

> revisa de nuevo, ya abri el proyecto y continua

> continua y acaba

> AYUDAME BAJANDO ESTE PROYECTO DE GIT, Y HACER UNA EXPLICACION EN GENERAL DE TODO LO QUE SE HA ECHO Y ESO

> Que hace falta, mira esta es la guia del laboratorio

> Pero como tal en la implementacion del laboratorio en cisco, que hace falta para hacerlo?

> A ver ayudame a terminar de configurar lo que falta paso a paso

> Listo, actualiza la wiki y completa todo lo que falte y añade este que es el montaje final con todo lo que me dijiste para que quedara el 100% terminado

> revisame la [wiki] https://github.com/YeisonD6/rcd-equipo3 y dime si cumple con los parametros del documento que te envie [...] si no es asi dame la wiki perfecta y subela, hay unas [capturas] borrosas arreglalas [...] y que [todo] lo que el profe pide en la wiki

> dame la wiki ya hecha para copiar y pegar

> actualizala

Las tres últimas instrucciones se enviaron a Claude. La penúltima iba acompañada del índice de evidencias y de las trece configuraciones del 10 de noviembre. El registro completo está en la página [Declaración de IA](https://github.com/YeisonD6/rcd-equipo3/wiki/Declaracion-de-IA).

### Validación y aplicación

| Asistencia de la IA | Cómo se validó |
|---|---|
| Plan de direccionamiento y configuración base | Lectura de las configuraciones vivas y pruebas de ping entre sedes |
| Redistribución sin bucles | `show ip route` y ping bidireccional `PC4`–`PC7` después de aplicar la distancia 175 |
| Sintaxis de SNMP | El IOS del 2960 rechazó la ACL en el comando de comunidad. Se corrigió y se comprobó con GET, SET y timeout en el MIB Browser |
| Programas del Tracker | Ejecución real en Programming. La propuesta con `BluetoothService.connect()` no funcionó y se sustituyó por envío con `send()` y recepción por evento |
| Diagnóstico del relay hacia `PC7` | Los comandos `clear crypto` sugeridos no resolvieron la incidencia. Se resolvió con la reapertura y el arranque ordenado |
| Redacción de la Wiki | Cada dato se contrastó con los archivos `*_running.txt`, con las capturas y con `e1_r1_ipsec_sa.txt` |

---

## 11. Referencias

[1] J. M. Aranda L. K. y S. E. Quevedo G., «Proyecto final. Diseño e implementación de una red empresarial», Redes y Comunicación de Datos 2026-2, versión 1.0, oct. 2026, pp. 1–5.

[2] Docentes RCD, «Rúbricas PF RCD 262», hoja T_1, 2026.

[3] S. Thomson, T. Narten y T. Jinmei, «IPv6 Stateless Address Autoconfiguration», RFC 4862, sep. 2007. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc4862

[4] R. Coltun, D. Ferguson, J. Moy y A. Lindem, «OSPF for IPv6», RFC 5340, jul. 2008. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc5340

[5] S. Kent y K. Seo, «Security Architecture for the Internet Protocol», RFC 4301, dic. 2005. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc4301

[6] E. Nordmark y R. Gilligan, «Basic Transition Mechanisms for IPv6 Hosts and Routers», RFC 4213, oct. 2005. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc4213

[7] T. Mrugalski *et al.*, «Dynamic Host Configuration Protocol for IPv6 (DHCPv6)», RFC 8415, nov. 2018. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc8415

[8] S. Kent, «IP Encapsulating Security Payload (ESP)», RFC 4303, dic. 2005. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc4303

[9] *IEEE Standard for Local and Metropolitan Area Networks — Bridges and Bridged Networks*, IEEE Std 802.1Q-2018, 2018.

[10] R. Presuhn, Ed., «Version 2 of the Protocol Operations for the Simple Network Management Protocol (SNMP)», RFC 3416, dic. 2002. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc3416

[11] Cisco Networking Academy, «Cisco Packet Tracer», ayuda integrada de la herramienta y referencia de la API JavaScript de IoT, 2026.
