### Modificar un jugador.
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Camilo Riaño - 29/09/2021 |
| Nombre | Modificar un jugador|
| Descripción | En esta caso se modificaran los datos que sean necesarios en la ficha técnica del jugador.|
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  | RQ01, RQU2, RQ03|
| Precondiciones  | El jugador a modificar debe estar almacenado en la base de datos |
| Postcondiciones | Los cambios realizados en la ficha técnica del jugador han sido guardados correctamente en la base de datos |
| Mockup| ![VModificarJugador](https://user-images.githubusercontent.com/90293345/135318904-d53efa43-e8b2-40ed-bc56-b9c174834495.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. El usuario accede a la opción de modificar jugador ingresando en el campo buscar el id del jugador a modificar| 2.Sistema validara que el id sea el correcto y mostrara los datos disponibles para modificar |
| 3. Usuario modificar los datos necesarios y dará clik en la opción "GUARDAR" | 4. Validar que los datos no estén vacíos  |
| | 5. Validar que los datos estén digitados correctamente |
| | 6. Persistir la información, y devolver mensaje de éxito |
| | 7. Mostrar en pantalla el mensaje de éxito |
| | 8. Volver al modulo Jugador |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Los datos no son vacíos | 2.1. No busco|
|  | 2.2. Mensaje en pantalla "El campo de búsqueda se encuentra vacío, favor digitar el id del jugador"|
|  | 2.3. Volver a la pantalla de jugador|
| 4. Los datos no son vacíos | 4.1. No almaceno  |
|  | 4.2. Mensaje en pantalla "Algunos campos se encuentran vacíos"|
|  | 4.3. Volver a la pantalla de acceso|
| 5. Los datos no son correctos| 5.1. No digito datos correctamente|
|  | 5.2. Mensaje en pantalla "Alguno de los campos no fueron digitados correctamente, por favor validar"|
|  | 5.3. Volver a la pantalla de acceso|

[Volver a los casos de uso](CASOS-DE-USO)