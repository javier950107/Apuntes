# Reconocimiento: escaneo de puertos con Nmap

## Comando base (escaneo rápido de todos los puertos TCP)
Corrección del comando que anoté en la primera sesión de apuntes:

    nmap -p- --open -T5 -v -n <IP>

### Variante rápida (versión actual)
Comando definitivo de <usuario>: máxima velocidad, triple verbose, sin resolución
DNS y sin host-discovery (asume el host vivo):

    nmap -p- -sS --min-rate 5000 --open -vvv -n -Pn <ip> -oG <archivo>

- `-sS` — SYN stealth scan (manda SYN, no completa el three-way handshake):
  rápido y sigiloso. **Requiere root** → ejecutar con `sudo` delante; si no,
  Nmap cae a TCP connect (`-sT`) y pierde sigilo/velocidad.
- `--min-rate 5000` — piso de 5000 paquetes/seg: la espera entre paquetes no
  pasa de ~1/5000 s. (Se quitó `-T5`; el ritmo ahora lo manda solo `--min-rate`.)
- `-vvv` — triple verbose: detalle extra durante el escaneo (timing,
  retransmisiones, servicios detectados en vivo). Más que `-v`.
- `-n` — NO hace resolución DNS inversa de la IP → acelera y evita ruido de red.
- `-Pn` — salta el host discovery (no manda ping ICMP/ACK). Trata al host como
  vivo siempre; clave si el firewall bloquea ping o el objetivo (IoT/router) no
  responde a ping pero sí tiene puertos abiertos.
- `-oG <archivo>` — guarda en formato **grepable** (una línea por host, campos
  separados por tabulador; fácil de parsear con `grep`/`awk`/`cut`). Ideal para
  filtrar puertos abiertos después o automatizar. Alternativas: `-oN` (normal),
  `-oX` (XML, para tools como `xsltproc`), `-oA` (todos los formatos a la vez).
- Nota: a 5000 pps los 65 535 puertos TCP se recorren en segundos. En redes con
  pérdida puede saltarse puertos abiertos → bajar a `--min-rate 1000` si hace
  falta precisión. `-Pn` + `-sS` igual necesitan `sudo`.

### Enumeración de servicios y versiones (fase 2)
Una vez que el escaneo rápido dio los puertos abiertos, se enumeran esos puertos
con scripts por defecto y detección de versiones. Ejemplo sobre los puertos 22 y 500:

    nmap -sC -sV -p22,500 <ip> -oN targeted

- `-sC` — ejecuta los scripts NSE por defecto (categoría `default`/`safe`): banner,
  detección de servicios comunes, info útil sin ser intrusivo. Equivale a
  `--script=default`.
- `-sV` — version detection: sondea para identificar el servicio y su versión
  (p. ej. `OpenSSH 8.9`, `Apache 2.4.41`), no solo el puerto abierto.
- `-p22,500` — lista explícita de puertos a enumerar (sustituir por los puertos
  abiertos que arrojó el escaneo rápido, separados por comas; rango `-p1-1000`).
- `-oN targeted` — guarda en formato **normal** (`-oN`) en el archivo `targeted`
  (lectura humana). Para grepable usar `-oG`, para XML `-oX`.
- Tip: añadir `-Pn` si el host no responde ping, y `-n` para omitir DNS.

### Bandera por bandera
- `nmap` — scanner de redes/puertos.
- `-p-` — escanea los 65 535 puertos TCP (por defecto nmap solo prueba los 1 000 más comunes).
- `--open` — muestra únicamente puertos abiertos (oculta closed/filtered).
- `-T5` — plantilla de temporización "agresiva": lo más rápido. Ojo: ruidoso y puede perder
  puertos en redes inestables; usa `-T4` si hay pérdida de paquetes.
- `-v` — verbose: muestra progreso en pantalla.
- `-n` — no hace resolución DNS inversa (acelera el escaneo).
- `<IP>` — objetivo (IPv4 del host a escanear).

### Notas / siguientes pasos (apuntes futuros)
- Variante rápida ya cubierta arriba: `nmap -p- -sS --min-rate 5000 --open -vvv -n -Pn <ip>` (ejecutar con `sudo` por `-sS`).
- `-Pn` — salta el host discovery si el objetivo no responde a ping (firewall bloqueando ICMP).
- Una vez conocidos los puertos, enumerar servicios:
  `nmap -p <PUERTOS> -sC -sV -n <IP>`  (`-sC` = scripts default, `-sV` = versiones).
- Detección de SO: añadir `-O`.
- Escaneo UDP (más lento): `-sU --top-ports 100`.
- Scripts específicos: `--script <nombre>` (ej. `vuln`, `http-enum`, `ssl-enum-ciphers`).
- Guardar resultados: `-oN salida.txt` (normal), `-oX salida.xml`, `-oA` (todos los formatos).
- Para redes con CG-NAT (premisa "CG-NAT = seguro" del homelab): el escaneo externo no llega,
  pero un contenedor comprometido puede hacer egreso/C2 hacia afuera — cubrir también ingress+egreso IPv6.

## CUÁNDO USARLO
Fase de reconocimiento activo contra un objetivo autorizado (tu homelab / máquina CTF).
Nunca contra redes ajenas sin permiso.
