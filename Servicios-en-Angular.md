Un servicio en angular representa un clase de typescript que podra ser utilizada por varios componentes permitiendonos compartir informacion. 

Son basicamente metodos centralizamos en una clase de typescript para que de esta manera los demás componentes puedan acceder al mismo servicio y puedan utilizar la informacion que se comparta por el servicio 

Mirar ejemplo en App listado personas carpeta app, archivo LoggingService.service.ts

Utilizar la importacion (inyeccion) del provider desde el app.module.ts.


# Inyectar un servicio dentro de otro servicio
Utilizamos el decorador @Injectable() arriba de la clase y declaramos normalmente desde el constructor
el atributo de tipo servicio que queremos utilizar-