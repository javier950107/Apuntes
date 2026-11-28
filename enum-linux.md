# Enumeración básica de Linux (post-explotación)

## Qué es / cuándo usarlo
Tras atrapar y estabilizar una shell (ver nc-listener.md y tty-upgrade.md), lo
primero es **enumerar el sistema**: conocer quién eres, qué puedes leer y dónde
están las vías de escalada de privilegios. Aquí los comandos más comunes de recon
local.

## Sesión de ejemplo
Usuario `<usuario>` en el equipo `<máquina>` (CTF/lab):

    <usuario>@<máquina>:~$ cd /root
    bash: cd: /root: Permiso denegado
    <usuario>@<máquina>:~$ id
    uid=1000(<usuario>) gid=1000(<usuario>) grupos=1000(<usuario>),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),117(lpadmin),125(sambashare),128(libvirt),993(kvm),995(input)
    <usuario>@<máquina>:~$ grep "sh$" /etc/passwd
    root:x:0:0:root:/root:/bin/bash
    <usuario>:x:1000:1000:<dominio>/<usuario>,,,:/home/<usuario>:/bin/bash

## Qué revela cada comando

### 1. `cd /root` → "Permiso denegado"
- Comprueba si eres **root** o puedes leer directorios privilegiados.
- `Permiso denegado` confirma que NO eres root (vas como `<usuario>`, uid 1000).
- Test rápido de privilegios: si funcionara, ya tendrías acceso a /root.

### 2. `id` → tu identidad y grupos
Muestra UID, GID y **grupos** a los que perteneces. Datos clave:
- `uid=1000(<usuario>)` → usuario normal, no root (root es uid 0).
- Grupos: `4(adm)`, `27(sudo)`, `128(libvirt)`, `993(kvm)`, etc.
- 🔑 **Hallazgo importante**: estás en el grupo **`sudo` (gid 27)** → probablemente
  puedes correr comandos como root vía `sudo` (posible escalada de privilegios).
  Siguiente paso natural: `sudo -l` para ver qué puede ejecutar como root.

### 3. `grep "sh$" /etc/passwd` → usuarios con shell real
- `/etc/passwd` lista cuentas; la última columna es el shell.
- `"sh$"` = líneas que terminan en `sh` → solo usuarios con shell de login válido
  (`/bin/bash`, `/bin/sh`), filtrando servicios sin login interactivo.
- En el ejemplo aparecen `root` y `<usuario>`: las cuentas "humanas" candidatas a
  objetivo o reaprovechamiento de acceso.

## Siguientes comandos de enumeración (apuntes)
- `sudo -l` — lista qué comandos puedes correr como root (clave si estás en sudo).
- `cat /etc/passwd` / `cat /etc/group` — ver todas las cuentas y grupos.
- `uname -a` — kernel y arquitectura (buscar exploits de kernel).
- `cat /etc/os-release` — distribución y versión.
- `crontab -l` / `ls -la /etc/cron.*` — tareas programadas (persistencia/ejecución).
- `find / -perm -4000 -type f 2>/dev/null` — binarios SUID (escalada clásica).
- `ip a` / `ip r` — interfaces y rutas de red.

## Puertos escuchando y cuentas locales (red/servicios)
Tras tener shell, conviene ver QUÉ servicios corren en la máquina (y en qué
interfaz) y qué cuentas tienen directorio home (candidatos a usuario).

### `ls -l /home/` → cuentas con home
- Lista los subdirectorios de `/home`; cada uno suele ser un usuario real.
- Complementa a `grep "sh$" /etc/passwd`: aquí ves los nombres de login y, por
  los permisos/grupo, pistas de quién es admin. Usa `ls -l` (no solo `ls`) para
  ver dueño y grupo.

### `ss -nltp` → puertos en escucha (TCP)
- `-n` números (no resuelve nombres), `-l` listening, `-t` TCP, `-p` proceso dueño.
- Muestra qué servicios están abiertos y en qué interfaz (`0.0.0.0` = todas las
  interfaces; `127.0.0.1` = solo localhost → puede requerir túnel SSH para
  alcanzarlos, ver ssh-tunneling.md).
- Ej.: `ss -nltp | grep 8080` para ver quién escucha en 8080.

### `lsof` → verifica puertos/conexiones en TU máquina
- En el atacante: `lsof -i :443` confirma que tu listener `nc -nlvp 443` está a la
  espera y en qué interfaz. Útil para depurar por qué no llega la reverse shell.
- `lsof -i` lista todas las conexiones/escuchas de red activas.

## Cuándo usarlo
Inmediatamente después de estabilizar la shell: antes de intentar escalar, entiende
el entorno (qué usuario eres, a qué grupos perteneces, qué cuentas existen).
