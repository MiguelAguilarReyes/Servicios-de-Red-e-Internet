# Actividad #7: Reescritura y Redirección de URLs en Apache2

En esta práctica se configura y verifica el funcionamiento del módulo **`mod_rewrite`** dentro de **Apache HTTP Server** en un entorno **Ubuntu**, apoyándonos en la documentación oficial sobre mapeo de recursos y resolviendo los casos prácticos planteados sobre reescritura interna y redirecciones HTTP.

---

## Fundamentos teóricos (Documentación oficial)

Antes de redactar las reglas de reescritura, repasamos los conceptos esenciales en la documentación oficial sugerida en el enunciado:

- **Traducción de URLs a rutas del sistema de ficheros (`http://httpd.apache.org/docs/current/urlmapping.html`):** Detalla cómo el servidor web convierte una ruta solicitada por el cliente en un recurso físico del disco mediante directivas como `DocumentRoot`, `Alias` y `Redirect`.
- **Módulo `mod_rewrite` (`http://httpd.apache.org/docs/current/mod/mod_rewrite.html`):** Motor de reglas basado en expresiones regulares que permite transformar o redirigir URLs dinámicamente antes de resolver el recurso final.
- **Instrucciones clave:**
  - `RewriteEngine On`: Habilita el motor de reescritura dentro del contexto correspondiente (`VirtualHost`, `<Directory>` o `.htaccess`).
  - `RewriteBase`: Define la ruta base de URL para resolver reescrituras relativas dentro de carpetas.
  - `RewriteCond`: Establece condiciones previas obligatorias para que se aplique la regla `RewriteRule` que le sigue.
  - `RewriteRule`: Especifica el patrón de búsqueda (expresión regular), la ruta o URL destino y las banderas (*flags*) como `[L]` (*Last*), `[R=301]` (*Redirect*) o `[NC]` (*No Case*).

---

## Paso 1: Activar `mod_rewrite` y preparar el entorno con PHP

De serie, `mod_rewrite` viene incluido en Apache 2.4 en Ubuntu pero desactivado. Lo habilitamos mediante `a2enmod`, instalamos PHP (necesario para ejecutar los scripts dinámicos de prueba) y reiniciamos el demonio de Apache.


miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo a2enmod rewrite
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apt update && sudo apt install -y php libapache2-mod-php
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo systemctl restart apache2

<img width="1600" height="608" alt="imagen" src="https://github.com/user-attachments/assets/07280cec-ba38-4229-86e4-c85f481f3bbe" />

## Paso 2: Ubicar la configuración en <Directory> (evitando .htaccess)

Siguiendo la indicación del enunciado, en lugar de recurrir a ficheros .htaccess, colocamos las directivas de reescritura directamente en el bloque <Directory /var/www/html> dentro de /etc/apache2/sites-available/000-default.conf, ganando eficiencia y centralizando la administración.
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo nano /etc/apache2/sites-available/000-default.conf

Plantilla base dentro de <VirtualHost *:80>:
Apache

<Directory /var/www/html>
    Options FollowSymLinks
    AllowOverride None
    RewriteEngine On
    RewriteBase /

    # Aquí se irán incorporando las reglas RewriteRule de cada apartado
</Directory>

## Paso 3: Casos prácticos (pledin - Módulo mod_rewrite en Apache)

