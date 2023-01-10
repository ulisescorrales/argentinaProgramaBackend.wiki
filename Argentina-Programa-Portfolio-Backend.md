El deploy se encuentra disponible en https://argentinaprogramabackend-n3d0.onrender.com/. Como se usa una cuenta gratuita, la aplicación se frena cuando pasan 15 minutos sin recibir peticiones HTTP (https://render.com/docs/free). Ante la primer petición HTTP, tarda 5 minutos aproximadamente en inicializarse (la página se quedará cargando todo ese tiempo) y luego el frontend funcionará con total solvencia.

Fue desarrollado con Spring Boot intengrando la seguridad mediante autenticación con JWT para las peticiones de modificación, eliminación y alta de nuevos objetos. Solo un usuario administrador autenticado puede crear o modificar otro usuario.

Se comunica con una base de datos SQL alojada en https://www.clever-cloud.com/.

El archivo application.properties se ocultó para no exponer los datos de usuario y contraseña de la base de datos.
![Diagrama AP](https://user-images.githubusercontent.com/95178852/211670497-ec997899-dd18-4b29-8be5-d435225a0a3e.jpg)
