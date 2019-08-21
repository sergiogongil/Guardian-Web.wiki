El fichero ubicado en el directorio "<code>core/</code>" y nombrado "<code>config.php</code>", tiene que ser editado con los datos del administrador, sitio Web y bases de datos.
<pre>
    $paginaweb = "";                                     // (REQUERIDO) Tu página Web, ejemplo: guardianweb.es
    $base = "";                                          // (REQUERIDO) Se usa para <base href=""> Ubicación del direcctorio. ejemplo: https://www.guardianweb.es/guardian/
    $usuario = "root";                                   // (REQUERIDO) Nombre de usuario de tu base de datos
    $pass = "";                                          // (REQUERIDO) Contraseña de tu base de datos
    $db = "guardian";                                    // (REQUERIDO) Nombre de la base de datos, ejemplo: guardian
    $servidor = "localhost";                             // (REQUERIDO) Servidor, generalmente: localhost
    $tabla = "registros";                                // (REQUERIDO) Nombre de la tabla de la base de datos ejemplo: "registros"
    $email = "";                                         // (REQUERIDO) Dirección de email del administrador (para recibir avisos de incidencia).
    $nombre = "Administrador";                           // (OPCIONAL) Nombre del administrador.
    $accesos = "100";                                    // (OPCIONAL) Al superar este número de visitas por día e IP, se mandará aviso por email al admin.
</pre>
