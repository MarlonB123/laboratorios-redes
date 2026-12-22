# NAT

Dos redes privadas que se comunican por un enlace serial usando direcciones públicas. El archivo `nat.pkt` tiene los tres tipos de NAT:

**Estático:** una IP privada siempre sale con la misma IP pública.

```
ip nat inside source static 192.168.1.2 1.1.1.1
```

**Dinámico:** los equipos toman una IP pública libre de un grupo.

```
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat pool Pool_IPpublica 1.1.1.1 1.1.1.14 netmask 255.255.255.240
ip nat inside source list 1 pool Pool_IPpublica
```

**PAT:** toda la red sale con una sola IP pública. Es lo que usa un router de casa.

```
ip nat inside source list 1 interface Serial0/1/0 overload
```
