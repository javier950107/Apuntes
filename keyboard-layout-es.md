# Layout de teclado ES en Linux (CTF / cajón)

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
