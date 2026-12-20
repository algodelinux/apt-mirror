# apt-mirror (fork con mejoras para centros educativos)

Paquete Debian/Ubuntu basado en [apt-mirror](https://github.com/apt-mirror/apt-mirror), mantenido por [Esteban M. Navas Martín](https://github.com/algodelinux) y adaptado a las necesidades de un centro educativo: espejo local de repositorios APT, gestión de rutas de red, verificación y reparación automática de descargas, e integración nativa con systemd.

## Características principales

- **apt-mirror** con las modificaciones de [Stifler6996/apt-mirror](https://github.com/Stifler6996/apt-mirror) e índices en memoria, lock y reintentos paranoicos iterativos configurables.
- **Integración con systemd**: unidades `apt-mirror.service` (oneshot) y `apt-mirror.timer`, sin dependencia de cron.
- **apt-mirror-init**: envoltorio que gestiona las rutas y puertas de enlace (`gateways` configurables vía `/etc/default/apt-mirror`, variable `APT_MIRROR_GATEWAYS`), con restauración de rutas garantizada mediante `trap`.
- **verify-mirror-md5**: verificación y reparación de descargas por MD5, con cuatro modos de operación (ver más abajo). Sustituye a los antiguos `check-new-packages-downloaded-by-apt-mirror`, `retry-failed-md5-downloads-by-apt-mirror` y `check-apt-mirror`.
- **apt-mirror-clean y apt-mirror-die**: limpieza del espejo y utilidades auxiliares.
- Rotación de logs con **logrotate** y configuración de ejemplo para espejo de Ubuntu Noble.

## Instalación

Descarga el `.deb` de la última [release](https://github.com/algodelinux/apt-mirror/releases) e instala:

```bash
wget https://github.com/algodelinux/apt-mirror/releases/download/0.5.13/apt-mirror_0.5.13_all.deb
sudo apt install ./apt-mirror_0.5.13_all.deb
```

O construye desde fuente:

```bash
git clone https://github.com/algodelinux/apt-mirror.git
cd apt-mirror
dpkg-buildpackage -us -uc
sudo apt install ../apt-mirror_0.5.13_all.deb
```

## Configuración

### mirror.list

Edita `/etc/apt/mirror.list` para definir repositorios y rutas:

```text
set base_path    /var/spool/apt-mirror
set mirror_path  $base_path/mirror
set skel_path    $base_path/skel
set var_path     $base_path/var
set cleanscript  $var_path/clean.sh
set postmirror_script $var_path/postmirror.sh
set run_postmirror 0
set _threads 5
deb http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu noble-updates main restricted universe multiverse
deb http://security.ubuntu.com/ubuntu noble-security main restricted universe multiverse
clean http://archive.ubuntu.com/ubuntu
```

### Gateways (/etc/default/apt-mirror)

Si el espejo necesita rutas específicas para alcanzar los repositorios (redes de centro sin salida directa), configúralas ahí:

```text
APT_MIRROR_GATEWAYS="192.168.1.1"
```

`apt-mirror.service` las usa al levantar `apt-mirror-init` antes del espejo, y las rutas se restauran siempre al terminar.

## Ciclo de trabajo con systemd

```text
apt-mirror.timer
  └─ apt-mirror.service (oneshot, user apt-mirror)
       ├─ apt-mirror-init $APT_MIRROR_GATEWAYS   (rutas de red)
       ├─ apt-mirror                                 (sincronización)
       └─ ExecStartPost: verify-mirror-md5 all      (verificación + reintento)
```

El estado del servicio es honesto: si la verificación MD5 no puede dejar el espejo íntegro, la unidad termina en estado `failed` y queda visible en el journal y en `systemctl status`.

### Programación

```bash
# ver el temporizador
systemctl list-timers apt-mirror.timer

# ejecutar una pasada manual
sudo systemctl start apt-mirror.service

# journal de la última pasada
journalctl -u apt-mirror.service -b
```

## verify-mirror-md5

Verifica la integridad MD5 de los paquetes del espejo y reintenta la descarga de los rotos. Cuatro modos:

| Modo | Lee | Descarga | Escribe |
|------|-----|----------|---------|
| `new` | `var/NEW` | reintenta rotos | añade a `var/FAILED` |
| `failed` | `var/FAILED` | reintenta todos | reescribe `var/FAILED` con los no curados |
| `all` | `NEW` + `FAILED` | sí | ciclo completo (uso recomendado) |
| `full` | `var/MD5` + espejo entero | **no** | alimenta `var/FAILED` |

```bash
verify-mirror-md5 all                 # verificación tras cada pasada
verify-mirror-md5 full                # auditoría de integridad completa
verify-mirror-md5 failed              # reparar lo pendiente
```

Detalles: reintentos con `wget` (3 intentos), bloqueo con `flock` (una sola instancia simultánea), y los paquetes que siguen rotos permanecen en `var/FAILED` para pasadas posteriores. Ver `man verify-mirror-md5`.

## Actualizar desde versiones anteriores

Al instalar la 0.5.13, los antiguos scripts de verificación desaparecen automáticamente. Si tu `postmirror.sh` local los invocaba, sustituye esas llamadas por una sola:

```bash
verify-mirror-md5 all
```

O mejor, déjalo en manos del servicio: el paquete ya engancha la verificación como `ExecStartPost` de `apt-mirror.service` (evita ejecutarla dos veces).

## Estructura del repositorio

```text
apt-mirror              # espejo principal (perl)
apt-mirror-init         # gestión de rutas/gateways
apt-mirror-clean        # limpieza del espejo
apt-mirror-die          # utilidades
verify-mirror-md5       # verificación y reparación MD5
apt-mirror.service      # unidad systemd del espejo
apt-mirror.timer        # temporizador de programación
mirror.list             # configuración de ejemplo
etc-default/apt-mirror # gateways por defecto
debian/                 # empaquetado Debian
```

## Releases

Las versiones publicadas (con su changelog) están en la página de [releases](https://github.com/algodelinux/apt-mirror/releases).

## Autor

**Esteban M. Navas Martín** ([algodelinux](https://github.com/algodelinux)) - [algodelinux.com](https://algodelinux.com)

Basado en [apt-mirror/apt-mirror](https://github.com/apt-mirror/apt-mirror) y las modificaciones de [Stifler6996/apt-mirror](https://github.com/Stifler6996/apt-mirror).
