# 03 - Zero Trust (Security+ 1.2)

Zero Trust significa no confiar en nadie solo por estar dentro de la red. Cada acceso se verifica.

> **Never trust, always verify:** nunca confíes, siempre verifica.

---

## Mi imagen mental: la oficina con guardia

Estar dentro del edificio no significa tener acceso libre a cualquier oficina, piso o área.

Voy a la oficina donde está el PEP y le digo: "Hola, viejo, necesito entrar a esta oficina". Él llama por radio a su central de control, donde está el Policy Engine, que recibe mis datos de identidad y decide si me deja entrar o no.

- **Si no cumplo con la política:** no me deja entrar.
- **Si la cumplo:** le pide al Policy Administrator que me genere e imprima una credencial nueva para colgármela en el cuello. Me la envían y el PEP me deja entrar.

La credencial es temporal y solo sirve para esa oficina. Si voy a otra puerta, el guardia vuelve a llamar por radio.

---

## Quién hace qué

### Policy Engine (PE)
- **Función:** decide.
- **En la analogía:** la central que permite, rechaza o anula el acceso.

### Policy Administrator (PA)
- **Función:** comunica la decisión al PEP y genera la credencial o token.
- **En la analogía:** quien imprime la credencial y avisa al guardia.

### Policy Enforcement Point (PEP)
- **Función:** aplica la decisión.
- **En la analogía:** el guardia que abre la puerta o no.

**Fórmula:** Engine decide → Administrator comunica → PEP aplica.

---

## Los dos planos

- **Plano de control (Control plane):** donde se decide. Aquí están el Policy Engine y el Policy Administrator.
- **Plano de datos (Data plane):** donde pasa el tráfico. Aquí está el PEP.

---

## Identidad adaptativa (Adaptive identity)

No se revisa solo quién eres, también el contexto:

- desde dónde te conectas;
- qué dispositivo usas;
- si tu comportamiento es normal.

**Ejemplo:** la misma clave usada desde otro país a las 3 a. m. puede exigir más verificación o ser rechazada.

---

## Ejemplo práctico

Un empleado conectado a la red de la oficina quiere entrar al servidor de sueldos. No puede entrar directo: primero debe cumplir la política de acceso de ese servidor.

## Idea clave

La ubicación en la red no da confianza. Cada acceso se pide, se evalúa y se puede anular.

## Recurso

- [Zero Trust, Professor Messer (SY0-701, 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/zero-trust-sy0-701/)
