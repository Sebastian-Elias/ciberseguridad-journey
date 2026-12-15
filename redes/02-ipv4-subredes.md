# 02 - IPv4, subredes y NAT

## Qué es una dirección IPv4
- Es un número de 32 bits que identifica a un equipo en una red.
- Se escribe en 4 octetos separados por puntos, cada uno de 0 a 255. Ejemplo: 192.168.1.10
- Tiene dos partes: la parte de RED (a qué red pertenece) y la parte de HOST (qué equipo es dentro de esa red).

## Qué indica la máscara
- La máscara dice cuántos bits son de red y cuántos son de host.
- Notación CIDR: el /24 significa que los primeros 24 bits son de red.
- /24 equivale a la máscara 255.255.255.0

### Ejemplo: 192.168.1.10/24
- Red: 192.168.1.0
- Hosts usables: 192.168.1.1 a 192.168.1.254 (254 equipos)
- Broadcast: 192.168.1.255 (sirve para enviar a todos los de la red)
- Fórmula de hosts usables: 2^(bits de host) - 2. Con /24 hay 8 bits de host, así que 2^8 - 2 = 254

### Máscaras comunes
- /8 = 255.0.0.0 (unos 16 millones de hosts)
- /16 = 255.255.0.0 (65.534 hosts)
- /24 = 255.255.255.0 (254 hosts)
- /30 = 255.255.255.252 (2 hosts, típico en enlaces entre routers)

## Rangos privados (RFC 1918)
- 10.0.0.0/8, que va de 10.0.0.0 a 10.255.255.255
- 172.16.0.0/12, que va de 172.16.0.0 a 172.31.255.255
- 192.168.0.0/16, que va de 192.168.0.0 a 192.168.255.255
- Estas IP no salen a Internet; se usan dentro de casas y empresas.
- Otras especiales: 127.0.0.1 es localhost (el propio equipo) y 169.254.x.x (APIPA) aparece cuando el equipo no obtuvo IP por DHCP.

## Qué hace NAT
- NAT (Network Address Translation) traduce las IP privadas a una IP pública.
- El router de mi casa tiene UNA IP pública que le da el ISP. Todos mis equipos (PC, celular) usan IP privadas 192.168.x.x.
- Cuando un equipo sale a Internet, el router cambia la IP privada de origen por la pública y anota en una tabla qué conexión es de quién (usando puertos). Esto se llama PAT o NAT overload.
- Cuando vuelve la respuesta, el router revisa la tabla y la entrega al equipo correcto.

### Por qué existe
- Las IPv4 públicas se agotaron (hay unos 4.300 millones en total).
- NAT permite que muchos equipos compartan una sola IP pública.

### Relevancia en seguridad
- Desde Internet no se puede llegar directo a un equipo interno si no hay una regla (port forwarding) que lo permita.
- En los logs de un SOC, la IP pública que ves puede representar a muchos usuarios detrás de un NAT.
