## Punto de partida

### Ejercicio A1.1: La lista de las siete carencias

1. Se utiliza ROOT y no requiere contraseña.
   - **Consecuencia con usuarios reales:** Cualquier atacante podría acceder a la base de datos con privilegios totales, permitiendo la lectura, modificación o borrado de todos los datos de los usuarios.

2. Hay que iniciar el panel de control de Xampp, abrir el servidor de Apache y mySQL y abrir la URL del proyecto (http://localhost/proyectoMercado/index.php).
   - **Consecuencia con usuarios reales:** Si el servidor se reinicia por un fallo eléctrico, la aplicación quedará caída indefinidamente hasta que alguien intervenga de forma manual.

3. Queda registrado en la ruta C:\xampp\php\logs\php_error_log.
   - **Consecuencia con usuarios reales:** Al estar los logs guardados de forma estática en una sola máquina sin monitorización, es imposible detectar errores o brechas de seguridad a tiempo.

4. Mi versión es la php 8.2.12 y la de mi compañero es la misma.
   - **Consecuencia con usuarios reales:** Al depender de instalaciones locales manuales sin aislamiento, cualquier actualización imprevista puede romper la compatibilidad y dejar la aplicación inaccesible.


## Ejercicio A1.2: Las dos máquinas del grupo

**Proceso de creación y comandos principales:**
1. Creamos la máquina base con Debian 13. Como el instalador de Debian deja `sudo` sin instalar si se pone contraseña de root, entramos como root e instalamos los paquetes esenciales:
   `apt update && apt install sudo openssh-server`
2. Convertimos la máquina en plantilla y la clonamos dos veces (`dev.grupo7` y `pro.grupo7`).
3. Asignamos las IPs estáticas editando el archivo de red y comprobamos conectividad.

**Errores y problemas documentados:**
* **Problema de red al clonar:** Para evitar que ambas máquinas colisionaran en la red local heredando la misma dirección MAC de la plantilla, nos aseguramos de que cada clon regenerara su propia MAC durante el proceso de clonación.
* Tras verificar con `ping 192.168.56.152` que se veían entre ellas correctamente, tomamos la instantánea `recien-clonada` en ambas.

---

## Ejercicio A1.3: Acceso y entorno de desarrollo

**Proceso de configuración SSH y comandos principales:**
1. Generamos las claves en nuestros equipos físicos locales usando:
   `ssh-keygen -t rsa`
2. Extrajimos la clave pública en Windows mediante `Get-Content ~/.ssh/id_rsa.pub` en PowerShell.
3. En la máquina virtual `dev.grupo7`, preparamos el directorio y el archivo de claves autorizadas:
   `mkdir -p ~/.ssh && chmod 700 ~/.ssh`
   `nano ~/.ssh/authorized_keys`
4. Tras verificar el acceso sin clave de los tres miembros procedimos a desactivar el acceso por contraseña clásica en `nano /etc/ssh/sshd_config` cambiando a `PasswordAuthentication no`, aplicando el cambio con `systemctl restart ssh`.
5. Instalamos el entorno necesario y levantamos la API:
   `apt install -y git php-cli php-mysql mariadb-server`
   `git clone https://github.com/esrora/tablon-avisos.git`
   `php -S 0.0.0.0:8000`

## Ejercicio A1.4: Endurecimiento y preparación del entorno de producción

**Proceso de configuración y comandos principales:**
1. Sobre la máquina virtual pro.grupo7, creamos el usuario de servicio dedicado al sistema, sin carpeta personal ni intérprete de órdenes, comprobando que se deniega el inicio de sesión:
   `sudo useradd -r -s /usr/sbin/nologin tablonsu - tablon`

2. Creamos el directorio exclusivo de la aplicación asignando al usuario de servicio como propietario:
   `sudo mkdir -p /opt/tablonsudo chown -R tablon:tablon /opt/tablon`
   
3. Instalamos y configuramos el cortafuegos ufw estableciendo una política restrictiva y permitiendo exclusivamente los puertos de administración y tráfico web:
   `sudo apt update && sudo apt install -y ufw`
   `sudo ufw default deny incomingsudo ufw default allow outgoing`
   `sudo ufw allow 22/tcp && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp`
   `sudo ufw enable`

4. Instalamos el servidor web Nginx y comprobamos que sirve la página de prueba por defecto en el puerto 80:
   `sudo apt install -y nginx`
   `sudo systemctl enable --now nginx`
   `curl -I http://localhost`

5. Verificamos desde la máquina dev.grupo7 que los puertos internos o de desarrollo de producción (como el puerto 3000) permanecen incomunicados y protegidos:
   `nc -zv 192.168.56.153 3000`

## Ejercicio A1.5: Despliegue y configuración del entorno de producción

**Proceso de configuración y comandos principales:**
1. Preparamos el entorno de base de datos en la máquina virtual pro.grupoN instalando Node.js y PostgreSQL, creando la base de datos de producción e importando el esquema sin incluir el archivo de datos iniciales en el artefacto:
   `sudo apt update && sudo apt install -y nodejs postgresql`
   `sudo -u postgres psql -c "CREATE DATABASE tablon_db;"`
   `sudo -u postgres psql -d tablon_db -f init.sql`

2. Construimos el artefacto de aplicación en dev.grupoN instalando únicamente las dependencias de producción y empaquetando la API junto al cliente web en un archivo comprimido que incluye la versión:
   `npm install --production`
   `tar -czvf tablon-v1.0.0.tgz dist/ package.json node_modules/ client/`
3. Transferimos el artefacto a pro.grupoN, creamos la ruta de despliegue correspondiente y desempaquetamos los ficheros en su directorio de destino:
   `sudo mkdir -p /opt/tablon`
   `sudo tar -xzvf tablon-v1.0.0.tgz -C /opt/tablon`

4. Escribimos y habilitamos el archivo de unidad de servicio de systemd (tablon-api.service) para garantizar la persistencia del proceso backend:
   `sudo nano /etc/systemd/system/tablon-api.service`
   `sudo systemctl daemon-reload`
   `sudo systemctl enable --now tablon-api.service`

5. Configuramos Nginx como proxy inverso para servir los archivos estáticos del cliente web y redirigir todo el tráfico del prefijo /api/ hacia el servicio local de la API:
   `sudo nano /etc/nginx/sites-available/tablon`
   `sudo ln -s /etc/nginx/sites-available/tablon /etc/nginx/sites-enabled/`
   `sudo systemctl restart nginx`

6. Ajustamos la configuración global del frontend en web/config.js definiendo la URL base del dominio o IP de producción:
   `nano /opt/tablon/client/web/config.js`

7. Reiniciamos la máquina virtual completa para verificar el arranque automático de todos los servicios de la pila:
   `sudo reboot`

8. Comprobamos desde el navegador y mediante comandos la respuesta del endpoint /api/version devolviendo el entorno de producción y la correcta visualización de los avisos del tablón:
   `curl -s http://localhost/api/version`











# Bitácora de Infraestructura y Despliegue — Grupo 7

## Punto de partida

### Ejercicio A1.1: La lista de las siete carencias

1. **Usuario de base de datos sin restricciones:** Se utiliza `root` y no requiere contraseña.
   - *Consecuencia con usuarios reales:* Cualquier atacante podría acceder a la base de datos con privilegios totales, permitiendo la lectura, modificación o borrado de todos los datos de los usuarios.
2. **Arranque manual de servicios:** Hay que iniciar el panel de control de XAMPP, abrir el servidor de Apache y MySQL y abrir la URL del proyecto (`http://localhost/proyectoMercado/index.php`).
   - *Consecuencia con usuarios reales:* Si el servidor se reinicia por un fallo eléctrico, la aplicación quedará caída indefinidamente hasta que alguien intervenga de forma manual.
3. **Gestión de registros (logs):** Queda registrado en local en la ruta `C:\xampp\php\logs\php_error_log`.
   - *Consecuencia con usuarios reales:* Al estar los logs guardados de forma estática en una sola máquina sin monitorización centralizada, es imposible detectar errores o brechas de seguridad a tiempo.
4. **Dependencia del entorno local:** Mi versión es PHP 8.2.12 y la de mi compañero es la misma, instalada manualmente.
   - *Consecuencia con usuarios reales:* Al depender de instalaciones locales manuales sin aislamiento, cualquier actualización imprevista puede romper la compatibilidad y dejar la aplicación inaccesible.

---

## Ejercicio A1.2: Las dos máquinas del grupo

*Proceso de creación y comandos principales:*
1. Creamos la máquina base con Debian 13 (instalación mínima sin entorno gráfico). Instalamos los paquetes esenciales de administración y acceso remoto:
   ```bash
   apt update && apt install -y sudo openssh-server
   ```
2. Convertimos la máquina base en plantilla y generamos dos clones completos (`dev-grupo7` y `pro-grupo7`), regenerando las direcciones MAC en ambos clones para evitar colisiones en la red del aula.
3. Configuramos el direccionamiento IP estático en `/etc/network/interfaces` en cada máquina:
   - **`dev-grupo7`:** `192.168.205.7`
   - **`pro-grupo7`:** `192.168.205.17`
4. Verificamos conectividad mutua mediante `ping` entre ambas máquinas y creamos la instantánea `recien-clonada` en ambas antes de iniciar la configuración de servicios.

*(El detalle completo de hardware asignado —vCPU, RAM y disco— y direccionamiento queda documentado en `infra/maquinas.md`).*

---

## Ejercicio A1.3: Acceso y entorno de desarrollo (`dev-grupo7`)

*Proceso de configuración SSH y entorno Node.js / PostgreSQL:*
1. Cada miembro del grupo generó su par de claves SSH (`ssh-keygen -t ed25519` / `rsa`) y añadimos todas las claves públicas al fichero de claves autorizadas del usuario `grupo7` en `dev-grupo7`:
   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   nano ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ```
2. Tras comprobar que todos los integrantes acceden sin contraseña, desactivamos la autenticación por contraseña en `/etc/ssh/sshd_config` (`PasswordAuthentication no`), reiniciamos el demonio (`sudo systemctl restart ssh`) y verificamos que las conexiones sin clave registrada son rechazadas (`Permission denied (publickey)`).
3. Instalamos Git, Node.js y PostgreSQL en `dev-grupo7`, clonamos el repositorio oficial de la aplicación y cargamos el esquema y datos de ejemplo:
   ```bash
   sudo apt update && sudo apt install -y git nodejs npm postgresql
   git clone [https://github.com/esrora/tablon-avisos.git](https://github.com/esrora/tablon-avisos.git) ~/tablon-avisos
   sudo -u postgres psql -c "CREATE DATABASE tablon_dev;"
   sudo -u postgres psql -d tablon_dev -f ~/tablon-avisos/db/init.sql
   ```
4. Configuramos `api/.env` y arrancamos la API Node.js en el puerto `3000`, verificando el funcionamiento de `/api/version` y `/api/avisos`:
   ```bash
   cd ~/tablon-avisos/api && npm install
   npm start
   curl -s http://localhost:3000/api/version
   ```

*(Las órdenes exactas y salidas de verificación de acceso y desarrollo están documentadas en `infra/acceso.md`).*

---

## Ejercicio A1.4: Endurecimiento y preparación del entorno de producción (`pro-grupo7`)

*Proceso de configuración y comandos principales:*
1. Creamos el usuario de servicio dedicado `tablon` sin directorio personal ni shell interactiva, y verificamos que no permite iniciar sesión:
   ```bash
   sudo useradd -r -s /usr/sbin/nologin tablon
   sudo su - tablon
   # Salida: This account is currently not available.
   ```
2. Creamos el directorio exclusivo de despliegue en `/opt/tablon` asignando la propiedad al usuario `tablon`:
   ```bash
   sudo mkdir -p /opt/tablon
   sudo chown -R tablon:tablon /opt/tablon
   ls -ld /opt/tablon
   ```
3. Instalamos y configuramos el cortafuegos `ufw` con política por defecto de denegación entrante, habilitando exclusivamente SSH (`22/tcp`), HTTP (`80/tcp`) y HTTPS (`443/tcp`):
   ```bash
   sudo apt update && sudo apt install -y ufw
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw allow 22/tcp && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
   sudo ufw enable
   sudo ufw status verbose
   ```
4. Instalamos Nginx, lo habilitamos en el arranque y comprobamos que sirve en el puerto `80`:
   ```bash
   sudo apt install -y nginx
   sudo systemctl enable --now nginx
   curl -I http://localhost
   ```
5. Comprobamos desde `dev-grupo7` (`192.168.205.7`) que el puerto interno de la API (`3000`) en `pro-grupo7` (`192.168.205.17`) permanece cerrado al exterior:
   ```bash
   curl --max-time 3 [http://192.168.205.17:3000/api/version](http://192.168.205.17:3000/api/version)
   # Salida: curl: (28) Connection timed out after 3002 milliseconds
   ```

*(Las salidas completas y reglas de cortafuegos están documentadas en `infra/produccion.md`).*

---

## Ejercicio A1.5: Despliegue y configuración del entorno de producción (`pro-grupo7`)

*Proceso de configuración y comandos principales:*
1. **Base de datos de producción:** Instalamos Node.js y PostgreSQL en `pro-grupo7`, creamos el usuario y la base de datos de producción e importamos únicamente el esquema (`schema.sql` / estructura sin datos de prueba):
   ```bash
   sudo apt update && sudo apt install -y nodejs postgresql
   sudo -u postgres psql -c "CREATE DATABASE tablon_pro;"
   sudo -u postgres psql -d tablon_pro -f schema.sql
   ```
2. **Construcción y transferencia del artefacto (`1.0.0`):** En `dev-grupo7`, instalamos exclusivamente las dependencias de producción (`--omit=dev`) y empaquetamos `api/` y `web/` excluyendo los ficheros sensibles de entorno (`api/.env`), transfiriéndolo por `scp` a `/tmp` de `pro-grupo7`:
   ```bash
   cd ~/tablon-avisos/api && npm ci --omit=dev && cd ..
   mkdir -p ~/artefactos
   tar czf ~/artefactos/tablon-1.0.0.tgz --exclude=api/.env api web
   scp ~/artefactos/tablon-1.0.0.tgz grupo7@192.168.205.17:/tmp/
   ```
3. **Despliegue en `/opt/tablon` y variables de entorno:** En `pro-grupo7`, extraemos el paquete en `/opt/tablon`, creamos el fichero `/opt/tablon/api/.env` con los parámetros de producción (`NODE_ENV=produccion`, `APP_VERSION=1.0.0`, credenciales de PostgreSQL) y ajustamos permisos:
   ```bash
   sudo tar xzf /tmp/tablon-1.0.0.tgz -C /opt/tablon
   sudo chown -R tablon:tablon /opt/tablon
   ```
4. **Servicio `systemd` (`tablon-api.service`):** Creamos la unidad `/etc/systemd/system/tablon-api.service` ejecutándose bajo el usuario `tablon` con `EnvironmentFile=/opt/tablon/api/.env` y `Restart=always`, y la habilitamos:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now tablon-api
   ```
5. **Proxy inverso en Nginx y resolución de nombres:** Configuramos el sitio en `/etc/nginx/sites-available/tablon` para servir `/opt/tablon/web` en `/` y redirigir `/api/` hacia `http://127.0.0.1:3000`. Añadimos `192.168.205.17 grupo7.aula.local` en `/etc/hosts` y apuntamos el cliente web al dominio de producción en `/opt/tablon/web/config.js`:
   ```javascript
   const CONFIG = {
     API_URL: '[http://grupo7.aula.local](http://grupo7.aula.local)',
   };
   ```
6. **Verificación tras reinicio completo:** Reiniciamos la máquina (`sudo reboot`) y comprobamos el arranque automático de los tres servicios, la respuesta de la API y los registros persistentes:
   ```bash
   systemctl is-enabled tablon-api nginx postgresql
   # enabled / enabled / enabled
   systemctl is-active tablon-api nginx postgresql
   # active / active / active
   curl -sS [http://grupo7.aula.local/api/version](http://grupo7.aula.local/api/version)
   # {"version":"1.0.0","commit":"sin-commit","entorno":"produccion","minClientVersion":"0.0.0"}
   journalctl -u tablon-api -n 5 --no-pager
   ```

*(Los ficheros de configuración de Nginx, la unidad `systemd` y las capturas del despliegue completo se encuentran en `infra/despliegue.md`).*

---

## Ejercicio A1.6: Actualización de versión, vuelta atrás y medición de disponibilidad

*Proceso de actualización controlada (`1.0.0` -> `1.1.0` -> `1.0.0` -> `1.1.0`):*
1. **Nueva versión (`1.1.0`) en `dev-grupo7`:** Modificamos la cabecera de `web/index.html` a `<h1>Tablón de avisos del aula</h1>`, incrementamos la versión a `1.1.0` en `api/package.json` (`npm version 1.1.0 --no-git-tag-version`), registramos el commit (`2df0a9f`) y generamos el artefacto `~/artefactos/tablon-1.1.0.tgz` excluyendo `api/.env`.
2. **Monitorización externa (`testigo.sh`):** Ejecutamos en `dev-grupo7` (`~/medicion/testigo.sh`) un script que consulta cada segundo `http://grupo7.aula.local/api/version` y registra la marca horaria junto al código HTTP en `testigo.txt` (`938` segundos totales monitorizados).
3. **Ejecución de los tres ciclos de despliegue en `pro-grupo7`:** En cada operación detuvimos `tablon-api`, extrajimos el artefacto correspondiente en `/opt/tablon` excluyendo `api/.env` y `web/config.js` para conservar la configuración de producción, restauramos `chown -R tablon:tablon /opt/tablon`, actualizamos `APP_VERSION` en `.env` y arrancamos de nuevo el servicio.

### Resultados de indisponibilidad medidos (`testigo.txt`)

| Operación | Versión desplegada | Franja horaria medida | Tiempo sin servicio (HTTP != 200) |
| :--- | :---: | :---: | :---: |
| **1. Primer despliegue** | `1.0.0` -> `1.1.0` | `17:16:44` – `17:17:46` | **63 segundos** |
| **2. Vuelta atrás (rollback)** | `1.1.0` -> `1.0.0` | `17:19:15` – `17:19:29` | **15 segundos** |
| **3. Segundo despliegue** | `1.0.0` -> `1.1.0` | `17:19:51` – `17:20:23` | **33 segundos** |
| **Total acumulado en operaciones** | — | — | **111 segundos** |

- **Análisis del tiempo de corte:** En el primer despliegue la indisponibilidad fue mayor (`63 s`) al ejecutarse los comandos por primera vez paso a paso; en las operaciones posteriores el tiempo se redujo a `15 s` y `33 s` al tener los artefactos preparados en `/tmp` y encadenar las órdenes de extracción, permisos y reinicio del servicio.
