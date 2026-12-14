# Diseño de casos de prueba

## 1. Introducción

El diseño de casos de prueba se ha realizado a partir de la implementación de la calculadora de aparcamiento y de las reglas de negocio establecidas en el enunciado.

Se han aplicado técnicas de caja negra y caja blanca con el objetivo de detectar el mayor número posible de errores con un conjunto razonado de pruebas.

## 2. Identificación de las unidades de prueba

La principal unidad de prueba es el método:

`CalculadoraAparcamiento.calcularPrecio(entrada, salida)`

También se han considerado pruebas complementarias de la aplicación y de la interfaz de consola.

## 3. Variables de prueba

| Variable | Tipo | Descripción |
|---|---|---|
| entrada | LocalDateTime | Fecha y hora de entrada |
| salida | LocalDateTime | Fecha y hora de salida |
| precio | double | Resultado esperado |

La duración de la estancia se obtiene a partir de las fechas de entrada y salida.

## 4. Técnicas de diseño utilizadas

### 4.1. Clases de equivalencia

Se consideran situaciones válidas e inválidas, incluyendo fechas nulas, salidas anteriores a la entrada, estancias gratuitas, estancias facturables y estancias que alcanzan el máximo diario.

### 4.2. Valores límite

Se comprueban valores próximos a los cambios de comportamiento, especialmente los 30 minutos gratuitos, el momento en que se alcanza el máximo diario y los límites entre bloques diarios facturables.

### 4.3. Conjetura de errores

Se consideran situaciones especiales como fechas nulas, años bisiestos, fechas inexistentes, diferencias inferiores a un minuto y estancias de larga duración.

### 4.4. Each Use

Se seleccionan casos que permiten utilizar los valores de prueba identificados.

### 4.5. N-wise y Pairwise

Se estudian las combinaciones entre los valores de entrada y salida.

Al existir dos parámetros de entrada, la combinación de todos sus pares coincide con la combinación completa de los valores seleccionados.

### 4.6. Cobertura de decisiones

Se diseñan pruebas que permitan comprobar los resultados verdaderos y falsos de las decisiones del método.

### 4.7. Cobertura MC/DC

Se analiza la influencia independiente de las condiciones que intervienen en las decisiones del programa.

## 5. Casos implementados en el laboratorio

| Técnica | Pruebas ejecutadas |
|---|---:|
| Each Use | 34 |
| Pairwise | 102 |
| Cobertura de decisiones | 3 |
| MC/DC | 4 |
| Total de pruebas de la calculadora | 143 |

Adicionalmente, se han ejecutado 9 pruebas relacionadas con la aplicación y la consola.

## 6. Documentación del trabajo teórico

El documento teórico recoge la resolución de los diez apartados solicitados en el enunciado.

- **Documento PDF:** pendiente de incorporar el enlace definitivo.
- **Fichero CSV complementario:** pendiente de incorporar el enlace definitivo.

## 7. Conclusiones

La utilización conjunta de diferentes técnicas permite comprobar tanto el comportamiento funcional del programa como su estructura interna.

La cobertura real obtenida mediante la ejecución de las pruebas se documenta en la página [[Resultados del testing]].

[[Home]]