# Bitácora de Infraestructura y Despliegue — Grupo 7

Aplicación: tablon-avisos (API Node.js + PostgreSQL + Nginx)

## Resumen de la infraestructura

| Máquina | Rol | IP | Servicios |
| :--- | :--- | :--- | :--- |
| dev-grupo7 | Desarrollo | 192.168.205.7 | Git, Node.js, PostgreSQL (tablon_dev) |
| pro-grupo7 | Producción | 192.168.205.17 | Nginx, Node.js, PostgreSQL (tablon_pro), tablon-api.service |

Índice

- [A1.1 Punto de partida](#a11-punto-de-partida-la-lista-de-las-siete-carencias)
- [A1.2 Las dos máquinas del grupo](#a12-las-dos-máquinas-del-grupo)
- [A1.3 Acceso y entorno de desarrollo](#a13-acceso-y-entorno-de-desarrollo-dev-grupo7)
- [A1.4 Endurecimiento de producción](#a14-endurecimiento-y-preparación-de-producción-pro-grupo7)
- [A1.5 Despliegue en producción](#a15-despliegue-y-configuración-de-producción-pro-grupo7)
- [A1.6 Actualización, vuelta atrás y medición](#a16-actualización-de-versión-vuelta-atrás-y-medición-de-disponibilidad)

---

## A1.1 Punto de partida: la lista de las siete carencias

Situación inicial del proyecto en local (XAMPP):

| Aspecto | Situación inicial |
| :--- | :--- |
| Credenciales de la base de datos | Se usa root y no requiere contraseña. |
| Cómo se arranca | Iniciar el panel de XAMPP, arrancar Apache y MySQL y abrir http://localhost/proyectoMercado/index.php. |
| Dónde se registran los errores | En local, en C:\xampp\php\logs\php_error_log. |
| Versión de PHP | PHP 8.2.12; mi compañero tiene la misma, instalada manualmente. |

---

## A1.2 Las dos máquinas del grupo

Objetivo: crear dos máquinas Debian 13 idénticas en origen (desarrollo y producción).

1. Máquina base. Debian 13, instalación mínima sin entorno gráfico, con administración y acceso remoto:
   bash
   apt update && apt install -y sudo openssh-server
   
2. Clonado. Convertimos la base en plantilla y generamos dos clones completos (dev-grupo7 y pro-grupo7), regenerando las MAC para evitar colisiones en la red del aula.
3. Red estática en /etc/network/interfaces:

   | Máquina | IP |
   | :--- | :--- |
   | dev-grupo7 | 192.168.205.7 |
   | pro-grupo7 | 192.168.205.17 |

4. Verificación. ping entre ambas e instantánea recien-clonada en las dos antes de configurar servicios.

> Hardware asignado (vCPU, RAM, disco) y direccionamiento: infra/maquinas.md.

---

## A1.3 Acceso y entorno de desarrollo (dev-grupo7)

Objetivo: acceso solo por clave SSH y entorno funcional de la aplicación.

### Acceso SSH

1. Claves. Cada miembro genera su par (ssh-keygen -t ed25519 o rsa) y se añaden todas las públicas a authorized_keys del usuario grupo7:
   bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   nano ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   
2. Cierre de contraseñas. Con todos accediendo sin contraseña, ponemos PasswordAuthentication no en /etc/ssh/sshd_config y reiniciamos el servicio SSH:
   bash
   sudo systemctl restart ssh
   
   Comprobación: una conexión sin clave registrada se rechaza con Permission denied (publickey).

### Entorno de desarrollo

3. Instalación y datos. Git, Node.js y PostgreSQL; clonado del repositorio; carga del esquema y datos de ejemplo:
   bash
   sudo apt update && sudo apt install -y git nodejs npm postgresql
   git clone [https://github.com/esrora/tablon-avisos.git](https://github.com/esrora/tablon-avisos.git) ~/tablon-avisos
   sudo -u postgres psql -c "CREATE DATABASE tablon_dev;"
   sudo -u postgres psql -d tablon_dev -f ~/tablon-avisos/db/init.sql
   
4. Arranque de la API (puerto 3000) tras configurar api/.env:
   bash
   cd ~/tablon-avisos/api && npm install
   npm start
   curl -s http://localhost:3000/api/version
   
   Comprobación: responden /api/version y /api/avisos.

> Órdenes exactas y salidas: infra/acceso.md.

---

## A1.4 Endurecimiento y preparación de producción (pro-grupo7)

Objetivo: dejar producción mínima y segura antes de desplegar.

1. Usuario de servicio tablon, sin shell interactiva:
   bash
   sudo useradd -r -s /usr/sbin/nologin tablon
   sudo su - tablon
   # Salida: This account is currently not available.
   
2. Directorio de despliegue /opt/tablon, propiedad de tablon:
   bash
   sudo mkdir -p /opt/tablon
   sudo chown -R tablon:tablon /opt/tablon
   ls -ld /opt/tablon
   
3. Cortafuegos ufw: denegar todo lo entrante y abrir solo SSH, HTTP y HTTPS:

   | Puerto | Servicio | Estado |
   | :--- | :--- | :--- |
   | 22/tcp | SSH | Permitido |
   | 80/tcp | HTTP | Permitido |
   | 443/tcp | HTTPS | Permitido |
   | Resto | — | Denegado |

   bash
   sudo apt update && sudo apt install -y ufw
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw allow 22/tcp && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
   sudo ufw enable
   sudo ufw status verbose
   
4. Nginx instalado, habilitado en el arranque y sirviendo en el puerto 80:
   bash
   sudo apt install -y nginx
   sudo systemctl enable --now nginx
   curl -I http://localhost
   
5. Puerto de la API cerrado al exterior. Desde dev-grupo7 probamos el 3000 de pro-grupo7:
   bash
   curl --max-time 3 [http://192.168.205.17:3000/api/version](http://192.168.205.17:3000/api/version)
   # Salida: curl: (28) Connection timed out after 3002 milliseconds
   
   El timeout confirma que la API solo es accesible a través de Nginx.

---

## A1.5 Despliegue y configuración de producción (pro-grupo7)

Objetivo: llevar la versión 1.0.0 a producción como servicio que arranca solo.

1. Base de datos de producción (solo estructura, sin datos de prueba):
   bash
   sudo apt update && sudo apt install -y nodejs postgresql
   sudo -u postgres psql -c "CREATE DATABASE tablon_pro;"
   sudo -u postgres psql -d tablon_pro -f schema.sql
   
2. Artefacto 1.0.0 en dev-grupo7: dependencias solo de producción, empaquetado sin api/.env y envío por scp:
   bash
   cd ~/tablon-avisos/api && npm ci --omit=dev && cd ..
   mkdir -p ~/artefactos
   tar czf ~/artefactos/tablon-1.0.0.tgz --exclude=api/.env api web
   scp ~/artefactos/tablon-1.0.0.tgz grupo7@192.168.205.17:/tmp/
   
3. Despliegue en /opt/tablon. Extraemos el paquete y ajustamos permisos:
   bash
   sudo tar xzf /tmp/tablon-1.0.0.tgz -C /opt/tablon
   sudo chown -R tablon:tablon /opt/tablon
   
   Creamos /opt/tablon/api/.env con la configuración de producción: NODE_ENV=produccion, APP_VERSION=1.0.0 y credenciales de PostgreSQL.
4. Servicio systemd tablon-api.service: usuario tablon, EnvironmentFile=/opt/tablon/api/.env, Restart=always:
   bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now tablon-api
   
5. Nginx como proxy inverso (/etc/nginx/sites-available/tablon):
   - / sirve /opt/tablon/web.
   - /api/ redirige a http://127.0.0.1:3000.

   Nombre de dominio: 192.168.205.17 grupo7.aula.local en /etc/hosts, y el cliente web apunta a él en /opt/tablon/web/config.js:
   javascript
   const CONFIG = {
     API_URL: '[http://grupo7.aula.local](http://grupo7.aula.local)',
   };
   
6. Verificación tras reinicio completo (sudo reboot):
   bash
   systemctl is-enabled tablon-api nginx postgresql
   # enabled / enabled / enabled
   systemctl is-active tablon-api nginx postgresql
   # active / active / active
   curl -sS [http://grupo7.aula.local/api/version](http://grupo7.aula.local/api/version)
   # {"version":"1.0.0","commit":"sin-commit","entorno":"produccion","minClientVersion":"0.0.0"}
   journalctl -u tablon-api -n 5 --no-pager
   

> Configuración de Nginx, unidad systemd y capturas: infra/despliegue.md.

---

## A1.6 Actualización de versión, vuelta atrás y medición de disponibilidad

Objetivo: medir cuántos segundos se queda sin servicio la aplicación al desplegar a mano.
Secuencia: 1.0.0 → 1.1.0 → 1.0.0 → 1.1.0.

### 1. Preparación de la versión 1.1.0, empaquetado y envío (dev-grupo7)

| Elemento | Valor |
| :--- | :--- |
| Cambio visible | Cabecera de web/index.html: <h1>Tablón de avisos del aula</h1> |
| Número de versión | 1.1.0 (npm version 1.1.0 --no-git-tag-version en api/package.json) |
| Commit | 2df0a9f |
| Artefacto | ~/artefactos/tablon-1.1.0.tgz (excluyendo api/.env) |

Comandos ejecutados en dev-grupo7 (192.168.205.7) para modificar el código, subir la versión, generar el nuevo artefacto y transferirlo a producción:

bash
# 1. Modificar la cabecera en web/index.html
cd ~/tablon-avisos
sed -i 's|<h1>.*</h1>|<h1>Tablón de avisos del aula</h1>|' web/index.html

# 2. Incrementar la versión en api/package.json y registrar el commit
cd ~/tablon-avisos/api
npm version 1.1.0 --no-git-tag-version
cd ~/tablon-avisos
git commit -am "Version 1.1.0: cambio de cabecera en index.html"

# 3. Instalar dependencias limpias de producción y crear el artefacto .tgz (sin api/.env)
cd ~/tablon-avisos/api && npm ci --omit=dev && cd ~/tablon-avisos
tar czf ~/artefactos/tablon-1.1.0.tgz --exclude=api/.env api web

# 4. Transferir el artefacto por SSH (scp) a /tmp de pro-grupo7
scp ~/artefactos/tablon-1.1.0.tgz grupo7@192.168.205.17:/tmp/


### 2. Testigo de disponibilidad (testigo.sh)

Se ejecuta en dev-grupo7 (~/medicion/testigo.sh) durante toda la prueba (938 s). Cada segundo consulta la API y anota hora y código HTTP:

bash
#!/bin/bash
# testigo.sh - consulta cada segundo y registra hora + código HTTP
while true; do
  echo "$(date +%T) $(curl -s -o /dev/null -w '%{http_code}' [http://grupo7.aula.local/api/version](http://grupo7.aula.local/api/version))"
  sleep 1
done


- Resultado: testigo.txt (entregado en infra/testigo.txt), una línea HH:MM:SS código por segundo.
- Criterio de corte: cualquier código distinto de 200 (incluido 000, fallo de conexión).

### 3. Procedimiento de cada despliegue (pro-grupo7)

Comandos ejecutados en pro-grupo7 (192.168.205.17) para desplegar la versión 1.1.0 conservando .env y web/config.js:

bash
# 1. Parar el servicio
sudo systemctl stop tablon-api

# 2. Extraer el artefacto en /opt/tablon sin sobrescribir api/.env ni web/config.js
sudo tar xzf /tmp/tablon-1.1.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js

# 3. Restaurar el propietario recursivo a tablon:tablon
sudo chown -R tablon:tablon /opt/tablon

# 4. Actualizar APP_VERSION en /opt/tablon/api/.env
sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.1.0|' /opt/tablon/api/.env

# 5. Arrancar de nuevo el servicio y comprobar la versión desplegada
sudo systemctl start tablon-api
sleep 1
curl -s http://localhost/api/version


(Para la vuelta atrás a 1.0.0 se repitió exactamente este mismo bloque usando /tmp/tablon-1.0.0.tgz y cambiando APP_VERSION=1.0.0 en .env).

### 4. Resultados

| Operación | Versión | Franja medida (testigo.txt) | Duración total | Segundos sin servicio |
| :--- | :---: | :---: | :---: | :---: |
| 1. Primer despliegue | 1.0.0 → 1.1.0 | 17:16:44 – 17:17:46 | 63 s | *63 s* |
| 2. Vuelta atrás | 1.1.0 → 1.0.0 | 17:19:15 – 17:19:29 | 15 s | *15 s* |
| 3. Segundo despliegue | 1.0.0 → 1.1.0 | 17:19:51 – 17:20:23 | 33 s | *33 s* |
| *Total* | — | — | *111 s* | *111 s* |

Disponibilidad durante la medición: (938 − 111) / 938 ≈ 88,2 %.

> Tabla completa y evidencias: infra/medicion.md.

### 5. Comparación: primer frente a segundo despliegue

- El primer despliegue tuvo *63 s* sin servicio y el segundo *33 s: **30 s menos* (casi la mitad).
- El procedimiento y el artefacto eran los mismos, así que la diferencia viene de la ejecución manual: la primera vez fuimos consultando la guía y ejecutando comando a comando, mientras que en el segundo despliegue ya conocíamos el orden exacto y encadenamos las órdenes.
- La vuelta atrás (*15 s*) fue la más corta porque el artefacto tablon-1.0.0.tgz ya estaba transferido en /tmp de pro-grupo7 y reutilizamos los comandos del historial de terminal.
- Conclusión: el corte depende del tiempo humano entre stop y start, no del tiempo técnico de arrancar la API.

### 6. Problemas encontrados al desplegar a mano

| # | Problema | Consecuencia |
| :-: | :--- | :--- |
| 1 | La API se para antes de extraer y no vuelve hasta acabar todos los pasos | Corte inevitable de decenas de segundos |
| 2 | tar con sudo deja ficheros de root | Sin chown -R tablon:tablon la API no arranca o no lee los ficheros |
| 3 | APP_VERSION se edita a mano en .env | La versión mostrada puede no coincidir con el artefacto |
| 4 | Transferencia manual por scp a /tmp | Pasos repetidos y fáciles de equivocar (ruta, IP, artefacto) |
| 5 | No hay comprobación automática (health check) | Solo sabemos que volvió el servicio mirando testigo.txt o con curl |
| 6 | La vuelta atrás exige repetir todo el proceso | El rollback no es un solo paso |

### 7. Propuesta razonada para reducir el corte

Qué lo provoca. La API está parada durante todo el bloque extraer → chown → editar .env → arrancar, y todo se hace a mano. El corte es el tiempo de esos pasos, no el de arrancar Node.

Propuesta: despliegue por versiones con enlace simbólico y script.

1. Preparar sin parar nada: extraer en /opt/tablon/releases/1.1.0 con permisos y .env listos (el .env y config.js compartidos viven fuera de las releases y se enlazan).
2. Enlace current: /opt/tablon/current apunta a la release activa; systemd y Nginx usan current.
3. Conmutar al instante:
   bash
   ln -sfn /opt/tablon/releases/1.1.0 /opt/tablon/current
   sudo systemctl restart tablon-api
   
   El corte se reduce al reinicio de la API (1–3 s).
4. Rollback en un paso: repetir el paso anterior apuntando a la release previa, que sigue en disco (sin scp ni extracción).
5. Script desplegar.sh con comprobación final (curl /api/version debe devolver la versión esperada) para eliminar el factor humano.
6. Mejora adicional: el front estático lo sirve Nginx y no necesita parar la API; con dos instancias (puertos 3000 y 3001) y un upstream en Nginx se podría llegar a corte cero (blue-green).

Resultado esperado: pasar de 33–63 s a unos pocos segundos, independientemente de quién ejecute el despliegue. Se validaría repitiendo la medición con testigo.sh.
