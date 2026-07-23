# Planificación del proyecto: Descomposición de tareas

[Volver al indice](../README.md)

Una vez definido el alcance del proyecto, el siguiente paso consiste en planificar el trabajo que será necesario realizar para completar cada una de las funcionalidades.

Para ello se utiliza una técnica conocida como **Descomposición de Tareas** o **Work Breakdown Structure (WBS)**.

Su objetivo es dividir un proyecto grande en actividades más pequeñas, organizadas y fáciles de administrar.

---

# ¿Qué es la descomposición de tareas?

La descomposición de tareas consiste en dividir un proyecto en partes cada vez más pequeñas hasta obtener actividades que puedan desarrollarse, asignarse y estimarse con facilidad.

En lugar de pensar en el proyecto como un único trabajo enorme, se divide en módulos, funcionalidades y finalmente en tareas individuales.

Mientras más pequeñas y específicas sean las tareas, más sencillo será administrar el proyecto.

---

# ¿Por qué dividir un proyecto?

Intentar desarrollar un proyecto completo sin una planificación previa suele provocar:

- Dificultad para estimar tiempos.
- Omisión de actividades importantes.
- Retrasos durante el desarrollo.
- Sobrecarga de trabajo.
- Falta de organización.

Dividir el proyecto permite visualizar claramente todo el trabajo que deberá realizarse.

---

# La jerarquía de un proyecto

Generalmente un proyecto puede dividirse en varios niveles.

```text
Proyecto

├── Módulo de autenticación
│   ├── Diseño del formulario
│   ├── Validación de datos
│   ├── Inicio de sesión
│   ├── Recuperación de contraseña
│   └── Cierre de sesión
│
├── Gestión de productos
│   ├── Registrar producto
│   ├── Editar producto
│   ├── Eliminar producto
│   └── Consultar productos
│
├── Inventario
│   ├── Registrar entradas
│   ├── Registrar salidas
│   └── Consultar existencias
│
└── Reportes
    ├── Reporte de ventas
    └── Reporte de inventario
```

Esta estructura permite comprender rápidamente cómo está organizado el proyecto.

---

# ¿Qué tan grande debe ser una tarea?

No existe una regla absoluta.

Sin embargo, una buena tarea debe cumplir las siguientes características:

- Tener un objetivo específico.
- Poder asignarse a una sola persona.
- Ser fácil de comprender.
- Poder completarse en un tiempo relativamente corto.
- Ser sencilla de estimar.

Por ejemplo:

❌ Mala tarea

> Desarrollar el sistema de ventas.

Es demasiado grande.

✔ Mejor división

- Diseñar formulario de ventas.
- Crear tabla de ventas.
- Crear API para registrar ventas.
- Validar productos disponibles.
- Actualizar inventario.
- Mostrar comprobante.

Ahora cada actividad puede estimarse de manera independiente.

---

# Identificación de dependencias

No todas las tareas pueden comenzar al mismo tiempo.

Algunas dependen de que otras hayan sido completadas.

Ejemplo:

```text
Diseñar base de datos
        │
        ▼
Crear tablas
        │
        ▼
Desarrollar API
        │
        ▼
Desarrollar interfaz
        │
        ▼
Realizar pruebas
```

Conocer estas dependencias ayuda a planificar correctamente el orden de ejecución.

---

# Priorización de tareas

Una vez divididas las actividades, es recomendable asignar una prioridad.

Una clasificación sencilla puede ser:

## Alta

Actividades indispensables para que el sistema funcione.

Ejemplos:

- Inicio de sesión.
- Base de datos.
- Registro de productos.

---

## Media

Funcionalidades importantes, pero que pueden desarrollarse después.

Ejemplos:

- Reportes.
- Búsquedas avanzadas.
- Exportación de datos.

---

## Baja

Mejoras o funcionalidades adicionales.

Ejemplos:

- Personalización del perfil.
- Temas visuales.
- Animaciones.

Esta priorización resulta especialmente útil cuando el tiempo o el presupuesto son limitados.

---

# Herramientas para organizar tareas

Las tareas pueden administrarse utilizando diferentes herramientas.

Algunas de las más utilizadas son:

- GitHub Projects.
- Trello.
- Jira.
- Notion.
- Microsoft Planner.
- Hojas de cálculo.

La herramienta utilizada es menos importante que mantener las tareas organizadas y actualizadas.

---

# Buenas prácticas

Al planificar un proyecto se recomienda:

- Dividir las tareas lo máximo posible.
- Evitar tareas demasiado grandes.
- Definir claramente el objetivo de cada actividad.
- Identificar dependencias.
- Asignar prioridades.
- Actualizar la planificación conforme avance el proyecto.

---

# Conclusión

La descomposición de tareas permite transformar un proyecto complejo en un conjunto de actividades pequeñas, organizadas y fáciles de administrar.

Una buena planificación facilita el seguimiento del avance del proyecto, reduce la posibilidad de olvidar actividades importantes y constituye la base para realizar estimaciones de tiempo confiables.

Una vez que las tareas han sido definidas, el siguiente paso consiste en estimar cuánto tiempo y esfuerzo requerirá completar cada una de ellas.

---

- [Volver al indice](../README.md)
- [Siguiente](06-estimacion-de-tiempos.md)