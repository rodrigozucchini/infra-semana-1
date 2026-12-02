# Fundamentos de Sistemas y Linux

> Apunte de estudio: conceptos base de infraestructura + administración básica de Linux, con práctica guiada y ejercicios.

---

## 1. Capas de un sistema

Todo servicio informático se apoya en una pila de capas. Cada capa **usa** la de abajo y **ofrece algo** a la de arriba. Si falla una capa inferior, fallan todas las superiores.

```
┌───────────────────────────────────────────────────────────┐
│  SERVICIO     Lo que consume el usuario                   │
│               Ej: web de la empresa, correo, API de pagos │
├───────────────────────────────────────────────────────────┤
│  PLATAFORMA   Entorno donde corre la aplicación           │
│               Ej: Nginx, Apache, Java/JVM, Python,        │
│               PostgreSQL, Docker, Kubernetes              │
├───────────────────────────────────────────────────────────┤
│  RED          Comunicación entre equipos                  │
│               Ej: IP, rutas, DNS, firewall, puertos, VLAN │
├───────────────────────────────────────────────────────────┤
│  SISTEMA      Administra el hardware y corre procesos     │
│  OPERATIVO    Ej: Ubuntu, RHEL, Windows Server            │
├───────────────────────────────────────────────────────────┤
│  HARDWARE     Recursos físicos                            │
│               Ej: CPU, RAM, discos, placa de red          │
└───────────────────────────────────────────────────────────┘
```

| Capa | Pregunta que responde | Quién suele administrarla |
|---|---|---|
| Hardware | ¿Hay recursos físicos suficientes y sanos? | Data center / proveedor cloud |
| Sistema operativo | ¿Están bien los procesos, discos, usuarios, parches? | SysAdmin |
| Red | ¿Los equipos se encuentran y se pueden hablar? | Equipo de redes |
| Plataforma | ¿Está instalado y configurado el runtime / base de datos? | SysAdmin / DevOps |
| Servicio | ¿El usuario puede usarlo? | Desarrollo / Operaciones |

> 💡 **Para diagnosticar** un problema conviene ir de abajo hacia arriba: ¿el equipo está prendido? → ¿el SO responde? → ¿hay red? → ¿el servicio de plataforma corre? → ¿la aplicación responde?

---

## 2. Dónde corre la infraestructura: on-premises, cloud, híbrido y edge

| Modelo | Qué es | Ventajas | Desventajas | Ejemplo |
|---|---|---|---|---|
| **On-premises** | Servidores propios, en un data center propio | Control total, datos en casa | Inversión inicial alta, mantenimiento propio | Banco con su propio CPD |
| **Cloud** | Recursos alquilados a un proveedor (AWS, Azure, GCP) | Escala rápido, pago por uso, sin hardware | Dependencia del proveedor, costos que crecen | Startup en AWS |
| **Híbrido** | Mezcla de on-prem + cloud conectados | Flexibilidad: lo sensible adentro, lo variable afuera | Más complejo de integrar y asegurar | Base de datos local + web en la nube |
| **Edge** | Procesamiento cerca de donde se generan los datos | Baja latencia, funciona sin conexión estable | Muchos equipos distribuidos para gestionar | Sensores en una fábrica, cajas de supermercado |

**Modelos de servicio en cloud** (quién administra qué capa):

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| Vos administrás | SO, plataforma, app | Solo la app | Nada (solo usás) |
| Ejemplo | VM en AWS EC2 | Heroku, App Service | Gmail, Microsoft 365 |

---

## 3. Servidores físicos, virtuales y contenedores

```
   FÍSICO                  VIRTUAL (VMs)                 CONTENEDORES
┌──────────┐        ┌──────┐ ┌──────┐ ┌──────┐     ┌─────┐ ┌─────┐ ┌─────┐
│   App    │        │ App  │ │ App  │ │ App  │     │ App │ │ App │ │ App │
├──────────┤        ├──────┤ ├──────┤ ├──────┤     ├─────┴─┴─────┴─┴─────┤
│    SO    │        │ SO   │ │ SO   │ │ SO   │     │ Motor (Docker)      │
├──────────┤        ├──────┴─┴──────┴─┴──────┤     ├─────────────────────┤
│ Hardware │        │ Hipervisor             │     │ SO anfitrión        │
└──────────┘        ├────────────────────────┤     ├─────────────────────┤
                    │ Hardware               │     │ Hardware            │
                    └────────────────────────┘     └─────────────────────┘
```

