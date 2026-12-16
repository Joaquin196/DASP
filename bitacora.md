# Bitácora de Infraestructura y Despliegue — Grupo 7

**Aplicación:** `tablon-avisos` (API Node.js + PostgreSQL + Nginx)

## Resumen de la infraestructura

| Máquina | Rol | IP | Servicios |
| :--- | :--- | :--- | :--- |
| `dev-grupo7` | Desarrollo | `192.168.205.7` | Git, Node.js, PostgreSQL (`tablon_dev`) |
| `pro-grupo7` | Producción | `192.168.205.17` | Nginx, Node.js, PostgreSQL (`tablon_pro`), `tablon-api.service` |

**Índice**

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
| **Credenciales de la base de datos** | Se usa `root` y no requiere contraseña. |
| **Cómo se arranca** | Iniciar el panel de XAMPP, arrancar Apache y MySQL y abrir `http://localhost/proyectoMercado/index.php`. |
| **Dónde se registran los errores** | En local, en `C:\xampp\php\logs\php_error_log`. |
| **Versión de PHP** | PHP 8.2.12; mi compañero tiene la misma, instalada manualmente. |

---

## A1.2 Las dos máquinas del grupo

**Objetivo:** crear dos máquinas Debian 13 idénticas en origen (desarrollo y producción).

1. **Máquina base.** Debian 13, instalación mínima sin entorno gráfico, con administración y acceso remoto:

   ```bash
   apt update && apt install -y sudo openssh-server
   ```

2. **Clonado.** Convertimos la base en plantilla y generamos dos clones completos (`dev-grupo7` y `pro-grupo7`), **regenerando las MAC** para evitar colisiones en la red del aula.
3. **Red estática** en `/etc/network/interfaces`:

   | Máquina | IP |
   | :--- | :--- |
   | `dev-grupo7` | `192.168.205.7` |
   | `pro-grupo7` | `192.168.205.17` |

4. **Verificación.** `ping` entre ambas e instantánea `recien-clonada` en las dos antes de configurar servicios.

> Hardware asignado (vCPU, RAM, disco) y direccionamiento: `infra/maquinas.md`.

### Guía paso a paso para recrear las máquinas

#### Parte A — Plantilla base (`debian-base-grupo7`)

1. **Crear la VM en Proxmox.** Entrar en `https://192.168.10.90:8006` con el usuario del grupo y pulsar **Crear VM** con estos valores:

   | Parámetro | Valor |
   | :--- | :--- |
   | Nombre / VM ID | `debian-base-grupo7` / `900` |
   | ISO | `debian-13-netinst.iso` |
   | Sistema | Marcar **Qemu Agent** |
   | Disco | 8 GiB |
   | CPU / Memoria | 1 núcleo / 1024 MiB |
   | Red | Puente `vmbr0` (el resto por defecto) |

2. **Instalar Debian** (arrancar la VM y abrir la consola de Proxmox). Puntos clave:

   | Pantalla | Valor |
   | :--- | :--- |
   | Nombre de la máquina | `debian` (provisional) |
   | Contraseña de root | Poner una (así Debian **no** instala `sudo` ni mete a `grupo7` en el grupo `sudo`; se arregla después) |
   | Usuario | `grupo7` |
   | Particionado | Guiado, todo el disco en una partición |
   | Selección de programas | Desmarcar el entorno de escritorio; dejar solo **servidor SSH** y utilidades estándar |

3. **Configurar y actualizar desde la consola.** Al iniciar sesión como `grupo7` aún no existe `sudo`.

   Pasar a root con el entorno completo:

   ```bash
   su -
   ```

   Actualizar los paquetes:

   ```bash
   apt update && apt upgrade -y
   ```

   Instalar `sudo`, el servidor SSH y el agente de invitado de QEMU:

   ```bash
   apt install -y sudo openssh-server qemu-guest-agent
   ```

   Activar e iniciar el agente de invitado:

   ```bash
   systemctl enable --now qemu-guest-agent
   ```

   Añadir a `grupo7` al grupo `sudo`:

   ```bash
   usermod -aG sudo grupo7
   ```

   Comprobar el grupo de `grupo7`:

   ```bash
   id grupo7
   ```

   Comprobar que SSH está habilitado y activo:

   ```bash
   systemctl is-enabled ssh; systemctl is-active ssh
   ```

   Apagar la máquina:

   ```bash
   poweroff
   ```

4. **Convertir en plantilla.** Con la VM apagada, clic derecho sobre `debian-base-grupo7` → **Convertir en plantilla** (confirmar con *Sí*). Ya no arranca directamente y solo sirve para clonar.

#### Parte B — Clones `dev-grupo7` y `pro-grupo7`

5. **Clonar la plantilla dos veces.** Clic derecho sobre la plantilla → **Clonar**, siempre en **Modo: Clon completo** (no enlazado, para que no dependa de la plantilla):

   | Clon | VM ID | Nombre |
   | :--- | :---: | :--- |
   | Primero | `901` | `dev-grupo7` |
   | Segundo | `902` | `pro-grupo7` |

6. **Ajustar recursos de cada clon:**

   | Clon | Núcleos | RAM | Disco |
   | :--- | :---: | :---: | :---: |
   | `dev-grupo7` | 2 | 2 GB | ampliado a 16 GB |
   | `pro-grupo7` | 1 | 1 GB | 10 GB |

7. **Identidad: `machine-id`, nombre de host y claves SSH.** Arrancar el clon y entrar en la consola de Proxmox.

   Comprobar el `machine-id` actual:

   ```bash
   cat /etc/machine-id
   ```

   Vaciarlo y generar uno nuevo:

   ```bash
   sudo truncate -s 0 /etc/machine-id
   ```

   ```bash
   sudo systemd-machine-id-setup
   ```

   Poner el nombre de host. **En `dev-grupo7`:**

   ```bash
   sudo hostnamectl set-hostname dev-grupo7
   ```

   ```bash
   sudo sed -i 's/debian/dev-grupo7/g' /etc/hosts
   ```

   **En `pro-grupo7`** (mismo proceso cambiando `dev` por `pro`):

   ```bash
   sudo hostnamectl set-hostname pro-grupo7
   ```

   ```bash
   sudo sed -i 's/debian/pro-grupo7/g' /etc/hosts
   ```

   Borrar y regenerar las claves de host SSH (en ambos clones):

   ```bash
   sudo rm -f /etc/ssh/ssh_host_* && sudo dpkg-reconfigure openssh-server
   ```

8. **IP fija y DNS (en `dev` y en `pro`).** Comprobar el nombre real de la interfaz (suele ser `ens18`):

   ```bash
   ip -br a
   ```

   Editar la red, cambiando `dhcp` por `static`:

   ```bash
   sudo nano /etc/network/interfaces
   ```

   Contenido para **`dev-grupo7`** (en `ens18`):

   ```text
   auto ens18
   iface ens18 inet static
       address 192.168.205.7/24
       gateway 192.168.205.1
   ```

   Para **`pro-grupo7`** el bloque es el mismo con `address 192.168.205.17/24`.

   Configurar el servidor de nombres:

   ```bash
   echo 'nameserver 192.168.205.1' | sudo tee /etc/resolv.conf
   ```

   Reiniciar la máquina:

   ```bash
   sudo reboot
   ```

   Verificar la IP en cada máquina:

   ```bash
   ip -4 -br a show ens18
   ```

   Hacer ping en ambos sentidos (desde `dev`; desde `pro` se hace `ping -c 3 192.168.205.7`) y comprobar **0 % de pérdida**:

   ```bash
   ping -c 3 192.168.205.17
   ```

