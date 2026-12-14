## 1. Preparación, dominios (hosts), PHP y MySQL/MariaDB
Qué poner en la terminal

Actualiza paquetes, instala Apache, PHP y el servidor de base de datos (en Debian/Ubuntu suele instalarse MariaDB como reemplazo de MySQL), y habilita los módulos necesarios
:

<img width="886" height="110" alt="imagen" src="https://github.com/user-attachments/assets/453618a4-da20-4e6f-9495-00950d534c54" />

Configura el archivo /etc/hosts:   

Bashsudo nano /etc/hosts

Añade estas líneas:   

<img width="1132" height="261" alt="imagen" src="https://github.com/user-attachments/assets/d9ea5f8e-d01a-477a-97b4-cefa686be2f5" />


Prepara la base de datos y el usuario para WordPress:   

Bash sudo mysql -u root

Dentro de la consola SQL:

<img width="1135" height="440" alt="imagen" src="https://github.com/user-attachments/assets/d24682fe-8c47-4b01-a157-951e8fbf777a" />

Se ha instalado y configurado el servidor web Apache junto con PHP y el motor de base de datos MariaDB/MySQL, habilitando los módulos necesarios para la ejecución de scripts PHP
y la conexión a base de datos. Asimismo, se han definido en el archivo /etc/hosts los dominios internos centro.intranet, departamentos.centro.intranet y servidor2.centro.intranet 
apuntando a la dirección IP del servidor para simular la resolución interna del centro educativo.

## 2. WordPress en centro.intranet
Descarga y descomprime WordPress en /var/www/wordpress, asigna permisos a www-data y crea el VirtualHost para centro.intranet:

<img width="1206" height="753" alt="imagen" src="https://github.com/user-attachments/assets/2eb19030-b4ab-4d38-971e-cbd46e52237c" />

Crea el archivo de VirtualHost:

Bash sudo nano /etc/apache2/sites-available/centro.intranet.conf

Pega esta configuración:

<img width="1200" height="724" alt="imagen" src="https://github.com/user-attachments/assets/8d3ffe6c-8920-4379-a986-408e1fe02841" />

Activa el sitio y comprueba la configuración:

<img width="1139" height="723" alt="imagen" src="https://github.com/user-attachments/assets/c977b373-b0d4-4519-8d8a-ab282b0ae0fc" />

<img width="1141" height="680" alt="imagen" src="https://github.com/user-attachments/assets/48e483a6-b87a-4915-80c6-72ab00d1970e" />


Se ha descargado y desplegado WordPress en el directorio /var/www/wordpress, configurando un VirtualHost en Apache para el dominio centro.intranet
y creando su base de datos dedicada en MariaDB. Finalmente, se ha completado la instalación inicial desde el navegador web.

## 3. Aplicación Python con mod_wsgi y autenticación en departamentos.centro.intranet
lInstala el módulo WSGI de Apache para Python 3 y apache2-utils (para crear usuarios con htpasswd):

<img width="1132" height="726" alt="imagen" src="https://github.com/user-attachments/assets/6d59d534-31f2-4c1c-b722-f1078450b2c7" />

Crea el directorio de la aplicación y el script WSGI de prueba:

Bashsudo mkdir -p /var/www/departamentos_app
sudo nano /var/www/departamentos_app/app.py

Pega este código de ejemplo:

<img width="1208" height="752" alt="imagen" src="https://github.com/user-attachments/assets/d0dda935-edb8-46dc-9d38-9c1d4b42f47d" />

Crea el archivo de credenciales:

<img width="1134" height="717" alt="imagen" src="https://github.com/user-attachments/assets/1c510d10-21cd-4438-8bbe-c12ecb05d5e9" />

Crea el VirtualHost de departamentos.centro.intranet con autenticación básica:

Bashsudo nano /etc/apache2/sites-available/departamentos.centro.intranet.conf

Pega esta configuración:

<img width="1202" height="747" alt="imagen" src="https://github.com/user-attachments/assets/f9473f9e-75b3-4be7-a0fe-7c9c7337a302" />

Activa el sitio y recarga Apache:

<img width="1136" height="198" alt="imagen" src="https://github.com/user-attachments/assets/842097f3-4152-47e3-b6f4-d6bd1c61f373" />

Se ha activado el módulo wsgi en Apache y desplegado una aplicación web en Python en departamentos.centro.intranet.
Para restringir el acceso únicamente al personal autorizado, se ha configurado autenticación básica HTTP (AuthType Basic) mediante un archivo de contraseñas generado con htpasswd. 

## 4. Instalación y configuración de AWStats

Instala awstats, habilita cgi y crea la configuración específica para centro.intranet:

<img width="1139" height="719" alt="imagen" src="https://github.com/user-attachments/assets/9af698c9-4053-4bf1-aa54-2114516ed2f8" />

Revisa o ajusta estas líneas clave dentro de /etc/awstats/awstats.centro.intranet.conf:

<img width="1138" height="721" alt="imagen" src="https://github.com/user-attachments/assets/69b49c40-8a08-45b4-93fb-9cde671468b2" />

Genera las estadísticas iniciales y comprueba los permisos del directorio de datos de AWStats:

<img width="1197" height="753" alt="imagen" src="https://github.com/user-attachments/assets/38811894-6798-4b56-b2f4-6613a2e3e9cf" />

Accede en el navegador a [http://centro.intranet/cgi-bin/awstats.pl?config=centro.intranet](http://centro.intranet/cgi-bin/awstats.pl?config=centro.intranet).

<img width="1134" height="677" alt="imagen" src="https://github.com/user-attachments/assets/e7367436-f961-4c73-94d5-3f1d33ba8032" />

Se ha instalado y configurado AWStats para analizar los registros de acceso (access.log) generados por Apache y ofrecer estadísticas web de visitas, peticiones y clientes mediante CGI.

## 5. Segundo servidor web (servidor2.centro.intranet en puerto 8080) + PHP + phpMyAdmin 

Instala Nginx, PHP-FPM y phpmyadmin:

<img width="1125" height="664" alt="imagen" src="https://github.com/user-attachments/assets/24f46989-e30a-465c-8ee5-abf4bd946327" />

<img width="1131" height="214" alt="imagen" src="https://github.com/user-attachments/assets/027fc9be-0caf-4012-8882-0fb5acbb3d8f" />

Comprueba qué socket PHP-FPM tienes activo y crea el bloque de servidor para servidor2.centro.intranet escuchando en el puerto 8080:

Bashls /run/php/
sudo nano /etc/nginx/sites-available/servidor2.centro.intranet

Pega esta configuración:   

<img width="1133" height="715" alt="imagen" src="https://github.com/user-attachments/assets/574ef1ea-dcac-42e4-8ea9-724462593a7e" />

Crea un index.php de prueba, activa el sitio en Nginx y reinicia servicios:

<img width="1134" height="719" alt="imagen" src="https://github.com/user-attachments/assets/95f63f06-8507-4601-9198-c31ecd2f6c6e" />

Prueba [http://servidor2.centro.intranet:8080](http://servidor2.centro.intranet:8080) 

<img width="871" height="628" alt="imagen" src="https://github.com/user-attachments/assets/129394bc-abff-4726-8b3e-f5180652691f" />


Se ha desplegado un segundo servidor web con Nginx escuchando en el puerto 8080 bajo el dominio servidor2.centro.intranet