- **Servidor físico (bare metal):** un SO directamente sobre el hardware. Máximo rendimiento, pero se desaprovechan recursos si la app usa poco.
- **Máquina virtual (VM):** un **hipervisor** (VMware ESXi, Proxmox, KVM, Hyper-V, VirtualBox) divide el hardware en varias máquinas, **cada una con su propio SO completo**. Aislamiento fuerte; pesa GB y arranca en minutos.
  - *Hipervisor tipo 1:* corre sobre el hardware (ESXi, Proxmox). Producción.
  - *Hipervisor tipo 2:* corre sobre un SO (VirtualBox, VMware Workstation). Laboratorio.
- **Contenedor:** empaqueta la app con sus librerías, pero **comparte el kernel** del SO anfitrión. Pesa MB, arranca en segundos, ideal para microservicios. Aislamiento menor que una VM.

---

## 4. Servicios compartidos

Son servicios de los que dependen **todos** los demás. Si se caen, falla casi todo.

| Servicio | Para qué sirve | Ejemplos | Si falla… |
|---|---|---|---|
| **DNS** | Traduce nombres a IPs (`web.empresa.com → 10.0.0.5`) | BIND, Windows DNS, Route 53 | Nada se encuentra por nombre |
| **Identidad** | Usuarios y contraseñas centralizados, autenticación y permisos | Active Directory, LDAP/FreeIPA, Entra ID | Nadie puede iniciar sesión |
| **Tiempo (NTP)** | Sincroniza los relojes de todos los equipos | chrony, ntpd, `systemd-timesyncd` | Falla Kerberos/AD, certificados, y los logs no se pueden correlacionar |
| **Logs centralizados** | Junta los registros de todos los equipos en un solo lugar | rsyslog, journald, ELK, Graylog, Loki | No se puede investigar incidentes ni auditar |

---

## 5. Linux: distribuciones y gestores de paquetes

Linux es el **kernel**; una **distribución** = kernel + herramientas + gestor de paquetes + políticas de soporte.

| Familia | Distribución | Características | Paquetes | Gestor |
|---|---|---|---|---|
| Debian | **Debian** | Muy estable, comunitaria | `.deb` | `apt` |
| Debian | **Ubuntu (Server)** | Basada en Debian, LTS cada 2 años con 5 años de soporte, muy usada en cloud | `.deb` | `apt` |
| Red Hat | **RHEL** | Comercial, con soporte pago, estándar en empresas | `.rpm` | `dnf` |
| Red Hat | **Rocky Linux** | Gratuita, compatible 1:1 con RHEL | `.rpm` | `dnf` |
| Red Hat | **AlmaLinux** | Gratuita, compatible con RHEL | `.rpm` | `dnf` |

### apt vs dnf

| Acción | Debian / Ubuntu | RHEL / Rocky / Alma |
|---|---|---|
| Actualizar índice de paquetes | `sudo apt update` | `sudo dnf check-update` |
| Actualizar el sistema | `sudo apt upgrade` | `sudo dnf upgrade` |
| Instalar | `sudo apt install nginx` | `sudo dnf install nginx` |
| Desinstalar | `sudo apt remove nginx` | `sudo dnf remove nginx` |
| Buscar | `apt search nginx` | `dnf search nginx` |
| Info de un paquete | `apt show nginx` | `dnf info nginx` |
| Listar instalados | `apt list --installed` | `dnf list installed` |

> `apt update` **solo refresca la lista** de paquetes disponibles; `apt upgrade` es el que **instala** las actualizaciones.

---

## 6. Jerarquía de archivos (FHS)

# 6. Jerarquía de archivos Linux (FHS)

En Linux todo parte de una única raíz `/`. A diferencia de Windows, no existen unidades como `C:` o `D:`. Los discos y dispositivos se montan dentro de directorios.

## Diagrama de jerarquía

