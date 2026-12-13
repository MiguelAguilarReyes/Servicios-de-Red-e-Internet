En 1 solo texto de copiar y pegar
Markdown

# Actividad #5: Gestión de Acceso mediante la Directiva Directory

## 1. Preparación de los directorios de prueba (`dir1` y `dir2`)

Ejecutamos la creación de los directorios `dir1` y `dir2` dentro de `/var/www/html` junto con sus respectivos archivos `index.html` de prueba:


miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo mkdir -p /var/www/html/dir1 /var/www/html/dir2
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ echo "Directorio 1" | sudo tee /var/www/html/dir1/index.html
Directorio 1
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ echo "Directorio 2" | sudo tee /var/www/html/dir2/index.html
Directorio 2

<img width="2720" height="382" alt="imagen" src="https://github.com/user-attachments/assets/3776046a-b8d2-4e49-800d-93f03a433239" />


Comprobamos mediante ls -la que las carpetas y los ficheros se han generado correctamente con los permisos correspondientes:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ ls -la /var/www/html/dir1 /var/www/html/dir2
/var/www/html/dir1:
total 12
drwxr-xr-x 2 root root 4096 Dec  7 19:44 .
drwxr-xr-x 6 root root 4096 Dec  7 19:48 ..
-rw-r--r-- 1 root root   13 Dec  7 19:50 index.html

/var/www/html/dir2:
total 12
drwxr-xr-x 2 root root 4096 Dec  7 19:50 .
drwxr-xr-x 6 root root 4096 Dec  7 19:48 ..
-rw-r--r-- 1 root root   13 Dec  7 19:50 index.html

<img width="1839" height="544" alt="imagen" src="https://github.com/user-attachments/assets/17870dce-d180-4fe3-a348-40e6a1b799ea" />

2. Análisis de diferencias entre bloques de control y migración a Require
Caso A: Evaluación Order Deny,Allow
Apache

<Directory /var/www/example1>
    Order Deny,Allow
    Deny from All
    Allow from 192.168.1.100
</Directory>

    Comportamiento: En este esquema antiguo, Apache procesa primero las restricciones Deny y posteriormente las excepciones Allow, prevaleciendo la última regla que coincida. Como resultado, se bloquea el acceso a cualquier cliente salvo a la dirección IP 192.168.1.100.

    Sintaxis equivalente en Apache 2.4:

Apache

<Directory /var/www/example1>
    Require ip 192.168.1.100
</Directory>

Caso B: Evaluación Order Allow,Deny
Apache

<Directory /var/www/example1>
    Order Allow,Deny
    Deny from All
    Allow from 192.168.1.100
</Directory>

    Comportamiento: Bajo este orden, el acceso queda denegado de partida y se evalúan primero las reglas Allow seguidas de las Deny (teniendo Deny prioridad absoluta). Al figurar Deny from All, se deniega el acceso de forma total a todos los clientes, invalidando cualquier permiso anterior.

    Sintaxis equivalente en Apache 2.4:

Apache

<Directory /var/www/example1>
    Require all denied
</Directory>

3. Configuración de reglas individuales de acceso sobre dir1

Las siguientes restricciones se implementan dentro del contenedor <Directory /var/www/html/dir1> en el fichero de sitio virtual /etc/apache2/sites-available/000-default.conf, validando la sintaxis y recargando el servicio tras cada ajuste.
3.1. Autorizar conexiones únicamente desde 10.3.0.100

    Sintaxis heredada (Apache 2.2): Allow from 10.3.0.100

    Sintaxis vigente (Apache 2.4): Require ip 10.3.0.100

Editamos el archivo de configuración /etc/apache2/sites-available/000-default.conf añadiendo la directiva Require ip 10.3.0.100 para el directorio dir1:
Apache

ServerAdmin webmaster@localhost
DocumentRoot /var/www/html
Redirect /prueba/pagina2.html /prueba2/pagina2.html

ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined

Alias "/mis-docs" "/home/miguel/public_html/documentos/"

<Directory /var/www/html/dir1>
    Require ip 10.3.0.100
</Directory>

<img width="1248" height="826" alt="imagen" src="https://github.com/user-attachments/assets/5e932d76-43f6-40d5-8ddf-c5357673b0de" />


