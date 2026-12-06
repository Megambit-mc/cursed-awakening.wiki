# Energía maldita

La **energía maldita (CE)** es el combustible de todo: técnicas, Artes, Reforzamiento, defensas, invocaciones y dominios. Se ve en la barra de CE del HUD, del color de tu energía.

## Tu reserva
| | Cómo se calcula |
|---|---|
| **CE máxima** | Lo que te tocó al nacer (200-300) + 25 por nivel + 50 por punto de **Producción** (tope 20 000) |
| **Regeneración** | 0,5 + 0,05 por punto de **Control** + 0,2 por punto de **Producción**, cada segundo |
| **Recarga total** | **Dormir** la noche, o reaparecer tras morir |

- Algunos rasgos cambian la reserva: **Reserva inmensa** ×2, **Simuriano** ×2,5 y la **Restricción Celestial de cuerpo** ×1,5. La **Restricción Celestial de energía** no tiene CE (ver [Orígenes](Origenes)).
- Comida y objetos que devuelven CE: Onigiri +40, Dango +25, Ración del hechicero +15, Fragmento cargado +30. El **Cristal de amatista cargado** es una batería: guarda hasta 200 y te la devuelve (ver [Objetos](Objetos)).

## Cuánto cuesta una habilidad
**Costo = (costo base + 0,8 % de tu CE máxima) × rebaja por Control (hasta −40 %) × Maestría (−3 % por rango) × Esfuerzo × Zona**

- Así, una habilidad media cuesta **unos 30-45 CE en todos los grados**.
- El **Reforzamiento**, las **invocaciones** con mantenimiento y el **dominio** también gastan un poco más por segundo cuanto mayor es tu reserva. En Grado Especial la regeneración ya no lo paga todo sola, salvo que hayas subido mucho la energía.
- **Seis Ojos**: todo cuesta la mitad. **Gran Output**: +20 % de costo. **Catalizador de amatista**: la siguiente habilidad cuesta la mitad.
- La barra de CE te enseña cuánto costaría la habilidad seleccionada, **en rojo** si no te alcanza.
- **Cargar** (mantener **V**): hasta 3 s (menos con Maestría), de ×1 a ×2 de potencia.
- Si llegas a 0 entras en **agotamiento de energía**: ver [Agotamiento y Daño cerebral](Agotamiento-y-Dano-cerebral).

## Reforzamiento (R)
Cubres el cuerpo de energía. Escala con la stat **Reforzamiento**.

| Te da | Te cuesta |
|---|---|
| +20-100 % de velocidad, +30-200 % de salto, +2-10 de daño y +10-250 % de daño, hasta −30 % de daño recibido, sin daño de caída. Moverte no gasta hambre | 4-8 CE/s (hasta −75 % con Control). Con el **uniforme del Instituto** completo, −10 % |

- Se ve como en el anime: **llamas del color de tu energía con contorno de tinta** (también en tu brazo en primera persona). Las de otros jugadores, hechiceros NPC y jefes solo las ves dentro de tu alcance de Sensing; la Restricción Celestial, solo con las Gafas de Maki puestas.
- 🆕 *1.8:* la **regeneración natural** ya no gasta hambre por la vida que no cura, así que con daño pequeño y constante la comida dura mucho más.
- Con el Reforzamiento encendido ganas un **20 % más de EXP** y puedes conectar un [Destello Negro](Destello-Negro).
- Quedarte sin CE con él encendido: 3 s de agotamiento de energía.

### Flujo de energía maldita
El Reforzamiento **empieza en los puños** y se extiende a medida que aprendes:
| Etapa | Cómo fluye |
|---|---|
| **1 · Puños** | Solo en los puños |
| **2 · A trozos** | Por partes del cuerpo, a ratos |
| **3 · Cuerpo entero** | Todo el cuerpo |
| **4 · Contenida** | Todo el cuerpo, sin derrochar |