/
├── bin/        → Comandos esenciales (ls, cp, mv, cat)
├── sbin/       → Comandos administrativos del sistema
├── boot/       → Kernel y archivos de arranque (GRUB)
├── dev/        → Dispositivos representados como archivos
├── etc/        → Configuración del sistema
│   ├── passwd      → Información de usuarios
│   ├── shadow      → Contraseñas cifradas
│   ├── group       → Información de grupos
│   ├── hosts       → Resolución local de nombres
│   ├── fstab       → Montajes automáticos
│   └── ssh/        → Configuración de SSH
│
├── home/       → Directorios personales de usuarios
│   ├── ana/
│   ├── pedro/
│   └── usuario/
│
├── root/       → Directorio personal del administrador root
├── var/        → Datos variables del sistema
│   ├── log/        → Registros (logs)
│   ├── www/        → Archivos de servidores web
│   ├── cache/      → Datos en caché
│   ├── spool/      → Colas de trabajos
│   └── lib/        → Datos variables de aplicaciones
│
├── tmp/        → Archivos temporales
├── usr/        → Programas, librerías y documentación
│   ├── bin/        → Ejecutables
│   ├── sbin/       → Herramientas administrativas
│   ├── lib/        → Bibliotecas
│   ├── share/      → Datos compartidos y documentación
│   └── local/      → Software instalado localmente
│
├── opt/        → Software adicional de terceros
├── mnt/        → Puntos de montaje manuales
├── media/      → Montaje automático de dispositivos extraíbles
├── proc/       → Información virtual de procesos y kernel
├── sys/        → Información virtual de dispositivos y kernel
└── srv/        → Datos ofrecidos por servicios del sistema
```

## ¿Para qué sirve cada directorio?

| Directorio | Función |
|---|---|
| `/` | Raíz de todo el sistema de archivos. |
| `/bin` | Comandos esenciales del sistema. |
| `/sbin` | Herramientas administrativas. |
| `/boot` | Archivos necesarios para iniciar Linux. |
| `/dev` | Representación de dispositivos. |
| `/etc` | Archivos de configuración del sistema. |
| `/home` | Directorios personales de usuarios normales. |
| `/root` | Directorio personal del administrador root. |
| `/var` | Datos que cambian durante el funcionamiento del sistema. |
| `/tmp` | Archivos temporales. |
| `/usr` | Programas, librerías y documentación. |
| `/opt` | Software adicional de terceros. |
| `/mnt` | Puntos de montaje manuales. |
| `/media` | Montaje de dispositivos extraíbles. |
| `/proc` | Información sobre procesos y kernel. |
| `/sys` | Información sobre dispositivos y kernel. |
| `/srv` | Datos utilizados por servicios del sistema. |

## Archivos importantes de `/etc`

| Archivo | Función |
|---|---|
| `/etc/passwd` | Información de los usuarios del sistema. |
| `/etc/shadow` | Contraseñas cifradas y datos de expiración. |
| `/etc/group` | Información de grupos. |
| `/etc/hosts` | Asociación local entre IP y nombres de host. |
| `/etc/fstab` | Configuración de montajes automáticos. |

## Rutas en Linux

- **Ruta absoluta:** comienza desde la raíz `/`. Ejemplo: `/etc/hosts`.
- **Ruta relativa:** parte del directorio actual. Ejemplo: `../documentos`.
- `~` : representa el directorio personal del usuario actual.
- `.` : representa el directorio actual.
- `..` : representa el directorio padre.

## Comandos para explorar la jerarquía

```bash
# Mostrar el directorio actual
pwd

# Listar la raíz del sistema
ls -la /

# Explorar configuraciones
ls -la /etc

# Consultar los usuarios
cat /etc/passwd

# Mostrar las primeras 5 líneas
head -n 5 /etc/passwd

# Consultar los logs
ls -la /var/log

# Consultar discos y puntos de montaje
df -h

# Mostrar la estructura de directorios
tree -L 2 /
```

## Conceptos que tenés que recordar

- `/etc` = Configuración.
- `/home` = Usuarios.
- `/root` = Administrador.
- `/var/log` = Registros del sistema.
- `/tmp` = Archivos temporales.
- `/boot` = Arranque.
- `/dev` = Dispositivos.
- `/usr` = Programas y librerías.
- `/proc` = Información de procesos.

**Importante:** En Ubuntu moderno, `/bin` y `/sbin` normalmente son enlaces simbólicos hacia `/usr/bin` y `/usr/sbin`. Además, `/proc` y `/sys` son sistemas de archivos virtuales, no directorios convencionales.

```

Archivos clave: `/etc/passwd` (usuarios), `/etc/group` (grupos), `/etc/shadow` (contraseñas cifradas), `/etc/hosts`, `/etc/fstab` (montajes), `/var/log/` (logs).

**Rutas:** absoluta empieza con `/` (`/etc/hosts`); relativa parte del directorio actual (`../docs`). `~` = tu home, `.` = aquí, `..` = arriba.

---

## 7. Usuarios, grupos y permisos

