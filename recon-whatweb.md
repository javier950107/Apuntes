# Fingerprinting web con WhatWeb

## Qué es
WhatWeb reconoce tecnologías de sitios web: CMS (WordPress, Drupal, Joomla),
lenguajes (PHP, Python, Ruby), frameworks (Flask, Django, Express, Laravel),
servidores (Apache, nginx, IIS) y más. Se usa tras un escaneo nmap que deje un
puerto web abierto (80, 443, 8080, 5000, etc.) para saber con qué tratas antes
de profundizar.

## Comando base
    whatweb http://10.10.50.100:5000

- Apunta a la URL **con esquema** (`http://` o `https://`). El ejemplo
  `10.10.50.100:5000` es un servicio web en el puerto 5000 (típico de apps
  Flask/dev o paneles internos).
- Devuelve una línea con las firmas detectadas, p. ej.
  `Apache[2.4.41]`, `Flask`, `Python[3.8]`, `jQuery`, `Bootstrap`.

## Flags útiles (apuntes)
- `-v` — verbose: detalle por plugin detectado.
- `-a N` — nivel de agresividad 1-4 (más agresivo = más sondeos y más ruido).
- `-t N` — hilos en paralelo (acelera con varias URLs).
- `-i archivo` — lee objetivos desde un archivo (una URL por línea).
- `-o archivo` — guarda resultados (formato según extensión: .txt, .json, .xml).
- `--no-errors` — suprime errores de conexión.
- `-u "User-Agent"` — cambia el User-Agent enviado.
- `-l` — lista todos los plugins disponibles.

## Cuándo usarlo
Reconocimiento web: después de nmap, al tener un puerto HTTP/HTTPS abierto, para
identificar el CMS/framework/servidor y buscar después exploits o rutas típicas
de esa tecnología.
