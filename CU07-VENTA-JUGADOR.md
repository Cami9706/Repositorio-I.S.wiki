### Seleccionar información de un club.
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Camilo Riaño - 18/10/2021 |
| Nombre | Venta Jugador.|
| Descripción | Consultar la información de los clubes, el club se selecciona dentro de una lista de 20 clubes registrados en la liga, consultar los jugadores del club seleccionado y mostrara la respectiva lista de jugadores; Posteriormente se debe seleccionar el jugador que será vendido, escoger el tipo de venta, ya sea por intercambio+Monto o por precio del mercado, y posteriormente seleccionar el club al cual será vendido dicho jugador.|
| Datos entrada| Club, Jugador |
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  | RQ05|
| Precondiciones  | Cargar la lista de los 20 clubes, cargar los datos de los jugadores|
| Postcondiciones | N/A|
| Mockup| ![VVentaJugador](https://user-images.githubusercontent.com/90293345/138160980-ee05ff13-b668-4c52-bc1e-1b210c3a25db.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Selecciona de la lista el club al cual pertenece el jugador que se quiere vender| 1.1 Validar selección |
| | 1.2 Validar que los datos estén seleccionados correctamente|
| | 1.3 Carga la información|
| 2. Selecciona jugador| 2.1 Validar selección |
| | 2.2 Validar que los datos estén seleccionados correctamente|
| | 2.3 Carga la información|
| 3. Selecciona Tipo de venta | 3.1 Validar selección |
| | 3.2 Validar que la selección este correctamente|
| | 3.3 Carga la información|
| 4. Selecciona Club al cual será transferido| 4.1 Validar selección |
| | 4.2 Validar que la selección este correctamente|
| | 4.3 Carga la información|
| 5. Hacer click sobre botón "TRANSFERIR"| 5.1 Validar que todos los campos esten seleccionados correctamente |
| | 5.2 Persistir la información, y devolver mensaje de éxito|
| | 5.3 Mostrar en pantalla el mensaje de éxito|
| | 5.4 Ingresar a la pantalla venta de jugador|

 


## Excepciones



[Volver a los casos de uso](CASOS-DE-USO)