### Conceptos
- **Usuario:** identidad con un **UID**. `root` (UID 0) puede todo. Los usuarios de sistema (UID < 1000) corren servicios.
- **Grupo:** conjunto de usuarios con un **GID**. Sirve para dar permisos a varios a la vez. Cada usuario tiene un grupo **primario** y puede tener **secundarios**.
- **sudo:** permite a un usuario normal ejecutar comandos como root. En Ubuntu, pertenecer al grupo `sudo` da ese permiso (en RHEL es el grupo `wheel`).

### Comandos de usuarios y grupos

```bash
sudo adduser ana                 # crea usuario con home y pide contraseña (Ubuntu, interactivo)
sudo useradd -m -s /bin/bash ana # alternativa estándar, no interactiva
sudo passwd ana                  # asigna/cambia contraseña
sudo groupadd desarrollo         # crea grupo
sudo usermod -aG desarrollo ana  # agrega ana al grupo (¡-a es clave, sin él reemplaza los grupos!)
sudo usermod -aG sudo ana        # le da permisos de sudo
sudo deluser ana / sudo userdel -r ana  # elimina usuario (-r borra el home)
id ana                           # muestra UID, GID y grupos
groups ana                       # lista grupos
whoami                           # usuario actual
su - ana                         # cambiar a otro usuario
```

### Permisos

```
$ ls -l informe.txt
-rw-r-----  1  ana  desarrollo  1024  nov 30  informe.txt
│└┬┘└┬┘└┬┘      │      │
│ │  │  │       │      └── grupo dueño
│ │  │  │       └── usuario dueño
│ │  │  └── otros (o):  ---  sin permisos
│ │  └──── grupo (g):   r--  solo lectura
│ └─────── dueño (u):   rw-  lectura y escritura
└───────── tipo: - archivo, d directorio, l enlace
```

| Permiso | Valor | En un archivo | En un directorio |
|---|---|---|---|
| `r` | 4 | Leer contenido | Listar contenido (`ls`) |
| `w` | 2 | Modificar | Crear/borrar archivos dentro |
| `x` | 1 | Ejecutar | Entrar (`cd`) |

**Notación octal:** se suma por cada grupo de tres. `rwx`=7, `rw-`=6, `r-x`=5, `r--`=4.

| Octal | Simbólico | Uso típico |
|---|---|---|
| 755 | `rwxr-xr-x` | Scripts, directorios públicos |
| 644 | `rw-r--r--` | Archivos de texto/config |
| 640 | `rw-r-----` | Config con datos que solo ve el grupo |
| 770 | `rwxrwx---` | Carpeta compartida de un equipo |
| 600 | `rw-------` | Claves privadas, archivos secretos |

```bash
chmod 640 informe.txt            # octal
chmod u+x script.sh              # simbólico: suma ejecución al dueño
chmod g-w,o-r archivo            # quita escritura al grupo y lectura a otros
chown ana archivo                # cambia dueño
chown ana:desarrollo archivo     # cambia dueño y grupo
chgrp desarrollo archivo         # cambia solo el grupo
chmod -R 770 /srv/proyecto       # -R = recursivo
```

**Permisos especiales (para conocer):**
- **setgid en directorio** (`chmod g+s dir` o `2770`): los archivos nuevos heredan el grupo del directorio. Ideal para carpetas compartidas.
- **sticky bit** (`chmod +t dir`): solo el dueño puede borrar sus archivos (así funciona `/tmp`).
- **umask:** define permisos por defecto de archivos nuevos (`umask 022` → archivos 644, directorios 755).

---

## 8. Comandos esenciales

### Navegación y archivos
```bash
pwd; ls -la; cd /etc; mkdir -p a/b/c; cp -r origen destino; mv viejo nuevo; rm -r dir
cat archivo; less archivo; head -n 5 archivo; tail -f /var/log/syslog   # -f sigue en vivo
man comando          # manual de cualquier comando
```

### find — buscar archivos
```bash
find /etc -name "*.conf"                 # por nombre
find /home -user ana                     # por dueño
find /var/log -mtime -1                  # modificados en el último día
find / -type f -size +100M 2>/dev/null   # archivos de más de 100 MB (oculta errores)
find /srv -perm 777                      # permisos peligrosos
find /tmp -name "*.tmp" -delete          # buscar y borrar
```

