El deploy se encuentra disponible en https://argentinaprogramabackend-n3d0.onrender.com/. Como se usa una cuenta gratuita, la aplicación se frena cuando pasan 15 minutos sin recibir peticiones HTTP (https://render.com/docs/free). Ante la primer petición HTTP, tarda 2 minutos aproximadamente en inicializarse (la página se quedará cargando todo ese tiempo) y luego el frontend funcionará con total solvencia.

Fue desarrollado con Spring Boot intengrando la seguridad mediante autenticación con JWT para las peticiones de modificación, eliminación y alta de nuevos objetos.

Se comunica con una base de datos SQL alojada en https://www.clever-cloud.com/. Se ocultó aplication.properties para no exponer usuario y contraseña.