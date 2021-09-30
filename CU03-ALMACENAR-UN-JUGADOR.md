### Almacenar un jugador.
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Camilo Riaño - 29/09/2021 |
| Nombre | Almacenar un jugador|
| Descripción | Se deberá llenar los campos correspondientes al formulario para la creación de un jugador:  Identificador único, numero de documento, Fecha Nacimiento, Nombres, Apellidos, nacionalidad, teléfono, posición, estatura, peso, club actual, tiempo de contrato en meses, historial deportivo y precio del mercado y persistir la información del mismo. Todos los campos deben estar diligenciados en su totalidad, ya que no podrá hacer falta ninguno de estos puesto que son importantes para la ficha tecnica del jugador. |
| Datos entrada| Identificador único, numero de documento, Fecha Nacimiento, Nombres, Apellidos, nacionalidad, teléfono, posición, estatura, peso, club actual, tiempo de contrato en meses, historial deportivo y precio del mercado. |
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  | RQ03|
| Precondiciones  | Acceder desde el modulo del jugador |
| Postcondiciones | N/A|
| Mockup| ![VAñadirJugador](https://user-images.githubusercontent.com/90293345/135318495-13aeaa62-3f71-400d-bd26-e81a35599b85.PNG)|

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