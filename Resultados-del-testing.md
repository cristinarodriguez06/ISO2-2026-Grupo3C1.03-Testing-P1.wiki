# Resultados del testing

## 1. Introducción

En esta página se documentan los resultados obtenidos durante la ejecución de las pruebas unitarias del Problema 1.

El objetivo es comprobar el funcionamiento de la aplicación y verificar que se alcanza la cobertura mínima exigida.

## 2. Entorno de ejecución

- **Fecha de ejecución:** 14/12/2026.
- **Sistema operativo:** Windows.
- **Entorno de desarrollo:** Visual Studio Code.
- **Versión objetivo de Java:** 17.
- **JUnit:** 5.11.0.
- **Maven Surefire:** 3.3.0.
- **JaCoCo:** 0.8.13.
- **Versión del proyecto:** 1.0.1.

## 3. Procedimiento de ejecución

Se han ejecutado los siguientes comandos:

```bash
mvn validate
mvn clean verify
mvn site
```

La construcción finalizó correctamente con BUILD SUCCESS.

## 4. Resultados de Maven Surefire

### 4.1. Resultados generales

| Indicador | Resultado |
|---|---:|
| Pruebas ejecutadas | 152 |
| Pruebas superadas | 152 |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas | 0 |
| Tasa de éxito | 100 % |

### 4.2. Resultados por clase

| Clase | Pruebas | Fallos | Errores |
|---|---:|---:|---:|
| AppTest | 3 | 0 | 0 |
| CalculadoraAparcamientoDecisionesTest | 3 | 0 | 0 |
| CalculadoraAparcamientoEachUseTest | 34 | 0 | 0 |
| CalculadoraAparcamientoMCDCTest | 4 | 0 | 0 |
| CalculadoraAparcamientoPairwiseTest | 102 | 0 | 0 |
| ConsolaTest | 6 | 0 | 0 |
| **Total** | **152** | **0** | **0** |

Todas las pruebas se han ejecutado satisfactoriamente.

## 5. Resultados de cobertura JaCoCo

### 5.1. Cobertura global

| Métrica | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Instrucciones | 124/127 | 97,64 % |
| Líneas | 36/37 | 97,30 % |
| Ramas | 6/6 | 100 % |
| Métodos | 6/7 | 85,71 % |
| Clases | 3/3 | 100 % |

### 5.2. Cobertura por clase

| Clase | Instrucciones | Líneas | Ramas |
|---|---:|---:|---:|
| CalculadoraAparcamiento | 100 % | 100 % | 100 % |
| Consola | 100 % | 100 % | No aplicable |
| App | 93,02 % | 92,31 % | No aplicable |

### 5.3. Cobertura de la lógica de negocio

La clase CalculadoraAparcamiento presenta una cobertura completa:

- 55 de 55 instrucciones.
- 14 de 14 líneas.
- 6 de 6 ramas.

Por tanto, se cumple el requisito de incluir los métodos críticos responsables de la lógica de negocio dentro de la cobertura alcanzada.

### 5.4. Verificación automática

JaCoCo se ha configurado para exigir un mínimo del 80 % de cobertura de líneas y ramas.

La ejecución de Maven mostró:

```text
All coverage checks have been met.
BUILD SUCCESS
```

## 6. Análisis de los resultados

Se han superado satisfactoriamente las 152 pruebas ejecutadas.

La cobertura global supera los límites establecidos y la lógica de negocio presenta una cobertura del 100 %.

Únicamente queda una línea sin cubrir en la clase App, correspondiente a la capa de presentación.

Estos resultados no garantizan la ausencia absoluta de defectos, pero demuestran que los casos implementados se han ejecutado correctamente y que se ha alcanzado la cobertura prevista.

## 7. Evidencias de ejecución

### 7.1. Informe Surefire

![Informe Surefire](https://raw.githubusercontent.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/main/docs/pruebas/evidencias/surefire.png)

[Consultar informe Surefire](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/blob/main/docs/pruebas/surefire-report.html)

### 7.2. Informe JaCoCo

![Informe JaCoCo](https://raw.githubusercontent.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/main/docs/pruebas/evidencias/jacoco.png)

[Consultar informe JaCoCo](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/blob/main/docs/pruebas/jacoco/index.html)

[Consultar fichero CSV de cobertura](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/blob/main/docs/pruebas/jacoco/jacoco.csv)

## 8. Organización de los informes

Los informes y evidencias se encuentran en la carpeta `docs/pruebas`.

Se conservan los informes HTML, los resultados de ejecución y las capturas correspondientes.

En las copias publicadas de los informes XML de Surefire se han eliminado las propiedades personales del entorno de ejecución, manteniendo los resultados de los casos de prueba.

## 9. Gestión de la configuración

### 9.1. Ramas utilizadas

- `develop`: rama de desarrollo e integración.
- `main`: rama de versiones estables.
- `hotfix/testing-problema1`: rama de incorporación de pruebas e informes.

### 9.2. Commits de la fase de testing

| Commit | Descripción |
|---|---|
| c60c5a9 | Corrección de paquetes Java e instrucciones de ejecución |
| 0d66302 | Configuración de JUnit, Surefire y JaCoCo |
| 1214aa8 | Actualización de versión y cobertura mínima |
| ac90599 | Incorporación de los casos de prueba JUnit |
| 14de3f0 | Incorporación de informes y evidencias |

### 9.3. Pull Requests

- [PR nº 1: integración de la hotfix en main](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/pull/1).
- [PR nº 2: integración de la hotfix en develop](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/pull/2).

Ambos Pull Requests han sido aprobados y fusionados.

### 9.4. Versiones publicadas

- [v1.0.0 – Implementación inicial](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/releases/tag/v1.0.0).
- [v1.0.1 – Pruebas JUnit P1](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/releases/tag/v1.0.1).

## 10. Conclusiones

La fase de testing ha finalizado satisfactoriamente, alcanzando los objetivos de cobertura establecidos.

Los resultados, las pruebas y los informes se encuentran disponibles en el repositorio y han sido integrados en las ramas main y develop.

[[Home]]