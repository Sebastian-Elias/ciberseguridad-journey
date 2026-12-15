# Modelos OSI y TCP/IP

## Modelo OSI (7 capas)

### 7. Aplicación
- **Qué hace:** es la interfaz con las aplicaciones del usuario.
- **Ejemplos:** HTTP, HTTPS, DNS, SSH, SMTP, FTP.
- **Unidad de datos:** datos.

### 6. Presentación
- **Qué hace:** da formato, codifica, comprime y cifra los datos.
- **Ejemplos:** TLS/SSL, JPEG, ASCII, UTF-8.
- **Unidad de datos:** datos.

### 5. Sesión
- **Qué hace:** abre, mantiene y cierra las sesiones entre equipos.
- **Ejemplos:** RPC, NetBIOS.
- **Unidad de datos:** datos.

### 4. Transporte
- **Qué hace:** comunicación de extremo a extremo, con puertos y control de errores.
- **Ejemplos:** TCP, UDP.
- **Unidad de datos:** segmento (TCP) o datagrama (UDP).

### 3. Red
- **Qué hace:** direccionamiento lógico (IP) y enrutamiento entre redes.
- **Ejemplos:** IP, ICMP, router.
- **Unidad de datos:** paquete.

### 2. Enlace de datos
- **Qué hace:** entrega dentro de la misma red local usando direcciones MAC.
- **Ejemplos:** Ethernet, Wi-Fi (802.11), switch.
- **Unidad de datos:** trama.

### 1. Física
- **Qué hace:** transmite bits por el medio físico.
- **Ejemplos:** cable UTP, fibra óptica, ondas de radio, hub.
- **Unidad de datos:** bits.

**Truco para recordar de la 1 a la 7:** Fui En Ruta Transportando Sillas Para Ana
(Física, Enlace, Red, Transporte, Sesión, Presentación, Aplicación).

## Modelo TCP/IP (4 capas)

- **Aplicación** → equivale a las capas OSI 7, 6 y 5. Ejemplos: HTTP, DNS, SSH, TLS.
- **Transporte** → equivale a la capa OSI 4. Ejemplos: TCP, UDP.
- **Internet** → equivale a la capa OSI 3. Ejemplos: IP, ICMP.
- **Acceso a la red** → equivale a las capas OSI 2 y 1. Ejemplos: Ethernet, Wi-Fi, cables.

OSI es un modelo teórico de referencia. TCP/IP es el que se usa en la práctica en Internet.

## Encapsulación

Al **enviar**, los datos bajan por las capas y cada una agrega su encabezado (puertos en transporte, IPs en red, MACs en enlace).
Al **recibir**, los datos suben y cada capa lee y quita su encabezado (desencapsulación).
Por ejemplo, una petición HTTP viaja dentro de un segmento TCP, dentro de un paquete IP, dentro de una trama Ethernet.

## Por qué importa en seguridad

- Cada ataque y cada defensa ocurre en alguna capa. Un firewall de red filtra en las capas 3 y 4, un WAF en la capa 7, y el ARP spoofing ataca la capa 2.
- En un SOC, saber en qué capa está el problema acelera la investigación.
