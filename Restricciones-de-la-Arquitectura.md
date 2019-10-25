# Restricciones técnicas
| | Restricción| Motivación|
| --- | --- | --- |
| TC1 | Implementacion del backend en .NetCore | El docente solicita que los API desarrollados deben ser contenerizables, la tecnología .NetCore permite que esto sea posible. |
| TC2 | Implementacion del frontend en Ionic |Los arquitectos de la solución deciden que la aplicación pueda ser lanzada en Android y en IOs, Ionic es un framework que nos permite desarrollar un solo app compilable para ambas plataformas. |
| TC3 | Amigable con la memoria | Al ser un desarrollo para plataformas se solicita garantizar la mayor economía posible en el uso de los recursos del dispositivo. |
# Restricciones Organizacionales
| | Restricción| Motivación|
| --- | --- | --- |
| OC1 | Equipo | Cristian Gallego, Alexandra Castrillón, Oscar Solís, Alexis Ruano. |
| OC2 | Calendario | Empezando el 27 de septiembre de 2019 hasta el 31 de octubre de 2019. |
| OC3 | IDE de desarrollo| Las herramientas que se usarán para realizar la codificación serán:<br/><br/>Visual Studio<br/>SQL Server Management.<br/>VS Code<br/>Compass (for mongoDB). |
| OC4 | Configuración y control de versionamiento| Para versionar todo el código se usará repositorios privados de GitHub.<br/>La configuración de las plataformas estará integrada en cada API. |
| OC5 | Pruebas  | Las herramientas que se usaran para realizar son:<br/><br/>IDE IntelliJ<br/>Lenguaje java framework serenity<br/>Appium para la conexión con los dispositivos. |
| OC6 | Publicado bajo licencia de código abierto | El desarrollo de estos componentes no será de carácter privado y deberá pertenecer a la universidad y a su academia. |
# Convenciones
| | Convención| Motivación|
| --- | --- | --- |
| C1 | Documentación de la arquitectura | La documentación está basada en la implementación descrita en el modelo en español de arc42 y la diagramación según el modelo C4 de diseño. |
| C2 | Convenciones de código |Para lenguaje C# se usaran las convenciones descritas [aquí](https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md)<br/>Para lenguaje JavaScript (React) se usaran las convenciones descritas [aquí](https://www.freecodecamp.org/news/10-points-to-remember-thatll-help-you-master-coding-in-reactjs-library-d0520d8c73d8/) y [aquí](https://medium.com/@wittydeveloper/react-components-naming-convention-️-b50303551505) |
| C3 | Idioma | Todo lo relacionado con la interfaz será desarrollado en **español**. |
| C4 | Convenciones de nombramiento | [C#](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)<br/><br/>[JavaScript](http://snowdream.github.io/javascript-style-guide/javascript-style-guide/es/naming-conventions.html)<br/><br/>[SQL server](https://www.red-gate.com/simple-talk/blogs/sql-naming-conventions/)<br/><br/>[MongoDB](https://docs.mongodb.com/manual/faq/fundamentals/#faq-small-documents)|