Validamos la sintaxis de Apache con apache2ctl configtest, recargamos el servicio y comprobamos con curl -i que al acceder desde localhost nos devuelve un error 403 Forbidden:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
Syntax OK
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo systemctl reload apache2
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ curl -i http://localhost/dir1/
HTTP/1.1 403 Forbidden
Date: Mon, 07 Dec 2026 19:08:57 GMT
Server: Apache
Content-Length: 239
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "[http://www.w3.org/TR/html4/strict.dtd](http://www.w3.org/TR/html4/strict.dtd)">
<html><head>
<title>403 Forbidden</title>
</head><body>
<h1>Forbidden</h1>
<p>You don't have permission to access this resource.</p>
</body></html>

<img width="1703" height="576" alt="imagen" src="https://github.com/user-attachments/assets/013f783f-fc84-4d68-8935-84fa9f13f803" />

3.2. Autorizar conexiones desde el dominio "marisma.intranet"

    Sintaxis heredada (Apache 2.2): Allow from marisma.intranet

    Sintaxis vigente (Apache 2.4): Require host marisma.intranet

Modificamos el bloque <Directory /var/www/html/dir1> en 000-default.conf para restringir el acceso únicamente al dominio marisma.intranet:
Apache

<Directory /var/www/html/dir1>
    Require host marisma.intranet
</Directory>

<img width="2816" height="352" alt="imagen" src="https://github.com/user-attachments/assets/1e9a4e5e-6bb0-4b6e-a2a0-b116a1adbd15" />


Secuencia de edición, validación y recarga del servicio:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo nano /etc/apache2/sites-available/000-default.conf
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest
Syntax OK
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo systemctl reload apache2
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ curl -i http://localhost/dir1/

3.3. Autorizar conexiones desde cualquier subdominio de "marisma.intranet"

    Sintaxis heredada (Apache 2.2): Allow from .marisma.intranet

    Sintaxis vigente (Apache 2.4): Require host .marisma.intranet

Actualizamos la directiva anteponiendo un punto (.marisma.intranet) para permitir el acceso desde cualquier subdominio perteneciente a dicha intranet:
Apache

<Directory /var/www/html/dir1>
    Require host .marisma.intranet
</Directory>



Secuencia de edición, validación y recarga del servicio:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo nano /etc/apache2/sites-available/000-default.conf
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest
Syntax OK
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo systemctl reload apache2

3.4. Autorizar conexiones desde la red "10.3.0.100" con máscara "255.255.0.0"

    Sintaxis heredada (Apache 2.2): Allow from 10.3.0.100/255.255.0.0

    Sintaxis vigente (Apache 2.4): Require ip 10.3.0.100/255.255.0.0

Configuramos la regla especificando la dirección de red junto con su máscara de subred completa (255.255.0.0):
Apache

<Directory /var/www/html/dir1>
    Require ip 10.3.0.100/255.255.0.0
</Directory>



Verificamos que la sintaxis sea correcta (Syntax OK) y aplicamos los cambios recargando el demonio de Apache:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
Syntax OK
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo systemctl reload apache2


4. Política combinada de acceso final para dir1

    Condición solicitada: Permitir peticiones procedentes de "marisma.intranet" pero bloquear expresamente el acceso desde la IP "10.3.0.101".

Utilizamos el contenedor lógico <RequireAll> para combinar ambas condiciones en dir1: permitir el acceso desde marisma.intranet pero bloquear explícitamente la IP 10.3.0.101:
Apache

<Directory /var/www/html/dir1>
    <RequireAll>
        Require host marisma.intranet
        Require not ip 10.3.0.101
    </RequireAll>
</Directory>



Comandos empleados para validar, aplicar y auditar el registro de errores en dir1:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo nano /etc/apache2/sites-available/000-default.conf
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest
Syntax OK
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo systemctl reload apache2
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ curl -i http://localhost/dir1/
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo tail -n 5 /var/log/apache2/error.log

5. Política combinada de acceso final para dir2

    Condición solicitada: Permitir peticiones procedentes del rango "10.3.0.100/8" pero denegar explícitamente aquellas que provengan de "marisma.intranet".

Aplicamos la restricción combinada sobre dir2 mediante <RequireAll> para autorizar el rango 10.3.0.100/8 y denegar las peticiones procedentes de marisma.intranet:
Apache

<Directory /var/www/html/dir2>
    <RequireAll>
        Require ip 10.3.0.100/8
        Require not host marisma.intranet
    </RequireAll>
</Directory>



Comandos empleados para validar, aplicar y auditar el registro de errores en dir2:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo nano /etc/apache2/sites-available/000-default.conf
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest
Syntax OK
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo systemctl reload apache2
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ curl -i http://localhost/dir2/
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo tail -n 5 /var/log/apache2/error.log