### grep — buscar texto dentro de archivos
```bash
grep "error" /var/log/syslog             # líneas que contienen "error"
grep -i "error" archivo                  # sin distinguir mayúsculas
grep -r "PermitRootLogin" /etc/ssh/      # recursivo
grep -v "^#" archivo                     # excluye comentarios
grep -n "root" /etc/passwd               # muestra número de línea
grep -c "Failed" /var/log/auth.log       # cuenta coincidencias
```

### sed — editar texto en flujo
```bash
sed 's/viejo/nuevo/' archivo             # reemplaza 1ª coincidencia por línea (muestra en pantalla)
sed 's/viejo/nuevo/g' archivo            # todas las coincidencias
sed -i 's/8080/80/g' config.conf         # -i modifica el archivo
sed -n '5,10p' archivo                   # imprime líneas 5 a 10
sed '/^#/d' archivo                      # borra líneas que empiezan con #
```

### awk — procesar columnas
```bash
awk '{print $1}' archivo                     # 1ª columna (separador: espacios)
awk -F: '{print $1, $3}' /etc/passwd         # usuario y UID (separador ":")
awk -F: '$3 >= 1000 {print $1}' /etc/passwd  # solo usuarios "humanos"
df -h | awk 'NR>1 {print $5, $6}'            # % de uso y punto de montaje
```

### cut y sort — recortar y ordenar
```bash
cut -d: -f1 /etc/passwd                  # campo 1 con delimitador ":"
cut -c1-10 archivo                       # caracteres 1 a 10
sort archivo                             # orden alfabético
sort -n numeros.txt                      # numérico
sort -r / sort -u                        # inverso / sin duplicados
sort -t: -k3 -n /etc/passwd              # ordena por 3er campo (UID)
... | sort | uniq -c | sort -rn          # contar repeticiones (patrón clásico)
```

### tar — empaquetar y comprimir
```bash
tar -czvf backup.tar.gz /etc             # c=crear z=gzip v=verbose f=archivo
tar -tzvf backup.tar.gz                  # t=listar contenido
tar -xzvf backup.tar.gz -C /tmp/restore  # x=extraer en un destino
tar -cJvf backup.tar.xz carpeta          # J = xz (comprime más)
```

### Tuberías y redirecciones
```bash
comando > archivo     # guarda salida (sobrescribe)
comando >> archivo    # agrega al final
comando 2> errores    # guarda errores
cmd1 | cmd2           # la salida de cmd1 es la entrada de cmd2
```
> Ejemplo combinado: **top 5 IPs con intentos fallidos de SSH**
> `grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head -5`

---

## 9. Práctica: Ubuntu Server en una VM

### Instalación
1. Descargar la ISO de **Ubuntu Server LTS** desde ubuntu.com.
2. En **VirtualBox** (o VMware/Proxmox), crear VM: 2 CPU, 2 GB RAM, 20 GB de disco.
3. Red: **NAT** (sale a internet) o **Bridged** (la VM tiene IP en tu red local, más cómodo para SSH).
4. Instalar: idioma, teclado, red (DHCP), disco completo, crear usuario admin, ✅ **marcar "Install OpenSSH server"**.
5. Reiniciar, quitar la ISO e iniciar sesión.

### Primeros pasos
```bash
sudo apt update && sudo apt upgrade -y   # actualizar
hostnamectl                              # nombre y versión del SO
ip a                                     # ver IP
timedatectl                              # ver hora y si NTP está sincronizado
sudo timedatectl set-timezone America/Argentina/Buenos_Aires
systemctl status ssh                     # verificar SSH
```
Desde tu PC: `ssh usuario@IP_DE_LA_VM`

> 💡 Tomá un **snapshot** de la VM recién instalada: si rompés algo, volvés atrás en segundos.

---

## 10. Ejercicios

### Ejercicio 1 — Capas (teórico)
Una web de turnos médicos corre en una VM en Azure con Ubuntu, Nginx y PostgreSQL. Ubicá cada elemento en su capa: *servidor físico de Azure, Ubuntu, IP pública y DNS, Nginx, PostgreSQL, la web de turnos*. Luego respondé: si el DNS falla, ¿qué ve el usuario? ¿Y si el disco se llena?

### Ejercicio 2 — Modelos (teórico)
Elegí on-prem, cloud, híbrido o edge para cada caso y justificá:
a) Tienda online con picos en Black Friday. b) Hospital que no puede sacar historias clínicas del edificio pero quiere un portal web público. c) Cámaras con reconocimiento en una ruta sin buena conexión.

### Ejercicio 3 — Usuarios, grupos y permisos (práctico, en la VM)
Escenario: una empresa con dos equipos.

