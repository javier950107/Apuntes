# Túneles y reenvío de puertos con SSH

## Qué es
El **reenvío de puertos (port forwarding)** de SSH hace llegar un puerto de una
máquina remota a tu máquina local (o viceversa) por el túnel cifrado. En
pentesting se usa para alcanzar servicios que solo escuchan en `localhost` del
objetivo (no expuestos) o para pivotar.

## Reenvío local (`-L`): traer un puerto remoto a tu máquina
    ssh <user>@<ip> -L 8081:127.0.0.1:8080
> `tu_local:8081` → (túnel SSH) → `127.0.0.1:8080` en el objetivo. Tras conectar,
> abres `http://127.0.0.1:8081` en TU máquina y hablas con el servicio que en el
> objetivo solo está en localhost:8080.
- Útil cuando `ss -nltp` en el objetivo muestra el servicio en `127.0.0.1` (no
  `0.0.0.0`) y no puedes tocarlo directamente.
- Múltiples: `-L 8081:127.0.0.1:8080 -L 3306:127.0.0.1:3306`.

## Verificar puertos en TU máquina (`lsof`)
    lsof -i :8081
> Confirma que el túnel/local listener está escuchando en ese puerto y en qué
> interfaz. `lsof -i` lista todas las conexiones de red activas. Útil para depurar
> por qué no conecta el túnel o la reverse shell.

## Listar puertos en el OBJETIVO (`ss`)
    ss -nltp
> En el objetivo: `-n` números, `-l` listening, `-t` TCP, `-p` proceso. Muestra
> servicios y en qué interfaz escuchan (`127.0.0.1` = solo local → necesitas
> túnel; `0.0.0.0` = todas las interfaces). Filtra: `ss -nltp | grep 3306`.

## Variantes
- Reenvío remoto (`-R`): abrir un puerto en el objetivo que apunte a tu máquina
  (útil para traer una shell/servicio hacia afuera cuando el firewall bloquea
  entrada).
- Proxy dinámico (`-D 9050`): SOCKS para rutear tráfico por el túnel (pivoting).

## Pitfalls
- El puerto local debe estar libre; si 8081 está ocupado, usa otro.
- El túnel vive mientras dure la sesión SSH; al cerrarla, se cierra.
- Si el servicio del objetivo escucha en `127.0.0.1` y NO haces túnel, desde tu
  máquina `curl http://objetivo:8080` fallará (no expuesto). Usa `-L`.

## Cuándo usarlo
Para alcanzar paneles/DB/servicios del objetivo que no están expuestos a la red,
o para pivotar hacia redes internas.
