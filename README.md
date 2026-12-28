# MineSafe Tracker: gestión de incidentes para minería

Aplicación web para registrar incidentes en operaciones mineras, seguir las acciones correctivas y conservar un historial de cambios.

> **Estado:** proyecto propio de aprendizaje, sin uso en producción. Este repositorio presenta el proyecto; el código fuente es privado.

## El problema

Cuando los incidentes se registran en planillas y mensajes sueltos, cuesta saber qué se corrigió, quién lo hizo y qué sectores tienen más riesgo.

## La solución

MineSafe reúne esa información en un solo sistema. Un incidente crítico no se puede cerrar mientras tenga tareas pendientes.

## Seguridad y trazabilidad

- **Acceso por roles:** Administrador, Seguridad e Higiene, Supervisor y Operario, cada uno con sus permisos.
- **Auditoría:** historial cronológico de los cambios.
- **Regla de cierre:** bloquea el cierre de incidentes críticos con tareas pendientes.
- **Validación:** controla los datos ingresados en los formularios.

## Funcionalidades

- Registro de incidentes, actos inseguros y condiciones inseguras
- Evidencias fotográficas y documentos
- Seguimiento de acciones correctivas
- Tablero con indicadores y gráficos
- Notificaciones internas
- Exportación de reportes en CSV
- Modo demo local, sin configuración externa

## Tecnologías

| Área | Herramientas |
|---|---|
| Aplicación | Next.js (App Router), React, TypeScript |
| Interfaz | Tailwind CSS, Recharts, Lucide React |
| Formularios y validación | React Hook Form, Zod |
| Datos | Almacenamiento local para la demo, Supabase opcional |

## Qué aprendí

- Modelar roles y permisos
- Traducir reglas de seguridad operativa a reglas del sistema
- Separar la aplicación de la forma en que se guardan los datos

## Próximos pasos

- Uso sin conexión
- Integración con mapas
- Avisos por WhatsApp o email
- Más métricas de seguridad e higiene

## Autor

Desarrollo individual de Ricardo Romero · [GitHub](https://github.com/ricarromero) · [LinkedIn](https://linkedin.com/in/ricardo-octavio-romero-896860263)
