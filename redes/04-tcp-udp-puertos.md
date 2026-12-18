# TCP, UDP y puertos

## La idea en una analogía

Imagina que tu computador es un **edificio de departamentos**:

- La **dirección IP** es la dirección del edificio (la calle y el número).
- El **puerto** es el número de departamento. Cada servicio "vive" en su propio departamento: la web en el 443, SSH en el 22, etc.
- Para mandar algo hay dos tipos de servicio de entrega: **TCP** y **UDP**.

## TCP: el courier con firma

TCP es como un courier que **exige firma**:

1. Antes de entregar, toca el timbre y confirma que alguien está (esto es el **handshake**).
2. Entrega los paquetes **numerados**, para que se armen en orden.
3. Si un paquete se pierde, **lo vuelve a enviar**.

Resultado: llega todo, completo y en orden, pero es más lento.

**Se usa cuando no puede faltar nada:** páginas web, correos, descargas de archivos y SSH.

### El handshake de 3 pasos

Es como una llamada telefónica:

1. **SYN:** "Hola, ¿me escuchas?" (el cliente pide conectarse).
2. **SYN-ACK:** "Sí, te escucho. ¿Y tú a mí?" (el servidor acepta).
3. **ACK:** "Sí, te escucho. Hablemos." (el cliente confirma).

Recién después de esos 3 pasos empiezan a viajar los datos.

**Fórmula para recordar:** SYN → SYN-ACK → ACK.

**Por qué importa en seguridad:** un ataque "SYN flood" manda miles de "Hola, ¿me escuchas?" sin terminar nunca el paso 3, y así satura al servidor, que queda esperando respuestas.

## UDP: el que lanza el diario

UDP es como el repartidor que **lanza el diario al patio**:

- No toca el timbre ni pide firma.
- No revisa si llegó ni lo vuelve a lanzar.

Resultado: es muy rápido, pero puede perderse algo.

**Se usa cuando importa más la velocidad que la perfección:** videollamadas, streaming, juegos en línea y consultas DNS. Si en una videollamada se pierde un pedacito, la llamada sigue igual: no tiene sentido detenerse a reenviarlo.

## Cómo decidir: TCP o UDP

Hazte una pregunta: **¿es grave si se pierde un pedacito?**

- **Sí, es grave** (un archivo, una página, una contraseña) → **TCP**.
- **No tanto, importa la rapidez** (voz, video, juegos) → **UDP**.

## Los puertos más importantes

Los puertos van del 0 al 65.535. Los primeros 1.024 son los "conocidos", reservados para servicios estándar.

### Acceso remoto
- **22 – SSH:** terminal remota **cifrada**. Es la forma segura.
- **23 – Telnet:** terminal remota **sin cifrar**. Insegura, se reemplaza por SSH.
- **3389 – RDP:** escritorio remoto de Windows.

### Web
- **80 – HTTP:** web **sin cifrar**.
- **443 – HTTPS:** web **cifrada** con TLS.

### Correo
- **25 – SMTP:** enviar correos entre servidores.
- **110 – POP3:** descargar correos (sin cifrar).
- **143 – IMAP:** leer correos desde el servidor (sin cifrar).
- **587 – SMTP con TLS:** enviar correos de forma segura.
- **993 – IMAPS:** IMAP cifrado.

### Transferencia de archivos
- **20 y 21 – FTP:** transferir archivos **sin cifrar** (21 = control, 20 = datos).
- **22 – SFTP:** transferir archivos cifrados, usando SSH.

### Servicios de red
- **53 – DNS:** traduce nombres (google.com) a IPs. Usa UDP para consultas normales y TCP para respuestas grandes.
- **67 y 68 – DHCP:** asigna IPs automáticamente (UDP).
- **123 – NTP:** sincroniza la hora (UDP).
- **161 – SNMP:** monitoreo de equipos de red (UDP).

### Windows y empresas
- **389 – LDAP:** consultar directorios como Active Directory (sin cifrar).
- **636 – LDAPS:** LDAP cifrado.
- **445 – SMB:** compartir archivos e impresoras en Windows. Muy atacado (WannaCry lo usó).
- **88 – Kerberos:** autenticación en Active Directory.

### Bases de datos
- **3306 – MySQL**
- **1433 – Microsoft SQL Server**

## El patrón que más preguntan en Security+

Muchos protocolos tienen una versión **insegura** y una **segura**. El examen suele preguntar cuál reemplaza a cuál:

- Telnet (23) → **SSH (22)**
- HTTP (80) → **HTTPS (443)**
- FTP (20/21) → **SFTP (22)** o FTPS (989/990)
- LDAP (389) → **LDAPS (636)**
- POP3 (110) → **POP3S (995)**
- IMAP (143) → **IMAPS (993)**

**Fórmula:** si una pregunta dice "reemplazar un protocolo inseguro", busca la versión que agrega cifrado (casi siempre termina en **S**: SSH, HTTPS, SFTP, LDAPS).

