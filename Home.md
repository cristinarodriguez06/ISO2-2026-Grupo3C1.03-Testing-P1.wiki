# Problema 1 – Calculadora de aparcamiento

## 1. Información del proyecto

- **Asignatura:** Ingeniería del Software II.
- **Curso académico:** 2026/2027.
- **Grupo:** 3C1.03.
- **Problema:** P1 – Calculadora de aparcamiento.

El proyecto consiste en una aplicación desarrollada en Java que calcula el coste de una estancia en un aparcamiento a partir de las fechas y horas de entrada y salida, teniendo en cuenta los primeros 30 minutos gratuitos, una tarifa de 0,05 € por minuto adicional y un máximo de 20 € por bloque diario facturable.

## 2. Organización del equipo

### Paso 1. Implementación del programa

- Lucía Villoldo Jiménez.
- Celia Zarcero de la Morena.

### Paso 2. Diseño teórico de los casos de prueba

- Pareja responsable del diseño teórico (completar nombres y apellidos).

### Paso 3. Implementación de las pruebas de laboratorio

- Pareja responsable de las pruebas JUnit del P1 (completar nombres y apellidos).

## 3. Paso 1 – Implementación del programa

La aplicación se ha desarrollado utilizando Java 17 y Maven, separando la lógica de negocio de la interfaz de usuario.

Las clases principales del proyecto son:

- `CalculadoraAparcamiento`: valida las fechas y calcula el importe de la estancia.
- `Consola`: gestiona la introducción de fechas y la presentación de los resultados.
- `App`: coordina la ejecución del programa y gestiona las excepciones.

La implementación se encuentra disponible en la rama `develop` del repositorio.

[[Repositorio del proyecto P1](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1)](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1)

El programa permite calcular el precio según las tarifas establecidas, gestionar las fechas incorrectas y mostrar el resultado por consola.

**Estado: completado.**

## 4. Paso 2 – Diseño teórico de los casos de prueba

El documento teórico recoge los diez apartados correspondientes al diseño de los casos de prueba del problema P1.

Se han estudiado las clases de equivalencia, los valores límite y la conjetura de errores, además de aplicar las técnicas de cobertura Each Use, N-wise, Pairwise, cobertura de decisiones y MC/DC.

Los casos diseñados incluyen 34 pruebas Each Use, 102 combinaciones N-wise/Pairwise, 3 casos de cobertura de decisiones y 4 casos MC/DC.

Se incluye un fichero CSV complementario con los casos de prueba y sus resultados esperados.

- **Documento PDF:** pendiente de incorporar el enlace definitivo.
- **Fichero CSV:** pendiente de incorporar el enlace definitivo.

**Estado: diseño teórico realizado; pendiente de incorporar los enlaces a los archivos.**

## 5. Paso 3 – Implementación de las pruebas de laboratorio

Las pruebas JUnit se han desarrollado en una rama `hotfix`, utilizando los casos definidos en el documento teórico.

Se ha utilizado Maven Surefire para ejecutar las pruebas y JaCoCo para obtener los informes de cobertura.

Además de las pruebas de la calculadora, se han incluido pruebas complementarias para comprobar la entrada de datos y el funcionamiento general de la aplicación.

### Resultados

En la ejecución local de las pruebas se obtuvieron los siguientes resultados:

- **Número de pruebas ejecutadas:** 152.
- **Número de pruebas superadas:** 152.
- **Número de pruebas fallidas:** 0.
- **Número de errores:** 0.
- **Cobertura de instrucciones:** aproximadamente 97 %.
- **Cobertura de ramas:** 100 %.
- **Cobertura mínima exigida:** 80 %, superada.

La compilación y ejecución mediante `mvn clean verify` finalizaron correctamente, sin fallos y cumpliendo los requisitos de cobertura configurados.

### Informes

- **Informe de ejecución de Surefire:** pendiente de incorporar el enlace.
- **Informe de cobertura de JaCoCo:** pendiente de incorporar el enlace.
- **Pull Request de integración:** pendiente de confirmar y enlazar.

**Estado: pruebas implementadas y verificadas localmente; integración en `develop` pendiente de confirmar.**