# 03 - Frontend Login y Dashboard

En esta sección se presentan las evidencias relacionadas con el acceso al sistema desde el frontend desarrollado con React + Vite.

El frontend permite iniciar sesión, visualizar el panel principal y navegar hacia los módulos principales del sistema: usuarios, usuarios inactivos, salas y reservas.

---

## Ejecución del frontend

Para levantar el frontend se utiliza el siguiente comando:

```bash
npm.cmd run dev
```

Al ejecutarse correctamente, Vite deja disponible la aplicación en la siguiente ruta local:

```txt
http://localhost:5173
```

---

## Evidencia 1: Frontend ejecutándose

### Descripción

Se ejecuta el frontend desde la terminal de Visual Studio Code. El sistema queda disponible en el puerto `5173`, permitiendo acceder a la interfaz web desde el navegador.

### Resultado esperado

- Frontend levantado correctamente.
- Aplicación disponible en `http://localhost:5173`.
- Interfaz de login visible.

### Imagen


<img width="1259" height="591" alt="image" src="https://github.com/user-attachments/assets/cb599e7c-3029-4374-a0df-42d80c887618" />


```txt
<img width="800" height="256" alt="image" src="https://github.com/user-attachments/assets/361b3a6d-708c-40f0-a00e-af444d21717f" />
```

---

## Pantalla de inicio de sesión

La pantalla de inicio de sesión permite ingresar al sistema con un usuario registrado en el backend.

Credenciales utilizadas para la prueba:

```txt
Correo: admin@reservas.cl
Contraseña: admin123
```

---

## Evidencia 2: Login frontend

### Descripción

Se visualiza la pantalla de inicio de sesión del sistema. El usuario administrador ingresa sus credenciales para acceder al panel principal.

### Resultado esperado

- Formulario de login visible.
- Campos de correo electrónico y contraseña disponibles.
- Botón para ingresar al sistema.
- Conexión con el backend para validar credenciales.

### Imagen

<img width="1172" height="647" alt="image" src="https://github.com/user-attachments/assets/0d481fb4-8a97-4e36-b3dd-31155f49bd9a" />


```txt

```

---

## Dashboard principal

Después de iniciar sesión correctamente, el sistema redirige al panel principal.  
Desde este panel se puede acceder a los módulos principales:

- Usuarios.
- Usuarios inactivos.
- Salas.
- Reservas.

---

## Evidencia 3: Dashboard principal

### Descripción

Se inicia sesión correctamente desde el frontend y se muestra el panel principal del sistema. El dashboard confirma que el usuario se encuentra autenticado y permite navegar hacia los módulos principales.

### Resultado esperado

- Inicio de sesión correcto.
- Usuario autenticado visible.
- Acceso a módulos del sistema.
- Navegación principal funcionando.

### Imagen



```txt


```
<img width="1200" height="597" alt="image" src="https://github.com/user-attachments/assets/87994475-c5d4-465a-937f-d39293463796" />
---

## Importancia del frontend en el sistema

El frontend permite comprobar que la API backend puede ser consumida desde una aplicación cliente real.  
Gracias a esta interfaz, es posible probar visualmente los flujos principales del sistema, como la gestión de usuarios, salas y reservas.

Esto demuestra que el backend no solo responde desde Swagger o Postman, sino que también permite la interacción desde una aplicación web conectada.