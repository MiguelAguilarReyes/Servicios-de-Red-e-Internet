
# Actividad #8: Configuración de Virtual Hosts

En esta práctica se configura el alojamiento virtual basado en nombres (*Name-based Virtual Hosting*) en **Apache HTTP Server 2.4** sobre **Ubuntu** en Proxmox (`miguel@miguel-Standard-PC-i440FX-PIIX-1996`), permitiendo servir múltiples sitios web independientes (`ejemplo.com` y `pruebas.com` / `prueba.com`) desde un único servidor.

---

## Resumen teórico (Documentación oficial de Apache)

- **Virtual Host (Hosting Virtual):** Permite ejecutar más de un sitio web en una misma máquina física o virtual.
- **Tipos de Virtual Hosts:**
  - **Basados en IP (*IP-based*):** Cada sitio web dispone de una dirección IP distinta.
  - **Basados en nombre (*Name-based*):** Varios dominios comparten una misma dirección IP; Apache distingue qué web servir leyendo la cabecera HTTP `Host` enviada por el navegador.
- **Directivas principales:** `<VirtualHost>`, `ServerName` (dominio principal), `ServerAlias` (dominios alternativos como `www.`) y `DocumentRoot` (carpeta raíz del sitio).

---

## Paso 1: Crear la estructura de directorios

Por defecto, Apache sirve archivos desde `/var/www/html`. Para alojar dos sitios independientes, creamos un directorio raíz (`public_html`) para cada dominio dentro de `/var/www/`.

```bash
sudo mkdir -p /var/www/[ejemplo.com/public_html](https://ejemplo.com/public_html)
sudo mkdir -p /var/www/[pruebas.com/public_html](https://pruebas.com/public_html)

```

<img width="886" height="421" alt="imagen" src="https://github.com/user-attachments/assets/afe91d6f-172f-4657-b411-a2ece7bb5770" />

---

## Paso 2: Asignar permisos y propiedades

Cambiamos el propietario de los directorios para que nuestro usuario habitual (`$USER`, es decir, `miguel`) pueda editar el contenido web sin necesidad de usar `sudo` constantemente, y aseguramos los permisos de lectura (`755`) en `/var/www` para que el servidor pueda mostrar el contenido.

```bash
sudo chown -R $USER:$USER /var/www/[ejemplo.com/public_html](https://ejemplo.com/public_html)
sudo chown -R $USER:$USER /var/www/[pruebas.com/public_html](https://pruebas.com/public_html)

```

<img width="886" height="421" alt="imagen" src="https://github.com/user-attachments/assets/b46a04c1-f98f-4512-afe5-70f14f8bcb21" /> 

```bash
sudo chmod -R 755 /var/www

```

<img width="886" height="421" alt="imagen" src="https://github.com/user-attachments/assets/3a126749-09e8-4b63-b31f-5bf2f09e89b6" />

---

## Paso 3: Crear páginas de demostración para cada Virtual Host

Creamos un archivo `index.html` distinto en cada carpeta para poder comprobar visualmente que Apache distingue ambos sitios web.

### 3.1. Página para `ejemplo.com`

```bash
nano /var/www/[ejemplo.com/public_html/index.html](https://ejemplo.com/public_html/index.html)

```

Contenido:

```html
<html>
  <head>
    <title>Bienvenido a Ejemplo.com!</title>
  </head>
  <body>
    <h1>¡Éxito! El virtual host ejemplo.com esta funcionando!</h1>
  </body>
</html>

```

<img width="886" height="421" alt="imagen" src="https://github.com/user-attachments/assets/7b3578c1-70d0-41fb-84d9-b1dc2767f502" />

### 3.2. Página para `pruebas.com`

```bash
nano /var/www/[pruebas.com/public_html/index.html](https://pruebas.com/public_html/index.html)

```

Contenido:

```html
<html>
  <head>
    <title>Bienvenido a Pruebas.com!</title>
  </head>
  <body>
    <h1>¡Éxito! El Virtual Host pruebas.com esta funcionando!</h1>
  </body>
</html>

```