9. **Instantánea `recien-clonada`.** En cada clon: pestaña **Instantáneas** → **Tomar instantánea**, nombre exacto `recien-clonada`, **sin incluir la RAM**.
10. **Tabla de entrega** (`infra/maquinas.md`):

    | Nombre | VMID | IP | Recursos | Para qué sirve |
    | :--- | :---: | :--- | :--- | :--- |
    | `debian-base-grupo7` | 900 | no arranca | 1 vCPU · 1 GB · 8 GB | Plantilla: Debian 13 mínimo con SSH, sudo y agente |
    | `dev-grupo7` | 901 | `192.168.205.7` | 2 vCPU · 2 GB · 16 GB | Desarrollo: se clona el proyecto, se prueba y se construye |
    | `pro-grupo7` | 902 | `192.168.205.17` | 1 vCPU · 1 GB · 10 GB | Producción: solo ejecuta el artefacto, con Nginx delante |

---

## A1.3 Acceso y entorno de desarrollo (`dev-grupo7`)

**Objetivo:** acceso solo por clave SSH y entorno funcional de la aplicación.

### Acceso SSH

1. **Claves.** Cada miembro genera su par (`ssh-keygen -t ed25519` o `rsa`) y se añaden todas las públicas a `authorized_keys` del usuario `grupo7`:

   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   ```

   ```bash
   nano ~/.ssh/authorized_keys
   ```

   ```bash
   chmod 600 ~/.ssh/authorized_keys
   ```

2. **Cierre de contraseñas.** Con todos accediendo sin contraseña, ponemos `PasswordAuthentication no` en `/etc/ssh/sshd_config` y reiniciamos el servicio SSH:

   ```bash
   sudo systemctl restart ssh
   ```

   **Comprobación:** una conexión sin clave registrada se rechaza con `Permission denied (publickey)`.

### Entorno de desarrollo

3. **Instalación y datos.** Git, Node.js y PostgreSQL; clonado del repositorio; carga del esquema y datos de ejemplo:

   ```bash
   sudo apt update && sudo apt install -y git nodejs npm postgresql
   ```

   ```bash
   git clone https://github.com/esrora/tablon-avisos.git ~/tablon-avisos
   ```

   ```bash
   sudo -u postgres psql -c "CREATE DATABASE tablon_dev;"
   ```

   ```bash
   sudo -u postgres psql -d tablon_dev -f ~/tablon-avisos/db/init.sql
   ```

4. **Arranque de la API** (puerto `3000`) tras configurar `api/.env`:

   ```bash
   cd ~/tablon-avisos/api && npm install
   ```

   ```bash
   npm start
   ```

   ```bash
   curl -s http://localhost:3000/api/version
   ```

   **Comprobación:** responden `/api/version` y `/api/avisos`.

> Órdenes exactas y salidas: `infra/acceso.md`.

### Guía paso a paso del acceso y del entorno

#### Parte A — Acceso por clave SSH (`dev-grupo7`, `192.168.205.7`)

1. **Generar el par de claves en tu equipo (no en el servidor).** En Linux o macOS (cambia el comentario por el tuyo):

   ```bash
   ssh-keygen -t ed25519 -C "pablo@elcampico"
   ```

   Aceptar la ruta por defecto y poner una frase de paso. `id_ed25519` es la clave **privada** (nunca sale de tu equipo) e `id_ed25519.pub` la **pública** (la única que se copia).

2. **Copiar la clave pública a `dev`.** En Linux / macOS:

   ```bash
   ssh-copy-id grupo7@192.168.205.7
   ```

   En Windows (PowerShell), donde no existe `ssh-copy-id`:

   ```powershell
   ssh-keygen -t ed25519 -C "pablo@elcampico"
   ```

   ```powershell
   type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh grupo7@192.168.205.7 "cat >> ~/.ssh/authorized_keys"
   ```

   > Usar siempre `>>` (nunca `>`) para no borrar las claves de los demás, y no pegar la clave a mano en un editor si se parte en dos líneas.

3. **Probar que se entra por clave.** Si entra sin pedir la contraseña de `grupo7` (como mucho pide tu frase de paso), ya funciona:

   ```bash
   ssh grupo7@192.168.205.7
   ```

4. **Comprobar claves y permisos en `dev-grupo7`.** Contar las claves (una línea por miembro):

   ```bash
   wc -l ~/.ssh/authorized_keys
   ```

   Ver a quién pertenece cada clave:

   ```bash
   cut -d' ' -f3 ~/.ssh/authorized_keys
   ```

   Ajustar los permisos (700 en `~/.ssh` y 600 en `authorized_keys`):

   ```bash
   chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
   ```

   Comprobarlos:

   ```bash
   ls -ld ~/.ssh ~/.ssh/authorized_keys
   ```

5. **Desactivar la contraseña sin quedarte fuera.** Antes: asegurarse de que **todos** entran por clave y dejar una sesión abierta de reserva sin cerrar hasta el final.

   ```bash
   sudo nano /etc/ssh/sshd_config
   ```

   Dejar estas dos líneas activas (sin `#` delante):

   ```text
   PasswordAuthentication no
   PubkeyAuthentication yes
   ```

   Validar la sintaxis y reiniciar solo si la validación no falla:

   ```bash
   sudo sshd -t && sudo systemctl restart ssh
   ```

   Desde **otra terminal**, comprobar que se sigue entrando con clave:

   ```bash
   ssh grupo7@192.168.205.7 "echo dentro"
   ```

   Comprobar que la contraseña ya no funciona (debe responder `Permission denied (publickey)`):

   ```bash
   ssh -o PubkeyAuthentication=no grupo7@192.168.205.7
   ```

6. **Si algo falla:**

   | Síntoma | Causa y solución |
   | :--- | :--- |
   | `ssh-copy-id: connection refused` | El servidor SSH no está instalado o arrancado. Desde la consola de Proxmox: `sudo apt install openssh-server` y `sudo systemctl status ssh`. |
   | Sigue pidiendo contraseña tras copiar la clave | Permisos demasiado abiertos o clave partida en dos líneas. Revisar `chmod 700 ~/.ssh` y `chmod 600 ~/.ssh/authorized_keys`. |
   | Alguien se queda fuera | Entrar por la consola de Proxmox, poner `PasswordAuthentication yes`, reiniciar `ssh` y repetir con calma. Anotarlo en `infra/acceso.md`. |

#### Parte B — Entorno de desarrollo

7. **Actualizar el sistema e instalar paquetes** (Git, curl, Node.js, npm, PostgreSQL y JDK con Maven):

   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

   ```bash
   sudo apt install -y git curl nodejs npm postgresql openjdk-21-jdk maven
   ```

   Anotar las versiones exactas instaladas:

   ```bash
   node --version; psql --version
   ```

