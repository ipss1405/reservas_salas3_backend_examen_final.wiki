# 07 - Validaciones y errores

En esta sección se presentan las evidencias relacionadas con las validaciones y manejo de errores implementados en el Sistema de Reservas de Salas.

Estas validaciones permiten controlar que los datos ingresados sean correctos antes de crear o modificar registros. Además, ayudan a mantener la integridad de la información en la base de datos.

---

## Validaciones principales del sistema

El sistema incorpora validaciones en distintos módulos, especialmente en la gestión de reservas.

Las principales validaciones implementadas son:

- Validación de token JWT.
- Validación de campos obligatorios.
- Validación de existencia de usuario.
- Validación de existencia de sala.
- Validación de sala disponible.
- Validación de horario permitido entre `08:00` y `18:00`.
- Validación de hora de término mayor a hora de inicio.
- Validación de disponibilidad de sala.
- Validación para impedir reservas en fechas pasadas.
- Prevención de reservas solapadas.
- Manejo de errores con respuestas JSON.

---

## Evidencia 1: Fecha pasada

### Descripción

Se intenta verificar disponibilidad utilizando una fecha anterior a la fecha actual.  
El sistema bloquea la operación y muestra un mensaje de error indicando que no se pueden gestionar reservas en fechas pasadas.

Esta validación fue incorporada para evitar que se creen o consulten reservas en fechas antiguas.

### Resultado esperado

- El sistema no permite continuar con la operación.
- Se muestra mensaje de error.
- El backend responde con código `400 Bad Request`.
- No se crea ninguna reserva.

### Respuesta esperada desde backend

```json
{
  "estado": "error",
  "mensaje": "No se pueden gestionar reservas en fechas pasadas"
}
```

### Imagen

<img width="1005" height="448" alt="image" src="https://github.com/user-attachments/assets/c50b3e4b-da28-4284-9ec7-34d307b5e3da" />

<img width="1118" height="565" alt="image" src="https://github.com/user-attachments/assets/4ca95942-7248-4ba1-94bb-0b6b3466bb7b" />


```txt

```

---

## Evidencia 2: Horario fuera del rango permitido

### Descripción

Se intenta crear o consultar una reserva fuera del horario permitido por el sistema.  
El backend valida que las reservas solo puedan realizarse entre las `08:00` y las `18:00`.

Ejemplo de horario inválido:

```txt
Hora inicio: 19:00
Hora término: 20:00
```

### Resultado esperado

- El sistema rechaza la solicitud.
- El backend responde con código `400 Bad Request`.
- Se muestra un mensaje claro indicando el horario permitido.

### Respuesta esperada desde backend

```json
{
  "estado": "error",
  "mensaje": "Las reservas solo pueden realizarse entre 08:00 y 18:00"
}
```

### Imagen
<img width="921" height="408" alt="image" src="https://github.com/user-attachments/assets/b85becfb-1a0c-4de9-8543-6ef7f24e6383" />
<img width="973" height="472" alt="image" src="https://github.com/user-attachments/assets/df8ee52e-cbbb-487d-80f0-4c64960dc273" />



```txt

```

---

## Evidencia 3: Sala ocupada

### Descripción

Se intenta verificar o crear una reserva en una sala que ya tiene una reserva registrada en el mismo horario.

El sistema detecta el conflicto de horario y evita que se cree una reserva duplicada o solapada.

### Resultado esperado

- El sistema detecta que la sala no está disponible.
- No se permite crear la reserva.
- El backend responde con código `409 Conflict`.
- Se muestra un mensaje indicando que la sala no está disponible en ese horario.

### Respuesta esperada desde backend

```json
{
  "estado": "error",
  "mensaje": "La sala no está disponible en ese horario"
}
```

### Imagen
<img width="1130" height="569" alt="image" src="https://github.com/user-attachments/assets/a6274a10-8d49-4c8d-87a4-5f125f4ca450" />



```txt

```

---

## Evidencia 4: Token no proporcionado

### Descripción

Se intenta acceder a una ruta protegida sin enviar token JWT.  
El sistema bloquea el acceso porque las rutas internas requieren autenticación.

### Resultado esperado

- El sistema no permite acceder al recurso.
- El backend responde con código `401 Unauthorized`.
- Se muestra un mensaje indicando que el token no fue proporcionado.

### Respuesta esperada desde backend

```json
{
  "estado": "error",
  "mensaje": "Token no proporcionado"
}
```


```

---

## Evidencia 5: Campos obligatorios incompletos

### Descripción

Se intenta crear un registro sin enviar todos los campos obligatorios.  
El backend valida la información antes de procesar la solicitud.

En el caso de reservas, los campos obligatorios son:

- Usuario.
- Sala.
- Fecha.
- Hora de inicio.
- Hora de término.

### Resultado esperado

- El sistema rechaza la solicitud incompleta.
- El backend responde con código `400 Bad Request`.
- Se informa qué datos son obligatorios.

### Respuesta esperada desde backend

```json
{
  "estado": "error",
  "mensaje": "Usuario, sala, fecha, hora de inicio y hora de término son obligatorios"
}
```

### Imagen
<img width="959" height="414" alt="image" src="https://github.com/user-attachments/assets/ba99e098-2a98-4508-8aff-304163879555" />



```txt

```

---

## Importancia de las validaciones

Las validaciones permiten que el sistema sea más seguro, consistente y confiable.

Gracias a estas reglas, el backend evita:

- Reservas en fechas pasadas.
- Reservas fuera del horario permitido.
- Reservas duplicadas en una misma sala y horario.
- Acceso no autorizado a rutas protegidas.
- Creación de registros incompletos.
- Inconsistencias en la base de datos.

Estas validaciones demuestran que el sistema no solo realiza operaciones CRUD, sino que también aplica reglas de negocio antes de guardar o modificar información.