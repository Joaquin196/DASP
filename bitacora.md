# Bitácora de Infraestructura y Despliegue — Grupo 7

## Punto de partida

### Ejercicio A1.1: La lista de las siete carencias

1. Se utiliza `root` y no requiere contraseña.
  
2. Hay que iniciar el panel de control de XAMPP, abrir el servidor de Apache y MySQL y abrir la URL del proyecto (`http://localhost/proyectoMercado/index.php`).
  
3. Queda registrado en local en la ruta `C:\xampp\php\logs\php_error_log`.
  
4. Mi versión es PHP 8.2.12 y la de mi compañero es la misma, instalada manualmente.
   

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
2. Tras comprobar que todos los integrantes acceden sin contraseña, desactivamos la autenticación por contraseña en `/etc/ssh/sshd_config` (`PasswordAuthentication no`), reiniciamos el daemon (`sudo systemctl restart ssh`) y verificamos que las conexiones sin clave registrada son rechazadas (`Permission denied (publickey)`).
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

## Ejercicio A1.6: Actualización de versión, vuelta atrás y medición de disponibilidad

### 1. Preparación de la versión 1.1.0 (dev-grupo7)
- Cambiamos la cabecera de web/index.html a <h1>Tablón de avisos del aula</h1>.
- Subimos la versión con npm version 1.1.0 --no-git-tag-version (api/package.json).
- Registramos el commit 2df0a9f y generamos ~/artefactos/tablon-1.1.0.tgz excluyendo api/.env.

(Detalle y evidencias en infra/medicion.md.)

### 2. Testigo de disponibilidad (testigo.sh)
Script ejecutado en dev-grupo7 (~/medicion/testigo.sh) durante toda la prueba (938 s). Cada segundo consulta la API y anota la hora y el código HTTP:

bash
#!/bin/bash
# testigo.sh - consulta cada segundo y registra hora + código HTTP
while true; do
  codigo=$(curl -s -o /dev/null -m 1 -w "%{http_code}" http://grupo7.aula.local/api/version)
  echo "$(date +%H:%M:%S) $codigo" >> testigo.txt
  sleep 1
done

(Pegad aquí el contenido REAL de vuestro script si difiere.)

El fichero resultante testigo.txt se entrega en el repositorio (infra/testigo.txt). Cada línea es HH:MM:SS código; cuenta como corte toda línea con código distinto de 200 (incluido 000, que indica fallo de conexión).

### 3. Los tres ciclos de despliegue (pro-grupo7)
En cada operación: systemctl stop tablon-api → extraer el artefacto en /opt/tablon excluyendo api/.env y web/config.js → chown -R tablon:tablon /opt/tablon → actualizar APP_VERSION en .env → systemctl start tablon-api.

### Resultados (resumen; tabla completa en infra/medicion.md)

| Operación | Versión | Franja medida (testigo.txt) | Duración total | Segundos sin servicio |
| :--- | :---: | :---: | :---: | :---: |
| 1. Primer despliegue | 1.0.0 → 1.1.0 | 17:16:44 – 17:17:46 | <X> s | *63 s* |
| 2. Vuelta atrás | 1.1.0 → 1.0.0 | 17:19:15 – 17:19:29 | <X> s | *15 s* |
| 3. Segundo despliegue | 1.0.0 → 1.1.0 | 17:19:51 – 17:20:23 | <X> s | *33 s* |
| *Total* | — | — | <X> s | *111 s* |

Disponibilidad durante la medición: (938 − 111) / 938 ≈ *88,2 %*.

### Comparación entre el primer y el segundo despliegue
El primer despliegue de la 1.1.0 tuvo 63 s sin servicio y el segundo 33 s, es decir, 30 s menos (casi la mitad). El procedimiento y el artefacto eran idénticos, así que la diferencia no viene del sistema sino de la ejecución manual: <explicad vuestra causa real, p. ej. la primera vez íbamos consultando la guía y escribiendo comandos; la segunda ya sabíamos el orden>. La vuelta atrás (15 s) fue la más corta porque <p. ej. el artefacto 1.0.0 ya estaba en /tmp y teníamos los comandos en el historial>. Conclusión: el corte depende del tiempo humano entre stop y start, no del tiempo técnico de arrancar la API.

### Problemas encontrados al desplegar a mano
1. *Corte inherente al orden de pasos:* la API se detiene antes de extraer y no vuelve hasta terminar todos los pasos manuales.
2. *Riesgo de sobrescribir la configuración de producción:* al extraer el .tgz se pisan api/.env y web/config.js; hubo que acordarse de --exclude en cada operación.
3. *Permisos rotos tras extraer:* el tar con sudo deja ficheros de root; sin chown -R tablon:tablon /opt/tablon la API no arranca/lee bien.
4. *APP_VERSION manual:* hay que editar .env a mano en cada despliegue y la versión mostrada puede no coincidir con el artefacto si se olvida.
5. *Transferencia manual por scp a /tmp:* pasos repetidos y fáciles de equivocar (artefacto, ruta o IP incorrectos).
6. *Sin comprobación automática:* no hay health check; sabíamos que el servicio volvía solo mirando testigo.txt o haciendo curl a mano.
7. *Vuelta atrás poco inmediata:* requiere repetir todo el proceso con el artefacto anterior; el rollback no es un solo paso.
8. *Dependencia de comandos escritos de memoria:* el tiempo varía según quién lo ejecute (63 s vs 33 s con el mismo procedimiento).

(Conservad solo los que realmente os pasaron y añadid los que no estén; mínimo 5.)

### Propuesta razonada para reducir el corte
*Qué lo provoca:* en nuestro procedimiento la API está parada durante todo el bloque extraer → chown → editar .env → arrancar, y todo eso se hace a mano. El corte equivale al tiempo de esos pasos, no al de arrancar Node.

*Propuesta: despliegue por versiones con enlace simbólico + script.*
1. Preparar la nueva versión *sin parar nada*: extraer en /opt/tablon/releases/1.1.0, con chown y su .env ya listos (el .env y config.js compartidos viven fuera de las releases y se enlazan).
2. Mantener /opt/tablon/current como enlace a la release activa; la unidad systemd y Nginx apuntan a current.
3. Conmutar en un instante: ln -sfn /opt/tablon/releases/1.1.0 /opt/tablon/current && systemctl restart tablon-api. El corte se reduce al reinicio de la API (1–3 s).
4. *Rollback* = repetir el paso 3 apuntando a la release anterior, que sigue en disco (segundos, sin scp ni extracción).
5. Meter todo en un script desplegar.sh con comprobación final (curl /api/version debe dar la versión esperada), para eliminar el factor humano.
6. Mejora adicional: el front estático lo sirve Nginx, así que no necesita parar la API; y con dos instancias de la API (puertos 3000 y 3001) y upstream en Nginx se podría llegar a corte cero (blue-green).

*Resultado esperado:* pasar de 33–63 s a unos pocos segundos, y hacer el tiempo independiente de quién ejecute el despliegue. Se podría validar repitiendo la medición con testigo.sh.
