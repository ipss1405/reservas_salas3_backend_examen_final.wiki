# Sistema de Reservas de Salas - Examen Final

Este Wiki documenta las evidencias funcionales del Sistema de Reservas de Salas desarrollado para el Examen Final de Desarrollo Backend.

El sistema está compuesto por:

- Backend API RESTful con Node.js, Express, Sequelize y MySQL.
- Documentación Swagger/OpenAPI.
- Autenticación JWT.
- Frontend desarrollado con React + Vite.
- Gestión de usuarios, salas y reservas.
- Validaciones de disponibilidad, horarios y fechas.

## Repositorio backend

El código fuente del backend se encuentra dentro de la carpeta:

`reservas_salas3_backend`

## Backend

Ruta local:

`http://localhost:3000`

Swagger:

`http://localhost:3000/api-docs`

## Frontend

Ruta local:

`http://localhost:5173`

## Funcionalidades principales

- Login con JWT.
- CRUD de usuarios.
- Eliminación lógica de usuarios.
- CRUD de salas.
- Eliminación lógica de salas.
- Gestión de reservas.
- Verificación de disponibilidad.
- Cambio de estado de reservas.
- Validación de horario permitido entre 08:00 y 18:00.
- Bloqueo de reservas en fechas pasadas.
- Prevención de reservas solapadas.
