# Levantamiento de requerimientos

[Volver al indice](../README.md)

El levantamiento de requerimientos es el proceso mediante el cual se obtiene toda la información necesaria para comprender el problema que el software deberá resolver.

Su objetivo no es hablar de tecnologías, bases de datos o lenguajes de programación, sino entender las necesidades del cliente y transformarlas en requerimientos claros, completos y verificables.

En esta etapa aún no se desarrolla software. El trabajo consiste en escuchar, analizar, hacer preguntas y documentar la información obtenida.

---

# ¿Por qué es importante?

Un proyecto solamente puede ser exitoso si el equipo de desarrollo comprende exactamente qué espera el cliente.

Es común que un cliente llegue con una idea general como:

> "Necesito una aplicación para administrar mi negocio."

Sin embargo, esa frase no proporciona información suficiente para comenzar a desarrollar el sistema.

El levantamiento de requerimientos tiene como propósito transformar ideas generales en especificaciones concretas que sirvan como base para todo el proyecto.

Mientras mejor sea esta etapa, menor será la cantidad de cambios durante el desarrollo.

---

# El cliente conoce su negocio, no el software

Uno de los errores más frecuentes de los desarrolladores principiantes consiste en asumir que el cliente sabe exactamente qué sistema necesita.

En realidad, el cliente es experto en su negocio, pero no necesariamente en el desarrollo de software.

Por ello, el desarrollador debe actuar como un analista, haciendo preguntas que permitan comprender los procesos del negocio y descubrir necesidades que el propio cliente podría no haber considerado.

Por ejemplo, un cliente puede solicitar:

> "Quiero un sistema para registrar ventas."

El desarrollador debe profundizar con preguntas como:

- ¿Quiénes podrán registrar ventas?
- ¿Se manejarán distintos tipos de usuarios?
- ¿Se controlará el inventario?
- ¿Cómo se realizarán los pagos?
- ¿Se emitirán facturas?
- ¿Se podrán cancelar ventas?
- ¿Será posible generar reportes?

Cada respuesta ayudará a construir una visión más completa del sistema.

---

# ¿Cómo obtener los requerimientos?

Existen diversas técnicas para obtener información del cliente.

## Entrevistas

Consisten en realizar reuniones donde el cliente explica sus necesidades mientras el analista formula preguntas para comprender el funcionamiento del negocio.

Es la técnica más utilizada en proyectos pequeños y medianos.

---

## Observación

En algunos casos resulta útil observar cómo trabaja actualmente el cliente.

Esto permite identificar procesos que el cliente podría olvidar mencionar durante una entrevista.

---

## Cuestionarios

Cuando existen muchos usuarios involucrados, pueden utilizarse formularios para recopilar información de manera estructurada.

---

## Revisión de documentación

Algunas organizaciones ya cuentan con manuales, formatos, reglamentos o procedimientos documentados.

Estos documentos pueden proporcionar información valiosa sobre el funcionamiento del negocio.

---

## Prototipos

Consiste en mostrar al cliente un diseño preliminar del sistema para validar si la solución propuesta cumple con sus expectativas.

Muchas veces el cliente comprende mejor una interfaz que una descripción escrita.

---

# Características de un buen requerimiento

Un requerimiento debe cumplir, en la medida de lo posible, con las siguientes características:

- Claro.
- Específico.
- Comprensible.
- Medible.
- Consistente.
- Alcanzable.
- Verificable.

Por ejemplo:

❌ **Mal requerimiento**

> El sistema debe ser rápido.

¿Qué significa "rápido"?

No existe una forma objetiva de comprobarlo.

✔ **Buen requerimiento**

> El sistema deberá mostrar los resultados de una búsqueda en un tiempo inferior a dos segundos bajo condiciones normales de operación.

Este requerimiento puede medirse y verificarse.

---

# Tipos de requerimientos

Generalmente los requerimientos se clasifican en dos grandes categorías.

## Requerimientos funcionales

Describen las funciones que deberá realizar el sistema.

En otras palabras, indican **qué podrá hacer el software**.

Ejemplos:

- El usuario podrá iniciar sesión.
- El administrador podrá registrar productos.
- El sistema calculará automáticamente el total de una venta.
- El cliente podrá consultar el historial de pedidos.
- El sistema enviará un correo electrónico al finalizar una compra.

---

## Requerimientos no funcionales

Describen las características de calidad y restricciones del sistema.

No indican qué hace el software, sino **cómo debe comportarse**.

Ejemplos:

- El sistema deberá estar disponible las 24 horas del día.
- El tiempo de respuesta no deberá superar los dos segundos.
- La información deberá transmitirse mediante HTTPS.
- La aplicación deberá ser compatible con dispositivos móviles.
- Las contraseñas deberán almacenarse utilizando algoritmos de cifrado seguros.

---

# Errores comunes durante el levantamiento de requerimientos

- Asumir información sin preguntarla.
- No documentar las respuestas del cliente.
- Utilizar términos ambiguos.
- Hablar inmediatamente de tecnologías.
- Aceptar cambios sin registrarlos.
- Pensar en la implementación antes de comprender el problema.

---

# Buenas prácticas

Durante una reunión con el cliente es recomendable:

- Escuchar antes de proponer soluciones.
- Hacer preguntas abiertas.
- Confirmar que la información fue comprendida correctamente.
- Documentar cada requerimiento.
- Evitar términos técnicos innecesarios.
- Solicitar ejemplos de situaciones reales.
- Identificar claramente qué necesita el cliente y qué considera únicamente una idea futura.

---

# Conclusión

El levantamiento de requerimientos constituye el punto de partida de cualquier proyecto de software.

Una comprensión adecuada del problema permitirá diseñar mejores soluciones, realizar estimaciones más precisas y reducir considerablemente los cambios durante el desarrollo.

Una vez obtenidos los requerimientos, el siguiente paso consiste en organizarlos y documentarlos formalmente en un documento de requerimientos.

---
- [Volver al indice](../README.md)
- [Siguiente](03-documento-de-requerimientos.md)
