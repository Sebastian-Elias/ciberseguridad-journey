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


Puertos esenciales
Un puerto es solo un número que indica a qué servicio va el tráfico dentro de un equipo. Los números son una convención (los define IANA), no una diferencia técnica. Para Security+ lo importante es saber cada pareja: protocolo inseguro y su reemplazo seguro.

Transferencia de archivos y acceso remoto
FTP usa los puertos 20 y 21 (el 21 para comandos y login, el 20 para datos) y sirve para subir archivos, por ejemplo un sitio web al hosting con FileZilla. Su problema es que todo viaja en texto plano, así que con Wireshark se ven el usuario, la clave y los archivos. En su lugar uso SFTP (22), que funciona dentro de SSH, o FTPS (989/990), que es FTP con TLS.

SSH usa el puerto 22 y sirve para administrar remotamente servidores y equipos de red, como cuando entro a mi VPS a reiniciar Nginx. SSH es seguro por sí mismo; el riesgo está en configurarlo mal, permitiendo login con contraseña y con el usuario root, porque bots prueban miles de claves por fuerza bruta. Lo correcto es usar llaves SSH, desactivar el login de root y usar fail2ban.

Telnet usa el puerto 23 y es una terminal remota antigua, por ejemplo para entrar a un router viejo. No transfiere archivos: envía comandos, y todo, incluida la contraseña, va en texto plano. Se reemplaza por SSH (22).

RDP usa el puerto 3389 y es el escritorio remoto de Windows, por ejemplo cuando soporte TI entra al PC de un usuario. Dejarlo abierto a internet es una de las entradas favoritas del ransomware. Solo debe usarse a través de una VPN, con NLA y MFA.

Correo
SMTP es el protocolo estándar para enviar correo en todo internet, no solo en Gmail. El puerto 25 es para que un servidor de correo entregue a otro servidor, y el 587 es para que un cliente o una app envíe correo con usuario y clave usando STARTTLS, que sube la conexión a TLS. La otra opción segura es SMTPS (465), cifrado desde el inicio.

POP3 (110) descarga el correo al equipo y lo borra del servidor, e IMAP (143) lo deja en el servidor para verlo igual en el celular y en el PC. Ambos envían las credenciales en texto plano, así que se usan sus versiones con TLS: POP3S (995) e IMAPS (993).

Web y nombres
DNS usa el puerto 53 y traduce nombres a IP, como cuando el navegador busca la IP de google.com. Sin protección se puede envenenar la caché (spoofing) y cualquiera ve mis consultas. DNSSEC firma las respuestas, y DoH (443) o DoT (853) cifran la consulta.

HTTP usa el puerto 80 y es la web sin cifrar, por lo que formularios y cookies se pueden interceptar (man-in-the-middle). Se reemplaza por HTTPS (443) con HSTS, que obliga al navegador a usar siempre HTTPS. En HTTPS lo vulnerable son las versiones antiguas, SSL y TLS 1.0/1.1; lo correcto es TLS 1.2 o 1.3.

Redes corporativas
SNMP usa los puertos 161 y 162 (traps) y sirve para monitorear equipos de red, por ejemplo Zabbix leyendo la CPU de un switch. Las versiones 1 y 2c envían la community string en texto plano; SNMPv3 agrega autenticación y cifrado.

LDAP usa el puerto 389 y sirve para consultar directorios como Active Directory, por ejemplo cuando una app valida a un empleado. Las credenciales viajan en texto plano, así que se usa LDAPS (636).

SMB usa el puerto 445 para carpetas e impresoras compartidas en Windows. SMBv1 fue explotado por EternalBlue en WannaCry. Se usa SMBv3 con cifrado y el 445 nunca se expone a internet.

Idea clave
Casi todos los inseguros fallan por lo mismo: envían credenciales en texto plano. La solución casi siempre es la versión del mismo protocolo con TLS o SSH, y no exponer a internet los servicios internos (SMB, RDP, bases de datos).
