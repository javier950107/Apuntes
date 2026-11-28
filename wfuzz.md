# Fuzzing web con Wfuzz

## Qué es
Wfuzz es una herramienta de **fuzzing / web content discovery**: inyecta palabras
de una wordlist en un punto de la petición (normalmente la ruta URL) para descubrir
directorios y archivos ocultos que no aparecen en el sitio público. Complementa el
fingerprinting de WhatWeb cuando ya sabes que hay un servicio web activo.

## Comando base
    wfuzz -c -t 200 --hc=404 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt http://10.10.10.10/FUZZ

- `-c` — salida con colores (más legible).
- `-t 200` — 200 hilos en paralelo (velocidad). Bajar si el servidor sufre o saltan
  falsos 404 por rate-limiting.
- `--hc=404` — oculta las respuestas con código HTTP 404 (Hide Code). Filtra el
  "not found" para que solo veas rutas que sí existen (200, 301, 302, 403, etc.).
- `-w <ruta>` — wordlist a usar. Aquí la `directory-list-2.3-medium.txt` de DirBuster
  (ruta típica en distros pentest). Si no está, usar SecLists:
  `/usr/share/seclists/Discovery/Web-Content/...`.
- `http://10.10.10.10/FUZZ` — URL objetivo; `FUZZ` es el marcador que Wfuzz reemplaza
  por cada palabra de la wordlist. También puede ir en parámetros:
  `http://x/login?user=FUZZ`.

## Variantes útiles (apuntes)
- `--hc=404 --hh=0` — también oculta por tamaño de respuesta (útil si el 404 tiene
  cuerpo distinto al de las rutas reales).
- `--sc=200,301,403` — inverso de `--hc`: solo muestra esos códigos (Show Code).
- Fuzzing de subdominios: `wfuzz -c -w subdoms.txt -u http://FUZZ.target.com`.
- Fuzzing de extensiones: `http://x/FUZZ.php` o combinar wordlists con `-w`.
- Múltiples puntos: `-w rutas.txt -w ext.txt -u http://x/FUZZ1.FUZZ2`.

## Cuándo usarlo
Fase de enumeración web: tras WhatWeb, para encontrar paneles, APIs, respaldos o
rutas ocultas (`/admin`, `/backup`, `/.git`, `/api`, etc.) que no están enlazados.

### Ejemplo real (HTB *Sea*)
    wfuzz -c -t 200 --hc=404 -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt http://sea.htb/FUZZ
Descubre el panel de administración oculto que luego es víctima de inyección de
comandos (ver command-injection.md / writeup-sea.md).
