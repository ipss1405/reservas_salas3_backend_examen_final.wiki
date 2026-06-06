# 01 - Backend y Swagger

En esta sección se presentan las evidencias relacionadas con la ejecución del backend y la documentación Swagger/OpenAPI del Sistema de Reservas de Salas.

El backend fue desarrollado con Node.js, Express, Sequelize ORM y MySQL. Su función principal es exponer una API RESTful para gestionar usuarios, salas y reservas.

## Ejecución del backend

Para levantar el servidor backend se utiliza el siguiente comando:

```bash
npm.cmd run dev


<img width="629" height="282" alt="image" src="https://github.com/user-attachments/assets/e43a9d32-4474-431a-b73a-8931727615f2" />

Swagger / OpenAPI

La documentación Swagger/OpenAPI se encuentra disponible en la siguiente ruta local:

http://localhost:3000/api-docs

Swagger permite visualizar y probar los endpoints principales del sistema, incluyendo:

Auth
Usuarios
Salas
Reservas
Disponibilidad de salas
Evidencia: Swagger funcionando

Descripción:

Se visualiza la documentación Swagger/OpenAPI del sistema, actualizada con el título del Examen Final. Desde esta interfaz se pueden probar los endpoints del backend y revisar sus métodos HTTP, parámetros, respuestas y posibles errores.

Resultado esperado:

Swagger carga correctamente.
Se muestra el título API Sistema de Reservas de Salas - Examen Final.
Se visualizan los módulos principales de la API.
Los endpoints se encuentran disponibles para pruebas.

Imagen:

<img width="1180" height="583" alt="image" src="https://github.com/user-attachments/assets/bb587682-5a3f-43a8-8a05-80534d919011" />


Importancia de Swagger en el proyecto

Swagger permite documentar la API de manera clara y ordenada. Gracias a esta herramienta, es posible revisar las rutas disponibles, los métodos HTTP utilizados, los parámetros requeridos y las respuestas JSON del backend.

Esto facilita la prueba del sistema y permite que otros usuarios o desarrolladores comprendan cómo consumir la API.

