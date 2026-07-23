# Alcance del proyecto

[Volver al indice](../README.md)

Una vez que los requerimientos han sido obtenidos y documentados, el siguiente paso consiste en definir el alcance del proyecto.

El alcance establece de forma clara qué funcionalidades serán desarrolladas durante el proyecto y cuáles quedarán fuera de la versión actual.

Definir el alcance permite establecer límites para el proyecto y evita que el trabajo crezca de forma descontrolada conforme avanza el desarrollo.

---

# ¿Qué es el alcance del proyecto?

El alcance del proyecto es la descripción de todos los productos, funcionalidades y entregables que serán desarrollados durante una etapa o versión específica del proyecto.

También especifica aquello que **no forma parte del proyecto**, evitando interpretaciones incorrectas por parte del cliente o del equipo de desarrollo.

En otras palabras:

> El alcance define los límites del proyecto.

---

# ¿Por qué es importante definir el alcance?

Sin un alcance claramente establecido pueden aparecer problemas como:

- Solicitudes constantes de nuevas funcionalidades.
- Incremento del tiempo de desarrollo.
- Aumento de los costos.
- Retrasos en la entrega.
- Conflictos entre el cliente y el desarrollador.
- Dificultad para estimar tiempos de trabajo.

Definir el alcance ayuda a que todas las personas involucradas tengan las mismas expectativas sobre el resultado final.

---

# Requerimientos vs Alcance

Es común confundir ambos conceptos, pero representan cosas diferentes.

## Requerimientos

Representan todas las necesidades identificadas durante el análisis del proyecto.

Responden a la pregunta:

> ¿Qué necesita el cliente?

---

## Alcance

Representa únicamente aquello que será desarrollado durante una versión específica del proyecto.

Responde a la pregunta:

> ¿Qué construiremos?

No todos los requerimientos deben desarrollarse inmediatamente.

En muchos proyectos algunas funcionalidades se posponen para versiones futuras.

---

# Ejemplo

Durante una entrevista, un cliente solicita las siguientes funcionalidades para una tienda en línea:

- Registro de usuarios.
- Inicio de sesión.
- Catálogo de productos.
- Carrito de compras.
- Pagos en línea.
- Lista de deseos.
- Sistema de cupones.
- Programa de recompensas.
- Chat con vendedores.
- Recomendaciones mediante inteligencia artificial.

Todas estas solicitudes forman parte de los **requerimientos**.

Sin embargo, el equipo de desarrollo decide que la primera versión del sistema incluirá únicamente:

- Registro de usuarios.
- Inicio de sesión.
- Catálogo.
- Carrito de compras.
- Pagos en línea.

Las demás funcionalidades quedarán programadas para futuras versiones.

Eso constituye el **alcance de la versión 1.0**.

---

# ¿Qué debe incluir el documento de alcance?

Un documento de alcance puede contener los siguientes apartados.

## Objetivo del proyecto

Describe brevemente qué se pretende lograr.

Ejemplo:

> Desarrollar una aplicación web para administrar las ventas e inventario de una empresa agrícola.

---

## Funcionalidades incluidas

Lista todas las características que sí serán desarrolladas.

Ejemplo:

- Registro de usuarios.
- Gestión de productos.
- Control de inventario.
- Registro de ventas.
- Reportes básicos.

---

## Funcionalidades excluidas

Especifica claramente qué no será desarrollado.

Ejemplo:

- Aplicación móvil.
- Facturación electrónica.
- Integración con sistemas externos.
- Programa de recompensas.
- Chat en tiempo real.

Esta sección es tan importante como la anterior, ya que evita malos entendidos durante el desarrollo.

---

## Entregables

Describe qué recibirá el cliente al finalizar el proyecto.

Por ejemplo:

- Aplicación web.
- Código fuente.
- Base de datos.
- Manual de usuario.
- Manual técnico.
- Documentación de instalación.

---

## Restricciones

Indica las condiciones bajo las cuales deberá desarrollarse el proyecto.

Ejemplos:

- Utilizar React para el frontend.
- Utilizar MySQL como base de datos.
- Implementar autenticación mediante JWT.
- Finalizar el proyecto antes del 30 de noviembre.

---

# El crecimiento descontrolado del alcance

Uno de los problemas más comunes en el desarrollo de software es el llamado **crecimiento del alcance** (*Scope Creep*).

Ocurre cuando el cliente comienza a solicitar nuevas funcionalidades una vez iniciado el desarrollo.

Por ejemplo:

Semana 1

> "Solo necesito un sistema para registrar ventas."

Semana 3

> "También quiero controlar inventario."

Semana 5

> "Aprovechando, agrega un sistema de reportes."

Semana 6

> "Sería útil que enviara correos electrónicos."

Semana 8

> "¿Podemos hacer también una aplicación móvil?"

Cada cambio puede parecer pequeño de manera individual, pero en conjunto representan un incremento considerable en el tiempo y la complejidad del proyecto.

---

# ¿Cómo manejar cambios en el alcance?

Los cambios no deben rechazarse automáticamente.

Es normal que durante el desarrollo surjan nuevas necesidades.

Sin embargo, cada modificación debe seguir un proceso.

1. Registrar la nueva solicitud.
2. Analizar su impacto.
3. Estimar el tiempo adicional.
4. Evaluar si afecta el costo del proyecto.
5. Actualizar la documentación.
6. Obtener la aprobación del cliente antes de comenzar el desarrollo.

De esta manera el proyecto permanece organizado y todas las partes conocen las consecuencias de cada cambio.

---

# Buenas prácticas

Al definir el alcance es recomendable:

- Especificar claramente qué se desarrollará.
- Especificar también qué no se desarrollará.
- Evitar términos ambiguos.
- Mantener el alcance realista.
- Priorizar las funcionalidades más importantes.
- Actualizar el documento cuando existan cambios aprobados.

---

# Conclusión

Definir el alcance del proyecto es una de las actividades más importantes de la planeación.

Mientras los requerimientos describen todas las necesidades del cliente, el alcance establece cuáles de ellas serán implementadas en una versión determinada del sistema.

Un alcance bien definido permite estimar tiempos con mayor precisión, controlar los cambios durante el desarrollo y reducir significativamente los conflictos entre el cliente y el equipo de desarrollo.

Una vez definido el alcance, el siguiente paso consiste en dividir el proyecto en tareas más pequeñas que puedan planificarse, asignarse y estimarse de manera individual.

---

- [Volver al indice](../README.md)
- [Siguiente](05-descomposicion-de-tareas.md)
