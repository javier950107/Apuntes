# Buscar exploits con SearchSploit

## Qué es
SearchSploit es la CLI de **Exploit-DB**: busca en la base de datos local de
exploits/PoCs por servicio, versión o palabra clave. Se usa tras identificar
tecnologías con `nmap -sV` o `whatweb`, para ver si existe un exploit conocido
contra esa versión.

> **Exploit-DB** (exploit-db.com) es el repositorio público del que se obtienen
> todos los exploits para las tecnologías variadas: servidores, CMS, frameworks,
> sistemas operativos, apps, etc. SearchSploit es el cliente que consulta esa
> base **de forma local/offline** (la descarga y la mantiene con `-u`); `-w`
> opcionalmente también consulta la web en línea.

## Comando base
    searchsploit <término>

Ejemplos:
    searchsploit Apache 2.4.41
    searchsploit "WordPress 5.4"
    searchsploit Flask

## Flags útiles (apuntes)
- `-h` — ayuda completa.
- `-t` / `--title` — busca solo en el título del exploit (más preciso).
- `-e` / `--exact` — coincidencia exacta de la cadena.
- `-w` / `--www` — también busca en la web online de Exploit-DB (no solo local).
- `-m` / `--mirror` — copia el exploit encontrado a `./` para usarlo/leerlo.
- `-x` / `--examine` — muestra el contenido del exploit directamente.
- `--nmap archivo.xml` — lee un escaneo nmap en XML (`-oX`) y busca exploits
  automáticamente para cada servicio/versión. Enlaza con la fase 2 de nmap.
- `-u` / `--update` — actualiza la base de datos local de exploits.

## Flujo típico
1. `nmap -sC -sV -p<PUERTOS> <ip> -oX scan.xml` (detecta versiones).
2. `searchsploit --nmap scan.xml` (busca exploits para esas versiones).
3. `searchsploit -m <ruta_del_exploit>` para copiarlo y revisarlo.

## Cuándo usarlo
Fase de explotación: ya con servicio+versión, buscar exploit conocido. Verifica
siempre la versión exacta y lee el código antes de ejecutar nada.
