# 02 - Autenticación JWT

En esta sección se presentan las evidencias relacionadas con la autenticación del sistema mediante JWT.  
El backend permite iniciar sesión con credenciales válidas y entrega un token que posteriormente se utiliza para acceder a rutas protegidas.

---

## Endpoint de inicio de sesión

El endpoint utilizado para iniciar sesión es:

```txt
POST /api/auth/login
```

Ejemplo de credenciales utilizadas para la prueba:

```json
{
  "email": "admin@reservas.cl",
  "password": "admin123"
}
```

Cuando las credenciales son correctas, el sistema responde con código `200 OK`, entrega un mensaje de inicio de sesión correcto y genera un token JWT.

---

## Evidencia 1: Login exitoso desde Swagger

### Descripción

Se prueba el endpoint `POST /api/auth/login` desde Swagger utilizando las credenciales del usuario administrador.  
El sistema responde correctamente con estado `ok`, mensaje de login correcto, datos del usuario autenticado y token JWT.

### Resultado esperado

- Código HTTP: `200 OK`.
- Mensaje: `Login correcto`.
- Usuario autenticado correctamente.
- Token JWT generado.

### Imagen

<img width="921" height="495" alt="image" src="https://github.com/user-attachments/assets/c9827468-4e31-46e9-9a2e-06f91394abc9" />


```txt


```

---

## Uso del token JWT en Swagger

Después de iniciar sesión, el token generado debe copiarse y pegarse en el botón **Authorize** de Swagger.

El token debe pegarse:

- Sin comillas.
- Sin la palabra `Bearer`.
- Solo el contenido del token.

Esto permite que Swagger pueda ejecutar rutas protegidas del backend.

---

## Evidencia 2: Swagger autorizado con token JWT

### Descripción

Se utiliza el botón **Authorize** de Swagger para registrar el token JWT obtenido en el login.  
Una vez autorizado, Swagger permite ejecutar los endpoints protegidos del sistema.

### Resultado esperado

- Token ingresado correctamente.
- Swagger muestra autorización activa.
- Las rutas protegidas pueden ser ejecutadas.

### Imagen

<img width="921" height="387" alt="image" src="https://github.com/user-attachments/assets/c31e9acd-5a9b-437d-8178-e6cd558d2a79" />


```txt
Aquí debe ir la captura donde Swagger muestra bearerAuth autorizado.
```

---

## Importancia de la autenticación JWT

La autenticación JWT permite proteger los endpoints del sistema, evitando que usuarios no autenticados puedan acceder a funcionalidades internas.

En este proyecto, el token se utiliza para validar el acceso a módulos como:

- Usuarios.
- Salas.
- Reservas.
- Consulta de disponibilidad.
- Cambio de estado de reservas.

Esta implementación mejora la seguridad del backend y permite controlar el acceso a las funcionalidades principales del sistema.