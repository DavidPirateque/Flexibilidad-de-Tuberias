# Flexibilidad de tuberías en un bombeo de crudo

Análisis de esfuerzos, desplazamientos y cargas en boquillas de la succión y la descarga de cuatro bombas de crudo, según ASME B31.3. Lo hicimos como caso de estudio del curso de flexibilidad y esfuerzos en tuberías de IDOM y la Universidad Nacional de Colombia, en noviembre de 2026.

[**Abrir el visor 3D**](https://davidpirateque.github.io/Flexibilidad-de-Tuberias/) · [Leer el informe](Informe.pdf) · [Ver la presentación](Presentacion.pdf)

[![Visor 3D con la línea de succión coloreada por esfuerzo de expansión](imagenes/visor.png)](https://davidpirateque.github.io/Flexibilidad-de-Tuberias/)

## Qué analizamos

| Sistema | Recorrido | Tubería | Diseño | Cálculo |
| :-- | :-- | :-- | :-- | :-- |
| C-01, succión | De los tanques TK-1 y TK-2 a las bombas B-1 a B-4 | Cabezal de 16" y ramales de 8" | 50 psig, 250 °F | CAESAR II |
| C-02, descarga | De las bombas a los cabezales | Líneas de 6" y ramales de 4" | 105 psig, 230 °F | CAESAR II y modelo de vigas propio |

## Resultados

| Verificación | Succión | Descarga |
| :-- | :-- | :-- |
| Esfuerzo sostenido, diseño | 18,9 % del admisible | 34,0 % del admisible |
| Esfuerzo de expansión, diseño | 99,7 % del admisible | 26,4 % del admisible |
| Desplazamiento máximo en un eje | 18,0 mm | 13,6 mm |
| Boquillas de las bombas frente a API 610 | Superan el admisible, hasta 4,5 veces en fuerza y 5,8 en momento | Cumplen por resultante, 85 % como máximo |

Los esfuerzos cumplen en los dos sistemas. En la succión mandan las boquillas: hay que dar flexibilidad entre el cabezal y las bombas, con un lazo o un cambio de dirección en los ramales.

![Línea de descarga coloreada por esfuerzo de expansión](imagenes/descarga.png)

### Cómo cambió entre entregas

En la [primera entrega](Entrega-1/Presentacion.pdf) analizamos solo la succión, con 34 apoyos simples. Para la entrega final agregamos guías, topes de línea, láminas de PTFE y ramales de 8". El esfuerzo de expansión pasó del 25,3 % al 99,7 % del admisible: los soportes nuevos alinean la tubería, pero le restringen la dilatación.

## El modelo propio

De la descarga solo teníamos el modelo y los desplazamientos de un caso de CAESAR II. Los demás casos los resolvimos con un modelo de vigas 3D que incluye los factores de intensificación de codos y tes, apoyos de una dirección, holguras y fricción. Al compararlo con CAESAR II:

- El error RMS de desplazamiento en la descarga fue de 1,4 mm en X, 1,5 mm en Y y 0,4 mm en Z.
- En la succión, los esfuerzos sostenidos coinciden en la mediana y los de expansión salen 16 % más altos en promedio.

## Pendiente de revisar

- Los momentos admisibles de las boquillas de los tanques quedaron cargados con un error de unidades, así que esa verificación hay que repetirla.
- En la descarga, la fuerza horizontal por componente llega a entre 100 y 108 % del valor de tabla de API 610. Falta confirmarlo en CAESAR II con los ejes de cada bomba.

Es un ejercicio académico y no reemplaza un cálculo de ingeniería para construcción.

## Contenido

| Carpeta o archivo | Qué hay |
| :-- | :-- |
| [Informe.pdf](Informe.pdf) | Informe final, 21 de noviembre |
| [Presentacion.pdf](Presentacion.pdf) | Diapositivas de la sustentación final, 21 de noviembre |
| [Entrega-1](Entrega-1) | Diapositivas del 7 de noviembre y libro de Excel con el análisis de la succión |
| [Modelo-CAESAR-II](Modelo-CAESAR-II) | Modelo de la succión y reportes exportados de CAESAR II |
| [Normativa](Normativa) | Resumen de ASME B31.3, B31.4 y B31.8, cálculo de espesores y casos de carga |

El modelo de la descarga lo entregó el curso, por eso no está aquí.

## Autores

- Jorge Nicolás Garzón Acevedo, [@Nicolas-Eule](https://github.com/Nicolas-Eule)
- David Santiago Pirateque Suárez, [@DavidPirateque](https://github.com/DavidPirateque)
