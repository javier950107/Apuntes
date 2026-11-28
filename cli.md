# Comandos de línea de comandos (cheatsheet)

Apuntes de comandos generales de Linux/CLI que se usan durante el pentesting
(buscar, filtrar, manipular archivos). No son herramientas de seguridad en sí,
sino utilidad diaria en la terminal.

## Búsqueda sin distinguir mayúsculas/minúsculas: `grep -i`
Busca una cadena ignorando capitalización:

    grep -i "juan" lista.txt

- `-i` (ignore-case) — hace la búsqueda insensible al caso: encontraría
  `juan`, `Juan`, `JUAN`, `JuAn`, etc.
- Útil para no perder coincidencias por diferencias de mayúsculas (usuarios,
  rutas, texto en servicios enumerados).

### Variantes útiles (apuntes)
- `grep -ri "juan" /ruta` — recursivo en subdirectorios.
- `grep -in "juan" lista.txt` — muestra el número de línea (`-n`).
- `grep -iv "juan" lista.txt` — invierte: líneas que NO contienen la cadena.
- `comando | grep -i "patron"` — filtra la salida de otro comando, p. ej.
  `nmap ... | grep -i open` para ver solo puertos abiertos.
