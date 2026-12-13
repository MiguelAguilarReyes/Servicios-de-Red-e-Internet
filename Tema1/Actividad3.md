# Actividad #3: Arquitectura y Directivas Principales en Apache2 (Ubuntu)

---

## 1. Clasificación Rápida por Ámbito y Rutas en Ubuntu

Para no depender de una estructura tabular idéntica, a continuación se agrupan las directivas según su **función principal en la jerarquía de configuración** de Debian/Ubuntu (`/etc/apache2/`):

### A. Control de Flujo y Modularidad del Servidor
* **`<IfModule>`**
  * **Ámbitos válidos:** `server config`, `virtual host`, `directory`, `.htaccess`.
  * **Ficheros donde aparece:** `/etc/apache2/apache2.conf`, `/etc/apache2/ports.conf`, `/etc/apache2/mods-available/*.conf`, `/etc/apache2/sites-available/*.conf` y `/var/www/html/.htaccess`.
  * **Comportamiento base:** Carece de valor por defecto; actúa exclusivamente como evaluador lógico condicional.
* **`LoadModule`**
  * **Ámbitos válidos:** `server config`, `virtual host`.
  * **Ficheros donde aparece:** Declaraciones en `/etc/apache2/mods-available/*.load`, enlaces activos en `/etc/apache2/mods-enabled/*.load` y bibliotecas compiladas en `/usr/lib/apache2/modules/*.so`.
  * **Comportamiento base:** No carga ningún módulo automáticamente; solo enlaza aquellos declarados en los ficheros `.load` activos.
* **`Include` e `IncludeOptional`**
  * **Ámbitos válidos:** `server config`, `virtual host`, `directory`.
  * **Ficheros donde aparece:** Principalmente en `/etc/apache2/apache2.conf` (para importar `ports.conf`, `mods-enabled/`, `conf-enabled/` y `sites-enabled/`).
  * **Comportamiento base:** Sin valor predeterminado; exige indicar una ruta de fichero o un comodín.

### B. Contenedores de Rutas, Archivos y Peticiones
* **`<Directory>`**
  * **Ámbitos válidos:** `server config`, `virtual host`.
  * **Ficheros donde aparece:** `/etc/apache2/apache2.conf`, `/etc/apache2/sites-available/*.conf` y `/etc/apache2/conf-available/*.conf`.
  * **Comportamiento base:** Mientras que el núcleo estándar de Apache permite el acceso total en `<Directory />`, Ubuntu lo restringe por seguridad mediante `Require all denied`.
* **`<Files>` y `<FilesMatch>`**
  * **Ámbitos válidos:** `server config`, `virtual host`, `directory`, `.htaccess`.
  * **Ficheros donde aparece:** `/etc/apache2/apache2.conf`, `/etc/apache2/sites-available/*.conf` y `/var/www/html/.htaccess`.
  * **Comportamiento base:** Sin valor predeterminado; solo se aplica si el nombre del archivo solicitado coincide con el patrón.
* **`<Location>`**
  * **Ámbitos válidos:** `server config`, `virtual host`.
  * **Ficheros donde aparece:** `/etc/apache2/apache2.conf`, `/etc/apache2/mods-available/*.conf`, `/etc/apache2/conf-available/*.conf` y `/etc/apache2/sites-available/*.conf`.
  * **Comportamiento base:** Sin valor predeterminado; evalúa coincidencias directamente sobre la URL de la petición.

### C. Alojamiento Virtual y Configuración Descentralizada
* **`<VirtualHost>`**
  * **Ámbitos válidos:** `server config`.
  * **Ficheros donde aparece:** Plantillas en `/etc/apache2/sites-available/*.conf` (como `000-default.conf`) y enlaces simbólicos activos en `/etc/apache2/sites-enabled/*.conf`.
  * **Comportamiento base:** Si ninguna directiva `ServerName` coincide con el dominio solicitado, Apache sirve el primer bloque `<VirtualHost>` cargado para esa IP y puerto.
* **`.htaccess`**
  * **Ámbitos válidos:** `directory`.
  * **Ficheros donde aparece:** Dentro de cualquier directorio web publicado, habitualmente `/var/www/html/.htaccess` o sus subcarpetas.
  * **Comportamiento base:** El nombre por defecto viene fijado por `AccessFileName .htaccess`, pero Ubuntu lo mantiene deshabilitado por defecto con `AllowOverride None`.

---

## 2. Ficha Técnica Detallada por Directiva

### 1. `<IfModule>` (Evaluación Condicional)
* **Propósito técnico:** Encierra bloques de directivas que únicamente serán interpretados si un módulo concreto está disponible en el servidor (ya sea compilado de forma estática en el binario de Apache o cargado dinámicamente con `LoadModule`). Admite el prefijo `!` para ejecutar reglas cuando dicho módulo **no** está cargado.
* **Contextos permitidos:** `server config`, `virtual host`, `directory`, `.htaccess`.
* **Rutas de implementación en Ubuntu:**
  * `/etc/apache2/apache2.conf`
  * `/etc/apache2/ports.conf`
  * `/etc/apache2/mods-available/*.conf` (activados mediante enlace en `/etc/apache2/mods-enabled/`)
  * `/etc/apache2/sites-available/*.conf`
  * `/var/www/html/.htaccess`
* **Valor por defecto:** No aplica (estructura de control de flujo).
* **Referencia oficial:** *Apache Core - `<IfModule>`*.
* **Ejemplo de configuración en Ubuntu (`/etc/apache2/ports.conf`):**
```apache
<IfModule ssl_module>
    Listen 443
</IfModule>
