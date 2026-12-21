# Equipos de red y segmentación

## La analogía: una empresa en un edificio

Piensa en la red de una empresa como un **edificio de oficinas**:

- Cada **piso** es una red local.
- Los **pasillos** conectan las oficinas de un mismo piso.
- El **ascensor** lleva de un piso a otro y hacia la calle.
- El **guardia de la entrada** decide quién entra y quién sale.

Cada equipo de red cumple uno de esos papeles.

## Los equipos, uno por uno

### Hub (el megáfono)
- Repite todo lo que recibe a **todos** los equipos conectados.
- Es como gritar en el pasillo: todos escuchan, aunque el mensaje sea para uno solo.
- Trabaja en la **capa 1 (física)**.
- Es obsoleto e inseguro: cualquiera conectado puede escuchar el tráfico de los demás.

### Switch (el pasillo inteligente)
- Conecta los equipos de **una misma red local** (un mismo piso).
- Aprende qué equipo está en cada puerto usando la **dirección MAC**, y entrega cada mensaje **solo a quien corresponde**.
- Trabaja en la **capa 2 (enlace de datos)**.

### Router (el ascensor)
- Conecta **redes distintas** entre sí (un piso con otro, o la oficina con Internet).
- Decide el camino usando la **dirección IP**.
- Trabaja en la **capa 3 (red)**.
- El "router" de tu casa en realidad es un router, un switch, un punto de acceso y un firewall en una sola caja.

### Firewall (el guardia de la entrada)
- Revisa el tráfico y lo **permite o bloquea** según reglas.
- Una regla típica dice: "permitir HTTPS (443) desde Internet hacia el servidor web; bloquear todo lo demás".
- Un firewall de red clásico trabaja en las **capas 3 y 4** (IPs y puertos).
- Un **firewall de nueva generación (NGFW)** o un **WAF** llegan a la **capa 7**: entienden aplicaciones y ataques web.

### Punto de acceso, o AP (la antena del piso)
- Conecta los equipos **inalámbricos** (Wi-Fi) a la red con cable.
- Es la puerta de entrada más expuesta, porque la señal sale del edificio. Por eso debe usar cifrado fuerte (WPA3, o al menos WPA2).

## Fórmula para no confundirlos

- ¿Conecta equipos de la **misma red**? → **Switch** (capa 2, MAC).
- ¿Conecta **redes distintas**? → **Router** (capa 3, IP).
- ¿**Filtra** lo que pasa? → **Firewall** (capas 3-4, o 7 si es NGFW/WAF).
- ¿Da acceso **Wi-Fi**? → **Punto de acceso**.

## Segmentación: no poner todo en el mismo piso

**Segmentar** es dividir la red en partes separadas, para que si un atacante entra a una, no pueda llegar fácilmente al resto.

Analogía: un barco con compartimentos estancos. Si uno se inunda, el barco no se hunde.

### VLAN (pisos virtuales)
- Divide un mismo switch físico en **varias redes separadas**, como si fueran pisos distintos.
- Ejemplo: VLAN 10 para Finanzas, VLAN 20 para Invitados y VLAN 30 para Cámaras. Están en el mismo switch, pero no se ven entre sí.
- Para pasar de una VLAN a otra hay que pasar por un router o un firewall, y ahí se controla quién puede.

### DMZ (la recepción del edificio)
- Es una zona intermedia entre **Internet** y la **red interna**.
- Ahí van los servidores que deben ser visibles desde afuera: el sitio web, el correo, etc.
- Si un atacante compromete el servidor web, queda en la recepción y no llega directo a las oficinas internas.
- La red queda así: **Internet → firewall → DMZ → firewall → red interna**.

### VPN (el túnel privado)
- Crea un **túnel cifrado** a través de Internet.
- Sirve para que un trabajador remoto entre a la red de la empresa como si estuviera en la oficina, o para unir dos sucursales.
- Si alguien intercepta el tráfico, solo ve datos cifrados.

## Por qué importa en seguridad y en un SOC

- **Sin segmentación**, un solo equipo infectado puede llegar a toda la red. Así se propagó WannaCry por el puerto 445.
- Los **logs del firewall** son de las fuentes que más revisa un analista SOC: muestran conexiones permitidas y bloqueadas.
- Si un equipo de la red de **Invitados** intenta conectarse a la red de **Finanzas**, es una alerta, porque la segmentación debería impedirlo.
- Un servidor en la **DMZ** que empieza a conectarse hacia la red interna es una señal clásica de que fue comprometido.

## Ejercicio para hacerlo solo

Diseña en 5 líneas la red de una pyme con: 10 empleados, Wi-Fi para clientes, un sitio web propio y un contador que trabaja desde su casa.
Pista: piensa qué VLANs crearías, qué iría en la DMZ y dónde usarías VPN.
