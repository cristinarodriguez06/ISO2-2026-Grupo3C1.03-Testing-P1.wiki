# Uso de inteligencia artificial

## 1. Introducción

Durante el proyecto se han utilizado herramientas de inteligencia artificial como apoyo a la comprensión de conceptos, la gestión de la configuración, la verificación de pruebas y la elaboración de documentación técnica.

Las propuestas obtenidas se han contrastado con el enunciado de la asignatura, los materiales docentes y los resultados reales de ejecución.

## 2. Herramientas utilizadas durante la integración

| Característica | Descripción |
|---|---|
| Herramienta | ChatGPT |
| Desarrollador | OpenAI |
| Modelo | GPT-6.2 |
| Modalidad de acceso | ChatGPT mediante interfaz web |
| Cuantización | Información no disponible para el usuario |

## 3. Finalidades del uso de inteligencia artificial

### 3.1. Gestión de la configuración

Se ha utilizado ChatGPT como herramienta de asistencia para comprender y aplicar los conceptos relacionados con:

- Gestión de ramas locales y remotas.
- Estrategia Git Flow.
- Creación y organización de commits.
- Integración de cambios mediante Pull Requests.
- Gestión de etiquetas y releases.
- Sincronización de las ramas main y develop.

### 3.2. Configuración de Maven

La inteligencia artificial ha asistido en la revisión y modificación del fichero pom.xml.

En particular, se ha utilizado para comprender:

- Las dependencias de JUnit.
- La ejecución de pruebas mediante Surefire.
- La generación de informes mediante JaCoCo.
- La configuración de los objetivos prepare-agent, report y check.
- El establecimiento de los límites mínimos de cobertura.
- El funcionamiento del parámetro haltOnFailure.

### 3.3. Ejecución y análisis de las pruebas

Se ha utilizado ChatGPT para interpretar la salida obtenida mediante Maven y comprender los informes generados.

La herramienta ha ayudado a distinguir entre pruebas superadas, fallos, errores, cobertura de instrucciones, cobertura de líneas y cobertura de ramas.

Los resultados publicados proceden de ejecuciones reales del proyecto.

### 3.4. Documentación

Se ha utilizado inteligencia artificial para organizar y redactar las páginas de la wiki.

Para ello se han consultado:

- El código fuente del repositorio.
- Las clases de prueba JUnit.
- El fichero pom.xml.
- Los informes Surefire y JaCoCo.
- El enunciado del segundo trabajo de teoría.
- Los materiales docentes de la asignatura.

### 3.5. Protección de información personal

La herramienta ha asistido en la identificación y eliminación de propiedades del entorno local presentes en las copias de los informes XML de Surefire destinadas al repositorio público.

Se han conservado los resultados de las pruebas sin modificar sus valores.

## 4. Ejemplos representativos de instrucciones

### Gestión de la configuración

Explicar cómo incorporar las pruebas mediante una rama hotfix, integrarlas en main, publicar una release y sincronizar posteriormente develop.

### Configuración de Maven

Revisar el fichero pom.xml y justificar la configuración de Surefire y JaCoCo conforme a los materiales docentes.

### Análisis de cobertura

Interpretar los resultados de los informes y comprobar si se cumplen los requisitos mínimos de cobertura.

### Documentación

Preparar la wiki del proyecto utilizando información real del código fuente, las pruebas ejecutadas y los informes generados.

## 5. Validación humana

Las propuestas realizadas por la inteligencia artificial se han comprobado mediante:

- Revisión del enunciado y de los apuntes.
- Comprobación de los cambios en el fichero pom.xml.
- Ejecución local de Maven.
- Revisión de los resultados de las pruebas.
- Consulta de los informes de cobertura.
- Revisión y aprobación independiente de los Pull Requests.

La ejecución de las pruebas ha permitido confirmar que la configuración propuesta funciona correctamente.

## 6. Limitaciones identificadas

La inteligencia artificial puede proponer configuraciones adicionales que no sean estrictamente necesarias según el enunciado.

Por ello, se han contrastado las recomendaciones con los materiales docentes y las indicaciones proporcionadas por la profesora.

La cuantización del modelo utilizado no se encuentra disponible para el usuario.

Esta declaración describe el uso de inteligencia artificial durante la integración, verificación y documentación del P1. El uso realizado durante las demás fases deberá declararse conforme a las herramientas efectivamente utilizadas por sus responsables.

## 7. Conclusiones

La inteligencia artificial ha facilitado la comprensión y realización de determinadas tareas técnicas.

Sin embargo, la validez de los resultados se ha comprobado mediante la ejecución real del proyecto y la revisión de los cambios por las integrantes del equipo.

[[Home]]