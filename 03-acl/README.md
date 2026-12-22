# Listas de acceso (ACL)

Control de qué equipos pueden llegar a un servidor, desde la red 192.168.10.0/24.

**Estándar:** filtra solo por origen. Aquí se bloquea un equipo y se permite el resto de la red.

```
ip access-list standard ACL1
 deny host 192.168.10.5
 permit 192.168.10.0 0.0.0.255
```

**Extendida:** filtra por origen, destino y protocolo. Aquí un solo equipo puede hacer ping al servidor y todo lo demás se bloquea.

```
ip access-list extended ACL1ex
 permit icmp host 192.168.10.5 host 10.10.10.10 echo
 permit icmp host 192.168.10.5 host 10.10.10.10 echo-reply
 deny ip any any
```

- `acl-numeradas.pkt`: ACL 1 y 101
- `acl-nombradas.pkt`: ACL con nombre
