# Árbol de Calidad
[[images/ArbolDeCalidad.png]]
# Escenarios de calidad

|Escenario de calidad||
|---|---|
|Atributo de calidad|Mantenibilidad|
|Estimulo|Cambio de versión de algoritmo de búsqueda de productos|
|Fuente del estimulo|Agregación o modificación de algoritmo de búsqueda de productos|
|Ambiente|App Granny|
|Artefacto|Código Fuente|
|Respuesta|Cambios realizados sin excesiva dificultad y sin efectos secundarios|
|Medida de la respuesta|Los cambios deben hacerse en el tiempo estimado.|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Usabilidad|
|Estimulo|Abrir la aplicación|
|Fuente del estimulo|Usuario de appGranny|
|Ambiente|Acceder a la aplicación desde cualquier dispositivo móvil|
|Artefacto|Aplicación móvil|
|Respuesta|La aplicación móvil se visualiza en el dispositivo|
|Medida de la respuesta|La aplicación se visualiza correctamente ajustándose a las dimensiones del dispositivo|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Disponibilidad|
|Estimulo|Interacción con la aplicación|
|Fuente del estimulo|Usuarios de la aplicación|
|Ambiente|App Granny en Alta concurrencia |
|Artefacto|Api de consulta de productos|
|Respuesta|Denegación del servicio|
|Medida de la respuesta|Tratar de denegar el servicio del Sistema el menor tiempo posible|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Seguridad|
|Estimulo|Realización de petición a los servicios de consulta y registro|
|Fuente del estimulo|Aplicación diferente a la aplicación AppGranny|
|Ambiente|Servicios consumidos por consumidos por aplicaciones externas al sistema en producción|
|Artefacto|Módulo de seguridad|
|Respuesta|Los servicios no permiten acceder al sistema|
|Medida de la respuesta|Los servicios retornan una respuesta HTTP 401 Unauthorized|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Rendimiento|
|Estimulo|Registrando un producto|
|Fuente del estimulo|Usuario de la aplicación|
|Ambiente|En cualquier momento del tiempo con la aplicación productiva|
|Artefacto|Servicio que realiza el registro del producto|
|Respuesta|Mensaje indicando el correcto registro del producto|
|Medida de la respuesta|El mensaje de respuesta no debe ser mayor a 7 segundos|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Rendimiento|
|Estimulo|Consultar un producto|
|Fuente del estimulo|Usuario de la aplicación|
|Ambiente|En cualquier momento del tiempo con la aplicación productiva|
|Artefacto|Servicio que permite consultar producto|
|Respuesta|Obtiene la información del producto si existe, o mensaje indicando que no hay información del producto.|
|Medida de la respuesta|La respuesta debe ser dada en un periodo de tiempo no mayor a 7 segundos.|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Eficiencia de desempeño|
|Estimulo|Realizar un registro de un producto|
|Fuente del estimulo|Consumidor|
|Ambiente|App granny|
|Artefacto|Lectura código de barras|
|Respuesta|Información del producto|
|Medida de la respuesta|Tiempo de carga de la información del producto|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Adecuación funcional|
|Estimulo|Realizar un registro de un producto|
|Fuente del estimulo|Consumidor|
|Ambiente|App granny|
|Artefacto|geolocalización|
|Respuesta|Visualizar la ubicación del usuario|
|Medida de la respuesta|Se visualiza supermercado en el cual se encuentra de forma correcta|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Portabilidad|
|Estimulo|Instalar aplicativo|
|Fuente del estimulo|Consumidor|
|Ambiente|App store de Android o IOS|
|Artefacto|Dispositivo Android o IOS|
|Respuesta|El aplicativo de granny es instalado|
|Medida de la respuesta|Se instala con éxito el aplicativo tanto en Android como en IOS|

|Escenario de calidad||
|---|---|
|Atributo de calidad|Eficiencia de desempeño|
|Estimulo|Consultar producto|
|Fuente del estimulo|Consumidor|
|Ambiente|App Granny|
|Artefacto|Búsqueda por palabra asociada al producto|
|Respuesta|Listado de productos asociados a la palabra con sus precios y ubicación|
|Medida de la respuesta|Tiempo en el que se listan los productos|