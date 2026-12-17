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
