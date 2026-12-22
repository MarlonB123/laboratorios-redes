# Enrutamiento entre VLAN

Red con un router, tres switches y 11 computadoras, separada en VLAN. El router comunica las VLAN usando subinterfaces (router on a stick).

| VLAN | Uso | Subred | Puerta de enlace |
|---|---|---|---|
| 2 | Usuarios zona 2 | 10.26.0.0/29 | 10.26.0.1 |
| 3 | Usuarios zona 2 | 10.26.0.8/29 | 10.26.0.9 |
| 4 | Usuarios zona 1 | 10.26.0.16/29 | 10.26.0.17 |
| 26 | Gestión zona 1 | 10.26.0.24/29 | 10.26.0.25 |
| 26 | Gestión zona 2 | 10.26.0.32/29 | 10.26.0.33 |
| 99 | Nativa de los troncales | | |
| 999 | Puertos sin uso | | |

Medidas de seguridad aplicadas:

- La gestión de los switches va en una VLAN separada de los usuarios
- La VLAN nativa no es la 1
- Los puertos sin uso están en una VLAN aislada
- Los troncales solo permiten las VLAN necesarias

La configuración de cada equipo está en `configuraciones/`, sin las claves.