1. Crear los grupos `desarrollo` y `soporte`.
2. Crear los usuarios `ana` y `luis` (desarrollo), `marta` (soporte). `ana` además debe poder usar `sudo`.
3. Crear `/srv/proyectos` con dueño `root`, grupo `desarrollo`, permisos `2770` (solo desarrollo entra; archivos nuevos heredan el grupo).
4. Crear `/srv/manuales` donde `soporte` puede escribir y **todos** pueden leer.
5. Verificar: como `luis`, crear un archivo en `/srv/proyectos` y ver su grupo con `ls -l`. Como `marta`, intentar entrar a `/srv/proyectos` (debe fallar).

<details>
<summary>👀 Ver solución</summary>

```bash
sudo groupadd desarrollo
sudo groupadd soporte
sudo adduser ana;   sudo usermod -aG desarrollo,sudo ana
sudo adduser luis;  sudo usermod -aG desarrollo luis
sudo adduser marta; sudo usermod -aG soporte marta

sudo mkdir -p /srv/proyectos /srv/manuales
sudo chown root:desarrollo /srv/proyectos
sudo chmod 2770 /srv/proyectos
sudo chown root:soporte /srv/manuales
sudo chmod 2775 /srv/manuales

su - luis
touch /srv/proyectos/prueba.txt && ls -l /srv/proyectos   # grupo: desarrollo
exit
su - marta
cd /srv/proyectos        # Permission denied ✔
```
</details>

### Ejercicio 4 — Comandos (práctico)
Resolvé cada uno con una línea:
1. Listar solo los nombres de usuario de `/etc/passwd` ordenados alfabéticamente.
2. Mostrar los usuarios con UID ≥ 1000 y su shell.
3. Encontrar todos los `.conf` dentro de `/etc` modificados en los últimos 7 días.
4. Contar cuántas líneas de `/etc/ssh/sshd_config` **no** son comentarios ni están vacías.
5. Hacer una copia de `/etc/hosts` en tu home y, con `sed`, reemplazar `localhost` por `servidor-lab` en la copia.
6. Hacer un backup comprimido de `/etc` con la fecha en el nombre y listar su contenido.
7. Mostrar los 3 shells más usados en el sistema y cuántos usuarios usan cada uno.

<details>
<summary>👀 Ver solución</summary>

```bash
cut -d: -f1 /etc/passwd | sort
awk -F: '$3 >= 1000 {print $1, $7}' /etc/passwd
find /etc -name "*.conf" -mtime -7 2>/dev/null
grep -v -e '^#' -e '^$' /etc/ssh/sshd_config | wc -l
cp /etc/hosts ~/hosts.bak && sed -i 's/localhost/servidor-lab/g' ~/hosts.bak
sudo tar -czvf ~/etc-$(date +%F).tar.gz /etc && tar -tzf ~/etc-$(date +%F).tar.gz | head
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn | head -3
```
</details>

### Ejercicio 5 — Diagrama de capas (entregable)
Dibujá el diagrama de capas **de tu propia VM**: hardware (tu PC), hipervisor (VirtualBox), SO (Ubuntu Server + versión con `lsb_release -a`), red (IP con `ip a`, modo NAT/Bridged), plataforma (ej. instalá `nginx` con apt) y servicio (la página por defecto de Nginx en `http://IP_VM`). Indicá qué servicios compartidos usa (¿qué DNS? → `resolvectl status`; ¿sincroniza hora? → `timedatectl`; ¿dónde quedan los logs? → `journalctl -u nginx`).

---

## Resumen rápido

- Un sistema = **hardware → SO → red → plataforma → servicio**; se diagnostica de abajo hacia arriba.
- **On-prem** (control), **cloud** (elasticidad), **híbrido** (mezcla), **edge** (cerca del dato).
- **Física** (directo al hardware) → **VM** (SO propio sobre hipervisor) → **contenedor** (comparte kernel, liviano).
- **DNS, identidad, NTP y logs** son la base de la que dependen todos.
- Familias Linux: **Debian/Ubuntu → apt** y **RHEL/Rocky/Alma → dnf**.
- Config en `/etc`, logs en `/var/log`, usuarios en `/home`.
- Permisos `rwx` para **dueño/grupo/otros**, en octal r=4 w=2 x=1. `usermod -aG` para sumar a grupos.
- `find` busca archivos, `grep` busca texto, `sed` reemplaza, `awk`/`cut` sacan columnas, `sort` ordena, `tar` empaqueta.
