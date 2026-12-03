# Playbook Uptime Kuma — Monitorización de disponibilidad

Guía práctica para entender, instalar y probar Uptime Kuma en un laboratorio Proxmox con dos máquinas virtuales Debian 13: una que monitoriza y otra que se vigila, apagándola y parando servicios para ver cómo se detectan las caídas.

## Índice

1. [Qué es Uptime Kuma](#qué-es-uptime-kuma)
2. [Ejemplo sencillo: el vigilante del centro comercial](#ejemplo-sencillo-el-vigilante-del-centro-comercial)
3. [Montaje del laboratorio](#montaje-del-laboratorio)
4. [Instalación](#instalación)
5. [Primer acceso](#primer-acceso)
6. [Pruebas](#pruebas)
7. [Monitor Push: vigilar tareas programadas](#monitor-push-vigilar-tareas-programadas)
8. [Mantenimiento del contenedor](#mantenimiento-del-contenedor)
9. [Comandos favoritos](#comandos-favoritos)
10. [Recomendaciones para producción](#recomendaciones-para-producción)
11. [Fuentes](#fuentes)

---

## Qué es Uptime Kuma

Uptime Kuma es una herramienta de código abierto, autoalojada, para monitorizar la disponibilidad de servicios. Comprueba cada cierto tiempo si los servicios responden y avisa cuando uno cae o se recupera.

| Tipo de monitor | Qué comprueba | Ejemplo |
| --- | --- | --- |
| **HTTP(s)** | Que una web responde, con su código y su tiempo de respuesta | `https://miweb.com` |
| **HTTP(s) – Keyword** | Que la web contiene un texto concreto | Que la portada diga "Bienvenido" |
| **Ping** | Que un equipo responde en la red | Un servidor, un switch, una impresora |
| **TCP Port** | Que un puerto concreto está abierto | SSH (22), base de datos (5432) |
| **DNS** | Que un dominio resuelve a la IP correcta | `miweb.com → 1.2.3.4` |
| **Push** | Que un proceso da señales de vida a tiempo | Una copia de seguridad nocturna |
| **Certificado SSL** | Que el certificado no está a punto de caducar | Aviso X días antes |

Además:

- **Notificaciones** por más de 90 canales: Telegram, correo, Discord, Slack…
- **Páginas de estado** públicas o internas, del tipo "todos los sistemas operativos".

**Diferencia con las herramientas de seguridad:** Trivy, Gitleaks, CrowdSec y Lynis miran la seguridad. Uptime Kuma mira la **disponibilidad**: no sabe por qué algo cae, pero avisa de que ha caído. Una caída repentina también puede ser un síntoma de ataque (DoS).

## Ejemplo sencillo: el vigilante del centro comercial

Un vigilante llama cada minuto por el interfono a cada tienda: "¿Seguís abiertos?". Si una tienda no contesta dos veces seguidas, llama al responsable: "la tienda 5 no responde desde las 10:42". Cuando vuelve a contestar, avisa también. En la entrada hay un panel con todas las tiendas en verde o en rojo.

Uptime Kuma es el vigilante, la llamada y el panel.

## Montaje del laboratorio

| VM | Papel | Qué lleva |
| --- | --- | --- |
| **monitor** | Ejecuta Uptime Kuma | Debian 13 + Docker |
| **objetivo** | Máquina vigilada | Debian 13 + `openssh-server` |

El PC desde el que se trabaja debe llegar a la IP de la VM monitor para abrir la interfaz web.

### Snapshot antes de empezar (en el host Proxmox)

```bash
qm snapshot <VMID-monitor> antes-uptimekuma
```

- Crea un punto de restauración. Para volver a él: `qm rollback <VMID-monitor> antes-uptimekuma`.

## Instalación

La forma recomendada es con Docker: todo va dentro de un contenedor y no ensucia el sistema.

### 1. Instalar Docker (en monitor)

```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose
```

- `docker.io` es el motor de Docker empaquetado por Debian, firmado desde sus repositorios oficiales.
- `docker-compose` permite describir el contenedor en un fichero de texto en lugar de un comando largo.

```bash
sudo systemctl enable --now docker
sudo docker run --rm hello-world
```

- Arranca Docker y lo activa al inicio del sistema.
- `hello-world` es un contenedor de prueba: si muestra "Hello from Docker!", Docker funciona. `--rm` lo borra al terminar.

### 2. Crear el fichero de despliegue

```bash
mkdir -p ~/uptime-kuma && cd ~/uptime-kuma
cat > compose.yaml <<'EOF'
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - ./data:/app/data
EOF
```

| Línea | Qué hace |
| --- | --- |
| `image: louislam/uptime-kuma:2` | Imagen oficial, versión 2 |
| `restart: unless-stopped` | Docker lo vuelve a arrancar si la VM se reinicia o el contenedor falla |
| `ports: "3001:3001"` | Publica el puerto 3001 (el puerto por defecto) en la VM |
| `volumes: ./data:/app/data` | Guarda la base de datos en `./data`, para no perder la configuración al actualizar o recrear el contenedor |

> [!NOTE]
> Los datos no se pueden guardar en sistemas de ficheros de red como NFS.

### 3. Arrancar

```bash
sudo docker compose up -d
```

- Descarga la imagen y arranca el contenedor en segundo plano (`-d`).
- Si `docker compose` da error, usa la forma con guion: `sudo docker-compose up -d`.

```bash
sudo docker ps
sudo docker logs -f uptime-kuma
```

- `docker ps` debe mostrar `uptime-kuma` con estado `Up` (y `healthy` al cabo de un rato).
- `docker logs -f` muestra el log en directo. `Ctrl+C` sale sin parar el contenedor.

## Primer acceso

Abrir en el navegador:

```
http://<IP-monitor>:3001
```

1. Elegir **SQLite** como base de datos (la opción integrada).
2. Crear el **usuario administrador** con una contraseña fuerte. Quien llegue primero a esta pantalla se queda el control, así que hay que hacerlo justo después de arrancar.
3. Activar el doble factor en **Settings → Security → 2FA**.

## Pruebas

### 1. Crear monitores

En **"+ Add New Monitor"**:

| # | Monitor Type | Friendly Name | URL / Hostname | Port | Para qué |
| --- | --- | --- | --- | --- | --- |
| 1 | HTTP(s) | Debian web | `https://www.debian.org` | — | Una web externa |
| 2 | HTTP(s) – Keyword | Debian keyword | `https://www.debian.org` (Keyword: `Debian`) | — | Que la web contiene el texto esperado |
| 3 | Ping | Objetivo ping | `<IP-objetivo>` | — | Que la VM objetivo está encendida |
| 4 | TCP Port | Objetivo SSH | `<IP-objetivo>` | `22` | Que el servicio SSH responde |

Ajustes para que las pruebas vayan rápidas:

| Campo | Valor | Significado |
| --- | --- | --- |
| **Heartbeat Interval** | `20` | Segundos entre comprobaciones (por defecto 60) |
| **Retries** | `1` | Fallos seguidos antes de marcarlo como caído; evita falsas alarmas |

En unos segundos los cuatro monitores aparecen en **verde (Up)**, con una gráfica de tiempo de respuesta.

### 2. Parar un servicio (en objetivo)

```bash
sudo systemctl stop ssh
```

- A los 20–40 segundos, **"Objetivo SSH" pasa a rojo**, pero **"Objetivo ping" sigue en verde**: la máquina funciona y lo que falla es el servicio.

```bash
sudo systemctl start ssh
```

- El monitor vuelve a verde y el evento queda en el historial.

### 3. Apagar la máquina

Desde Proxmox: VM objetivo → **Shutdown**. **Caen los dos monitores** (ping y SSH). Al encenderla, se recuperan.

| Situación | Ping | TCP 22 | Diagnóstico |
| --- | --- | --- | --- |
| Todo correcto | Verde | Verde | — |
| SSH parado | Verde | Rojo | Falla el servicio |
| VM apagada | Rojo | Rojo | Falla la máquina o la red |

Combinar monitores permite distinguir dónde está el problema.

### 4. Notificaciones por Telegram

1. En Telegram, abrir **@BotFather**, enviar `/newbot` y seguir los pasos. Devuelve un **token** del tipo `123456:ABC-...`.
2. Abrir un chat con el bot nuevo y enviarle cualquier mensaje.
3. En Uptime Kuma: **Settings → Notifications → Setup Notification**:
   - **Notification Type**: Telegram.
   - **Bot Token**: el token del paso 1.
   - **Chat ID**: pulsar **Auto Get** (lo detecta gracias al mensaje del paso 2).
   - Marcar **Default enabled** y **Apply on all existing monitors**.
   - Pulsar **Test**: debe llegar un mensaje al móvil.
4. Repetir la prueba de parar SSH: llega un aviso al caer y otro al recuperarse.

> [!WARNING]
> El token del bot es un secreto: no debe aparecer en capturas ni en repositorios.

### 5. Página de estado

1. **Status Pages → New Status Page**: nombre (por ejemplo "Laboratorio") y slug (`lab`).
2. Añadir los monitores que se quieran mostrar y pulsar **Save**.
3. Abrirla en `http://<IP-monitor>:3001/status/lab`.

Permite que otras personas vean el estado de los servicios sin acceso a la administración.

## Monitor Push: vigilar tareas programadas

Los demás monitores **preguntan** a un servicio. El monitor Push **espera** a que una tarea le avise; si el aviso no llega a tiempo, da la alarma. Detecta lo que no ha pasado, como una copia de seguridad que falla en silencio.

### 1. Crear el monitor

1. **Add New Monitor → Monitor Type: Push**. Nombre: "Tarea programada". Heartbeat Interval: `60`.
2. Copiar la **Push URL** generada, del tipo `http://<IP-monitor>:3001/api/push/XXXXXXXX?status=up&msg=OK&ping=`.

### 2. Crear el script de la tarea (en objetivo)

```bash
mkdir -p ~/tareas
nano ~/tareas/backup-falso.sh
```

- Crea una carpeta para los scripts y abre un fichero nuevo.

```bash
#!/bin/bash
PUSH_URL="http://<IP-monitor>:3001/api/push/XXXXXXXX"

echo "$(date) - Empieza la copia de seguridad"
sleep 10
echo "$(date) - Copia terminada"

curl -fsS "${PUSH_URL}?status=up&msg=Backup%20OK&ping=" > /dev/null
```

| Línea | Qué hace |
| --- | --- |
| `#!/bin/bash` | Indica que el fichero se ejecuta con bash |
| `PUSH_URL=...` | La Push URL, solo hasta antes del `?` |
| `sleep 10` | Simula una tarea que tarda 10 segundos |
| `curl ... status=up` | Avisa a Uptime Kuma de que ha ido bien; `msg` es el texto que se ve en el panel (`%20` = espacio) |

```bash
chmod +x ~/tareas/backup-falso.sh
~/tareas/backup-falso.sh
```

- Da permiso de ejecución y lanza el script a mano. El monitor se pone en **verde** con el mensaje "Backup OK".
- Si no se vuelve a ejecutar, al pasar el intervalo (60 s) se pone en **rojo**.

### 3. Programarlo con cron

```bash
crontab -e
```

- Abre las tareas programadas del usuario. La primera vez pide elegir editor (`nano`).

Añadir al final:

```
* * * * * /home/<usuario>/tareas/backup-falso.sh >> /home/<usuario>/tareas/backup.log 2>&1
```

- `* * * * *` ejecuta la tarea cada minuto. En un caso real sería, por ejemplo, `0 3 * * *` (cada día a las 3:00).
- En cron hay que usar rutas completas. El usuario se ve con `whoami`.
- `>> backup.log 2>&1` guarda la salida y los errores en un log.

```bash
tail -f ~/tareas/backup.log
```

- Muestra el log en directo: cada minuto aparecen dos líneas nuevas y el monitor se mantiene en verde.

### 4. Simular un fallo

Cambiar en el script la línea `sleep 10` por:

```bash
sleep 10 && false || exit 1
```

- `false` siempre falla: simula un error durante la copia.
- `|| exit 1` termina el script sin llegar al `curl`, así que no hay aviso.
- Al pasar el intervalo, el monitor pasa a **rojo** y llega la alerta.

Para avisar del fallo al instante, en lugar de esperar al intervalo:

```bash
curl -fsS "${PUSH_URL}?status=down&msg=Backup%20FALLIDO&ping=" > /dev/null
```

Al restaurar la línea `sleep 10`, el monitor vuelve a verde en el minuto siguiente.

> [!IMPORTANT]
> Al terminar la prueba, quitar o comentar con `#` la línea de `crontab -e`; si no, la tarea seguirá ejecutándose cada minuto.

## Mantenimiento del contenedor

### Actualizar

```bash
cd ~/uptime-kuma
sudo docker compose pull && sudo docker compose up -d
```

- Descarga la imagen nueva y recrea el contenedor. Los datos se mantienen porque están en `./data`.

### Copia de seguridad

```bash
sudo docker compose stop
sudo tar czf ~/uptime-kuma-backup-$(date +%F).tar.gz -C ~/uptime-kuma data
sudo docker compose start
```

- Para el contenedor para que la base de datos no se copie a medio escribir, comprime `data` en un fichero con la fecha del día (`$(date +%F)` → `AAAA-MM-DD`) y lo vuelve a arrancar.

## Comandos favoritos

| Para qué | Comando |
| --- | --- |
| Arrancar Uptime Kuma | `sudo docker compose up -d` |
| Ver si está en marcha | `sudo docker ps` |
| Ver el log en directo | `sudo docker logs -f uptime-kuma` |
| Actualizar | `sudo docker compose pull && sudo docker compose up -d` |
| Avisar desde una tarea (Push) | `curl -fsS "<PUSH_URL>?status=up&msg=OK&ping="` |
| Ver tareas programadas | `crontab -l` |
| Simular caída de un servicio | `sudo systemctl stop ssh` |

## Recomendaciones para producción

- **No exponer el puerto 3001 a internet.** Ponerlo detrás de un proxy inverso con HTTPS (Caddy, nginx) o acceder solo por VPN.
- **Activar 2FA** en la cuenta de administración.
- **Monitorizar también desde fuera.** Si Uptime Kuma está en la misma red que lo que vigila, una caída de la conexión o del propio servidor lo deja sin poder avisar. Lo habitual es una segunda instancia en otro sitio que vigile también a la primera.
- **Ajustar Retries** para evitar falsas alarmas: 2 o 3 en servicios con cortes breves habituales.
- **Usar monitores Push** en copias de seguridad y tareas críticas, con el `curl` solo al final y solo si todo ha ido bien.

## Fuentes

- [Repositorio oficial de Uptime Kuma](https://github.com/louislam/uptime-kuma)
