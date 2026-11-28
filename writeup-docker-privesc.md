# Escalada a root vía Docker y montar sda2

## Resumen
Máquina tipo CTF/lab (usuario `<usuario>`). El camino a root fue aprovechar que el
entorno corre **dentro de Docker** y el disco de la máquina host queda accesible
como dispositivo de bloque. Montando esa partición desde el contenedor se lee el
filesystem del host y se extrae la credencial.

## Pasos de la resolución
1. **Enumeración inicial** (ver enum-linux.md): `id` mostró al usuario en el
   grupo **`sudo` (gid 27)** → escalada a root dentro del contenedor vía `sudo`.
2. **Localizar Docker**: ubicar dónde está montado/expuesto Docker (socket
   `/var/run/docker.sock` o volúmenes) para operar sobre el host desde el contenedor.
3. **Montar `sda2` dentro del Docker**: ya como root, montar la partición `sda2`
   (disco de la máquina) dentro del contenedor para acceder a su sistema de archivos:

       mount /dev/sda2 /mnt/mounted

   Tras montarlo, el contenido del disco del host queda disponible en `/mnt/mounted`.
4. **Leer la data del disco duro**: con `sda2` montado, se accede a TODO el
   contenido del disco de la máquina (no solo al aislamiento del contenedor).
5. **Obtener la contraseña del usuario**: dentro de esa data del disco venía la
   contraseña del usuario (en algún archivo/backup/config del host).

## Por qué funcionó
- El contenedor Docker tenía acceso al dispositivo de bloque del host (o al
  volumen del disco), permitiendo montar `sda2` y **escapar del aislamiento**
  del contenedor hacia el filesystem del host.
- Al ser root en el contenedor y poder montar el disco del host, se leyó
  información sensible que no estaba disponible desde la shell normal del usuario.

## Lecciones / apuntes
- Si estás en un contenedor Docker con privilegios (root + acceso a dispositivos),
  el host NO está aislado: puedes montar sus particiones.
- Siempre enumerar `id`/grupos en la shell inicial (sudo, docker, etc.).
- Buscar el socket de Docker (`/var/run/docker.sock`) y dispositivos de bloque
  (`ls /dev/sd*`, `fdisk -l`) para ver qué discos hay disponibles.
- Tras montar la partición, revisar `/etc/shadow`, backups, historiales (`.bash_history`,
  `.zsh_history`) y archivos de config con credenciales.
- Encaja con el flujo: Nmap → WhatWeb → SearchSploit → nc → TTY → enum-linux → (aquí) escalada.
