# Comandos

Todos los comandos del mod empiezan por **`/ce`** y son **solo para operadores** (nivel de permiso 2; en un mundo de un jugador, con los trucos activados). Un jugador normal no necesita ninguno: todo se hace con las teclas y la pantalla **K**.

> **Jugador opcional al final:** los comandos que tocan a un jugador aceptan uno o varios al final: `/ce grade set 5 Steve`, `/ce setstat all 200 @a`, `/ce stats @p`. Sin él actúan sobre quien los escribe. Quien lo escribe ve a quién se aplicó y el jugador cambiado recibe un aviso con el comando; las consultas (`get`, `stats`, `grade`, `mastery`, `color`, `fingers`, `quest`, `exorcism` sin más) no avisan. Desde la consola del servidor funcionan indicando el jugador. **No lo llevan** `/ce npc`, `/ce config`, `/ce balance` ni `/ce technique list`.

Lo que va entre `< >` es obligatorio; lo que va entre `[ ]`, opcional; `a|b` = una de las dos.

## Energía maldita
| Comando | Qué hace |
|---|---|
| `/ce get` | Muestra tu CE actual y máxima |
| `/ce set <cantidad>` | Pone tu CE en esa cantidad |
| `/ce add <cantidad>` | Suma (o resta, con un número negativo) CE |
| `/ce toggle reinforcement` | Enciende o apaga el Reforzamiento |
| `/ce toggle rct` | Enciende o apaga la Técnica Inversa |
| `/ce color` | Muestra tu color de energía |
| `/ce color set <n>` | Cambia el color de energía (número de la paleta, desde 0) |

## Nivel, stats, grado y Maestría
| Comando | Qué hace |
|---|---|
| `/ce stats` | Muestra tus stats, nivel y puntos sin gastar |
| `/ce upgrade <stat>` | Gasta un punto en ese stat (como el **+** de la pantalla K) |
| `/ce setstat <stat> <valor>` | Pone un stat en ese valor (hasta 200) |
| `/ce setstat all <valor>` | Pone todos los stats en ese valor |
| `/ce level set <nivel>` · `/ce level add <niveles>` | Poner o sumar niveles (el nivel actual sale en `/ce stats`) |
| `/ce exp set <exp>` · `/ce exp add <exp>` | Poner o sumar EXP |
| `/ce grade` · `/ce grade set <0-5>` | Ver o cambiar el grado: 0 sin grado, 1 Grado 4, 2 Grado 3, 3 Grado 2, 4 Grado 1, 5 Grado Especial |
| `/ce mastery` · `/ce mastery set <1-10>` · `/ce mastery add <xp>` | Ver, poner el rango o sumar XP de Maestría |

**Stats:** `physical` (Físico), `reinforcement` (Reforzamiento), `output`, `control`, `production` (Producción), `rct`, `sensing`, `luck` (Suerte), `barrier` (Barrera). El comando te los sugiere al escribir.

## Técnica innata
| Comando | Qué hace |
|---|---|
| `/ce technique awaken` | Despierta una técnica al azar (como al subir de nivel) |
| `/ce technique set <id>` | Te da esa técnica |
| `/ce technique list` | Lista todas las técnicas con su identificador |
| `/ce technique select <hueco>` | Selecciona la habilidad de ese hueco de la lista (desde 0) |
| `/ce technique select next` | Pasa a la siguiente habilidad |

