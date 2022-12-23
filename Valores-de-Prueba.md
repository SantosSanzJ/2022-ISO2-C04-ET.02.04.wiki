| Parámetros | Particiones de equivalencia | Valores | Valores de Prueba y por Límite Ligero | Valores de Prueba y por Límite Pesado | Valores de prueba por Conjetura de errores | Valores de prueba totales |
|----------|------------|------------|------------|------------|------------|------------|
| Lados[0] | Double (-inf,0], (0, inf) | 0,01-99999,99 | -10,0, 10 | -10, -1,0, 1,10 | 10,0002304 | -10, -1,0, 1,10, 10,0002304 |
| Lados[1] | Double (-inf,0], (0, inf) | 0,01-99999,99 | -10,0, 10 | -10, -1,0, 1,10 | 10,0002304 | -10, -1,0, 1,10, 10,0002304 |
| Lados[2] | Double (-inf,0], (0, inf) | 0,01-99999,99 | -10,0, 10 | -10, -1,0, 1,10 | 10,0002304 | -10, -1,0, 1,10, 10,0002304 |
| Ángulos[0] | Double (-inf,0], (0,180), [180, inf) | 0,01- 179,99 | -10,0, 10,180, 200 | -10, -1,0, 1,10,179, 180, 181, 200 | 10,0002304 | -10, -1,0, 1,10,179, 180, 181, 200, 10,0002304 |
| Ángulos[1] | Double (-inf,0], (0,180), [180, inf) | 0,01- 179,99 | -10,0, 10,180, 200 | -10, -1,0, 1,10,179, 180, 181, 200 | 10,0002304 | -10, -1,0, 1,10,179, 180, 181, 200, 10,0002304 |
| Ángulos[2] | Double (-inf,0], (0,180), [180, inf) | 0,01- 179,99 | -10,0, 10,180, 200 | -10, -1,0, 1,10,179, 180, 181, 200 | 10,0002304 | -10, -1,0, 1,10,179, 180, 181, 200, 10,0002304 |

En conjetura, hemos introducido un valor decimal con bastantes decimales porque son propensos a errores y creemos que podemos encontrar defectos en el programa.

No hemos introducido una string en conjetura de errores, debido a que nos era imposible probarlo, debido a que java a diferencia de python te obliga a que sea del tipo double para crear el objeto. Entonces, no puede ser una string.