## Por qué importa en un SOC

- Si ves tráfico al puerto **23 (Telnet)** o **21 (FTP)**, hay contraseñas viajando sin cifrar.
- Si un equipo de un usuario normal se conecta al **445 (SMB)** de muchos otros equipos, puede ser malware moviéndose por la red.
- Si hay **RDP (3389)** abierto a Internet, es un blanco común de ataques de fuerza bruta.


# 04 - Puertos esenciales

Un puerto es solo un número que indica a qué servicio va el tráfico dentro de un equipo. Los números son una convención (los define IANA), no una diferencia técnica.

> Para Security+ lo importante es saber cada pareja: **protocolo inseguro → reemplazo seguro**.

---

## Transferencia de archivos y acceso remoto

### FTP (20/21)
- **Uso:** subir archivos, por ejemplo un sitio web al hosting con FileZilla. El 21 lleva comandos y login, el 20 los datos.
- **Problema:** todo viaja en texto plano; con Wireshark se ven usuario, clave y archivos.
- **Solución:** SFTP (22), que funciona dentro de SSH, o FTPS (989/990), que es FTP con TLS.

### SSH (22)
- **Uso:** administrar remotamente servidores y equipos de red, como entrar a mi VPS a reiniciar Nginx.
- **Problema:** SSH es seguro por sí mismo; el riesgo es configurarlo mal (login con contraseña y root permitido), porque bots prueban miles de claves por fuerza bruta.
- **Solución:** llaves SSH, desactivar el login de root (`PermitRootLogin no`) y fail2ban.

### Telnet (23)
- **Uso:** terminal remota antigua, por ejemplo para entrar a un router viejo. No transfiere archivos, envía comandos.
- **Problema:** todo va en texto plano, incluida la contraseña.
- **Solución:** SSH (22).

### RDP (3389)
- **Uso:** escritorio remoto de Windows, por ejemplo cuando soporte TI entra al PC de un usuario.
- **Problema:** abierto a internet es una de las entradas favoritas del ransomware.
- **Solución:** usarlo solo a través de VPN, con NLA y MFA.

---

## Correo

### SMTP (25 / 587 / 465)
- **Uso:** protocolo estándar para enviar correo en todo internet (no solo Gmail).
  - **25:** un servidor de correo entrega a otro servidor.
  - **587:** un cliente o app envía correo con usuario y clave usando STARTTLS, que sube la conexión a TLS.
  - **465 (SMTPS):** cifrado desde el inicio.
- **Problema:** SMTP sin cifrar deja los correos legibles en tránsito.
- **Solución:** 587 con STARTTLS o 465.

### POP3 (110) e IMAP (143)
- **Uso:** POP3 descarga el correo al equipo y lo borra del servidor; IMAP lo deja en el servidor para verlo igual en el celular y en el PC.
- **Problema:** ambos envían las credenciales en texto plano.
- **Solución:** POP3S (995) e IMAPS (993).

---

## Web y nombres

### DNS (53)
- **Uso:** traduce nombres a IP, como cuando el navegador busca la IP de google.com.
- **Problema:** se puede envenenar la caché (spoofing) y cualquiera ve mis consultas.
- **Solución:** DNSSEC firma las respuestas; DoH (443) o DoT (853) cifran la consulta.

### HTTP (80) y HTTPS (443)
- **Uso:** HTTP es la web sin cifrar; HTTPS es la web con TLS.
- **Problema:** en HTTP, formularios y cookies se pueden interceptar (man-in-the-middle). En HTTPS lo vulnerable son las versiones antiguas: SSL y TLS 1.0/1.1.
- **Solución:** HTTPS con HSTS (obliga al navegador a usar siempre HTTPS) y solo TLS 1.2 o 1.3.

---

## Redes corporativas

### SNMP (161/162)
- **Uso:** monitorear equipos de red, por ejemplo Zabbix leyendo la CPU de un switch. El 162 recibe las alertas (traps).
- **Problema:** v1 y v2c envían la community string en texto plano.
- **Solución:** SNMPv3, que agrega autenticación y cifrado.

### LDAP (389)
- **Uso:** consultar directorios como Active Directory, por ejemplo cuando una app valida a un empleado.
- **Problema:** las credenciales viajan en texto plano.
- **Solución:** LDAPS (636).

### SMB (445)
- **Uso:** carpetas e impresoras compartidas en Windows.
- **Problema:** SMBv1 fue explotado por EternalBlue en WannaCry.
- **Solución:** SMBv3 con cifrado y nunca exponer el 445 a internet.

---

## Idea clave

Casi todos los inseguros fallan por lo mismo: **envían credenciales en texto plano**. La solución casi siempre es la versión del mismo protocolo con TLS o SSH, y no exponer a internet los servicios internos (SMB, RDP, bases de datos).
