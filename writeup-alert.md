# Writeup: Alert (HTB) — estrategia "sxc"

## Resumen
Máquina **Alert** de HackTheBox resuelta con la estrategia que <usuario> etiqueta
como **sxc**. Combina fuerza bruta de rutas web (Gobuster) + un vector donde un
"admin" (bot) visita una URL que le pasas, y la respuesta viene codificada en
base64. De ahí se llega a la config de Apache y a `/etc/passwd` para extraer
credenciales de un subdominio.

> Nota: apuntes de campo (voz-a-texto). Los pasos son la reconstrucción de
> <usuario>; conviene una pasada de limpieza/verificación al rehacer la máquina.

## Pasos de la resolución
1. **Enumeración web con Gobuster** (ver gobuster.md):
   ```
   gobuster dir -u http://alert.htb \
     -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt \
     -x php -t 200 -r --append-domain
   ```
   - Fuerza bruta de rutas/archivos `.php` con el diccionario de SecLists.
   - `--append-domain` + `-t 200 -r` ayudan a enumerar el subdominio de la máquina.

2. **El admin visita tu URL (vector de petición)**:
   - La máquina tiene una función donde **mandas un script/petición para que el
     admin te dé un link**, y ese script manda una petición al servidor que se
     dio de alta en el **puerto 80**, pero la info va **codificada en base64**.

3. **Decodificar la respuesta base64**:
   ```
   echo -n "<info>" | base64 -d
   ```
   - `<info>` = el bloque base64 que devolvió la petición. `base64 -d` lo decodifica.

4. **Leer la configuración de Apache**:
   - Archivo: `/etc/apache2/sites-available/000-default.conf`
   - Ahí se define el virtualhost / subdominio y la autenticación que pide.

5. **Obtener usuarios y contraseñas con `/etc/passwd`**:
   - `/etc/passwd` revela los usuarios y (vía el flujo de la máquina) sus
     contraseñas / hashes asociados.

6. **Consolidar acceso al subdominio**:
   - Se obtiene el **subdominio** y, con la config de Apache, el **usuario y
     contraseña** que pide ese subdominio → acceso a la siguiente fase (y a root
     de la máquina).

## Por qué funcionó
- La función "admin visita tu URL" permite inyectar/provocar peticiones que
  devuelven datos sensibles (codificados en base64 para evadir filtros simples).
- La config de Apache expone el subdominio y el esquema de autenticación.
- `/etc/passwd` + el virtualhost dan las credenciales del subdominio protegido.

## Lecciones / apuntes
- Gobuster con `-x php` y `--append-domain` es clave para máquinas con vhosts.
- Siempre decodificar base64 sospechoso (`echo -n "..." | base64 -d`).
- Revisar `/etc/apache2/sites-available/*.conf` y `/etc/passwd` al enumerar web.
- Encaja con el flujo: Nmap → WhatWeb → Gobuster → (request al admin) →
  base64 → Apache conf → /etc/passwd → subdominio → acceso.
