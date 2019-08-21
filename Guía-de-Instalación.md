Accede a tu gestor de bases de datos y si tienes la posibilidad, crea una base de datos llamada "<code>guardian</code>", si no, bastara con crear una tabla llamada "<code>registros</code>" (si está ocupado ese nombre, puedes poner otro).

Asegúrate que el usuario y contraseña para la base de datos, correspondan con los permisos adecuados.

Ahora puedes acceder a tu base de datos y a tu nueva tabla, e importar o copiar el código contenido en el fichero "db.txt" para crear la estructura de "registros".

En el fichero "<code>core/config.php</code>" tendrás que modificar los datos correspondientes.

Proteja mediante contraseña el directorio donde ubiques los ficheros, para que solo puedas acceder tu al panel de control.

Deberas incrustar en las páginas de tu sitio Web el código incluido en el "<code>index_demo.php</code>", con el que se crearan estos registros y se detectaran comportamiento inadecuados, enviando notificaciones de incidencias al administrador.

Listo! Ya tienes el control de tu sitio Web. Que lo disfrutes. ;)

Si quieres añadir una protección extra, puedes copiar el contenido de redirección incluido en "<code>.htaccess</code>", que redireccionara a los usuarios o bots, que traten de acceder a directorios susceptibles de hackeos, a los que bloqueara el acceso y baneara automáticamente.