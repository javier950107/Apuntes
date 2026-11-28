# Servidor HTTP con Python (transferencia de archivos)

## Qué es
`python3 -m http.server` levanta un servidor web trivial que sirve el directorio
actual por HTTP. En pentesting se usa para **transferir archivos** entre tu máquina
(atacante) y el objetivo (o viceversa): hospedar un exploit, un script o exfiltrar
datos sin montar nada pesado.

## Comando base
    python3 -m http.server 80

- Sirve el directorio donde ejecutas el comando, en el puerto 80.
- Desde el objetivo bajas archivos con `wget`/`curl`:
      wget http://<TU_IP>:80/archivo
- ⚠️ El puerto 80 (< 1024) requiere **root**. Si no eres root, usa uno alto:
      python3 -m http.server 8000

## Opciones útiles (apuntes)
- `--directory /ruta` — sirve un directorio concreto en vez del actual.
- `-b 0.0.0.0` — dirección de bind. Por defecto solo `localhost`; en el atacante
  usa `0.0.0.0` para que el objetivo pueda conectar desde otra IP.
- Cambiar puerto: `python3 -m http.server 8080` (evita necesidad de root).
- Para subir (no solo bajar) mejor combinar con `curl -T` en el objetivo o usar
  `nc`/`socat` (ver nc-listener.md).

## Cuándo usarlo
Fase de post-explotación / transferencia: mover tu herramienta o payload al
objetivo, o exfiltrar archivos del objetivo hacia tu máquina.
