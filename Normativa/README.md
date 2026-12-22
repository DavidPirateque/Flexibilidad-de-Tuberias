# Normativa y casos de carga

Resumen de las actividades del curso: qué cubren ASME B31.3, B31.4 y B31.8, cómo calcula cada una el espesor de la tubería y qué verifica cada caso de carga de CAESAR II.

## Qué cubre cada norma

| Norma | Dónde se usa | Cómo fija el margen de seguridad |
| :-- | :-- | :-- |
| ASME B31.3 | Tuberías de proceso dentro de refinerías y plantas químicas | Esfuerzo admisible tabulado por material y temperatura, y categoría del fluido |
| ASME B31.4 | Oleoductos y otros ductos de líquidos y lodos | Factor de diseño máximo de 0,72 sobre la fluencia mínima |
| ASME B31.8 | Transmisión y distribución de gas | Factor de diseño de 0,80 a 0,40, según cuánta gente vive cerca del ducto |

## Cálculo del espesor por presión interna

| Norma | Ecuación | Después |
| :-- | :-- | :-- |
| B31.3 | t = P·D / [2·(S·E·W + P·Y)] | Se suma la corrosión y se divide entre 0,875 por la tolerancia de fabricación |
| B31.4 | t = P·D / (2·F·E·Sy) | Se suma la corrosión |
| B31.8 | t = P·D / (2·F·E·T·Sy) | Se suma la corrosión, si aplica |

P es la presión, D el diámetro exterior, S el esfuerzo admisible, Sy la fluencia mínima, E el factor de junta, W el de soldadura a alta temperatura, Y un coeficiente del material, F el factor de diseño y T el de temperatura.

La diferencia principal está en la tolerancia de fabricación: B31.3 la descuenta aparte, mientras que B31.4 y B31.8 ya la incluyen en el factor de diseño.

### Ejemplo: la misma tubería con las tres normas

Tubería de 12" sin costura, acero grado B (Sy = 35 000 psi, S = 20 000 psi), 1 000 psig, temperatura ambiente y 0,125 in de corrosión.

| Norma | Espesor por presión | Espesor requerido |
| :-- | :-- | :-- |
| B31.3 | 0,313 in | 0,500 in (12,70 mm) |
| B31.4, F = 0,72 | 0,253 in | 0,378 in (9,60 mm) |
| B31.8, clase 1 división 2, F = 0,72 | 0,253 in | 0,378 in (9,60 mm) |
| B31.8, clase 2, F = 0,60 | 0,304 in | 0,429 in (10,89 mm) |
| B31.8, clase 3, F = 0,50 | 0,364 in | 0,489 in (12,43 mm) |
| B31.8, clase 4, F = 0,40 | 0,455 in | 0,580 in (14,74 mm) |

### Ejemplo: elegir la cédula con B31.3

Tubería de 6" en A106 Gr. B a 400 °F (S = 20 000 psi), con 1/16 in de corrosión.

| Presión | Espesor nominal mínimo | Cédula |
| :-- | :-- | :-- |
| 500 psig | 0,165 in | Sch 40 (0,280 in) |
| 1 000 psig | 0,257 in | Sch 40 (0,280 in) |
| 1 200 psig | 0,293 in | Sch 80 (0,432 in) |

## Casos de carga en CAESAR II

| Caso | Combinación | Qué verifica |
| :-- | :-- | :-- |
| HYD | WW + HP | La tubería llena de agua durante la prueba hidrostática |
| SUS | W + P | Peso y presión, contra el admisible en caliente Sh |
| Alt-SUS | W + P | Lo mismo, con los apoyos que siguen activos en caliente |
| OPE | W + T + P | Desplazamientos y cargas en boquillas y soportes. No se compara con un esfuerzo admisible |
| EXP | OPE − SUS | El rango de esfuerzo por dilatación, contra SA |
| OCC | SUS + evento ocasional | Viento, sismo, golpe de ariete o disparo de una válvula, contra 1,33·Sh |

El límite de expansión es SA = f·(1,25·Sc + 0,25·Sh). El método liberal aprovecha lo que el esfuerzo sostenido no usa: SA = f·[1,25·(Sc + Sh) − SL].

El factor f baja con el número de ciclos térmicos. Hasta la edición 2020 de B31.3 era f = 6·N^(−0,2). La edición 2022 lo cambió a f = 20·N^(−0,333). En ambas vale 1,0 para 7 000 ciclos o menos.

## Para tener en cuenta

Es un resumen de estudio. Para diseñar hay que usar los valores de la edición vigente de cada norma, en especial las tablas de esfuerzo admisible.
