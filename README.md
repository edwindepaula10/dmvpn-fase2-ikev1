# VPN Hub and Spoke DMVPN Fase 2 IKEv1

**Estudiante:** Edwin De Paula  
**Matricula:** 2024-2415  
**Institución:** Instituto Tecnológico de las Américas (ITLA)  
**Asignatura:** Seguridad en Redes

---

## Video

| Recurso | URL |
|---|---|
| Video YouTube | https://youtu.be/6hLJCqWjr7Y |

---

## Objetivo

Implementar una VPN hub and spoke punto a multipunto utilizando DMVPN Fase 2 con IKEv1, estableciendo un túnel mGRE multipunto cifrado entre un Hub y dos Spokes a través de un router ISP, con enrutamiento dinámico EIGRP para la propagación de rutas entre todos los sitios. En Fase 2, los Spokes se comunican directamente entre sí una vez resuelta la dirección NHRP, sin que el tráfico spoke-to-spoke tenga que pasar por el Hub.

---

## Topología

![Topología del laboratorio](docs/screenshots/topology.png)

| Dispositivo | Interfaz | Dirección IP | Descripción |
|---|---|---|---|
| HUB | GigabitEthernet1 | 10.24.15.1/30 | WAN hacia ISP |
| HUB | Tunnel0 | 172.24.15.1/24 | mGRE DMVPN |
| ISP | Ethernet0/0 | 10.24.15.2/30 | WAN hacia HUB |
| ISP | Ethernet0/1 | 10.24.15.5/30 | WAN hacia SPOKE1 |
| ISP | Ethernet0/2 | 10.24.15.9/30 | WAN hacia SPOKE2 |
| SPOKE1 | GigabitEthernet1 | 10.24.15.6/30 | WAN hacia ISP |
| SPOKE1 | GigabitEthernet2 | 192.168.15.1/24 | LAN Site B |
| SPOKE1 | Tunnel0 | 172.24.15.2/24 | mGRE DMVPN |
| SPOKE2 | GigabitEthernet1 | 10.24.15.10/30 | WAN hacia ISP |
| SPOKE2 | GigabitEthernet2 | 192.168.41.1/24 | LAN Site C |
| SPOKE2 | Tunnel0 | 172.24.15.3/24 | mGRE DMVPN |
| PC-A | eth0 | 192.168.15.10/24 | Gateway: 192.168.15.1 |
| PC-B | eth0 | 192.168.41.10/24 | Gateway: 192.168.41.1 |

---

## Parámetros de Configuración

### Fase 1 - IKEv1 (ISAKMP)

| Parámetro | Valor |
|---|---|
| Política | 10 |
| Cifrado | AES 256 |
| Hash | SHA-256 |
| Autenticación | Pre-shared Key |
| Grupo Diffie-Hellman | Grupo 14 (2048 bits) |
| Pre-shared Key | Edwin2024 |

### Fase 2 - IPSec (Transform Set)

| Parámetro | Valor |
|---|---|
| Nombre | TS-2415 |
| Protocolo | ESP |
| Cifrado | AES 256 |
| Integridad | SHA-256 HMAC |
| Modo | Transport |
| IPSec Profile | PROF-2415 |

### NHRP

| Parámetro | Valor |
|---|---|
| Network ID | 2415 |
| Autenticación | Edwin2024 |
| Tipo Hub | Static, multicast dynamic |
| Tipo Spoke | Static, NHS apuntando al Hub |

### Tunnel0 (mGRE)

| Parámetro | Valor |
|---|---|
| IP HUB | 172.24.15.1/24 |
| IP SPOKE1 | 172.24.15.2/24 |
| IP SPOKE2 | 172.24.15.3/24 |
| Modo del túnel | GRE Multipoint |

### EIGRP

| Parámetro | Valor |
|---|---|
| AS Number | 2415 |
| Redes anunciadas (HUB) | 172.24.15.0/24 |
| Redes anunciadas (SPOKE1) | 172.24.15.0/24, 192.168.15.0/24 |
| Redes anunciadas (SPOKE2) | 172.24.15.0/24, 192.168.41.0/24 |
| Split-horizon | Deshabilitado en HUB (`no ip split-horizon eigrp 2415`) |

---

## Explicación de la Configuración

### ¿Qué es DMVPN Fase 2?

