# 06 - Módulo Reservas

En esta sección se presentan las evidencias relacionadas con el módulo de reservas del Sistema de Reservas de Salas.

Este módulo permite gestionar reservas de salas, verificando previamente la disponibilidad según sala, fecha, hora de inicio y hora de término. Además, permite cambiar el estado de una reserva y cancelar registros mediante eliminación lógica.

---

## Funcionalidades del módulo

El módulo de reservas permite realizar las siguientes acciones:

- Listar reservas registradas.
- Seleccionar usuario y sala.
- Ingresar fecha, hora de inicio y hora de término.
- Verificar disponibilidad antes de crear una reserva.
- Crear reservas en estado `pendiente`.
- Cambiar estado de reserva a `confirmada`, `finalizada` o `cancelada`.
- Prevenir reservas en horarios ocupados.
- Validar reglas de horario y fecha.

---

## Evidencia 1: Listado de reservas

### Descripción

Se accede al módulo de reservas desde el frontend. El sistema muestra una tabla con las reservas registradas, indicando usuario, sala, fecha, hora de inicio, hora de término, estado, observación y acciones disponibles.

### Resultado esperado

- Página de reservas carga correctamente.
- Se visualizan reservas registradas.
- Se muestran los estados de cada reserva.
- Se encuentran disponibles acciones como confirmar, finalizar o cancelar.

### Imagen

<img width="1150" height="474" alt="image" src="https://github.com/user-attachments/assets/1edefce1-bb2c-468a-bb0d-c26d3022be20" />
<img width="1148" height="598" alt="image" src="https://github.com/user-attachments/assets/6fc71a38-08d6-4d82-8bfa-ddbb02412cfd" />


```txt

```

---

## Evidencia 2: Formulario de reserva

### Descripción

El formulario permite seleccionar un usuario, una sala, la fecha de reserva, hora de inicio, hora de término y una observación opcional.

Antes de crear una reserva, el sistema exige verificar la disponibilidad de la sala.

### Resultado esperado

- Formulario visible.
- Selector de usuario funcionando.
- Selector de sala funcionando.
- Campos de fecha y hora disponibles.
- Botón `Verificar disponibilidad` visible.
- Botón `Crear reserva` disponible según validación.



---

## Evidencia 3: Verificación de disponibilidad

### Descripción

Se verifica la disponibilidad de una sala antes de crear una reserva.  
Para esta prueba se selecciona una sala, una fecha futura y un horario disponible.

Datos utilizados en la prueba:

```txt
Usuario: Usuario Prueba
Sala: Sala Reuniones A
Fecha: 2026-06-20
Hora inicio: 12:00
Hora término: 13:00
Observación: Reserva de prueba examen final
```

### Resultado esperado

- El sistema consulta disponibilidad correctamente.
- La sala aparece como disponible.
- Se muestra el mensaje `La sala está disponible en ese horario`.
- El sistema permite continuar con la creación de la reserva.

### Imagen

<img width="1174" height="563" alt="image" src="https://github.com/user-attachments/assets/97855bd5-1e7c-4383-987d-dc3d308792d7" />


```txt

```

---

## Evidencia 4: Creación de reserva

### Descripción

Después de verificar la disponibilidad, se crea una nueva reserva desde el frontend.  
La reserva queda registrada inicialmente con estado `pendiente`.

### Resultado esperado

- La reserva se crea correctamente.
- La nueva reserva aparece en el listado.
- El estado inicial de la reserva es `pendiente`.
- Se registra usuario, sala, fecha, horario y observación.

### Imagen

<img width="1292" height="164" alt="image" src="https://github.com/user-attachments/assets/88f262d9-bb87-4a43-af8a-6d6e240369f4" />


```txt

```

---

## Evidencia 5: Cambio de estado de reserva

### Descripción

El sistema permite cambiar el estado de una reserva desde el frontend.  
Durante las pruebas se validaron cambios de estado como `confirmada`, `finalizada` y `cancelada`.

### Resultado esperado

- La reserva cambia correctamente de estado.
- El nuevo estado se refleja en el listado.
- El backend actualiza el registro mediante el endpoint correspondiente.

### Imagen

<img width="1137" height="166" alt="image" src="https://github.com/user-attachments/assets/dcd2718c-c5af-4df6-b420-c93898b1aead" />
<img width="1179" height="173" alt="image" src="https://github.com/user-attachments/assets/4f93be66-7c33-4c67-a385-00ff52940fd0" />
<img width="1144" height="153" alt="image" src="https://github.com/user-attachments/assets/b9c5800f-63ba-4d29-8fd8-b12942128d49" />


```txt

```

---

## Evidencia 6: Cancelación de reserva

### Descripción

El sistema permite cancelar una reserva sin eliminarla físicamente de la base de datos.  
La cancelación funciona como eliminación lógica, cambiando el estado de la reserva a `cancelada`.

### Resultado esperado

- La reserva cambia a estado `cancelada`.
- El registro permanece disponible en el listado.
- No se elimina físicamente la información de la reserva.


```

---

## Importancia del módulo de reservas

El módulo de reservas es una de las partes principales del sistema, ya que aplica reglas de negocio antes de registrar información.

La verificación de disponibilidad evita que una sala sea reservada dos veces en el mismo horario.  
Además, los estados de reserva permiten controlar el ciclo de vida de cada solicitud, desde su creación hasta su confirmación, finalización o cancelación.

Este módulo demuestra la conexión entre usuarios, salas y reservas, integrando frontend, backend y base de datos.