### Autenticar Administrador.
## Identificación

| **Campo**| **Información**|
| -----| ---- |
| Autor | Camilo Riaño - 29/09/2021 |
| Nombre | Autenticar Administrador|
| Descripción | Se debe autenticar a un único administrador con un nombre de usuario y una clave de mínimo 8 caracteres. Si se autentica lo redirige a la pantalla de opciones del administrador, si no lo deja en la pantalla de autenticación y presenta mensaje en pantalla "Verifique nombre de usuario y clave, intente de nuevo"  |
| Datos entrada| usuario del administrador, clave |
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  | RQ01|
| Precondiciones  | Estar registrado correctamente para tener acceso al perfil|
| Postcondiciones | Cargar ventana perfil administrador|
| Mockup| ![VAcceso](https://user-images.githubusercontent.com/90293345/135296988-8be8df1e-8540-40c9-9921-62aa06e76c16.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "INGRESAR"| 2.1 Validar que los datos no estén vacíos  |
| | 2.2 Validar que los datos estén digitados correctamente |
| | 2.3 Persistir la información, y devolver mensaje de éxito |
| | 2.4 Mostrar en pantalla el mensaje de éxito |
| | 2.5 Ingresar a la ventana del perfil administrador |

## Excepciones

| Paso | Solución|
| :---         |     :---:      |  
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de acceso|
| 4. Los datos no son correctos| 4.1. No digito datos correctamente|
|  | 3.2. Mensaje en pantalla "Nombre de usuario o contraseña incorrecta, favor validar nuevamente"|
|  | 3.3. Volver a la pantalla de acceso|

[Volver a los casos de uso](CASOS-DE-USO)