8. **Clonar el repositorio del tablón** y revisar su contenido (incluye `db/init.sql`):

   ```bash
   git clone https://github.com/efa-elcampico/tablon-avisos.git
   ```

   ```bash
   cd tablon-avisos && ls
   ```

9. **Usuario y base de datos en PostgreSQL, y datos de ejemplo.** Crear el usuario `tablon` (pide contraseña) y la base de datos `tablon` con ese propietario:

   ```bash
   sudo -u postgres createuser tablon --pwprompt
   ```

   ```bash
   sudo -u postgres createdb tablon --owner=tablon
   ```

   Cargar los datos iniciales conectando como `tablon` por red local (así las tablas quedan a su nombre):

   ```bash
   psql -h localhost -U tablon -d tablon -f db/init.sql
   ```

   Comprobar que hay 4 avisos:

   ```bash
   psql -h localhost -U tablon -d tablon -c "SELECT count(*) FROM avisos;"
   ```

10. **Preparar el `.env` en `api/`.** Copiar la plantilla:

    ```bash
    cd api && cp .env.example .env
    ```

    Editarlo:

    ```bash
    nano .env
    ```

    Valores de desarrollo (con la contraseña que pusiste a `tablon`):

    ```text
    PORT=3000
    ENTORNO=desarrollo
    DB_HOST=localhost
    DB_NAME=tablon
    DB_USER=tablon
    DB_PASSWORD=tu_contraseña
    ```

11. **Instalar dependencias y arrancar la API** (se deja en primer plano en esa terminal):

    ```bash
    npm install
    ```

    ```bash
    node --env-file=.env server.js
    ```

12. **Comprobar la API desde tu equipo** (no desde `dev`). En desarrollo `/api/version` responde entorno `desarrollo` y versión `0.0.0-dev`:

    ```bash
    curl http://192.168.205.7:3000/api/version
    ```

    Debe devolver los cuatro avisos de ejemplo:

    ```bash
    curl http://192.168.205.7:3000/api/avisos | head -c 110
    ```

13. **Qué se entrega y qué NO se sube:**

    | | Contenido |
    | :--- | :--- |
    | **Se entrega** | `infra/acceso.md` con las órdenes exactas en orden y una captura del navegador en `http://192.168.205.7:3000/api/version` (con tu dirección). |
    | **No se sube** | El `.env` (comprobar que está en `.gitignore` antes del commit) ni la contraseña de la base de datos en ningún documento. |
    | **Bitácora** | Anotar errores, qué falló y cómo se arregló. Ejemplo: si sale `Permission denied` al usar `sudo -u postgres` con un fichero de tu carpeta personal, usar `psql -h localhost -U tablon -d tablon -f db/init.sql`. |

---

## A1.4 Endurecimiento y preparación de producción (`pro-grupo7`)

**Objetivo:** dejar producción mínima y segura antes de desplegar.

1. **Usuario de servicio `tablon`**, sin shell interactiva:

   ```bash
   sudo useradd -r -s /usr/sbin/nologin tablon
   ```

   ```bash
   sudo su - tablon
   ```

   Salida esperada: `This account is currently not available.`

2. **Directorio de despliegue** `/opt/tablon`, propiedad de `tablon`:

   ```bash
   sudo mkdir -p /opt/tablon
   ```

   ```bash
   sudo chown -R tablon:tablon /opt/tablon
   ```

   ```bash
   ls -ld /opt/tablon
   ```

3. **Cortafuegos `ufw`:** denegar todo lo entrante y abrir solo SSH, HTTP y HTTPS:

   | Puerto | Servicio | Estado |
   | :--- | :--- | :--- |
   | `22/tcp` | SSH | Permitido |
   | `80/tcp` | HTTP | Permitido |
   | `443/tcp` | HTTPS | Permitido |
   | Resto | — | Denegado |

   ```bash
   sudo apt update && sudo apt install -y ufw
   ```

   ```bash
   sudo ufw default deny incoming
   ```

   ```bash
   sudo ufw default allow outgoing
   ```

   ```bash
   sudo ufw allow 22/tcp && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
   ```

   ```bash
   sudo ufw enable
   ```

   ```bash
   sudo ufw status verbose
   ```

4. **Nginx** instalado, habilitado en el arranque y sirviendo en el puerto 80:

   ```bash
   sudo apt install -y nginx
   ```

   ```bash
   sudo systemctl enable --now nginx
   ```

   ```bash
   curl -I http://localhost
   ```

5. **Puerto de la API cerrado al exterior.** Desde `dev-grupo7` probamos el `3000` de `pro-grupo7`:

   ```bash
   curl --max-time 3 http://192.168.205.17:3000/api/version
   ```

   Salida esperada: `curl: (28) Connection timed out after 3002 milliseconds`.
   El *timeout* confirma que la API solo es accesible a través de Nginx.

### Guía paso a paso del endurecimiento (`pro-grupo7`, `192.168.205.17`)

#### Parte A — Usuario, directorio y cortafuegos

Conectar por SSH a `pro-grupo7`:

```bash
ssh grupo7@192.168.205.17
```


1. **Crear el usuario de sistema `tablon`** (sin carpeta personal ni shell interactiva). Ejecutar en `pro-grupo7`:

   ```bash
   sudo useradd --system --no-create-home --shell /usr/sbin/nologin tablon
   ```

   Comprobar cómo queda el usuario:

   ```bash
   getent passwd tablon
   ```

   Verificar que no existe `/home/tablon`:

   ```bash
   ls -ld /home/tablon
   ```

   Comprobar que no se puede iniciar sesión con él (debe indicar `This account is currently not available.`):

   ```bash
   sudo su - tablon
   ```

2. **Crear y asignar `/opt/tablon`** a `tablon:tablon`:

   ```bash
   sudo mkdir -p /opt/tablon && sudo chown -R tablon:tablon /opt/tablon
   ```

   ```bash
   ls -ld /opt/tablon
   ```

3. **Instalar y configurar `ufw`** (reglas **antes** de activar). Comprobar si está instalado:

   ```bash
   sudo ufw status
   ```

   Instalarlo si no lo está:

   ```bash
   sudo apt install -y ufw
   ```

   Políticas por defecto:

   ```bash
   sudo ufw default deny incoming
   ```

   ```bash
   sudo ufw default allow outgoing
   ```

   Permitir primero el 22 (SSH) para no perder la conexión, y luego 80 y 443 (sin abrir el 3000 al exterior):

   ```bash
   sudo ufw allow 22/tcp
   ```

   ```bash
   sudo ufw allow 80/tcp
   ```

   ```bash
   sudo ufw allow 443/tcp
   ```

   Activar el cortafuegos (responder `y` cuando pregunte):

   ```bash
   sudo ufw enable
   ```

4. **Comprobar y entregar el estado.** Debe verse política por defecto `deny (incoming)` y solo abiertos `22/tcp`, `80/tcp` y `443/tcp` (se incluye en `infra/produccion.md`):

   ```bash
   sudo ufw status verbose
   ```