| Técnica | `<id>` |
|---|---|
| Ilimitado | `limitless` |
| Santuario | `shrine` |
| Diez Sombras | `ten_shadows` |
| Proporción 7:3 | `ratio` |
| Discurso Maldito | `cursed_speech` |
| Ráfaga de Granito | `granite_blast` |
| Manipulación de Sangre | `blood` |
| Copia | `copy` |
| Manipulación de Espíritus Malditos | `curse_manipulation` |
| Técnica del Juez | `judgement` |
| Muñeco de Paja | `straw_doll` |
| Boogie Woogie | `boogie_woogie` |
| Proyección | `projection` |
| Apuesta Pasiva Mortal | `idle_gamble` |
| Construcción | `construction` |
| Ángel | `angel` |
| Bestia Mítica Ámbar | `mythical_beast_amber` |
| Furia Estelar | `star_rage` |
| Formación de Hielo | `ice_formation` |
| Comediante | `comedian` |
| Manipulación del Cielo | `sky_manipulation` |
| Manipulación de Cuervos | `crow_manipulation` |
| Bestias Auspiciosas | `auspicious_beasts` |
| Cita de Amor | `love_rendezvous` |
| Manipulación de Cadáveres | `cursed_corpse` |
| Trasplante de Cerebro | `body_transfer` |
| Llamas del Desastre (Jogo) | `disaster_flames` |
| Plantas del Desastre (Hanami) | `disaster_plants` |
| Mareas del Desastre (Dagon) | `disaster_tides` |
| Mutación Pasiva (Mahito) | `idle_transfiguration` |

## Origen, especie y rasgos
| Comando | Qué hace |
|---|---|
| `/ce origin <id>` | Cambia tu origen: `sorcerer` (Hechicero), `body` (Hechicero con Restricción Celestial de cuerpo), `heavenly` (Restricción Celestial de energía), `vessel` (Vasija Potencial) |
| `/ce host <id>` | Cambia el anfitrión de una Vasija: `none`, `sukuna`, `ryu`, `uraume`, `angel`, `yorozu`, `uro`, `kenjaku`, `kashimo` |
| `/ce fingers` · `/ce fingers <0-20>` | Ver o poner los dedos de Sukuna (solo una Vasija sin otro anfitrión) |
| `/ce species <id>` | Cambia tu especie: `human` (Humano) o `curse` (Maldición) |
| `/ce trait add <id>` · `/ce trait remove <id>` | Da o quita un rasgo |

**Rasgos:** `six_eyes` (Seis Ojos), `electric` (Energía eléctrica), `rough` (Energía áspera), `great_output` (Gran Output), `immense_reserve` (Reserva inmensa), `lineage_gojo`, `lineage_zenin`, `lineage_inumaki`, `lineage_kamo` (linajes).

## Registro de exorcismos
| Comando | Qué hace |
|---|---|
| `/ce exorcism` | Muestra tu Registro de exorcismos |
| `/ce exorcism add <maldición>` | Apunta un tipo de maldición en tu Registro (el comando sugiere los nombres) |
| `/ce exorcism all` | Apunta todas |
| `/ce exorcism clear` | Vacía tu Registro |

## Pruebas y misiones
| Comando | Qué hace |
|---|---|
| `/ce npc <técnica> [grado 1-5] [maestría 1-10] [bando]` | Hace aparecer un hechicero NPC con esa técnica (mismo `<id>` de la tabla de arriba). Opcional: su grado, su Maestría y, después de la Maestría, su bando: `instituto` o `renegado` (por defecto, renegado) |
| `/ce quest` | Estado de tus Misiones del Instituto |
| `/ce quest skip` | Salta la misión actual (sin recompensa) |
| `/ce quest reset` | Empieza las misiones otra vez |

## Servidor y balance
| Comando | Qué hace |
|---|---|
| `/ce config reload` | Vuelve a leer `config/jjk.json` sin reiniciar (ver [Guía para servidores](Guia-para-servidores)) |
| `/ce balance sim` | Simulador de balance: escribe en la carpeta `jjk_balance/` del servidor cuántos golpes hacen falta para matar entre perfiles típicos (jugadores de cada grado, NPC, catástrofes y jefes) |
| `/ce balance hit` | Explica paso a paso el daño de tu último golpe |

## Ejemplos
- Probar una técnica desde cero: `/ce technique set limitless` → `/ce grade set 5` → `/ce mastery set 10` → `/ce level set 60`.
- Ser la Vasija de Sukuna con 10 dedos: `/ce origin vessel` → `/ce fingers 10`.
- Pelear contra un Gojo NPC de Grado Especial del Instituto: `/ce npc limitless 5 10 instituto`.