- Tu **Control** pone el techo (10 / 30 / 70 para pasar a la etapa 2, 3 y 4) y la **práctica** lo llena: 5, 20 y 60 minutos peleando con el Reforzamiento encendido.
- Las etapas bajas dan menos velocidad, salto y reducción de daño, pero cuestan menos CE.
- Al llegar a una etapa nueva la energía sube en anillos por tu cuerpo con su nombre en kanji. Tu etapa, el techo y la barra de práctica se ven en **K → Stats**, bajo Energía.
- Los hechiceros NPC fluyen según su grado; los jefes, contenidos del todo.

### Movilidad reforzada
🆕 *Llega en la 1.8 · inventado (no sale del canon).* Con el **Reforzamiento encendido** te mueves como los hechiceros en Shibuya, sin teclas nuevas. Viene con el Reforzamiento (lo tiene todo hechicero) y sale en **K → Artes**.
| Movimiento | Cómo | Costo |
|---|---|---|
| **Dash** | Doble toque de **W, A, S o D**: un impulso corto hacia ese lado | 8 CE, 1 s entre dos |
| **Doble salto** | **Saltar en el aire** | 6 CE, uno por salto |
| **Correr por paredes** | En el aire, mantén **W** junto a una pared que tengas al lado: la recorres casi sin caer (1,5-3 s por salto). **Saltar** te impulsa desde ella y te devuelve el doble salto; **agacharte** o soltar W te baja | 3 CE/s |

- Todo es más fuerte con el stat **Reforzamiento** y tu **etapa del flujo** (más flojo en la etapa 1).
- No funciona mientras puedes volar (creativo o técnicas de vuelo, que usan el doble salto para despegar).
- 🆕 *1.8:* unas **marcas bajo la mira** enseñan cuánto te queda de pared, si aún tienes el doble salto y cuándo está listo el dash. Se apagan en **K → Ajustes → Estados** (*Movilidad bajo la mira*).

## Guardia de CE (B, mantener)
Levantas una barrera de energía delante de ti.
- Bloquea del **40 al 75 % del daño frontal** (cono de 120°) y gasta **3 CE por punto bloqueado**. Vas un 40 % más lento.
- Sin CE **se rompe**: 3 s de agotamiento de energía. Contra la **Energía áspera** gasta ×1,5.

**Orden de las defensas:** técnica (el Infinito) → Guardia de CE → Reforzamiento. El **golpe garantizado** de un dominio se salta la técnica y la Guardia (ver [Dominios](Dominios)).

## Esfuerzo y Supresión
Con **Alt + rueda** (o **↑ / ↓**) eliges cuánta fuerza usas, del 10 al 100 %.
- El Esfuerzo escala tu cuerpo, el Reforzamiento, la RCT y el daño de tus habilidades. El costo de CE se multiplica por (0,25 + 0,75 × Esfuerzo).
- **No** cambia tu vida máxima, el Destello Negro, el Sensing ni la EXP.
- Quien se contiene parece **más pequeño** al Sensing de los demás ([Percepción](Percepcion)).

**Supresión** = Esfuerzo al **0 %** (desde Grado 3 con Control 30): tu energía queda oculta al Sensing de quien tenga un Sensing igual o menor que tu Control. A cambio, no puedes usar técnicas, Artes ni Reforzamiento, tu propio Sensing va a la mitad y al salir tardas 1 s en reactivarte.

## Energía maldita y daño
- Los espíritus de **Grado 2 o más resisten el daño físico**: G2 −75 %, G1 −90 %, Grado Especial −95 %.
- Cuenta como energía maldita: técnicas, Artes, shikigamis, herramientas malditas, golpes con el Reforzamiento a puño limpio y armas con **Imbuir arma**.

## Color de energía
Al nacer te toca uno de 12 colores. Tiñe auras, proyectiles, la Guardia, la barra de CE y lo que los demás perciben con el Sensing. Se cambia en **K → Perfil** por 100 puntos de stat.

## Ver también
- [Progresión](Progresion) · [Artes Jujutsu](Artes-Jujutsu) · [Destello Negro](Destello-Negro)
- [Agotamiento y Daño cerebral](Agotamiento-y-Dano-cerebral) · [Percepción](Percepcion) · [Controles](Controles)
