# Gobuster — Fuerza bruta de directorios/archivos web

## Qué es
Herramienta de **web content discovery**: fuerza bruta de rutas, directorios y
archivos en un servidor web usando un diccionario (wordlist). Útil para encontrar
paneles ocultos, archivos `.php`, backups, etc.

## Instalación
- En Kali/Parrot ya viene; si no:
  - `sudo apt install gobuster seclists`
- Diccionario **SecLists** (necesario para `-w`):
  - Ruta común: `/usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt`
  - Instalar SecLists: `sudo apt install seclists`
    (o clonar: `git clone https://github.com/danielmiessler/SecLists`)

## Comando base (directorios + extensión php)
```
gobuster dir -u http://alert.htb \
  -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -x php
```
- `dir` — modo directorios/archivos.
- `-u` — URL objetivo.
- `-w` — wordlist (diccionario de rutas a probar).
- `-x php` — también prueba rutas con extensión `.php` (archivos php ocultos).

## Flags vistos en la máquina Alert
- `-t 200` — número de hilos en paralelo (más rápido).
- `-r` — seguir redirecciones (HTTP 3xx).
- `--append-domain` — añade el dominio al final de cada palabra del diccionario.
  Útil para enumerar **subdominios / vhosts** (p.ej. combinado con `alert.htb`).

## Encaje en el flujo
Nmap → WhatWeb → **Gobuster/Wfuzz** (descubrir rutas) → SearchSploit → nc →
TTY → enum-linux → escalada.
