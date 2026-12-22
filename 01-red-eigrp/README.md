# Red con EIGRP

Red de 8 routers y 10 switches que conecta 10 VLAN. Entre los routers hay enlaces redundantes.

```mermaid
flowchart LR
    R4[Router4] --- R2[Router2]
    R4 --- R0[Router0]
    R4 --- R3[Router3]
    R2 --- R0
    R3 --- R0
    R0 --- R41["Router4(1)"]
    R41 --- R31["Router3(1)"]
    R41 --- R21["Router2(1)"]
    R41 --- R01["Router0(1)"]
    R21 --- R01
    R31 --- R01
```

## Qué se configuró

- **Enrutamiento:** EIGRP 100 en todos los routers, con enlaces /30 entre ellos
- **VLSM:** cada VLAN recibe una subred del tamaño que necesita
- **VLAN:** los routers atienden sus VLAN con subinterfaces 802.1Q
- **EtherChannel:** LACP en dos grupos y PAgP en otros dos
- **DHCP:** direcciones automáticas en las VLAN 10, 30 y 70
- **Seguridad de puertos:** aprendizaje de MAC (sticky) y respuesta ante equipos no autorizados

## Direcciones

| VLAN | Subred | Router |
|---|---|---|
| 10 | 10.10.22.128/26 | Router3 |
| 20 | 10.10.8.0/22 | Router2 |
| 30 | 10.10.0.0/21 | Router3(1) |
| 40 | 10.10.18.0/23 | Router2(1) |
| 50 | 10.10.22.192/27 | Router3(1) |
| 60 | 10.10.20.0/24 | Router0(1) |
| 70 | 10.10.12.0/22 | Router0(1) |
| 80 | 10.10.16.0/23 | Router4 |
| 90 | 10.10.21.0/24 | Router4 |
| 100 | 10.10.22.0/25 | Router2 |

La topología está en `red-eigrp.pkt` y la configuración de cada equipo en `configuraciones/`.
