# Tratamiento de la consola (upgrade a TTY interactiva)

## Qué es
Cuando recibes una reverse shell cruda con `nc` (ver nc-listener.md), NO tienes
una terminal real: no funcionan Tab, flechas, Ctrl+C (mata tu listener), ni
`clear`. Este procedimiento convierte esa shell muda en una **TTY interactiva
completa**.

## Procedimiento (método con `script`)
1. En la shell cruda, lanza un pseudo-terminal:
       script /dev/null -c bash
2. Envía la shell a segundo plano con **Ctrl+Z** (tu terminal local recupera el prompt).
3. En tu terminal local (donde corre `nc`), desactiva el eco y pasa a modo raw,
   y trae el job al frente:
       stty raw -echo; fg
4. Ya dentro de la shell (foreground), reinicia el terminal y define entorno:
       reset
       export TERM=xterm
       export SHELL=bash
5. Ajusta el tamaño al de tu ventana para que no se vea cortado:
       stty rows 51 columns 189

> Los valores `rows 51 columns 189` son del ejemplo; usa los de TU terminal.
> Consíguelos con `stty size` en tu terminal local ANTES de empezar.

## Por qué cada paso
- `script /dev/null -c bash` — crea un PTY (pseudo-terminal) y corre bash dentro;
  da una shell con control de terminal real.
- `Ctrl+Z` + `stty raw -echo; fg` — tu terminal local deja de interpretar teclas
  (raw) y se las pasa directas a la shell remota; `fg` la trae al frente. Esto
  permite Ctrl+C, flechas y edición sin romper el listener.
- `reset` — repinta el terminal tras el cambio a raw.
- `export TERM=xterm` — apps (vim, top, clear) saben qué capacidades usar.
- `stty rows/columns` — sincroniza el tamaño de la ventana.

## Alternativa (Python)
Si `script` no existe, en el paso 1 usa:
       python3 -c 'import pty; pty.spawn("/bin/bash")'
...y continúa desde el paso 2.

## Cuándo usarlo
Justo después de atrapar una reverse shell con `nc` (o ncat/socat): antes de
trabajar en serio en el objetivo.
