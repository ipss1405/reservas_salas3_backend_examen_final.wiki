
# 01 - Backend y Swagger

En esta sección se presentan las evidencias relacionadas con la ejecución del backend y la documentación Swagger/OpenAPI del Sistema de Reservas de Salas.

El backend fue desarrollado con Node.js, Express, Sequelize ORM y MySQL. Su función principal es exponer una API RESTful para gestionar usuarios, salas y reservas.

---

## Ejecución del backend

Para levantar el servidor backend se utiliza el siguiente comando:

```bash
npm.cmd run dev
```

Al ejecutar el servidor correctamente, la terminal muestra la conexión con MySQL y la ruta local del backend:

```txt
Conexión a MySQL establecida correctamente
Servidor ejecutándose en http://localhost:3000
```

---

## Evidencia 1: Backend ejecutándose

### Descripción

Se ejecuta el backend desde la terminal de Visual Studio Code. El sistema confirma la conexión correcta con MySQL y deja disponible el servidor en el puerto 3000.

### Resultado esperado

- Conexión con MySQL correcta.
- Servidor ejecutándose en `http://localhost:3000`.
- Backend disponible para recibir solicitudes HTTP.

### Imagen

<img width="671" height="277" alt="image" src="https://github.com/user-attachments/assets/a3009a8d-5aaa-4ce0-8d37-ccdd76d6eb6b" />


Ejemplo de cómo debe quedar después de pegar la imagen:

<img width="629" height="282" alt="Backend ejecutándose" src="URL_DE_LA_IMAGEN" />

---

## Swagger / OpenAPI

La documentación Swagger/OpenAPI se encuentra disponible en la siguiente ruta local:

```txt
http://localhost:3000/api-docs
```

Swagger permite visualizar y probar los endpoints principales del sistema, incluyendo:

- Auth
- Usuarios
- Salas
- Reservas
- Disponibilidad de salas

---

## Evidencia 2: Swagger funcionando

### Descripción

Se visualiza la documentación Swagger/OpenAPI del sistema, actualizada con el título del Examen Final. Desde esta interfaz se pueden probar los endpoints del backend y revisar sus métodos HTTP, parámetros, respuestas y posibles errores.

### Resultado esperado

- Swagger carga correctamente.
- Se muestra el título `API Sistema de Reservas de Salas - Examen Final`.
- Se visualizan los módulos principales de la API.
- Los endpoints se encuentran disponibles para pruebas.

### Imagen

PEGAR PANTALLAZO AQUÍ: pantalla de Swagger mostrando el título `API Sistema de Reservas de Salas - Examen Final`.

Ejemplo de cómo debe quedar después de pegar la imagen:

<img width="1180" height="583" alt="Swagger Examen Final" src="URL_DE_LA_IMAGEN" />

---

## Importancia de Swagger en el proyecto

Swagger permite documentar la API de manera clara y ordenada. Gracias a esta herramienta, es posible revisar las rutas disponibles, los métodos HTTP utilizados, los parámetros requeridos y las respuestas JSON del backend.

Esto facilita la prueba del sistema y permite que otros usuarios o desarrolladores comprendan cómo consumir la API.