<img width="886" height="341" alt="imagen" src="https://github.com/user-attachments/assets/d19a3b88-fd9e-427e-aacf-8afb02eb88b8" />

---

## Paso 4: Crear los archivos de configuración de cada Virtual Host

Apache almacena las configuraciones de los sitios disponibles en `/etc/apache2/sites-available/`. Tomamos como plantilla el archivo `000-default.conf` y lo abrimos con permisos de administrador para personalizar las directivas del bloque `<VirtualHost *:80>` (que atiende las peticiones al puerto 80 de HTTP).

### 4.1. Configurar `ejemplo.com.conf`

```bash
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/ejemplo.com.conf
sudo nano /etc/apache2/sites-available/ejemplo.com.conf

```

<img width="886" height="344" alt="imagen" src="https://github.com/user-attachments/assets/d41a4cb8-a54c-4e43-9008-74b9d0dad00a" />

Dejamos el archivo con la siguiente estructura:

```apache
<VirtualHost *:80>
    ServerAdmin admin@ejemplo.com
    ServerName ejemplo.com
    ServerAlias [www.ejemplo.com](https://www.ejemplo.com)
    DocumentRoot /var/www/[ejemplo.com/public_html](https://ejemplo.com/public_html)
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

```

<img width="886" height="345" alt="imagen" src="https://github.com/user-attachments/assets/7a810a76-1a94-46df-a498-dc344f3a58f7" />

### 4.2. Configurar `pruebas.com.conf`

Una vez configurado el primer Virtual Host, creamos el segundo copiando o editando la configuración y ajustando las directivas para el nuevo dominio:

```bash
sudo cp /etc/apache2/sites-available/ejemplo.com.conf /etc/apache2/sites-available/pruebas.com.conf
sudo nano /etc/apache2/sites-available/pruebas.com.conf

```

Modificamos las referencias para el segundo dominio:

```apache
<VirtualHost *:80>
    ServerAdmin admin@pruebas.com
    ServerName pruebas.com
    ServerAlias [www.pruebas.com](https://www.pruebas.com)
    DocumentRoot /var/www/[pruebas.com/public_html](https://pruebas.com/public_html)
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

```

<img width="886" height="343" alt="imagen" src="https://github.com/user-attachments/assets/4eb6f384-3e2f-4ba7-87d3-468ccc596c6e" />

---

## Paso 5: Habilitar los nuevos Virtual Hosts y reiniciar Apache

Utilizamos las herramientas de Apache para activar ambos Virtual Hosts y reiniciamos el servicio para que los cambios surtan efecto.

```bash
sudo a2ensite ejemplo.com.conf
sudo a2ensite pruebas.com.conf

```

<img width="886" height="342" alt="imagen" src="https://github.com/user-attachments/assets/6993d3ac-f16f-4430-8976-c4ae838de0d4" />

```bash
sudo service apache2 restart

```

<img width="886" height="351" alt="imagen" src="https://github.com/user-attachments/assets/8f740aee-88a5-4b73-8fcd-6615157bac47" />

---

## Paso 6: Configurar el archivo local `hosts` para pruebas

Si aún no estás utilizando nombres de dominio propios o DNS públicos, puedes probar la resolución local modificando temporalmente el archivo `/etc/hosts` en la máquina (`miguel`).

```bash
sudo nano /etc/hosts

```

Añadimos las líneas correspondientes al final del archivo:

```text
111.111.111.111 ejemplo.com
111.111.111.111 pruebas.com

```

<img width="886" height="343" alt="imagen" src="https://github.com/user-attachments/assets/c6fc0a75-8eca-49ca-86fd-3b80182908e0" />

---

## Paso 7: Verificación final en el navegador

Una vez aplicado el cambio, comprobamos en el navegador que ambos Virtual Hosts responden con su página correspondiente:

* `http://ejemplo.com`
* `http://pruebas.com` (o `prueba.com`)
<img width="886" height="220" alt="imagen" src="https://github.com/user-attachments/assets/4462f665-694e-4eea-a6b4-61d147df70c0" />

```

```

