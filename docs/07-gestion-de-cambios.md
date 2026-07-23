# Gestión de cambios en los requerimientos

[Volver al indice](../README.md)

Ningún proyecto de software permanece exactamente igual desde su inicio hasta su finalización.

Conforme avanza el desarrollo, es común que surjan nuevas ideas, necesidades adicionales o cambios en los procesos del cliente.

Por esta razón, la gestión de cambios constituye una parte fundamental de la administración de cualquier proyecto de software.

Su objetivo no es impedir que existan cambios, sino administrarlos de manera organizada para evitar retrasos, sobrecostos y conflictos entre el cliente y el equipo de desarrollo.

---

# ¿Qué es un cambio de requerimiento?

Un cambio de requerimiento es cualquier modificación realizada sobre las especificaciones previamente definidas para el proyecto.

Algunos ejemplos son:

- Agregar una nueva funcionalidad.
- Eliminar una característica existente.
- Modificar el comportamiento de una función.
- Cambiar una regla de negocio.
- Incorporar nuevas restricciones técnicas.

Todo cambio puede afectar el tiempo, el costo y el alcance del proyecto.

---

# ¿Por qué ocurren los cambios?

Los cambios son completamente normales durante el desarrollo de software.

Algunas de las causas más frecuentes son:

- El cliente comprende mejor sus necesidades conforme observa avances.
- Cambian los procesos internos de la empresa.
- Se detectan errores en los requerimientos iniciales.
- Aparecen nuevas oportunidades de negocio.
- Cambian las leyes o regulaciones aplicables.
- Surgen limitaciones técnicas no previstas.

La existencia de cambios no significa que el proyecto haya sido mal planificado.

Sin embargo, sí requiere una adecuada administración.

---

# El riesgo de aceptar cambios sin analizarlos

Uno de los errores más comunes consiste en aceptar inmediatamente cualquier solicitud del cliente.

Por ejemplo:

Cliente:

> "Solo necesito agregar un pequeño botón."

Aunque el cambio parezca sencillo, puede implicar:

- Modificaciones en la interfaz.
- Cambios en la base de datos.
- Nuevas validaciones.
- Actualización de la API.
- Nuevas pruebas.
- Actualización de la documentación.

Lo que aparentemente era un cambio pequeño puede afectar varias partes del sistema.

---

# Proceso para gestionar un cambio

Cada solicitud debe seguir un procedimiento antes de comenzar su desarrollo.

## 1. Registrar la solicitud

Todo cambio debe documentarse.

Debe quedar registrado:

- Fecha.
- Persona que solicita el cambio.
- Descripción del cambio.
- Motivo.

---

## 2. Analizar el impacto

Antes de aceptar el cambio es necesario responder preguntas como:

- ¿Qué módulos serán modificados?
- ¿Qué requerimientos se verán afectados?
- ¿Será necesario cambiar la base de datos?
- ¿Será necesario modificar interfaces?
- ¿Afectará funcionalidades existentes?

Este análisis permite comprender el verdadero alcance del cambio.

---

## 3. Estimar el esfuerzo

Una vez analizado el impacto, debe estimarse:

- Tiempo adicional.
- Recursos necesarios.
- Riesgos asociados.
- Posible incremento en el costo.

En esta etapa pueden reutilizarse las técnicas de estimación estudiadas anteriormente.

---

## 4. Actualizar la documentación

Si el cambio es aprobado, deben actualizarse los documentos correspondientes.

Por ejemplo:

- Documento de requerimientos.
- Alcance del proyecto.
- Planificación de tareas.
- Estimaciones de tiempo.
- Diagramas.
- Manuales.

La documentación siempre debe reflejar el estado actual del proyecto.

---

## 5. Obtener la aprobación

Antes de comenzar el desarrollo, el cliente debe conocer las consecuencias del cambio.

Esto incluye:

- Tiempo adicional.
- Cambios en la fecha de entrega.
- Posibles costos adicionales.
- Funcionalidades afectadas.

Una vez aprobado, el cambio puede incorporarse oficialmente al proyecto.

---

# Control de versiones del documento

Es recomendable mantener un historial de modificaciones.

Por ejemplo:

| Versión | Fecha | Descripción |
|---------:|:------|:------------|
| 1.0 | 10/08/2026 | Documento inicial |
| 1.1 | 15/08/2026 | Se agregó módulo de reportes |
| 1.2 | 22/08/2026 | Se modificó el proceso de autenticación |

Este historial facilita conocer la evolución del proyecto.

---

# Scope Creep

Uno de los mayores riesgos durante el desarrollo es el **crecimiento descontrolado del alcance** (*Scope Creep*).

Sucede cuando el proyecto incorpora cambios de manera continua sin ajustar:

- El tiempo.
- El presupuesto.
- La planificación.
- Los recursos.

Como consecuencia:

- Las fechas de entrega dejan de cumplirse.
- El proyecto se vuelve difícil de administrar.
- El costo aumenta.
- Disminuye la calidad del software.

Evitar el *Scope Creep* requiere documentar y evaluar cada cambio antes de implementarlo.

---

# Buenas prácticas

Para administrar correctamente los cambios se recomienda:

- Documentar todas las solicitudes.
- Analizar el impacto antes de aprobarlas.
- Actualizar la documentación del proyecto.
- Comunicar claramente las consecuencias del cambio.
- Registrar la aprobación del cliente.
- Mantener un historial de versiones.

---

# Un cambio no siempre es urgente

En algunos casos, una buena decisión consiste en no incorporar inmediatamente una nueva funcionalidad.

Si el cambio no es indispensable para cumplir los objetivos de la versión actual, puede programarse para una futura actualización.

Esto permite mantener estable el proyecto y cumplir las fechas de entrega establecidas.

---

# Conclusión

Los cambios forman parte natural del desarrollo de software.

Un proyecto exitoso no es aquel en el que nunca cambian los requerimientos, sino aquel que cuenta con un proceso organizado para evaluar, documentar y controlar cada modificación.

Gestionar adecuadamente los cambios permite conservar el control del alcance, mantener actualizada la documentación y ofrecer al cliente expectativas realistas sobre el tiempo, el costo y los resultados del proyecto.

Con ello concluye la etapa de planeación de un proyecto de software. Una planificación adecuada proporciona una base sólida para iniciar el desarrollo con objetivos claros, una organización definida y una visión compartida entre el cliente y el equipo de desarrollo.

---

- [Volver al indice](../README.md)