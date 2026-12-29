# Triage de puertos en Windows con PowerShell

Método para investigar un puerto en escucha y decidir si es esperable o si hay que escalarlo. Todos los comandos son de solo lectura.

> **puerto → proceso → servicio → ruta → firma → ¿autorizado?**

Utilicé como ejemplo el puerto 5900, asociado normalmente a VNC (control remoto). Los valores entre `< >` se reemplazan por los de cada caso.

---

## 1. Ver las conexiones

```powershell
Get-NetTCPConnection
```

### Estados

- **Listen:** un programa espera conexiones.
- **Established:** hay una conexión activa.
- **TimeWait:** la conexión ya se cerró y Windows la guarda un momento.
- **Bound:** el puerto está reservado, pero no escucha ni está conectado.

### Dirección local

- **`127.0.0.1` y `::1`:** solo se accede desde el mismo equipo.
- **`0.0.0.0` y `::`:** escucha en todas las interfaces; otros equipos podrían llegar si el firewall lo permite.

## 2. Puerto → proceso

```powershell
Get-Process -Id (Get-NetTCPConnection -LocalPort 5900).OwningProcess
```

El número de puerto es solo una pista. El proceso da mejor evidencia, aunque su nombre se puede imitar.

## 3. Proceso → servicio y ruta

```powershell
Get-CimInstance Win32_Service -Filter "ProcessId=<PID>" | Select-Object Name, State, StartMode, PathName
```

- **StartMode Auto:** arranca con Windows. Es normal en soporte remoto, pero también es una técnica de persistencia.
- **PathName:** `C:\Program Files` es lo esperable. `Temp`, `Downloads` o `AppData` merecen más revisión.

Si no devuelve nada, el proceso no es un servicio y la ruta se obtiene así:

```powershell
Get-Process -Id <PID> | Select-Object Name, Path
```

## 4. Ruta → firma digital

```powershell
Get-AuthenticodeSignature "<RUTA_DEL_EXE>" | Format-List Status, SignerCertificate
```

- **Valid:** el archivo no cambió desde que se firmó y Windows confía en el certificado.
- **Firmante:** debe coincidir con el fabricante del programa.
- **Certificado vencido con estado Valid:** es normal si se firmó con sello de tiempo mientras estaba vigente.
- **Vencido no es revocado:** un certificado revocado sí es una alerta.

La firma no dice quién instaló el programa ni si está autorizado.

## 5. ¿Está autorizado?

Las herramientas de control remoto, como VNC o AnyDesk, son legítimas, pero los atacantes también las usan para mantener el acceso. Por eso hay que confirmar con el área responsable:

- quién la instaló y para qué;
- si sigue siendo necesaria;
- quién puede conectarse, y si se usa VPN y MFA.

---

## Plantilla de cierre

> Puerto `<PUERTO>` en escucha, asociado a `<PROGRAMA>`, instalado como `<SERVICIO O APLICACIÓN>` en `<RUTA>`. Firma `<ESTADO>` de `<FABRICANTE>`. Conexiones activas al momento de la revisión: `<SÍ/NO>`. Pendiente: `<QUÉ FALTA CONFIRMAR>`.

---

## Idea clave

Que un programa sea legítimo no significa que esté autorizado. Un buen cierre separa **lo que se observó** de **lo que falta confirmar**.
