# Caso 01: eventos 4625 generados por Chrome

**Fecha:** 22 de diciembre de 2026
**Fuente:** Visor de eventos de Windows → Registros de Windows → Seguridad
**Resultado:** falso positivo (probable)

## Qué se observó

- **179 eventos 4625** (inicio de sesión fallido) en el registro de seguridad, **24 de ellos en el mismo día**.
- Los eventos aparecen separados por minutos u horas, no en ráfagas.

## Datos clave del evento revisado

- **Event ID:** 4625, error al iniciar sesión.
- **Tipo de inicio de sesión:** 2 (interactivo, es decir, desde el propio equipo).
- **Cuenta:** la cuenta local del usuario del equipo (`EQUIPO\usuario`).
- **Proceso que lo generó:** `C:\Program Files\Google\Chrome\Application\chrome.exe`
- **Dirección de red de origen:** `-` (vacía, sin origen de red).
- **Proceso de inicio de sesión:** Advapi.
- **Estado:** `0xC000006E` (restricción de cuenta).

## Análisis

1. **¿Desde dónde vino?** La dirección de red está vacía y el tipo es 2, así que el intento se originó **dentro del mismo equipo**, no desde la red ni desde Internet.
2. **¿Quién lo generó?** `chrome.exe`, desde su ruta legítima en `Program Files`. No es un ejecutable en una carpeta rara como `Temp` o `AppData`.
3. **¿Por qué lo haría Chrome?** El código de Chromium, en su administrador de contraseñas, llama a la función de Windows `LogonUser` con una **contraseña vacía**. Así comprueba si la cuenta de Windows tiene contraseña antes de decidir si pedirla para mostrar las claves guardadas. Windows registra ese intento como un inicio de sesión fallido.
4. **¿Hay patrón de ataque?** No. Una fuerza bruta mostraría muchos intentos en segundos, contra varias cuentas o desde una IP externa. Aquí hay eventos espaciados, una sola cuenta y origen local.
5. **El código de estado:** `0xC000006E` significa "restricción de cuenta". Una contraseña simplemente equivocada suele dar `0xC000006A`. Es coherente con la prueba de contraseña vacía que hace Chrome.

## Conclusión

Falso positivo probable: los 4625 los genera Chrome al verificar la configuración de la cuenta local. Solo se revisó un evento en detalle, así que el mismo origen para los otros 178 es **probable, no confirmado**.

## Nota estilo SOC N1

> 4625 repetidos, tipo 2, generados por chrome.exe (ruta legítima) en el equipo local. Sin origen de red ni patrón de fuerza bruta. Clasificado como falso positivo. Pendiente: revisar una muestra de eventos de otros días para confirmar que todos tienen el mismo proceso de origen.

## Qué aprendí

- Un 4625 no es automáticamente un ataque: hay que mirar **tipo de inicio de sesión**, **proceso**, **origen de red** y **frecuencia**.
- El campo **"Nombre de proceso del autor de la llamada"** suele ser el que resuelve el caso.
- Códigos útiles: `0xC000006A` = contraseña incorrecta, `0xC0000064` = usuario no existe, `0xC000006E` = restricción de cuenta, `0xC0000234` = cuenta bloqueada.

## Referencia

- [Código de Chromium: password_manager_util_win.cc](https://chromium.googlesource.com/chromium/src/+/87cce52e1898d568f6aa5439e6183d96e7bbb914/chrome/browser/password_manager/password_manager_util_win.cc), función `CheckBlankPasswordWithPrefs`.
