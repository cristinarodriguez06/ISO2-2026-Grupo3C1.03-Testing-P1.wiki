# Diseño de casos de prueba

## 1. Introducción

El diseño de casos de prueba se fundamenta en las técnicas estudiadas en el Tema 4 de Ingeniería del Software II.

Se han aplicado técnicas de caja negra y caja blanca con el objetivo de comprobar el comportamiento funcional de la calculadora de aparcamiento y la estructura interna del método encargado de calcular el precio.

## 2. Pseudocódigo del programa

El método de cálculo realiza las siguientes operaciones:

1. Comprueba que las fechas de entrada y salida no sean nulas.
2. Comprueba que la salida no sea anterior a la entrada.
3. Calcula la duración de la estancia en minutos completos.
4. Descuenta los primeros 30 minutos gratuitos.
5. Calcula los bloques diarios facturables y los minutos restantes.
6. Aplica la tarifa por minuto y el máximo diario.
7. Devuelve el importe total expresado en euros.

## 3. Identificación de las unidades de prueba

| Unidad de prueba | Finalidad |
|---|---|
| CalculadoraAparcamiento.calcularPrecio | Validación de fechas y cálculo del importe |
| Consola.leerFecha | Lectura y validación de fechas |
| Consola.mostrar | Presentación de mensajes |
| App.main | Coordinación de la aplicación y gestión de excepciones |

La unidad principal de prueba es el método calcularPrecio, debido a que contiene la lógica de negocio.

## 4. Identificación de las variables

| Variable | Tipo | Descripción |
|---|---|---|
| entrada | LocalDateTime | Fecha y hora de entrada |
| salida | LocalDateTime | Fecha y hora de salida |
| minutos | long | Duración de la estancia |
| minutosFacturables | long | Minutos después del período gratuito |
| dias | long | Bloques diarios facturables |
| resto | long | Minutos restantes |
| centimos | long | Importe calculado en céntimos |
| Resultado | double | Precio final en euros |

Las variables de entrada utilizadas para generar las combinaciones son entrada y salida. Las demás se calculan internamente.

## 5. Identificación de valores de prueba

### 5.1. Clases de equivalencia

Se han considerado situaciones válidas e inválidas:

- Fechas nulas.
- Salida anterior a la entrada.
- Estancias gratuitas.
- Estancias facturables que no alcanzan el máximo diario.
- Estancias que alcanzan el máximo diario.
- Estancias que abarcan varios bloques diarios.

### 5.2. Valores límite

Se han seleccionado valores próximos a los cambios de comportamiento de las reglas de negocio.

Entre ellos se encuentran:

- 29, 30 y 31 minutos de estancia.
- 429, 430 y 431 minutos de estancia.
- Límites entre bloques diarios facturables.
- Entrada y salida en el mismo instante.
- Salida inmediatamente anterior a la entrada.

### 5.3. Conjetura de errores

Se han considerado situaciones susceptibles de provocar errores:

- Parámetros nulos.
- Fechas inexistentes.
- Años bisiestos.
- Diferencias inferiores a un minuto.
- Estancias de larga duración.
- Formatos de fecha incorrectos.

## 6. Número máximo de combinaciones

Se han seleccionado tres valores para la fecha de entrada y 34 valores para la fecha de salida.

Por tanto, el número máximo de combinaciones de los valores seleccionados es:

3 × 34 = 102 casos de prueba.

## 7. Técnica Each Use

Se han seleccionado 34 casos de prueba que permiten utilizar al menos una vez todos los valores identificados para los parámetros de entrada.

Se consigue cubrir los 37 valores seleccionados sin necesidad de ejecutar inicialmente todas las combinaciones posibles.

Respecto a las 102 combinaciones completas, esta técnica supone una reducción del 66,67 % en el número de casos.

## 8. Técnica Pairwise

La técnica Pairwise garantiza que todos los pares de valores correspondientes a dos parámetros diferentes aparezcan al menos una vez.

Como el método únicamente recibe dos parámetros de entrada, Pairwise coincide con todas las combinaciones de los valores seleccionados.

Se han obtenido 102 casos de prueba, que representan el 100 % de los pares posibles dentro del conjunto de valores elegido.

## 9. Cobertura de decisiones

Se han identificado dos decisiones explícitas en el método:

- D1: entrada nula o salida nula.
- D2: salida anterior a la entrada.

Mediante tres casos de prueba se comprueban los resultados verdaderos y falsos de ambas decisiones.

La cobertura teórica de decisiones obtenida es del 100 %.

## 10. Cobertura MC/DC

Se han identificado tres condiciones:

- A: la fecha de entrada es nula.
- B: la fecha de salida es nula.
- C: la salida es anterior a la entrada.

Se han seleccionado cuatro casos de prueba destinados a demostrar la influencia independiente de cada condición sobre su decisión correspondiente.

La cobertura MC/DC teórica del diseño es del 100 % de las condiciones identificadas.

## 11. Comparación de las técnicas

| Técnica | Número de casos | Cobertura teórica |
|---|---:|---|
| N-wise | 102 | Todas las combinaciones seleccionadas |
| Each Use | 34 | 100 % de los valores seleccionados |
| Pairwise | 102 | 100 % de los pares seleccionados |
| Decisiones | 3 | 100 % de los resultados de decisiones |
| MC/DC | 4 | 100 % de las condiciones identificadas |

Las técnicas N-wise y Pairwise coinciden en este problema debido a la existencia de únicamente dos parámetros de entrada.

Los conjuntos de pruebas pueden compartir casos, ya que cada técnica persigue un objetivo de cobertura diferente.

## 12. Trazabilidad de las pruebas

| Técnica | Clase JUnit | Pruebas ejecutadas |
|---|---|---:|
| Each Use | CalculadoraAparcamientoEachUseTest | 34 |
| Pairwise | CalculadoraAparcamientoPairwiseTest | 102 |
| Decisiones | CalculadoraAparcamientoDecisionesTest | 3 |
| MC/DC | CalculadoraAparcamientoMCDCTest | 4 |
| Pruebas complementarias | AppTest | 3 |
| Pruebas complementarias | ConsolaTest | 6 |
| Total | | 152 |

## 13. Documentación del diseño definitivo

La memoria del trabajo teórico contiene los diez apartados solicitados en el enunciado, junto con las tablas de casos de prueba, las combinaciones Pairwise, el análisis de decisiones, MC/DC y las conclusiones.

El código de las pruebas implementadas se encuentra disponible en:

[Código fuente de las pruebas JUnit](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/tree/main/src/test/java/iso2/testing/p1)

Los resultados de ejecución y cobertura pueden consultarse en la página [[Resultados del testing]].

## 14. Conclusiones

La utilización conjunta de técnicas de caja negra y caja blanca permite comprobar tanto el comportamiento funcional del programa como su estructura interna.

La separación entre la lógica de negocio y la presentación facilita el diseño y la implementación de las pruebas.

La cobertura teórica del diseño debe distinguirse de la cobertura real de código obtenida mediante JaCoCo.

[[Home]]