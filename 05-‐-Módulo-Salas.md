# 05 - Módulo Salas

En esta sección se presentan las evidencias relacionadas con el módulo de salas del Sistema de Reservas de Salas.

Este módulo permite administrar las salas disponibles para reserva mediante operaciones CRUD. Además, incorpora eliminación lógica, cambiando el estado de una sala a `no_disponible` en vez de eliminarla físicamente de la base de datos.

---

## Funcionalidades del módulo

El módulo de salas permite realizar las siguientes acciones:

- Listar salas registradas.
- Crear nuevas salas.
- Editar datos de salas existentes.
- Cambiar el estado de una sala.
- Desactivar salas mediante eliminación lógica.

---

## Evidencia 1: Listado de salas

### Descripción

Se accede al módulo de salas desde el frontend. El sistema muestra una tabla con las salas registradas, incluyendo nombre, capacidad, ubicación, estado y acciones disponibles.

### Resultado esperado

- Página de salas carga correctamente.
- Se visualizan las salas registradas.
- Se muestran estados como `disponible` y `no_disponible`.
- Se encuentran disponibles las acciones de editar y eliminar.

### Imagen

<img width="1196" height="295" alt="image" src="https://github.com/user-attachments/assets/5db4f736-05a5-407b-9d50-79e5f2c8f25d" />


```txt
<img width="1179" height="325" alt="image" src="https://github.com/user-attachments/assets/d548a496-f01c-4372-9143-d63e3c77291e" />

```

---

## Evidencia 2: Creación de sala

### Descripción

Se crea una nueva sala desde el formulario del frontend. Para esta prueba se ingresan datos de ejemplo, indicando nombre, capacidad, ubicación y estado.

Datos utilizados en la prueba:

```txt
Nombre: Sala Examen
Capacidad: 15
Ubicación: Tercer piso
Estado: disponible
```

### Resultado esperado

- El formulario permite ingresar los datos de la sala.
- El sistema crea la sala correctamente.
- La nueva sala aparece en el listado.
- El estado inicial de la sala es `disponible`.

### Imagen

<img width="1253" height="99" alt="image" src="https://github.com/user-attachments/assets/af09f2ab-e49d-4fbc-a854-80cae7ccb49e" />


```txt

```

---

## Evidencia 3: Edición de sala

### Descripción

Se edita la sala creada anteriormente. El sistema permite modificar los datos registrados y actualizar la información en el listado.

Dato modificado en la prueba:

```txt
Nombre actualizado: Sala Examen Editada
```

### Resultado esperado

- El sistema permite cargar los datos de la sala seleccionada.
- Se actualiza correctamente el registro.
- El cambio se refleja en la tabla de salas.

### Imagen

<img width="1253" height="99" alt="image" src="https://github.com/user-attachments/assets/0898bfb9-471a-4977-8c0f-81fa6ffb53f5" />

```txt


```

---

## Evidencia 4: Eliminación lógica de sala

### Descripción

Se elimina la sala de prueba desde el frontend. El sistema no borra físicamente el registro, sino que cambia su estado a `no_disponible`.

Esta acción permite mantener trazabilidad de las salas registradas y evita perder información histórica que podría estar relacionada con reservas.

### Resultado esperado

- La sala cambia de estado `disponible` a `no_disponible`.
- La sala permanece visible en el listado.
- No se elimina físicamente el registro desde la base de datos.

### Imagen

<img width="1253" height="99" alt="image" src="https://github.com/user-attachments/assets/dcb3e3b5-c594-4b05-ae36-27669e408d57" />


```txt
Aquí debe ir la captura donde Sala Examen Editada aparece con estado no_disponible.
```

---

## Importancia del módulo de salas

El módulo de salas permite administrar los espacios disponibles para reserva dentro del sistema.

La eliminación lógica mediante el estado `no_disponible` es importante porque evita borrar registros de forma permanente y permite mantener un historial ordenado de las salas registradas.

Además, el estado de la sala se relaciona directamente con el módulo de reservas, ya que una sala marcada como `no_disponible` no debe ser utilizada para nuevas reservas.