5. **Si algo falla:**

   | Síntoma | Solución |
   | :--- | :--- |
   | `ufw: command not found` | `sudo apt install -y ufw` |
   | La sesión SSH se congela al activar | Entrar por la consola de Proxmox y ejecutar `sudo ufw allow 22/tcp` |
   | `su - tablon` abre una sesión | Corregir el intérprete: `sudo usermod --shell /usr/sbin/nologin tablon` |
   | Hay puertos de más en la lista | `sudo ufw status numbered` y borrar la sobrante con `sudo ufw delete N` |

#### Parte B — Nginx y comprobación de puertos

6. **Instalar y comprobar Nginx** en `pro-grupo7`:

   ```bash
   sudo apt install -y nginx
   ```

   Comprobar que queda habilitado y activo:

   ```bash
   systemctl is-enabled nginx; systemctl is-active nginx
   ```

7. **Página de prueba en el puerto 80.** Sustituir la página por defecto por una propia para identificar que responde tu máquina:

   ```bash
   echo "<h1>pro-grupo7: Nginx funciona</h1>" | sudo tee /var/www/html/index.html
   ```

8. **Comprobar el puerto 80 desde `dev-grupo7`** (verifica a la vez Nginx y la regla del 80 en `ufw`):

   ```bash
   curl http://192.168.205.17
   ```

9. **Comprobar que el puerto 3000 no responde desde fuera.** Desde `dev`, con límite de 3 segundos; con `ufw` activo debe dar `Connection timed out` (no *connection refused*):

   ```bash
   curl --max-time 3 http://192.168.205.17:3000/api/version
   ```

10. **Diferencia clave: *timed out* frente a *refused*:**

    | Resultado | Cuándo ocurre | Qué significa |
    | :--- | :--- | :--- |
    | `Connection timed out` | Con `ufw` activo | El cortafuegos descarta el paquete en silencio; el cliente espera hasta agotar el tiempo y no sabe si el puerto existe. |
    | `Connection refused` (código 7) | Sin `ufw` y sin nadie escuchando | El sistema responde al instante que el puerto está cerrado. |

    Para demostrar que es el cortafuegos el que provoca el *timeout* (sin dejarlo apagado más de lo necesario):

    En `pro-grupo7`, desactivar `ufw`:

    ```bash
    sudo ufw disable
    ```

    En `dev-grupo7`, repetir la petición (respuesta inmediata / código 7):

    ```bash
    curl --max-time 3 http://192.168.205.17:3000/api/version
    ```

    En `pro-grupo7`, volver a activar `ufw` enseguida:

    ```bash
    sudo ufw enable
    ```

    En `dev-grupo7`, repetir la petición (vuelve a dar *timeout*):

    ```bash
    curl --max-time 3 http://192.168.205.17:3000/api/version
    ```

11. **Qué se entrega en `infra/produccion.md`:** las órdenes de ambas partes, la salida de `sudo ufw status verbose` y la comprobación del puerto 3000 con su salida. Tabla de puertos de referencia:

    | Puerto | Qué hay | Desde fuera | Cómo se demuestra |
    | :---: | :--- | :---: | :--- |
    | 22 | SSH | Sí | Entras por SSH |
    | 80 | Nginx con la página de prueba | Sí | `curl http://192.168.205.17` desde `dev` |
    | 443 | Reservado, sin certificado todavía | Abierto, sin servicio | `ufw status verbose` |
    | 3000 | La API (a partir de la A5) | No | `curl --max-time 3` desde `dev`: *timeout* |

---

## A1.5 Despliegue y configuración de producción (`pro-grupo7`)

**Objetivo:** llevar la versión `1.0.0` a producción como servicio que arranca solo.

1. **Base de datos de producción** (solo estructura, sin datos de prueba):

   ```bash
   sudo apt update && sudo apt install -y nodejs postgresql
   ```

   ```bash
   sudo -u postgres psql -c "CREATE DATABASE tablon_pro;"
   ```

   ```bash
   sudo -u postgres psql -d tablon_pro -f schema.sql
   ```

2. **Artefacto `1.0.0`** en `dev-grupo7`: dependencias solo de producción, empaquetado sin `api/.env` y envío por `scp`:

   ```bash
   cd ~/tablon-avisos/api && npm ci --omit=dev && cd ..
   ```

   ```bash
   mkdir -p ~/artefactos
   ```

   ```bash
   tar czf ~/artefactos/tablon-1.0.0.tgz --exclude=api/.env api web
   ```

   ```bash
   scp ~/artefactos/tablon-1.0.0.tgz grupo7@192.168.205.17:/tmp/
   ```

3. **Despliegue en `/opt/tablon`.** Extraemos el paquete y ajustamos permisos:

   ```bash
   sudo tar xzf /tmp/tablon-1.0.0.tgz -C /opt/tablon
   ```

   ```bash
   sudo chown -R tablon:tablon /opt/tablon
   ```

   Creamos `/opt/tablon/api/.env` con la configuración de producción: `NODE_ENV=produccion`, `APP_VERSION=1.0.0` y credenciales de PostgreSQL.

4. **Servicio systemd** `tablon-api.service`: usuario `tablon`, `EnvironmentFile=/opt/tablon/api/.env`, `Restart=always`:

   ```bash
   sudo systemctl daemon-reload
   ```

   ```bash
   sudo systemctl enable --now tablon-api
   ```

5. **Nginx como proxy inverso** (`/etc/nginx/sites-available/tablon`):
   - `/` sirve `/opt/tablon/web`.
   - `/api/` redirige a `http://127.0.0.1:3000`.

   Nombre de dominio: se añade `192.168.205.17 grupo7.aula.local` a `/etc/hosts` y el cliente web apunta a él en `/opt/tablon/web/config.js`:

   ```javascript
   const CONFIG = {
     API_URL: 'http://grupo7.aula.local',
   };
   ```

6. **Verificación tras reinicio completo:**

   ```bash
   sudo reboot
   ```

   ```bash
   systemctl is-enabled tablon-api nginx postgresql
   ```

   Salida esperada: `enabled` / `enabled` / `enabled`.

   ```bash
   systemctl is-active tablon-api nginx postgresql
   ```

   Salida esperada: `active` / `active` / `active`.

   ```bash
   curl -sS http://grupo7.aula.local/api/version
   ```

   Salida esperada: `{"version":"1.0.0","commit":"sin-commit","entorno":"produccion","minClientVersion":"0.0.0"}`

   ```bash
   journalctl -u tablon-api -n 5 --no-pager
   ```

> Configuración de Nginx, unidad systemd y capturas: `infra/despliegue.md`.

### Guía paso a paso del despliegue (A5.1 a A5.4)

#### A5.1 — Preparar `pro` y construir el artefacto en `dev`

Conectar por SSH a `pro-grupo7`:

```bash
ssh grupo7@192.168.205.17
```

Y, en otra terminal, a `dev-grupo7`:

```bash
ssh grupo7@192.168.205.7
```


