# MineSafe Tracker 🛠️🛡️

MineSafe Tracker es una aplicación web para el registro, gestión, auditoría y seguimiento de incidentes dentro de operaciones mineras.

El proyecto está pensado como una solución orientada a empresas mineras, áreas de Seguridad e Higiene, supervisores y operarios que necesitan registrar incidentes, controlar acciones correctivas y consultar indicadores de seguridad.

> Este repositorio funciona como presentación pública del proyecto.  
> El código fuente completo se mantiene en un repositorio privado por motivos de seguridad, configuración interna y protección del desarrollo.

## 📌 Problema

En muchas operaciones industriales o mineras, el registro de incidentes puede depender de planillas, mensajes informales o reportes dispersos.

Esto dificulta:

- La trazabilidad de incidentes
- El seguimiento de acciones correctivas
- La consulta de indicadores
- La auditoría de cambios
- La identificación de sectores con mayor riesgo

## 💡 Solución

MineSafe Tracker centraliza la gestión de incidentes en una aplicación web con roles, dashboard, reportes, auditoría y seguimiento de acciones correctivas.

El sistema permite que cada tipo de usuario acceda a funciones según su responsabilidad dentro de la operación.

## 🚀 Funcionalidades principales

- Autenticación basada en roles
- Registro de incidentes, actos inseguros y condiciones inseguras
- Gestión de evidencias fotográficas y documentos
- Dashboard con indicadores y gráficos
- Seguimiento de acciones correctivas
- Bloqueo de cierre para incidentes críticos con tareas pendientes
- Auditoría e historial cronológico de cambios
- Notificaciones internas
- Exportación de reportes en CSV
- Modo demo local sin configuración externa

## 🛠️ Stack tecnológico

- Next.js
- React
- TypeScript
- Tailwind CSS
- Supabase
- Recharts
- React Hook Form
- Zod
- Lucide React

## 🧱 Arquitectura general

El sistema está organizado con una arquitectura web moderna basada en Next.js App Router.

Cuenta con:

- Vistas protegidas para el panel principal
- Componentes reutilizables
- Tipado estricto con TypeScript
- Adaptador de persistencia dual
- Modo demo local
- Integración opcional con Supabase para producción

## 👥 Roles del sistema

- Administrador
- Seguridad e Higiene
- Supervisor
- Operario

Cada rol tiene permisos específicos para registrar, consultar, gestionar o auditar información.

## 📸 Capturas

Próximamente se agregarán capturas del sistema.

## 📚 Aprendizajes

Durante el desarrollo de este proyecto trabajé en:

- Modelado de roles y permisos
- Diseño de interfaces para sistemas empresariales
- Organización de componentes en Next.js
- Validación de formularios con TypeScript
- Visualización de datos con gráficos
- Diseño de reglas de negocio para flujos críticos
- Pensamiento de producto aplicado a una necesidad real del sector minero

## 🔒 Estado del código

El código fuente completo se mantiene en un repositorio privado.

Este repositorio público tiene como objetivo presentar el proyecto, su arquitectura, funcionalidades y alcance técnico.

## 🔮 Mejoras futuras

- Modo offline PWA
- Integración con mapas reales
- Notificaciones externas por WhatsApp o email
- Clasificación automática de riesgos con IA
- Panel avanzado de métricas HSE
