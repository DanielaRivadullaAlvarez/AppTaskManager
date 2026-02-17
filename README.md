# AppTaskManager

Gestor de tareas simple y moderno hecho con React + TypeScript + Vite.  
Permite añadir, marcar como completadas y eliminar tareas. Muestra progreso en tiempo real con porcentaje y barra de progreso. Guarda el estado en `localStorage` para que tus tareas persistan entre sesiones.

**Cómo usar:**

- Escribe una tarea en el input y presiona **Enter** o haz clic en el botón **+**.
- Marca las tareas completadas con el checkbox.
- Elimina tareas con el icono de la papelera.

[Ver demo en Netlify](https://apptaskmanagervite.netlify.app)

## Funcionalidades

- Añadir, eliminar y marcar tareas como completadas.
- Barra de progreso con porcentaje completado.
- Persistencia de tareas usando `localStorage`.
- UI moderna con Shadcn/ui y Lucide-react.
- Validación del estado con Zod.

## Tecnologías

- React, TypeScript, Vite
- useReducer + useEffect
- Shadcn/ui, Lucide-react
- Zod para validación de datos