1. **Instalar Node y PostgreSQL en `pro`.** Solo hay Nginx y cortafuegos; para ejecutar la API hacen falta Node y PostgreSQL (**sin npm ni Git**: en producción no hay código fuente ni se construye nada):

   ```bash
   sudo apt install -y nodejs postgresql
   ```

2. **Crear usuario y base de datos de PostgreSQL en `pro`.** Igual que en `dev`, pero con **otra contraseña** (producción tiene sus propios secretos):

   ```bash
   sudo -u postgres createuser tablon --pwprompt
   ```

   ```bash
   sudo -u postgres createdb tablon --owner=tablon
   ```

3. **Copiar y cargar los datos de ejemplo (`db/init.sql`).** No van en el artefacto; se copian una vez desde `dev` y se cargan en `pro`. `scp` pedirá la contraseña de `grupo7` (en `pro` aún no hay claves).

   Desde `dev` (`192.168.205.7`, dentro de `~/tablon-avisos`):

   ```bash
   scp db/init.sql grupo7@192.168.205.17:/tmp/
   ```

   En `pro`:

   ```bash
   psql -h localhost -U tablon -d tablon -f /tmp/init.sql
   ```

4. **Instalar solo dependencias de producción en `dev`.** Dentro de `~/tablon-avisos/api`, `npm ci --omit=dev` instala únicamente las de producción, en las versiones exactas de `package-lock.json`:

   ```bash
   npm ci --omit=dev
   ```

5. **Subir a la raíz del proyecto y empaquetar `api` y `web`.** Se crea `~/artefactos` fuera del repositorio y se empaqueta excluyendo `api/.env`. **Sin `--exclude=api/.env`, la contraseña de la base de datos de desarrollo viajaría a producción dentro del paquete.**

   ```bash
   cd .. && mkdir -p ~/artefactos
   ```

   ```bash
   tar czf ~/artefactos/tablon-1.0.0.tgz --exclude=api/.env api web
   ```

6. **Comprobar el artefacto en `dev`** (existe, cuánto pesa y qué lleva dentro). El `.tgz` **no** se sube al repositorio: los artefactos se construyen, no se versionan.

   ```bash
   ls -lh ~/artefactos/tablon-1.0.0.tgz
   ```

   ```bash
   tar tzf ~/artefactos/tablon-1.0.0.tgz | head -5
   ```

7. **Copiar el artefacto a `pro` (`/tmp`) con `scp`** (no con Git ni con un pendrive):

   ```bash
   scp ~/artefactos/tablon-1.0.0.tgz grupo7@192.168.205.17:/tmp/
   ```

8. **Extraer en `/opt/tablon` y corregir el propietario en `pro`.** Se extrae con `sudo` porque la carpeta es de `tablon` y tú estás como `grupo7`. Al extraer con `sudo` todo queda a nombre de `root` (daría *Permission denied* al servicio), así que se revisa con `ls -l` y se devuelve la propiedad a `tablon:tablon` (**el paso que más se olvida**):

   ```bash
   sudo tar xzf /tmp/tablon-1.0.0.tgz -C /opt/tablon
   ```

   ```bash
   ls -l /opt/tablon
   ```

   ```bash
   sudo chown -R tablon:tablon /opt/tablon
   ```

   ```bash
   ls -l /opt/tablon
   ```

9. **Crear y configurar el `.env` de producción y proteger sus permisos.** Se parte de `.env.example`:

   ```bash
   sudo cp /opt/tablon/api/.env.example /opt/tablon/api/.env
   ```

   ```bash
   sudo nano /opt/tablon/api/.env
   ```

   Al editar:
   - Cambiar a `ENTORNO=produccion`.
   - Añadir `APP_VERSION=1.0.0` (sin comillas).
   - Poner la contraseña de la base de datos de `pro`.

   Asignar `tablon:tablon` y permisos `600` (nadie más puede leerlo, porque contiene una contraseña):

   ```bash
   sudo chown tablon:tablon /opt/tablon/api/.env && sudo chmod 600 /opt/tablon/api/.env
   ```

   Comprobarlo:

   ```bash
   sudo ls -l /opt/tablon/api/.env
   ```

#### A5.2 — Servicio systemd y proxy Nginx

