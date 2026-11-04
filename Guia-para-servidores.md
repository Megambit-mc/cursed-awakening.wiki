# Guía para servidores

## Instalación
El mod va **en el servidor y en todos los clientes**, con Fabric API. Mod Menu y EMI son opcionales y solo del cliente.

## Terreno
- `/gamerule jjkTerrainDamage false` desactiva **toda** la destrucción de terreno de las técnicas.
- Se respetan además el modo Aventura, la protección del spawn y `mobGriefing` (para los NPC).
- Los dominios y el Velo hacen una **copia temporal del terreno** en `<mundo>/jjk_domains/` y lo restauran siempre, incluso si el servidor se cae. La carpeta se vacía sola.

## Balance: `config/jjk.json`
- Se crea solo al arrancar con todos los valores del mod (daños, costos, enfriamientos, probabilidades, aparición de maldiciones…). Con cada versión se añaden las claves nuevas sin tocar las que cambiaste.
- **Multiplicadores rápidos** en la sección `Multiplicadores`: `DAMAGE` (todo el daño de técnica), `COST` (costos de CE), `COOLDOWN` (enfriamientos), `PLAYER_DAMAGE_TAKEN` (daño que reciben los jugadores), y uno por técnica (`TECHNIQUE_DAMAGE`) y por habilidad (`ABILITY_DAMAGE`, con el nombre en español: `"Azul": 1.5`).
- **`/ce config reload`** lo recarga sin reiniciar. Los cambios de vida máxima piden reiniciar.
- Borrar una clave la devuelve a su valor por defecto. Si el archivo tiene un error, el mod usa los valores por defecto y no lo sobrescribe.
- El servidor manda su balance a cada jugador al entrar, así la pantalla K muestra las cifras del servidor.
- En un mundo de un jugador también se puede cambiar desde **K → Ajustes → Balance del mod** (o el botón *Configurar* de Mod Menu). En un servidor dedicado esa pantalla es de solo lectura.

## Comandos
Todos empiezan por `/ce`, son **solo para operadores** y actúan sobre quien los escribe. Sirven para probar (nivel, grado, técnica, origen, NPC de prueba…) y para el servidor (`/ce config reload`, `/ce balance sim`). La lista completa, con los identificadores de técnicas, anfitriones y rasgos, está en **[Comandos](Comandos)**.

## PvP
Con el PvP del servidor desactivado, los jugadores (también los que son Maldición) no se pueden dañar entre sí.