Desarrollamos los ejercicios propuestos en la guía de referencia (http://www.josedomingo.org/pledin/2011/10/ejemplos-del-modulo-rewrite-en-apache-2-2/), generando los archivos en /var/www/html/ y comprobando el comportamiento de cada regla.
3.1. Reescritura directa de una página a otra (pagina1.html → pagina2.html)

Generamos dos páginas estáticas de prueba dentro de /var/www/html/:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ echo "<h1>Esta es la Página 1</h1>" | sudo tee /var/www/html/pagina1.html
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ echo "<h1>Esta es la Página 2 (destino reescrito)</h1>" | sudo tee /var/www/html/pagina2.html

<img width="2816" height="352" alt="imagen" src="https://github.com/user-attachments/assets/0a99df20-da3f-4819-b252-196bcd69e4ae" />


Incorporamos la regla dentro de <Directory /var/www/html>:
Apache

RewriteRule ^pagina1\.html$ pagina2.html [L]

<img width="491" height="197" alt="imagen" src="https://github.com/user-attachments/assets/4b0e1435-ed88-4141-812d-c69524576f84" />


    Mecánica: Al pedir http://localhost/pagina1.html, Apache entrega de forma interna el contenido de pagina2.html sin modificar la dirección mostrada en el navegador del cliente.

3.2. URLs limpias con parámetros (operacion.php)

Creamos el script /var/www/html/operacion.php encargado de leer tres valores por GET (op, op1 y op2):
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo nano /var/www/html/operacion.php

Código de operacion.php:
PHP

<?php
$op  =$_GET['op']  ?? '';
$op1 =$_GET['op1'] ?? 0;
$op2 =$_GET['op2'] ?? 0;

if ($op === 'suma') {
    echo "<h1>Resultado: $op1 +$op2 = " . ($op1 +$op2) . "</h1>";
} elseif ($op === 'resta') {
    echo "<h1>Resultado: $op1 -$op2 = " . ($op1 -$op2) . "</h1>";
} else {
    echo "<h1>Operación no válida</h1>";
}
?>

<img width="803" height="314" alt="imagen" src="https://github.com/user-attachments/assets/5b65edd2-d6ec-4a53-97b9-3f5ca2daa365" />


Añadimos la regla de transformación en <Directory /var/www/html>:
Apache

RewriteRule ^([a-z]+)/([0-9]+)/([0-9]+)$ operacion.php?op=$1&op1=$2&op2=$3 [L]

    ([a-z]+) almacena en $1 el identificador de la operación (únicamente letras en minúscula).

    ([0-9]+) almacena en $2 el primer valor numérico.

    ([0-9]+) almacena en $3 el segundo valor numérico.

    Mecánica: Cuando se solicita una ruta amigable como http://localhost/suma/5/3, Apache la resuelve internamente como operacion.php?op=suma&op1=5&op2=3.

<img width="800" height="218" alt="imagen" src="https://github.com/user-attachments/assets/c5b16df2-9559-4255-92e3-57d23da60264" />

## Paso 4: Reglas complementarias de redirección habituales (elarraydejota)

Apoyándonos en la guía adicional de redirecciones frecuentes con mod_rewrite, probamos reglas condicionales (RewriteCond) y redirecciones HTTP ([R=301]) en <Directory /var/www/html>, comprobando la configuración y recargando Apache antes de cada ensayo.
4.1. Redireccionar de dominio sin www hacia dominio con www
Apache

RewriteCond %{HTTP_HOST} ^ejemplo\.com$ [NC]
RewriteRule ^(.*)$ [http://www.ejemplo.com/$1](http://www.ejemplo.com/$1) [R=301,L]

    RewriteCond %{HTTP_HOST} detecta si el host solicitado carece del prefijo www

    [R=301,L] responde con una redirección permanente HTTP 301 hacia la dirección con www manteniendo la ruta capturada en $1

Prueba desde la consola:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest && sudo systemctl reload apache2
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ curl -i -H "Host: ejemplo.com" http://localhost/pagina2.html

<img width="1796" height="544" alt="imagen" src="https://github.com/user-attachments/assets/05020c34-01f6-45ac-833c-4e70143dd7ab" />


<img width="1573" height="608" alt="imagen" src="https://github.com/user-attachments/assets/6f772e55-0bd6-476f-8d6f-e8f060e5ecd0" />

4.2. Forzar redirección de HTTP a HTTPS
Apache

RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]

    Detecta si la sesión no emplea cifrado (%{HTTPS} off) y envía automáticamente al equivalente https://

Prueba desde la consola (cabecera de redirección antes de seguir a HTTPS):
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest && sudo systemctl reload apache2
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ curl -i http://localhost/pagina2.html

<img width="678" height="199" alt="imagen" src="https://github.com/user-attachments/assets/1cb4f20f-85d2-47be-adef-15557946c2f3" />

4.3. Bloquear el Hotlinking de imágenes desde dominios externos
Apache

RewriteCond %{HTTP_REFERER} !^$
RewriteCond %{HTTP_REFERER} !^http://(www\.)?ejemplo\.com/ [NC]
RewriteRule \.(gif|jpe?g|png)$ - [F,NC,L]

    Deniega ([F] - Forbidden 403) el acceso directo a ficheros .gif, .jpg, .jpeg y .png cuando la cabecera Referer apunta a un origen externo distinto al dominio autorizado

Prueba desde la consola:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo touch /var/www/html/prueba.png
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest && sudo systemctl reload apache2
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ curl -i -e "[http://ejemplo.com/](http://ejemplo.com/)" http://localhost/prueba.png
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ curl -i -e "[http://externo.com/](http://externo.com/)" http://localhost/prueba.png

<img width="1386" height="704" alt="imagen" src="https://github.com/user-attachments/assets/61f9d11c-1b9c-4407-af75-1d5f9b73be77" />

## Paso 5: Comprobar sintaxis, reiniciar Apache y verificar en el navegador

Revisamos que la configuración no presente fallos de sintaxis y reiniciamos el servicio web:
Bash

miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo apache2ctl configtest
miguel@miguel-Standard-PC-i440FX-PIIX-1996:~$ sudo systemctl restart apache2

<img width="2816" height="352" alt="imagen" src="https://github.com/user-attachments/assets/476d9c88-47f9-48a7-997d-15ad6c24a24e" />


Por último, abrimos el navegador en nuestra máquina virtual Ubuntu para validar visualmente los resultados:

    Visitamos http://localhost/pagina1.html y comprobamos que se renderiza el contenido de pagina2.html conservando pagina1.html en la barra de URL.

<img width="1004" height="381" alt="imagen" src="https://github.com/user-attachments/assets/49cbd7c5-af0c-467a-8736-c3a5e04dde9e" />


    Visitamos http://localhost/suma/5/3 y comprobamos que operacion.php muestra Resultado: 5 + 3 = 8.

<img width="765" height="327" alt="imagen" src="https://github.com/user-attachments/assets/08f7d307-6ef9-437b-a9d0-2526fc3eb868" />


