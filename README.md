# Manual de Ciberseguridad

Apuntes de <usuario> — pentesting / CTF casero / auditoría del homelab.
El agente (Hermes) arma el entorno; <usuario> ejecuta los ataques en sus propias
máquinas y pasa las notas en crudo; el agente las enriquece y documenta.

## ⚠️ Regla de oro
> Solo escanear/ejecutar contra equipos y redes propias o con autorización
> explícita. El uso sin permiso es ilegal. En el homelab aplica; en CTF usa las
> máquinas del laboratorio.
> Las notas marcadas "a limpiar al rehacer la máquina" son de campo (IPs/rutas
> específicas del lab) y deben resetearse al montar la máquina de nuevo.

## Índice del manual

### 1. Reconocimiento
- [Escaneo de puertos con Nmap](recon-nmap.md) — TCP completo, flags y variantes.
- [Fingerprinting web con WhatWeb](recon-whatweb.md) — CMS/frameworks/servidores.
- [Fuzzing web con Wfuzz](wfuzz.md) — descubrir rutas/archivos ocultos.
- [Fuerza bruta de rutas con Gobuster](gobuster.md) — directorios `.php`, SecLists, flags.
- [Buscar exploits con SearchSploit](searchsploit.md) — Exploit-DB local por servicio/versión.

### 2. Enumeración post-explotación
- [Enumeración básica de Linux](enum-linux.md) — `id`, grupos, usuarios, puertos (`ss`/`lsof`), `ls -l /home`.
- [Cheatsheet CLI](cli.md) — utilidad de terminal (`grep -i`, etc.).

### 3. Acceso / transferencia / cracking
- [Servidor HTTP con Python](http-server.md) — transferir archivos/payloads.
- [Listener con Netcat (nc)](nc-listener.md) — recibir reverse shells (`nc -nlvp 443`) + reverse shell bash.
- [Tratamiento de consola (TTY upgrade)](tty-upgrade.md) — estabilizar la shell a TTY.
- [Crackeo de hashes con Hashcat](hashcat.md) — modos (`-m 3200` bcrypt), `-O`, rockyou.

### 4. Explotación web
- [Inyección de comandos](command-injection.md) — dashboard root RCE, `#` para comentar, URL-encode, authorized_keys vía curl.

### 5. Movimiento / persistencia / túneles
- [Túneles y reenvío de puertos con SSH](ssh-tunneling.md) — `-L`, `lsof`, `ss -nltp`.

### 6. Writeups (máquinas resueltas)
- [Escalada a root vía Docker y montar sda2](writeup-docker-privesc.md) — sudo → montar disco del host → credencial.
- [Alert (HTB) — estrategia sxc](writeup-alert.md) — Gobuster + petición al "admin" → Apache conf + /etc/passwd → subdominio.
- [Máquina XSS — os.system RCE → SUID bash](writeup-xss-os-system.md) — Gobuster + Burp → `os.system` → reverse shell → `chmod u+s /bin/bash` + `bash -p`.
- [Sea (HTB) — dashboard root RCE → flag](writeup-sea.md) — wfuzz → inyección → hashcat → authorized_keys → SSH root.

## Flujo típico (cadena de herramientas)
Recon (nmap/whatweb) → descubrir web (wfuzz/gobuster) → explotar (command-injection /
XSS / searchsploit) → reverse shell (nc) → tratar TTY (tty-upgrade) → enumerar
(enum-linux) → crackear/levantar (hashcat / ssh-tunneling) → persistir (authorized_keys)
→ escribir writeup.