1. **Crear la unidad de systemd.** Abrir el fichero:

   ```bash
   sudo nano /etc/systemd/system/tablon-api.service
   ```

   Tres bloques: `[Unit]` (arranca tras la red y PostgreSQL), `[Service]` (usuario `tablon`, **nunca root**; reinicio a los 5 s si muere) y `[Install]` (para habilitarlo en el arranque):

   ```ini
   [Unit]
   Description=API del tablon de avisos
   After=network.target postgresql.service

   [Service]
   Type=simple
   User=tablon
   WorkingDirectory=/opt/tablon/api
   EnvironmentFile=/opt/tablon/api/.env
   ExecStart=/usr/bin/node server.js
   Restart=on-failure
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

   Guardar con `Ctrl+O` y salir con `Ctrl+X`.

2. **Recargar systemd, habilitar y arrancar.** Primero se lee la unidad nueva y luego `enable --now` la habilita en el arranque y la arranca en el momento:

   ```bash
   sudo systemctl daemon-reload
   ```

   ```bash
   sudo systemctl enable --now tablon-api
   ```

3. **Comprobar el estado y probar la API en local.** Buscar `enabled` en la línea *Loaded* y `active (running)` en *Active*:

   ```bash
   systemctl status tablon-api --no-pager
   ```

   Petición local al puerto 3000 (sin pasar aún por Nginx) para comprobar que responde y ha leído el `.env` (versión y entorno de producción):

   ```bash
   curl -s http://localhost:3000/api/version
   ```

   > Si no responde aquí, **no sigas con Nginx** (daría un 502) y revisa los registros:
   >
   > ```bash
   > journalctl -u tablon-api -n 30
   > ```

4. **Crear la configuración de Nginx del sitio:**

   ```bash
   sudo nano /etc/nginx/sites-available/tablon
   ```

   Escucha en el puerto 80, `server_name` del grupo, `root` en `/opt/tablon/web` y `location /api/` con `proxy_pass` a `127.0.0.1:3000` (así no hace falta abrir el 3000 en el cortafuegos):

   ```nginx
   server {
       listen 80;
       server_name grupo7.aula.local;

       root /opt/tablon/web;
       index index.html;

       location /api/ {
           proxy_pass http://127.0.0.1:3000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

   Guardar con `Ctrl+O` y salir con `Ctrl+X`.

5. **Activar el sitio, quitar el sitio por defecto, validar y recargar.** Enlace simbólico en `sites-enabled`:

   ```bash
   sudo ln -s /etc/nginx/sites-available/tablon /etc/nginx/sites-enabled/tablon
   ```

   Eliminar el sitio `default` (el de la página de prueba de la A4):

   ```bash
   sudo rm /etc/nginx/sites-enabled/default
   ```

   Validar la sintaxis (si falla, **no** recargar: el sitio anterior sigue funcionando mientras se corrige):

   ```bash
   sudo nginx -t
   ```

   ```bash
   sudo systemctl reload nginx
   ```

#### A5.3 — Cliente web y resolución de nombres

1. **Revisar `config.js` en `pro`.** El cliente llega empaquetado apuntando a `http://localhost:3000` (desarrollo), así que el navegador de un usuario pediría la API a su propio equipo:

   ```bash
   cat /opt/tablon/web/config.js
   ```

2. **Cambiar `config.js` al dominio del grupo (sin puerto)**, porque la API se sirve a través de Nginx en el puerto 80:

   ```bash
   sudo sed -i 's|http://localhost:3000|http://grupo7.aula.local|' /opt/tablon/web/config.js
   ```

   ```bash
   cat /opt/tablon/web/config.js
   ```

   A partir de aquí el navegador de cada usuario pedirá la API a ese nombre, así que **debe resolverse en cada equipo que abra el tablón**.

3. **Probar desde tu equipo por nombre y por IP.** `-sS` es importante: `-s` solo ocultaría también los errores.

   Por nombre (dará `curl: (6) Could not resolve host`, porque tu equipo aún no sabe qué IP corresponde):

   ```bash
   curl -sS http://grupo7.aula.local/api/version
   ```

   Por IP de `pro` (sí responde con el JSON de versión, commit y entorno `produccion`; confirma que Nginx y la API funcionan y que el problema es solo de resolución):

   ```bash
   curl -sS http://192.168.205.17/api/version
   ```

4. **Añadir el nombre al fichero `hosts` de tu equipo.** El aula no tiene DNS para los nombres de grupo:

   ```bash
   echo '192.168.205.17 grupo7.aula.local' | sudo tee -a /etc/hosts
   ```

   Comprobar que resuelve a `192.168.205.17`:

   ```bash
   ping -c 1 grupo7.aula.local
   ```

   Repetir la petición por nombre:

   ```bash
   curl -sS http://grupo7.aula.local/api/version
   ```

5. **Hacer lo mismo en `dev`** (en la A6 se lanzarán peticiones contra ese nombre):

   ```bash
   echo '192.168.205.17 grupo7.aula.local' | sudo tee -a /etc/hosts
   ```

   ```bash
   getent hosts grupo7.aula.local
   ```

6. **Comprobar el cliente web y `config.js` servidos por Nginx** desde tu equipo (extrae el `<title>` y muestra `config.js` ya actualizado):

   ```bash
   curl -sS http://grupo7.aula.local/ | grep -o "<title>.*</title>"
   ```

   ```bash
   curl -sS http://grupo7.aula.local/config.js
   ```

7. **Notas sobre el fichero `hosts`:**

   | Sistema | Ubicación | Después de editar |
   | :--- | :--- | :--- |
   | Linux | `/etc/hosts` (con `sudo nano` o `sudo tee -a`) | Nada |
   | macOS | `/etc/hosts` (con `sudo nano` o `sudo tee -a`) | `sudo dscacheutil -flushcache` |
   | Windows | `C:\Windows\System32\drivers\etc\hosts` (Bloc de notas como administrador) | `ipconfig /flushdns` |

   - **Ojo con `.local`:** en macOS y en muchos Linux se intenta resolver por mDNS y puede no consultar el DNS del aula; el fichero `hosts` funciona en todos.
   - **Abrir por nombre, no por IP:** `config.js` apunta al nombre; si entras por IP, el navegador pedirá la API a otro origen.

#### A5.4 — Verificación tras reinicio

1. **Reiniciar la máquina virtual entera** (no solo el servicio) para comprobar cómo se comporta tras un corte, sin tocar nada a mano. Al volver, iniciar sesión en `pro` con `grupo7`:

   ```bash
   sudo reboot
   ```

2. **Comprobar que los tres servicios arrancan solos.** `is-enabled` indica si están habilitados y `is-active` si ya están en marcha (el servicio es `tablon-api`, sin tilde):

   ```bash
   systemctl is-enabled tablon-api nginx postgresql
   ```

   ```bash
   systemctl is-active tablon-api nginx postgresql
   ```

   Debe devolver `enabled` tres veces y luego `active` tres veces.

3. **Comprobar versión y entorno en la propia máquina** (debe ser `produccion` y `1.0.0`):

   ```bash
   curl -sS http://localhost/api/version
   ```

4. **Revisar los registros persistentes** (`journalctl` conserva lo ocurrido incluso antes del reinicio):

   ```bash
   journalctl -u tablon-api -n 5 --no-pager
   ```

5. **Comprobar desde `dev` que el 3000 sigue cerrado y que por nombre sí responde.** La API solo se alcanza a través de Nginx:

   ```bash
   curl --max-time 3 http://192.168.205.17:3000/api/version
   ```

   ```bash
   curl -sS http://grupo7.aula.local/api/version
   ```

6. **Los seis errores habituales de la A5.** Regla de oro: **comprobar antes de tocar nada.**

   | # | Síntoma | Causa probable | Comprobación |
   | :-: | :--- | :--- | :--- |
   | 1 | El servicio arranca y muere en bucle | `EnvironmentFile` inexistente o `.env` con comillas | `journalctl -u tablon-api -n 30` |
   | 2 | `Permission denied` al leer ficheros | Extraído como `root` sin `chown` | `ls -l /opt/tablon` |
   | 3 | `502` en el navegador | La API no escucha, Nginx apunta a otro puerto, o (`203/EXEC` en `systemctl status`) falta Node en `pro` | `curl localhost:3000/api/version` dentro de `pro` y `systemctl status tablon-api` |
   | 4 | El cliente carga pero sin avisos | `config.js` sigue apuntando a `localhost` | Consola del navegador (`F12`) |
   | 5 | Tras reiniciar no vuelve | Se hizo `start` pero no `enable` | `systemctl is-enabled tablon-api` |
   | 6 | Por IP responde y por nombre no | El equipo que pregunta no resuelve el nombre del grupo | `curl -sS http://grupo7.aula.local/api/version` y `ping grupo7.aula.local` |

---

## A1.6 Actualización de versión, vuelta atrás y medición de disponibilidad

**Objetivo:** medir cuántos segundos se queda sin servicio la aplicación al desplegar a mano.
**Secuencia:** `1.0.0` → `1.1.0` → `1.0.0` → `1.1.0`.

### 1. Preparación de la versión 1.1.0, empaquetado y envío (`dev-grupo7`)

| Elemento | Valor |
| :--- | :--- |
| Cambio visible | Cabecera de `web/index.html`: `<h1>Tablón de avisos del aula</h1>` |
| Número de versión | `1.1.0` (`npm version 1.1.0 --no-git-tag-version` en `api/package.json`) |
| Commit | `2df0a9f` |
| Artefacto | `~/artefactos/tablon-1.1.0.tgz` (excluyendo `api/.env`) |

Comandos ejecutados en `dev-grupo7` para modificar el código, subir la versión, generar el artefacto y transferirlo a producción:

1. **Modificar la cabecera** en `web/index.html`:

   ```bash
   cd ~/tablon-avisos/web
   ```

   ```bash
   nano index.html
   ```

   Se cambia el título del `<h1>` a `Tablón de avisos del aula`.

2. **Incrementar la versión** en `api/package.json` y registrar el commit:

   ```bash
   cd ~/tablon-avisos/api && npm version 1.1.0 --no-git-tag-version && cd ..
   ```

   ```bash
   git commit -am "Version 1.1.0: título de la cabecera"
   ```

3. **Empaquetar el artefacto** sin incluir el `.env` de desarrollo:

   ```bash
   tar czf ~/artefactos/tablon-1.1.0.tgz --exclude=api/.env api web
   ```

4. **Enviar el paquete a `pro`:**

   ```bash
   scp ~/artefactos/tablon-1.1.0.tgz grupo7@192.168.205.17:/tmp/
   ```

### 2. Testigo de disponibilidad (`testigo.sh`)

Se ejecuta en `dev-grupo7` (`~/medicion/testigo.sh`) durante toda la prueba (**938 s**). Cada segundo consulta la API y anota hora y código HTTP; lo muestra en pantalla y lo guarda en `testigo.txt` mediante `tee`:

```bash
while true; do
  echo "$(date +%T) $(curl -s -o /dev/null -w '%{http_code}' http://grupo7.aula.local/api/version)"
  sleep 1
done | tee testigo.txt
```

- **Resultado:** `testigo.txt` (entregado en `infra/testigo.txt`), una línea `HH:MM:SS código` por segundo.
- **Criterio de corte:** cualquier código distinto de `200` (incluido `000`, fallo de conexión).

### 3. Procedimiento de cada despliegue (`pro-grupo7`)

Comandos ejecutados en `pro-grupo7` (`192.168.205.17`) para desplegar la versión 1.1.0 conservando `.env` y `web/config.js`:

1. **Parar el servicio:**

   ```bash
   sudo systemctl stop tablon-api
   ```

2. **Extraer el artefacto** en `/opt/tablon` sin sobrescribir `api/.env` ni `web/config.js`:

   ```bash
   sudo tar xzf /tmp/tablon-1.1.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
   ```

3. **Restaurar el propietario** recursivo a `tablon:tablon`:

   ```bash
   sudo chown -R tablon:tablon /opt/tablon
   ```

4. **Actualizar `APP_VERSION`** en `/opt/tablon/api/.env`:

   ```bash
   sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.1.0|' /opt/tablon/api/.env
   ```

5. **Arrancar de nuevo el servicio:**

   ```bash
   sudo systemctl start tablon-api
   ```

6. **Comprobar la versión desplegada:**

   ```bash
   curl -s http://localhost/api/version
   ```

> Para la **vuelta atrás a 1.0.0** se repite exactamente este mismo bloque usando `/tmp/tablon-1.0.0.tgz` en el paso 2 y `APP_VERSION=1.0.0` en el paso 4.

### 4. Resultados

| Operación | Versión | Franja medida (`testigo.txt`) | Duración total | Segundos sin servicio |
| :--- | :---: | :---: | :---: | :---: |
| 1. Primer despliegue | `1.0.0` → `1.1.0` | 17:16:44 – 17:17:46 | 63 s | **63 s** |
| 2. Vuelta atrás | `1.1.0` → `1.0.0` | 17:19:15 – 17:19:29 | 15 s | **15 s** |
| 3. Segundo despliegue | `1.0.0` → `1.1.0` | 17:19:51 – 17:20:23 | 33 s | **33 s** |
| **Total** | — | — | **111 s** | **111 s** |

**Disponibilidad durante la medición:** (938 − 111) / 938 ≈ **88,2 %**.

> Tabla completa y evidencias: `infra/medicion.md`.

### 5. Comparación: primer frente a segundo despliegue

- El primer despliegue tuvo **63 s** sin servicio y el segundo **33 s**: **30 s menos** (casi la mitad).
- El procedimiento y el artefacto eran los mismos, así que la diferencia viene de la ejecución manual: la primera vez fuimos consultando la guía y ejecutando comando a comando, mientras que en el segundo despliegue ya conocíamos el orden exacto y encadenamos las órdenes.
- La vuelta atrás (**15 s**) fue la más corta porque el artefacto `tablon-1.0.0.tgz` ya estaba transferido en `/tmp` de `pro-grupo7` y reutilizamos los comandos del historial de terminal.
- **Conclusión:** el corte depende del tiempo humano entre `stop` y `start`, no del tiempo técnico de arrancar la API.

### 6. Problemas encontrados al desplegar a mano

| # | Problema | Consecuencia |
| :-: | :--- | :--- |
| 1 | La API se para antes de extraer y no vuelve hasta acabar todos los pasos | Corte inevitable de decenas de segundos |
| 2 | `tar` con `sudo` deja ficheros de `root` | Sin `chown -R tablon:tablon` la API no arranca o no lee los ficheros |
| 3 | `APP_VERSION` se edita a mano en `.env` | La versión mostrada puede no coincidir con el artefacto |
| 4 | Transferencia manual por `scp` a `/tmp` | Pasos repetidos y fáciles de equivocar (ruta, IP, artefacto) |
| 5 | No hay comprobación automática (*health check*) | Solo sabemos que volvió el servicio mirando `testigo.txt` o con `curl` |
| 6 | La vuelta atrás exige repetir todo el proceso | El rollback no es un solo paso |

### 7. Propuesta razonada para reducir el corte

**Qué lo provoca.** La API está parada durante todo el bloque *extraer → `chown` → editar `.env` → arrancar*, y todo se hace a mano. El corte es el tiempo de esos pasos, no el de arrancar Node.

**Propuesta: despliegue por versiones con enlace simbólico y script.**

1. **Preparar sin parar nada:** extraer en `/opt/tablon/releases/1.1.0` con permisos y `.env` listos (el `.env` y `config.js` compartidos viven fuera de las releases y se enlazan).
2. **Enlace `current`:** `/opt/tablon/current` apunta a la release activa; systemd y Nginx usan `current`.
3. **Conmutar al instante.** El corte se reduce al reinicio de la API (1–3 s):

   ```bash
   ln -sfn /opt/tablon/releases/1.1.0 /opt/tablon/current
   ```

   ```bash
   sudo systemctl restart tablon-api
   ```

4. **Rollback en un paso:** repetir el paso anterior apuntando a la release previa, que sigue en disco (sin `scp` ni extracción).
5. **Script `desplegar.sh`** con comprobación final (`curl /api/version` debe devolver la versión esperada) para eliminar el factor humano.
6. **Mejora adicional:** el front estático lo sirve Nginx y no necesita parar la API; con dos instancias (puertos 3000 y 3001) y un `upstream` en Nginx se podría llegar a corte cero (*blue-green*).

**Resultado esperado:** pasar de 33–63 s a unos pocos segundos, independientemente de quién ejecute el despliegue. Se validaría repitiendo la medición con `testigo.sh`.

### Guía paso a paso de la actualización y la medición (A6.1 a A6.3)

#### A6.1 — Preparar la 1.1.0 y lanzar el testigo

Conectar por SSH a `dev-grupo7`:

```bash
ssh grupo7@192.168.205.7
```


1. **Hacer un cambio visible en el cliente web.** En `~/tablon-avisos` de `dev`, localizar la línea del `<h1>`:

   ```bash
   grep -n "<h1>" web/index.html
   ```

   Modificarla con `sed` (añadir "del aula"):

   ```bash
   sed -i 's|<h1>Tablón de avisos</h1>|<h1>Tablón de avisos del aula</h1>|' web/index.html
   ```

   Comprobar el resultado:

   ```bash
   grep -n "<h1>" web/index.html
   ```

2. **Subir la versión y registrar el cambio en Git** (`--no-git-tag-version` evita crear etiqueta):

   ```bash
   cd api && npm version 1.1.0 --no-git-tag-version && cd ..
   ```

   ```bash
   git commit -am "Version 1.1.0: título de la cabecera"
   ```

3. **Construir `tablon-1.1.0.tgz`.** Instalar dependencias de producción, volver a la raíz y empaquetar excluyendo `api/.env` (igual que en la A5):

   ```bash
   cd api && npm ci --omit=dev && cd ..
   ```

   ```bash
   tar czf ~/artefactos/tablon-1.1.0.tgz --exclude=api/.env api web
   ```

4. **Comprobar que están ambos paquetes (1.0.0 y 1.1.0).** El `1.0.0` es necesario para la vuelta atrás; si se borró, hay que reconstruirlo antes de medir:

   ```bash
   ls -lh ~/artefactos
   ```

5. **Crear `testigo.sh` en una carpeta aparte (`~/medicion`)** en `dev`, para no tener que teclearlo tres veces:

   ```bash
   mkdir -p ~/medicion && cd ~/medicion
   ```

   ```bash
   nano testigo.sh
   ```

   Contenido (guardar con `Ctrl+O`, `Enter` y salir con `Ctrl+X`):

   ```bash
   while true; do
     echo "$(date +%T) $(curl -s -o /dev/null -w '%{http_code}' http://grupo7.aula.local/api/version)"
     sleep 1
   done | tee testigo.txt
   ```

6. **Comprobar la resolución del nombre del grupo** (se añadió a `/etc/hosts` en la A5; sin eso el testigo marcaría `000`):

   ```bash
   getent hosts grupo7.aula.local
   ```

7. **Poner en marcha el testigo** y dejarlo corriendo en esa terminal durante toda la sesión:

   ```bash
   bash testigo.sh
   ```

#### A6.2 — Los tres despliegues cronometrados (en `pro`)

Conectar por SSH a `pro-grupo7`:

```bash
ssh grupo7@192.168.205.17
```


1. **Primer despliegue de la 1.1.0** (testigo y cronómetro ya en marcha en `dev`).

   Antes, enviar el artefacto desde `dev` a `pro`:

   ```bash
   scp ~/artefactos/tablon-1.1.0.tgz grupo7@192.168.205.17:/tmp/
   ```

   **Parar el servicio.** Desde este instante empieza el corte y el testigo pasa de `200` a `502` (Nginx responde, pero detrás no hay nadie):

   ```bash
   sudo systemctl stop tablon-api
   ```

   **Extraer sin pisar `.env` ni `config.js`.** Sin esos `--exclude` volverías a tener la configuración de desarrollo:

   ```bash
   sudo tar xzf /tmp/tablon-1.1.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
   ```

   **Corregir el propietario:**

   ```bash
   sudo chown -R tablon:tablon /opt/tablon
   ```

   **Actualizar `APP_VERSION`** (el número que muestra `/api/version` está escrito a mano en el `.env`):

   ```bash
   sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.1.0|' /opt/tablon/api/.env
   ```

   **Arrancar el servicio.** El testigo volverá a `200` unos segundos después, marcando el fin del corte; todo lo tardado entre `stop` y `start` es tiempo sin servicio:

   ```bash
   sudo systemctl start tablon-api
   ```

   Comprobar la respuesta de `/api/version` antes de abrir el navegador para ver el cambio y parar el cronómetro de este tramo:

   ```bash
   curl -s http://localhost/api/version
   ```

2. **Volver atrás a la 1.0.0.** Copiar de nuevo `tablon-1.0.0.tgz` desde `dev` a `/tmp` de `pro`:

   ```bash
   scp ~/artefactos/tablon-1.0.0.tgz grupo7@192.168.205.17:/tmp/
   ```

   Con el cronómetro en marcha, parar el servicio:

   ```bash
   sudo systemctl stop tablon-api
   ```

   Extraer el paquete anterior sin pisar `.env` ni `config.js`:

   ```bash
   sudo tar xzf /tmp/tablon-1.0.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
   ```

   Ajustar el propietario:

   ```bash
   sudo chown -R tablon:tablon /opt/tablon
   ```

   Devolver `APP_VERSION` a `1.0.0` (si se olvida, el código es el viejo pero el número seguiría diciendo `1.1.0`):

   ```bash
   sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.0.0|' /opt/tablon/api/.env
   ```

   Arrancar el servicio:

   ```bash
   sudo systemctl start tablon-api
   ```

   Verificar:

   ```bash
   curl -s http://localhost/api/version
   ```

   > Esto es posible porque se guardó `tablon-1.0.0.tgz`; sin él no hay vuelta atrás y habría que reconstruirlo desde el código.

3. **Segundo despliegue de la 1.1.0** (con cronómetro). Debería salir más rápido, al tener ya práctica y el paquete listo.

   ```bash
   sudo systemctl stop tablon-api
   ```

   ```bash
   sudo tar xzf /tmp/tablon-1.1.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
   ```

   Corregir el propietario y actualizar `APP_VERSION` en una misma línea:

   ```bash
   sudo chown -R tablon:tablon /opt/tablon && sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.1.0|' /opt/tablon/api/.env
   ```

   Arrancar y comprobar encadenando ambos comandos:

   ```bash
   sudo systemctl start tablon-api && curl -s http://localhost/api/version
   ```

#### A6.3 — Contar los segundos sin servicio (en `dev`)

Conectar por SSH a `dev-grupo7`:

```bash
ssh grupo7@192.168.205.7
```


1. **Parar el testigo y contar las líneas totales.** Pulsar `Ctrl+C` para detener `testigo.sh`; `testigo.txt` queda con una línea por cada segundo de la sesión:

   ```bash
   wc -l testigo.txt
   ```

   Resultado esperado: `938 testigo.txt`.

2. **Contar el total de segundos sin servicio.** Se invierte la búsqueda con `-v` y se cuentan las líneas con `-c`:

   ```bash
   grep -vc ' 200$' testigo.txt
   ```

   Resultado esperado: `111` (las tres operaciones sumadas).

3. **Separar los segundos sin servicio por operación.** Se filtra por las franjas horarias anotadas y se cuentan las líneas con `wc -l`.

   Primera operación (resultado esperado: `63`):

   ```bash
   awk '$1>="17:16:44" && $1<="17:17:46" && $2!="200"' testigo.txt | wc -l
   ```

   Segunda operación, vuelta atrás (resultado esperado: `15`):

   ```bash
   awk '$1>="17:19:15" && $1<="17:19:29" && $2!="200"' testigo.txt | wc -l
   ```

   Tercera operación (resultado esperado: `33`):

   ```bash
   awk '$1>="17:19:51" && $1<="17:20:23" && $2!="200"' testigo.txt | wc -l
   ```
