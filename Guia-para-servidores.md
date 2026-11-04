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

## Comandos (`/ce`, solo operadores)
| Comando | Para qué |
|---|---|
| `/ce stats`, `/ce setstat <stat>\|all <valor>` | Ver y cambiar stats |
| `/ce level`, `/ce exp`, `/ce grade [set]`, `/ce mastery [set\|add]` | Nivel, EXP, grado y Maestría |
| `/ce technique awaken\|set <id>\|list` | Técnica innata |
| `/ce origin sorcerer\|heavenly\|vessel`, `/ce host …`, `/ce fingers [0-20]` | Origen, anfitrión y dedos de Sukuna |
| `/ce species <id>`, `/ce trait add\|remove <id>` | Especie y rasgos |
| `/ce get\|set\|add` | Energía maldita |
| `/ce npc <técnica> [grado] [maestría]` | Invocar un hechicero NPC de prueba |
| `/ce quest`, `/ce quest skip\|reset` | Misiones del Instituto |
| `/ce config reload` | Recargar `config/jjk.json` |
| `/ce balance sim` | Simulador de balance: escribe en `jjk_balance/` cuántos golpes hacen falta para matar entre perfiles típicos |

## PvP
Con el PvP del servidor desactivado, los jugadores (también los que son Maldición) no se pueden dañar entre sí.
