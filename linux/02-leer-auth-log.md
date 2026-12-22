# Cómo leer un auth.log

## Qué es

- `/var/log/auth.log` es el registro de **autenticación** de Linux (Ubuntu y Debian).
- Guarda inicios de sesión (exitosos y fallidos), uso de `sudo` y cambios de usuarios.
- Es uno de los primeros archivos que revisa un analista SOC cuando sospecha de un acceso no autorizado.

## Cómo se lee una línea

Ejemplo:
`Dec 22 14:22:03 ubuntu-lab sshd[2311]: Failed password for root from 203.0.113.45 port 52346 ssh2`

1. **Fecha y hora:** `Dec 22 14:22:03`
2. **Equipo:** `ubuntu-lab`
3. **Programa y su número de proceso:** `sshd[2311]` (el servicio SSH)
4. **Qué pasó:** `Failed password for root` (contraseña incorrecta para el usuario root)
5. **Desde dónde:** `from 203.0.113.45 port 52346` (la IP de origen)

## Ejemplo completo (ficticio)

~~~
Dec 22 08:01:12 ubuntu-lab sshd[1021]: Accepted password for sebastian from 192.168.1.20 port 50122 ssh2
Dec 22 08:01:12 ubuntu-lab sshd[1021]: pam_unix(sshd:session): session opened for user sebastian(uid=1000) by (uid=0)
Dec 22 08:03:40 ubuntu-lab sudo: sebastian : TTY=pts/0 ; PWD=/home/sebastian ; USER=root ; COMMAND=/usr/bin/apt update
Dec 22 14:22:01 ubuntu-lab sshd[2309]: Invalid user admin from 203.0.113.45 port 52340
Dec 22 14:22:01 ubuntu-lab sshd[2309]: Failed password for invalid user admin from 203.0.113.45 port 52340 ssh2
Dec 22 14:22:02 ubuntu-lab sshd[2310]: Invalid user test from 203.0.113.45 port 52343
Dec 22 14:22:02 ubuntu-lab sshd[2310]: Failed password for invalid user test from 203.0.113.45 port 52343 ssh2
Dec 22 14:22:03 ubuntu-lab sshd[2311]: Failed password for root from 203.0.113.45 port 52346 ssh2
Dec 22 14:22:04 ubuntu-lab sshd[2312]: Failed password for root from 203.0.113.45 port 52349 ssh2
Dec 22 14:22:05 ubuntu-lab sshd[2313]: Failed password for root from 203.0.113.45 port 52352 ssh2
Dec 22 14:22:07 ubuntu-lab sshd[2314]: Invalid user oracle from 203.0.113.45 port 52355
Dec 22 14:22:07 ubuntu-lab sshd[2314]: Failed password for invalid user oracle from 203.0.113.45 port 52355 ssh2
Dec 22 14:22:09 ubuntu-lab sshd[2315]: Failed password for backup from 203.0.113.45 port 52358 ssh2
Dec 22 14:22:15 ubuntu-lab sshd[2316]: Accepted password for backup from 203.0.113.45 port 52361 ssh2
Dec 22 14:22:15 ubuntu-lab sshd[2316]: pam_unix(sshd:session): session opened for user backup(uid=1001) by (uid=0)
Dec 22 14:23:02 ubuntu-lab sudo:   backup : user NOT in sudoers ; TTY=pts/1 ; PWD=/tmp ; USER=root ; COMMAND=/bin/bash
~~~

## Qué cuenta este log, paso a paso

1. **08:01 – Normal.** `sebastian` entra por SSH desde una IP interna (`192.168.1.20`) y usa `sudo` para actualizar. Es actividad legítima.
2. **14:22:01 a 14:22:09 – Fuerza bruta.** Una IP externa (`203.0.113.45`) prueba muchos usuarios en pocos segundos: `admin`, `test`, `root`, `oracle`, `backup`. "Invalid user" significa que ese usuario ni siquiera existe: el atacante está adivinando.
3. **14:22:15 – Compromiso.** Después de varios fallos, aparece `Accepted password for backup` desde la **misma IP atacante**. El atacante adivinó la contraseña del usuario `backup`.
4. **14:23:02 – Intento de escalar privilegios.** Ya adentro, intenta abrir una terminal de root con `sudo /bin/bash`, pero falla porque `backup` no está en sudoers.

## Las señales que hay que reconocer

- **Muchos "Failed password" desde una misma IP en pocos segundos** = fuerza bruta.
- **Muchos "Invalid user" con nombres típicos** (admin, test, oracle, guest) = el atacante está adivinando usuarios.
- **Un "Accepted password" desde la misma IP justo después de los fallos** = probable compromiso. Es la línea más grave del log.
- **"user NOT in sudoers"** = alguien intentó obtener privilegios de root sin permiso.
- **Logins a horas raras o desde IPs externas** en un servidor que normalmente usan solo internos = sospechoso.

## Qué haría un analista SOC

1. **Contener:** bloquear la IP `203.0.113.45` en el firewall y deshabilitar o cambiar la contraseña de `backup`.
2. **Investigar:** revisar qué hizo `backup` después de entrar (comandos, archivos, conexiones).
3. **Escalar:** informar al nivel 2, porque hubo acceso exitoso.
4. **Prevenir:** usar llaves SSH en vez de contraseñas, deshabilitar el login de root por SSH y usar `fail2ban`, que bloquea IPs tras varios intentos fallidos.

## Comandos útiles para revisar el log

- `sudo tail -n 50 /var/log/auth.log`: últimas 50 líneas.
- `sudo grep "Failed password" /var/log/auth.log`: solo intentos fallidos.
- `sudo grep "Accepted" /var/log/auth.log`: solo accesos exitosos.
- `sudo grep "203.0.113.45" /var/log/auth.log`: todo lo que hizo una IP.
- Si `auth.log` no existe (algunas versiones nuevas de Ubuntu usan solo el journal): `sudo journalctl -u ssh`.
