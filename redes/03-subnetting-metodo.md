# 03 - Subnetting: método de las cuadras

## La analogía
- La red es una calle con casas numeradas. La calle se divide en cuadras del mismo tamaño.
- Primera casa de la cuadra = dirección de RED (el letrero con el nombre de la cuadra).
- Última casa de la cuadra = BROADCAST (el altoparlante que le habla a todos).
- Casas del medio = HOSTS utilizables (los vecinos).

## Paso 1: en qué octeto se corta
- /25 a /30: se trabaja en el 4.º octeto (prefijo - 24)
- /17 a /24: se trabaja en el 3.er octeto (prefijo - 16)
- /9 a /16: se trabaja en el 2.º octeto (prefijo - 8)
- Los octetos ANTES del corte se copian tal cual.

## Paso 2: el salto (tamaño de la cuadra)
- Cuenta la lista 128, 64, 32, 16, 8, 4, 2, 1 tantas veces como bits te dio el paso 1.
- El último valor que cuentas es el SALTO.
- Ejemplo /27: 27 - 24 = 3, así que cuento 128, 64, 32. Salto = 32.
- Truco: la suma de esos valores es la máscara (128 + 64 + 32 = 224, o sea 255.255.255.224).

## Guía rápida de saltos
- /25 o /17 o /9 = 128
- /26 o /18 o /10 = 64
- /27 o /19 o /11 = 32
- /28 o /20 o /12 = 16
- /29 o /21 o /13 = 8
- /30 o /22 o /14 = 4

## Paso 3: la red
- Cuenta de salto en salto desde 0 (0, 32, 64, 96...).
- La red es el múltiplo justo debajo (o igual) a tu número en el octeto del corte.
- Los octetos DESPUÉS del corte van en 0.

## Paso 4: el broadcast
- Octeto del corte: red + salto - 1 (o sea, la siguiente cuadra menos 1).
- Los octetos DESPUÉS del corte van en 255.

## Paso 5: hosts
- Primer host = red + 1
- Último host = broadcast - 1
- Cantidad de hosts:
  - Corte en el 4.º octeto: salto - 2
  - Corte en el 3.º: salto x 256 - 2
  - Corte en el 2.º: salto x 256 x 256 - 2

## Ejemplo 1: 192.168.78.179/27
- Corte en el 4.º octeto, 3 bits, salto 32
- 179 cae entre 160 y 192
- Red: 192.168.78.160
- Primer host: 192.168.78.161
- Último host: 192.168.78.190
- Broadcast: 192.168.78.191
- Hosts: 32 - 2 = 30

## Ejemplo 2: 172.23.79.153/18
- Corte en el 3.er octeto, 2 bits, salto 64
- 79 cae entre 64 y 128
- Red: 172.23.64.0
- Primer host: 172.23.64.1
- Último host: 172.23.127.254
- Broadcast: 172.23.127.255
- Hosts: 64 x 256 - 2 = 16.382

## Ejemplo 3: 10.117.224.25/10
- Corte en el 2.º octeto, 2 bits, salto 64
- 117 cae entre 64 y 128
- Red: 10.64.0.0
- Broadcast: 10.127.255.255
- Hosts: 64 x 256 x 256 - 2 = 4.194.302
