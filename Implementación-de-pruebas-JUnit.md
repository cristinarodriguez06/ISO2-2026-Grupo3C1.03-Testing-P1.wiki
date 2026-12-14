# Implementación de pruebas JUnit

## 1. Introducción

Las pruebas de laboratorio se han implementado mediante JUnit en el proyecto Maven correspondiente al Problema 1.

Se han incorporado pruebas funcionales de la calculadora y pruebas complementarias de la aplicación y la consola.

## 2. Tecnologías utilizadas

| Herramienta | Versión | Finalidad |
|---|---|---|
| Java | 17 | Lenguaje del proyecto |
| JUnit Jupiter | 5.11.0 | Implementación de pruebas |
| Maven Surefire | 3.3.0 | Ejecución de pruebas |
| Surefire Report | 3.3.0 | Generación de informes |
| JaCoCo | 0.8.13 | Medición de cobertura |
| Maven Site | 3.12.1 | Generación de documentación |

## 3. Estructura de las pruebas

```text
src/test/java/iso2/testing/p1/
    AppTest.java
    CalculadoraAparcamientoDecisionesTest.java
    CalculadoraAparcamientoEachUseTest.java
    CalculadoraAparcamientoMCDCTest.java
    CalculadoraAparcamientoPairwiseTest.java
    ConsolaTest.java
```

## 4. Descripción de las clases de prueba

### 4.1. CalculadoraAparcamientoEachUseTest

Contiene 34 casos de prueba parametrizados.

Comprueba diferentes duraciones, fechas nulas, valores límite y situaciones especiales.

### 4.2. CalculadoraAparcamientoPairwiseTest

Contiene 102 casos de prueba parametrizados, obtenidos mediante la combinación de tres valores de entrada y 34 valores de salida.

Para cada combinación se comprueba el importe esperado o la excepción correspondiente.

### 4.3. CalculadoraAparcamientoDecisionesTest

Contiene tres casos que comprueban:

- Una fecha nula.
- Una salida anterior a la entrada.
- Una estancia válida.

### 4.4. CalculadoraAparcamientoMCDCTest

Contiene cuatro casos destinados a comprobar la influencia de las condiciones presentes en las decisiones del método de cálculo.

### 4.5. AppTest

Contiene tres pruebas destinadas a comprobar el funcionamiento general de la aplicación, la presentación del precio y la gestión de errores.

### 4.6. ConsolaTest

Contiene seis pruebas destinadas a comprobar la lectura de fechas válidas e inválidas y la presentación de mensajes.

## 5. Pruebas parametrizadas

Las pruebas Each Use y Pairwise utilizan las anotaciones `@ParameterizedTest` y `@MethodSource`.

Esto permite reutilizar un mismo método de prueba con distintos parámetros, evitando la duplicación de código.

También se utiliza `@ValueSource` para comprobar diferentes entradas inválidas de consola.

## 6. Comprobaciones utilizadas

- `assertEquals`: verifica que el resultado coincide con el esperado.
- `assertThrows`: verifica que se produce la excepción correspondiente.
- `assertTrue`: comprueba que se cumple una condición.
- `assertFalse`: comprueba que una condición no se cumple.

En las comparaciones del importe se utiliza una tolerancia de 0,0001.

## 7. Configuración de Maven

El fichero pom.xml incorpora las dependencias de JUnit y la configuración de Surefire y JaCoCo.

JaCoCo utiliza tres objetivos:

- `prepare-agent`: prepara la medición de cobertura.
- `report`: genera el informe de cobertura.
- `check`: comprueba los límites mínimos establecidos.

| Parámetro | Valor |
|---|---|
| Cobertura mínima de líneas | 80 % |
| Cobertura mínima de ramas | 80 % |
| haltOnFailure | true |
| Versión del proyecto | 1.0.1 |

Con esta configuración, la construcción falla si no se alcanzan los límites establecidos.

## 8. Ejecución

```bash
mvn clean verify
mvn site
```

## 9. Gestión de la configuración

La incorporación de las pruebas se ha realizado en la rama `hotfix/testing-problema1`.

Posteriormente, los cambios se han integrado en main y develop mediante Pull Requests revisados y aprobados.

## 10. Enlaces

- [Código fuente de las pruebas](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/tree/main/src/test/java/iso2/testing/p1)
- [Fichero pom.xml](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/blob/main/pom.xml)
- [[Resultados del testing]]

[[Home]]