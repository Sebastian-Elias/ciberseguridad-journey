# 04 - Seguridad física y tecnologías de engaño (Security+ 1.2)

La seguridad física protege el lugar. Las tecnologías de engaño usan carnadas para descubrir al atacante.

---

## Seguridad física

Funciona por capas, de afuera hacia adentro.

### Bolardos (Bollards)
- **Función:** frenan vehículos, pero dejan pasar personas.

### Rejas e iluminación (Fencing, Lighting)
- **Función:** marcan el límite y quitan escondites.

### Vestíbulo de acceso (Access control vestibule)
- **Función:** dos puertas seguidas; normalmente la segunda no abre hasta que se cierra la primera.
- **Evita:** que alguien se cuele detrás de otra persona.

### Guardias y credenciales (Guards, Access badges)
- **Función:** verifican quién entra y dejan registro.

### Cámaras (Video surveillance)
- **Función:** graban lo que ocurre. Para generar una alerta, alguien debe mirar o un sistema debe analizar la imagen.

### Sensores (Sensors)
- **Infrarrojo:** detecta calor en movimiento.
- **Presión:** detecta peso o fuerza.
- **Microondas:** detecta movimiento en áreas amplias.
- **Ultrasónico:** detecta movimiento con ondas de sonido.

---

## Tailgating y piggybacking

- **Tailgating:** colarse detrás de alguien sin que lo note.
- **Piggybacking:** entrar con ayuda o consentimiento de quien tiene acceso.

**Ejemplo:** una persona sin credencial entra a la sala de servidores detrás de un empleado. El vestíbulo de acceso lo habría impedido (preventivo). Las cámaras y sensores solo lo habrían detectado (detectivos).

---

## Tecnologías de engaño

### Honeypot
- **Qué es:** un sistema falso para atraer y observar atacantes.
- **Analogía:** una casa de mentira para ver cómo actúa el ladrón.

### Honeynet
- **Qué es:** varios honeypots conectados en red.
- **Analogía:** un barrio completo de mentira.

### Honeyfile
- **Qué es:** un archivo falso y tentador que genera una alerta al abrirlo.
- **Ejemplo:** `contraseñas.xlsx`.

### Honeytoken
- **Qué es:** un dato falso y rastreable, como una credencial que nadie debería usar.
- **Uso:** si aparece en otro lugar, indica una filtración.

---

## Por qué sus alertas son confiables

Un inicio de sesión fallido es común y puede ser un error de escritura. En cambio, nadie tiene un motivo legítimo para abrir un honeyfile. Por eso genera pocos falsos positivos.

## Idea clave

Primero se intenta impedir el acceso, después detectarlo. El engaño ayuda a detectar a quien ya logró entrar.

## Recursos

- [Physical Security, Professor Messer (SY0-701, 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/physical-security-sy0-701/)
- [Deception and Disruption, Professor Messer (SY0-701, 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/deception-and-disruption-sy0-701/)
