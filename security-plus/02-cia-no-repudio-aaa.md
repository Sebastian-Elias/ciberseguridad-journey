# 02 - Tríada CIA, no repudio, AAA y análisis de brechas (Security+ 1.2)

La seguridad busca proteger tres cosas de la información: que no la vea quien no debe, que no se altere y que esté disponible.

---

## Tríada CIA

Son tres objetivos. CIA son sus iniciales en inglés.

### Confidencialidad (Confidentiality)
- **Qué es:** solo accede quien está autorizado.
- **Cómo se protege:** cifrado, control de acceso, MFA.
- **Ejemplo de falla:** se filtra una base de datos de clientes.

### Integridad (Integrity)
- **Qué es:** los datos no cambian sin que se detecte.
- **Cómo se protege:** hash, firmas digitales, certificados.
- **Ejemplo de falla:** alguien modifica el monto de una transferencia.

### Disponibilidad (Availability)
- **Qué es:** los sistemas funcionan cuando se necesitan.
- **Cómo se protege:** redundancia, respaldos, parches.
- **Ejemplo de falla:** un ataque de denegación de servicio deja un sitio caído.

> Para recordarlo: ¿lo **vieron**, lo **cambiaron** o **no está**?

---

## No repudio (Non-repudiation)

- **Qué es:** el autor de una acción no puede negar que la hizo.
- **Cómo se logra:** firma digital, que combina hash y clave privada.
- **Hash solo:** prueba que el dato no cambió, pero no quién lo envió.
- **Firma digital:** prueba que no cambió y quién lo firmó.

---

## AAA

Primero hay una **identificación**: decir quién eres, por ejemplo con un usuario. Después viene AAA.

### Autenticación (Authentication)
- **Pregunta:** ¿eres quien dices ser?
- **Ejemplo:** contraseña más código MFA.

### Autorización (Authorization)
- **Pregunta:** ¿qué puedes hacer?
- **Ejemplo:** puedes leer una carpeta, pero no borrar archivos.

### Registro (Accounting)
- **Pregunta:** ¿qué hiciste?
- **Ejemplo:** hora de inicio de sesión, datos enviados y hora de salida.

### También se autentican los equipos
Un dispositivo puede demostrar quién es con un certificado firmado por una autoridad certificadora (CA) de confianza.

---

## Análisis de brechas (Gap analysis)

- **Qué es:** comparar cómo está la seguridad hoy con cómo debería estar.
- **Referencia:** un marco como NIST o ISO/IEC 27001, o uno propio.
- **Resultado:** lista de brechas y un plan para cerrarlas.

---

## Idea clave

- **CIA:** qué se protege.
- **AAA:** quién entra, qué puede hacer y qué hizo.
- **No repudio:** el autor no puede negarlo.
- **Análisis de brechas:** qué falta para llegar a la meta.
