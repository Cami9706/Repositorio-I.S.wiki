### Borrar un jugador.
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Camilo Riaño - 29/09/2021 |
| Nombre | Borrar Eliminar un jugador|
| Descripción | En esta caso, el administrador podrá borrar toda la información que se tenga del jugador,  Identificador único, numero de documento, Fecha Nacimiento, Nombres, Apellidos, nacionalidad, teléfono, posición, estatura, peso, club actual, tiempo de contrato en meses, historial deportivo y precio del mercado. |
| Datos entrada |N/A |
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  | RQ01, RQU2, RQ03|
| Precondiciones  | Acceder desde el modulo del jugador con opción de "RETIRAR"|
| Postcondiciones | Se retirara la información del jugador en la base de datos |
| Mockup| ![VRetirarJugador](https://user-images.githubusercontent.com/90293345/135317421-8e636ccf-be32-4627-97b6-833b9116681d.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digitar los datos correspondientes|  |
| 2. Hacer click sobre botón "AÑADIR"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que los datos estén digitados correctamente |
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |
| | 7. Volver al modulo Jugador |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Algunos campos se encuentran vacíos"|
|  | 3.3. Volver a la pantalla de acceso|
| 4. Los datos no son correctos| 4.1. No digito datos correctamente|
|  | 3.2. Mensaje en pantalla "Alguno de los campos no fueron digitados correctamente, por favor validar"|
|  | 3.3. Volver a la pantalla de acceso|

[Volver a los casos de uso](CASOS-DE-USO)