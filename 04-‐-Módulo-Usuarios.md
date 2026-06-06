# 04 - Módulo Usuarios

En esta sección se presentan las evidencias relacionadas con el módulo de usuarios del Sistema de Reservas de Salas.

Este módulo permite gestionar los usuarios internos del sistema mediante operaciones CRUD. Además, permite aplicar eliminación lógica, cambiando el estado del usuario a `inactivo` sin eliminarlo físicamente de la base de datos.

---

## Funcionalidades del módulo

El módulo de usuarios permite realizar las siguientes acciones:

- Listar usuarios registrados.
- Crear nuevos usuarios.
- Editar datos de usuarios existentes.
- Desactivar usuarios mediante eliminación lógica.
- Visualizar usuarios inactivos.

---

## Evidencia 1: Listado de usuarios

### Descripción

Se accede al módulo de usuarios desde el frontend. El sistema muestra una tabla con los usuarios registrados, incluyendo nombre, correo, rol, estado y acciones disponibles.

### Resultado esperado

- Página de usuarios carga correctamente.
- Se visualizan usuarios registrados.
- Se muestran roles y estados.
- Se encuentran disponibles las acciones de editar y eliminar.

### Imagen

<img width="1176" height="286" alt="image" src="https://github.com/user-attachments/assets/87fe2909-2ad0-41f6-b791-384889c74007" />


```txt
<img width="1128" height="560" alt="image" src="https://github.com/user-attachments/assets/89eed1e2-9292-48bc-a70c-2a52e59e00af" />


```

---

## Evidencia 2: Creación de usuario

### Descripción

Se crea un nuevo usuario desde el formulario del frontend. Para esta prueba se utiliza un usuario de ejemplo, ingresando nombre, correo, contraseña y rol.

Datos utilizados en la prueba:

```txt
Nombre: Usuario Examen
Correo: examen@reservas.cl
Contraseña: examen123
Rol: usuario
```

### Resultado esperado

- El formulario permite ingresar los datos del usuario.
- El sistema crea el usuario correctamente.
- El nuevo usuario aparece en el listado.
- El estado inicial del usuario es `activo`.

### Imagen

<img width="1186" height="88" alt="image" src="https://github.com/user-attachments/assets/18fe77b3-0759-4df9-88f3-87cb81b9a8be" />


```txt

```

---

## Evidencia 3: Edición de usuario

### Descripción

Se edita el usuario creado anteriormente. El sistema permite modificar sus datos y actualizar la información en el listado.

Dato modificado en la prueba:

```txt
Nombre actualizado: Usuario Examen Editado
```

### Resultado esperado

- El sistema permite cargar los datos del usuario seleccionado.
- Se actualiza correctamente el registro.
- El cambio se refleja en la tabla de usuarios.



---

## Evidencia 4: Eliminación lógica de usuario

### Descripción

Se elimina el usuario de prueba desde el frontend. El sistema no borra físicamente el registro, sino que cambia su estado a `inactivo`.

Esta acción permite mantener trazabilidad de los usuarios registrados y evita la pérdida definitiva de información.

### Resultado esperado

- El usuario cambia de estado `activo` a `inactivo`.
- El usuario deja de formar parte del listado principal de usuarios activos.
- El registro se mantiene disponible para consulta posterior.

### Imagen


```txt
<img width="1168" height="71" alt="image" src="https://github.com/user-attachments/assets/66f3b679-89a0-4ca8-97ae-3efbc4e8a643" />

```

---

## Evidencia 5: Usuarios inactivos

### Descripción

Se accede al módulo de usuarios inactivos. En esta vista se muestra el usuario desactivado mediante eliminación lógica.

### Resultado esperado

- Página de usuarios inactivos carga correctamente.
- Se visualiza el usuario desactivado.
- El estado del usuario aparece como `inactivo`.

### Imagen



```txt
<img width="1160" height="421" alt="image" src="https://github.com/user-attachments/assets/5c74be3a-8749-4554-afb9-0eeedd96e165" />

```

---

## Importancia del módulo de usuarios

El módulo de usuarios permite administrar los accesos internos del sistema.  
La implementación de roles, estados y eliminación lógica permite mantener un mejor control de los usuarios registrados.

La eliminación lógica es importante porque conserva el historial del registro sin eliminarlo definitivamente de la base de datos.