# Crackeo de hashes con Hashcat

## Qué es
Hashcat es el crackeador de hashes más rápido (aprovecha GPU). Toma uno o varios
hashes y prueba contraseñas de un diccionario (o fuerza bruta) hasta que el hash
coincida. En pentesting/CTF se usa para recuperar contraseñas en texto claro a
partir de hashes volcados (`/etc/shadow`, volcados de DB, archivos de config).

## Comandos base (de los apuntes)
Listar modos disponibles cuando no sabes el tipo de hash:
    hashcat hash /usr/share/wordlists/rockyou.txt -O
> Sin `-m`, hashcat suele mostrar el listado de **modos** (`-m`) y su descripción.
> Ahí identificas el número del algoritmo (p.ej. `3200` = bcrypt).

Crackear con modo explícito:
    hashcat hash /usr/share/wordlists/rockyou.txt -O -m 3200
> `-m 3200` = **bcrypt** (usado en la máquina HTB *Sea*). `-O` = optimize (kernels
> optimizados, más rápido; requiere que el hash cumpla ciertas restricciones).

## Flags clave
- `-m <modo>` — tipo de hash. Modos comunes:
  - `0` MD5 · `100` SHA1 · `1400` SHA256 · `1000` NTLM (Windows)
  - `3200` bcrypt · `1800` sha512crypt (Linux `/etc/shadow`)
- `-a <ataque>` — modo de ataque: `0` diccionario (default), `1` combinator,
  `3` máscara/brute-force.
- `-O` — optimized kernels (más rápido; limita longitud al diccionario/regla).
- `-o <archivo>` — guarda los cracks encontrados.
- `--show` — muestra los hashes ya crackeados de una sesión previa.
- `-w 3` — workload (1–4); sube si tu GPU aguanta.

## Diccionario: rockyou.txt
- Ruta típica: `/usr/share/wordlists/rockyou.txt`.
- A menudo viene **comprimido** (`rockyou.txt.gz`): descomprimir con
  `gunzip /usr/share/wordlists/rockyou.txt.gz`.
- Diccionario de contraseñas filtradas más usado en CTF.

## Identificar el tipo de hash
- Prefijos: `$2y$`/`$2a$...` = bcrypt (→ `-m 3200`); `$6$` = sha512crypt;
  `$1$` = md5crypt; 32 hex sin prefijo = MD5, etc.
- `hashcat --help` lista todos los modos.

## Ejemplo (HTB *Sea*, hash bcrypt de usuario)
1. Obtener el hash (desde shadow/DB/archivo de config).
2. `hashcat -m 3200 -O hash /usr/share/wordlists/rockyou.txt`
3. Ver resultado: `hashcat -m 3200 --show hash`

## Pitfalls
- **bcrypt (`-m 3200`) es LENTO de propósito** (costo alto) → usa GPU; en CPU
  tarda mucho. No esperes el rendimiento de MD5.
- Sin `-m`, algunas versiones no asumen MD5 y dan error o listan modos. Pon `-m`
  siempre que sepas el tipo.
- `-O` falla si la contraseña supera cierta longitud; quítalo si ves error.
- rockyou.gz sin descomprimir → "No such file". Descomprime primero.

## Cuándo usarlo
Tras obtener hashes en post-explotación / escalada, para revelar contraseñas y
reusarlas (SSH, sudo, web admin).
