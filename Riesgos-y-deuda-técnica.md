* Granny depende del uso de la conexión a internet, ante una pérdida de este durante una petición la app fallará mostrando un mensaje de error apropiado.
* No existe ningún riesgo inherente al almacenamiento de dato puesto que Granny no gestiona directamente el almacenamiento y los API estan 99.99% disponibles para escuchar todas las solicitudes.
* Garantizar el estado de transacción no es necesario puesto que cada una de las dos únicas cosas que se almacena en la aplicación se almacenan independientemente sin generar algún tipo dependencia en la transacción. 