DMVPN (Dynamic Multipoint VPN) permite construir una topología hub and spoke donde un solo túnel mGRE en el Hub puede comunicarse dinámicamente con múltiples Spokes, sin necesidad de configurar un túnel punto a punto por cada Spoke. En Fase 2, una vez que NHRP resuelve la dirección NBMA de un Spoke remoto, los Spokes pueden establecer comunicación **directa entre sí**, sin pasar por el Hub — esto reduce la carga sobre el Hub y mejora la latencia entre sitios remotos.

### NHRP (Next Hop Resolution Protocol)

NHRP es el protocolo que permite que los Spokes registren su dirección NBMA (la IP WAN real) ante el Hub, y que luego puedan resolver dinámicamente las direcciones NBMA de otros Spokes para comunicarse directamente. El Hub actúa como NHRP Server (NHS), y cada Spoke se registra contra él con `ip nhrp nhs`.

### Importancia del Split-Horizon en DMVPN

Por defecto, EIGRP no anuncia una ruta de vuelta por la misma interfaz por la que la aprendió — esto se llama split-horizon, y es un mecanismo normal para prevenir loops de enrutamiento. Sin embargo, en una interfaz multipoint como Tunnel0 en DMVPN, todos los Spokes y el Hub comparten la misma interfaz física virtual. Esto significa que cuando el Hub aprende la ruta de un Spoke por Tunnel0, normalmente no la reenviaría de vuelta por la misma interfaz hacia el otro Spoke — bloqueando la comunicación spoke-to-spoke. Por eso es necesario deshabilitar split-horizon en el Hub con:

```
interface Tunnel0
 no ip split-horizon eigrp 2415
```

### Flujo de Negociación

1. HUB y cada Spoke negocian IKEv1 Fase 1 y Fase 2 IPSec sobre sus túneles mGRE individuales
2. Cada Spoke se registra ante el Hub vía NHRP usando `ip nhrp nhs`
3. EIGRP forma vecindad entre el Hub y cada Spoke a través de Tunnel0
4. El Hub aprende las rutas LAN de ambos Spokes y las redistribuye (gracias a `no ip split-horizon`)
5. SPOKE1 recibe la ruta hacia la LAN de SPOKE2 y viceversa
6. El tráfico fluye cifrado entre las LANs de ambos Spokes

---

## Verificación

### ISAKMP SA

```
show crypto isakmp sa
```

![Output show crypto isakmp sa](docs/screenshots/isakmp-sa.png)

Estado `QM_IDLE` con status `ACTIVE` confirma la negociación IKEv1 Fase 1 establecida entre SPOKE1 y el HUB.

### DMVPN

```
show dmvpn
```

![Output show dmvpn](docs/screenshots/dmvpn.png)

El peer aparece en estado `UP` con la dirección NBMA del Hub correctamente resuelta.

### NHRP

```
show ip nhrp
```

![Output show ip nhrp](docs/screenshots/nhrp.png)

Confirma la entrada NHRP estática hacia el Hub con su dirección NBMA correspondiente.

### EIGRP Neighbors

```
show ip eigrp neighbors
```

![Output show ip eigrp neighbors](docs/screenshots/eigrp-neighbors.png)

El Hub muestra vecindad EIGRP establecida con ambos Spokes a través de Tunnel0.

### EIGRP Routes

```
show ip route eigrp
```

![Output show ip route eigrp](docs/screenshots/eigrp-routes.png)

El Hub aprende las rutas LAN de ambos Spokes (192.168.15.0/24 y 192.168.41.0/24) vía Tunnel0.

### Prueba de Conectividad

```
ping 192.168.41.1 source 192.168.15.1
```

![Prueba de conectividad ping entre LANs](docs/screenshots/ping-test.png)

100% de success rate confirma la comunicación cifrada end-to-end entre las LANs de SPOKE1 y SPOKE2 a través de la topología DMVPN.

---

## Archivos del Repositorio

```
dmvpn-fase2-ikev1/
├── configs/
│   ├── HUB.txt
│   ├── ISP.txt
│   ├── SPOKE1.txt
│   └── SPOKE2.txt
├── docs/
│   └── screenshots/
│       ├── topology.png
│       ├── isakmp-sa.png
│       ├── dmvpn.png
│       ├── nhrp.png
│       ├── eigrp-neighbors.png
│       ├── eigrp-routes.png
│       └── ping-test.png
└── README.md
```

---

## Herramientas Utilizadas

- PNetLab — Plataforma de emulación de red
- Cisco CSR1000v 17.03 — HUB, SPOKE1, SPOKE2
- Cisco IOSv 15.4(2)T4 — ISP
- VMware — Virtualización del servidor PNetLab
