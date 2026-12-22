# Linux: usuarios, permisos y procesos

## Usuarios

- Linux es **multiusuario**: cada persona o servicio tiene su propia cuenta.
- **root** es el superusuario: puede hacer cualquier cosa en el sistema.
- Los usuarios normales tienen permisos limitados. Es una aplicación del principio de **mínimo privilegio**.
- **sudo** permite ejecutar un comando puntual como root, sin iniciar sesión como root. Pide tu contraseña y queda registrado.
- Los usuarios se agrupan en **grupos**, para dar permisos a varios a la vez (por ejemplo, el grupo `developers`).

### Archivos importantes
- `/etc/passwd`: lista de usuarios del sistema. La pueden leer todos.
- `/etc/shadow`: contraseñas cifradas (hashes). Solo root puede leerla.
- `/etc/group`: lista de grupos y sus miembros.

### Comandos útiles
- `whoami`: qué usuario soy.
- `id`: mi usuario y mis grupos.
- `sudo comando`: ejecutar algo como root.
- `su usuario`: cambiarse a otro usuario.
- `useradd` / `userdel`: crear o eliminar usuarios.
- `passwd`: cambiar contraseña.

## Permisos

Cada archivo o carpeta tiene permisos para **tres tipos de personas**:

1. **Dueño (u, user):** quien creó el archivo.
2. **Grupo (g, group):** los miembros del grupo del archivo.
3. **Otros (o, others):** todos los demás.

Y hay **tres permisos** posibles:

- **r (read):** leer el archivo o ver el contenido de la carpeta.
- **w (write):** modificar el archivo o crear y borrar dentro de la carpeta.
- **x (execute):** ejecutar el archivo como programa, o entrar a la carpeta.

### Cómo leer los permisos

Con `ls -l` se ve algo como `-rwxr-xr--`:

- El primer carácter indica el tipo: `-` es archivo y `d` es carpeta.
- Luego vienen 3 bloques de 3 letras: **dueño**, **grupo** y **otros**.
- En el ejemplo: el dueño tiene `rwx` (todo), el grupo tiene `r-x` (leer y ejecutar) y otros tienen `r--` (solo leer).
- Un guion `-` significa que ese permiso no está.

### Permisos con números (sumando)

Cada permiso vale un número:

- **r = 4**
- **w = 2**
- **x = 1**

Para cada tipo de persona se **suman** los permisos que tiene:

- rwx = 4 + 2 + 1 = **7**
- rw- = 4 + 2 = **6**
- r-x = 4 + 1 = **5**
- r-- = **4**
- --- = **0**

Se escriben 3 números seguidos: **dueño, grupo, otros**.

- **755** = dueño todo (7), grupo y otros leer y ejecutar (5). Típico de programas y carpetas.
- **644** = dueño leer y escribir (6), grupo y otros solo leer (4). Típico de archivos normales.
- **600** = solo el dueño lee y escribe. Típico de archivos privados, como claves SSH.
- **777** = todos pueden todo. **Peligroso**: casi nunca debería usarse.

### Comandos útiles
- `ls -l`: ver permisos.
- `chmod 644 archivo`: cambiar permisos con números.
- `chmod u+x archivo`: agregar ejecución al dueño (forma con letras).
- `chown usuario:grupo archivo`: cambiar dueño y grupo.

## Procesos

- Un **proceso** es un programa en ejecución.
- Cada proceso tiene un número único: el **PID** (Process ID).
- Cada proceso corre **como algún usuario**, y tiene los permisos de ese usuario.
- Los procesos tienen un "padre": el proceso que los inició. El primero de todos (PID 1) es `systemd` o `init`.
- Los **servicios** (o *daemons*) son procesos que corren en segundo plano, como un servidor web o SSH.

### Comandos útiles
- `ps aux`: lista todos los procesos.
- `top` o `htop`: procesos en tiempo real, con uso de CPU y memoria.
- `kill PID`: pedirle a un proceso que termine.
- `kill -9 PID`: forzar el cierre si no responde.
- `systemctl status servicio`: estado de un servicio (por ejemplo, `ssh`).
- `comando &`: ejecutar algo en segundo plano.

## Por qué importa en seguridad

- **Usuarios:** un atacante que entra como usuario normal busca **escalar privilegios** a root. Revisar quién tiene `sudo` es clave.
- **Permisos:** archivos con 777 o con permisos de escritura para "otros" son una puerta de entrada clásica. `/etc/shadow` legible por todos sería una falla grave.
- **Procesos:** en un SOC se buscan procesos extraños, procesos que corren como root sin motivo o procesos que se conectan a IPs desconocidas. Es una señal típica de malware.
- **Logs:** los inicios de sesión y el uso de `sudo` quedan registrados en `/var/log/auth.log` (Ubuntu/Debian).
