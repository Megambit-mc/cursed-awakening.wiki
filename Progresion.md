# Progresión

El mod tiene **tres ejes**, y cada uno responde una pregunta:
- **Nivel → stats:** ¿cuánta potencia tienes?
- **Maestría:** ¿qué tan bien dominas tu técnica?
- **Grado:** ¿qué repertorio tienes?

## Nivel y stats
Ganas EXP matando: más con espíritus malditos, hechiceros NPC y jefes (y un 20 % extra con el Reforzamiento encendido). Si ayudaste a matar una maldición y estabas cerca, recibes parte de su EXP.

Cada nivel da **8 puntos de stat** y cada ascenso de grado **10 más**. Se reparten en **K → Stats**. El tope blando es 100 y el duro, 200.

| Stat | Para qué sirve |
|---|---|
| **Físico** | Tu cuerpo: vida máxima, daño, velocidad y salto, siempre activos |
| **Reforzamiento** | La potencia del Reforzamiento, la Guardia de CE e Imbuir arma |
| **Output** | El daño de tus técnicas y de las Artes que lanzan energía |
| **Control** | Eficiencia: todo cuesta menos CE |
| **Producción** | Tu CE máxima y su regeneración |
| **RCT** | La Técnica Inversa (15 para usarla) y sus mejoras |
| **Sensing** | Alcance del Sensing (8 → 64 bloques) y lectura detallada |
| **Suerte** | Probabilidad de Destello Negro |
| **Barrera** | Tus dominios: duración, resistencia, choque y radio |

**Aptitudes:** cada stat tiene una letra (S, A, B o C) según tu genética. Una S rinde un 15 % más por punto; una C, un 10 % menos. Se ven junto a cada stat en K.

## Maestría de técnica (M1 → M10)
Sube **sola** al acertar con tu técnica, y más rápido si rematas al objetivo, si es de un grado igual o mayor al tuyo o si conectas un Destello Negro. Cada rango baja el costo, el tiempo de carga y el enfriamiento de tu técnica (en M10: −30 %, −50 % y −40 %). **La Maestría nunca da daño:** desbloquea habilidades.

**Muñeco de entrenamiento:** para practicar sin cazar. Se fabrica con una bala de heno arriba, palo-lana-palo en medio y un palo abajo. **Nunca pierde vida**, enseña el daño real de cada golpe y el **total del combo**, y entrena la Maestría de tu técnica a mitad de ritmo (hasta 600 por día de juego). Agachado + clic derecho con la mano vacía para recogerlo.

## Grado
| Ascenso | Nivel | Muertes | Maestría |
|---|---|---|---|
| Sin grado → G4 | 5 | 10 espíritus G4 | — |
| G4 → G3 | 15 | 5 G3 | M2 |
| G3 → G2 | 30 | 1 G2 | M4 |
| G2 → G1 | 45 | 1 G1 | M6 |
| G1 → Grado Especial | 60 | 1 de Grado Especial | M10 |

Las muertes de un grado más alto también cuentan. Si no tienes técnica innata, no se pide Maestría. Si eres una **Maldición**, asciendes matando **hechiceros** (la mitad de muertes) en vez de espíritus.

**Qué desbloquea cada grado:**
| Habilidades | Piden |
|---|---|
| Básicas | G4 · M1 |
| Intermedias | G3 · M3 |
| Avanzadas | G2 · M5 |
| **★ Técnica Máxima** | G1 · M7 |
| **◆ Expansión de Dominio** | Grado Especial · M10 |

La pestaña **K → Técnica** muestra arriba la siguiente habilidad que puedes desbloquear y qué te falta. 🆕 *1.8:* su conmutador **Cuadrícula | Árbol** enseña tus habilidades como un árbol, agrupadas por el grado que las desbloquea (G4 → Grado Especial), con cuántas tienes de cada escalón y, al pasar el ratón, qué pide cada una. Solo informa: no da ventajas extra.

## Poder y Defensa
Todo el que tiene energía maldita tiene un **Poder**, y de él sale su **Defensa**: el % de daño que no recibe, siempre activo.
- **Jugadores:** el Poder es la media de Output, Reforzamiento, Físico y Barrera, y la Defensa sale del Reforzamiento: ~71 % en Grado 4, ~77 % en Grado 3, ~81 % en Grado 2, ~85 % en Grado 1 y ~86 % en Grado Especial. El Reforzamiento encendido quita además un poco más.
- **Maldiciones, hechiceros NPC y jefes:** por su Poder. Las **maldiciones salvajes de Grado 4 y 3 no tienen Defensa**.
- **Invocaciones:** la Defensa de su dueño (Rika, nunca menos que una maldición de Grado Especial).
- **El daño sale solo de tus stats** (Output, Físico, Maestría): no hay bonos ocultos por superar en grado al objetivo. Contra los de abajo, tu ventaja es que pegas más y ellos tienen menos Defensa.
- **Límite de un golpe:** solo lo tienen los **jugadores y Rika** (ningún golpe les quita más del 34 % de su vida máxima; una Técnica Máxima, el 50 %) y los **jefes** (15 %; Técnica Máxima, 25 %). Nadie más.
- Tu Poder y tu Defensa se ven en **K → Stats** (pasa el ratón para el detalle), y los Seis Ojos muestran los de quien miras.

## Energía maldita (CE)
- Tu **CE máxima** crece con el nivel y la Producción; la **regeneración**, con el Control y la Producción. **Dormir** recarga toda la CE, y al **reaparecer** tras morir vuelves con la barra llena.
- Cada habilidad tiene un costo de CE que el Control y la Maestría rebajan. Además cuesta un 0,8 % de tu CE máxima, así que una habilidad pesa más o menos lo mismo en todos los grados (unos 30-45 CE).
- Si llegas a 0 entras en **agotamiento de energía**: ver [Agotamiento y Daño cerebral](Agotamiento-y-Dano-cerebral).

## Esfuerzo y Supresión
Con **Alt + rueda** eliges cuánta fuerza usas (10-100 %). Menos esfuerzo = menos daño y menos gasto. Al **0 %** entras en **Supresión** (desde G3 con Control 30): ocultas tu energía al Sensing de los demás a cambio de no poder usar técnicas, Artes ni Reforzamiento.

## Votos Vinculantes
Desde G3, en **K → Votos** puedes sellar hasta 2 votos: renuncias a algo a cambio de poder. Por ejemplo, *Manos desnudas* (las armas hacen la mitad, tus puños un 40 % más) o *Distancia* (tus técnicas no hacen nada a menos de 5 bloques, pero un 30 % más a partir de ahí). Sellar o romper un voto bloquea los cambios durante 1 día de juego.
