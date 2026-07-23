# Documento de requerimientos

[Volver al indice](../README.md)

Una vez que se han obtenido los requerimientos del cliente, el siguiente paso consiste en organizarlos dentro de un documento formal.

El documento de requerimientos es un registro escrito que describe de manera clara qué deberá hacer el sistema, cuáles son sus características y cuáles son los límites del proyecto.

Este documento sirve como punto de referencia durante todo el desarrollo y ayuda a evitar malentendidos entre el cliente y el equipo de desarrollo.

En otras palabras, representa el acuerdo técnico sobre lo que será construido.

---

# ¿Por qué documentar los requerimientos?

Confiar únicamente en conversaciones o mensajes puede ocasionar problemas durante el desarrollo.

Es común que, con el paso del tiempo, tanto el cliente como el desarrollador olviden algunos acuerdos o tengan interpretaciones diferentes sobre una misma funcionalidad.

Un documento de requerimientos permite:

- Tener un registro formal del proyecto.
- Evitar ambigüedades.
- Facilitar la comunicación entre todas las personas involucradas.
- Servir como base para la estimación de tiempos y costos.
- Definir claramente el alcance del proyecto.
- Reducir conflictos durante el desarrollo.

---

# Características de un buen documento

Un documento de requerimientos debe ser:

- Claro.
- Organizado.
- Fácil de leer.
- Completo.
- Consistente.
- Actualizable.

No es necesario que sea un documento de cientos de páginas.

En muchos proyectos pequeños y medianos basta con un documento de pocas páginas siempre que contenga toda la información importante.

---

# Estructura de un documento de requerimientos

Aunque cada organización utiliza sus propios formatos, una estructura sencilla puede contener los siguientes apartados.

---

# 1. Información general

Esta sección identifica el proyecto.

Debe incluir información como:

- Nombre del proyecto.
- Cliente.
- Responsable del documento.
- Fecha de elaboración.
- Versión del documento.

Ejemplo:

```text
Proyecto:
Sistema de Inventario AgroTech

Cliente:
AgroTech S.A.

Versión:
1.0

Fecha:
15 de agosto de 2026

Autor:
Juan Pérez
```

---

# 2. Descripción del proyecto

Aquí se explica de manera general cuál es el propósito del sistema.

Debe responder preguntas como:

- ¿Qué problema resolverá?
- ¿Para quién será desarrollado?
- ¿Cuál es su objetivo principal?

Ejemplo:

> El sistema permitirá administrar el inventario, las ventas y las compras de una empresa dedicada a la comercialización de productos agrícolas.

---

# 3. Objetivos

Se describen los objetivos que deberá cumplir el proyecto.

Ejemplo:

## Objetivo general

Desarrollar una aplicación web para administrar el inventario de la empresa.

## Objetivos específicos

- Registrar productos.
- Registrar proveedores.
- Controlar existencias.
- Registrar ventas.
- Generar reportes.

---

# 4. Actores o usuarios

En esta sección se identifican los diferentes tipos de usuarios que utilizarán el sistema.

Ejemplo:

- Administrador
- Empleado
- Cliente
- Supervisor

También puede describirse brevemente qué funciones realizará cada uno.

---

# 5. Requerimientos funcionales

Se enumeran todas las funciones que deberá realizar el sistema.

Es recomendable numerar cada requerimiento para facilitar su seguimiento.

Ejemplo:

**RF-01**

El administrador podrá iniciar sesión mediante correo electrónico y contraseña.

**RF-02**

El administrador podrá registrar nuevos productos.

**RF-03**

El sistema actualizará automáticamente el inventario después de cada venta.

---

# 6. Requerimientos no funcionales

Aquí se describen las características de calidad y restricciones del sistema.

Ejemplo:

**RNF-01**

La aplicación deberá ser compatible con los navegadores modernos.

**RNF-02**

El tiempo de respuesta no deberá superar los dos segundos.

**RNF-03**

Toda la comunicación deberá realizarse mediante HTTPS.

---

# 7. Restricciones

En ocasiones el proyecto debe cumplir ciertas condiciones impuestas por el cliente o por el entorno de trabajo.

Algunos ejemplos son:

- Utilizar una tecnología específica.
- Integrarse con un sistema existente.
- Ejecutarse únicamente en Windows.
- Cumplir con una fecha límite.
- Ajustarse a un presupuesto determinado.

---

# 8. Supuestos

Los supuestos son condiciones que se consideran verdaderas durante la planificación del proyecto.

Ejemplos:

- El cliente proporcionará toda la información necesaria.
- Los usuarios tendrán acceso a Internet.
- El servidor será proporcionado por el cliente.

Si alguno de estos supuestos deja de cumplirse, el proyecto puede requerir modificaciones.

---

# 9. Criterios de aceptación

Definen cuándo un requerimiento puede considerarse terminado.

Ejemplo:

**Requerimiento**

Registrar productos.

**Criterio de aceptación**

- El formulario valida los datos.
- El producto se almacena correctamente.
- El producto aparece en el listado.
- El usuario recibe un mensaje de confirmación.

Estos criterios permiten verificar objetivamente que una funcionalidad cumple con lo solicitado.

---

# 10. Anexos

Opcionalmente pueden incluirse:

- Bocetos de interfaces.
- Diagramas.
- Prototipos.
- Formularios.
- Imágenes.
- Glosario de términos.

Toda esta información ayuda a comprender mejor el proyecto.

---

# Recomendaciones

Al redactar un documento de requerimientos se recomienda:

- Escribir utilizando lenguaje claro.
- Evitar ambigüedades.
- Numerar todos los requerimientos.
- Mantener actualizado el documento.
- Registrar cualquier cambio realizado durante el proyecto.
- Compartir el documento con el cliente antes de iniciar el desarrollo.

---

# Conclusión

El documento de requerimientos constituye uno de los pilares de la planeación de un proyecto de software.

Más que un simple documento, representa el acuerdo entre el cliente y el equipo de desarrollo acerca de qué se construirá y bajo qué condiciones.

Una vez definido este documento, el siguiente paso consiste en delimitar el alcance del proyecto, es decir, establecer claramente qué funcionalidades formarán parte del desarrollo y cuáles quedarán fuera de la versión actual.

---
- [Volver al indice](../README.md)
- [Siguiente](04-alcance-del-proyecto.md)
