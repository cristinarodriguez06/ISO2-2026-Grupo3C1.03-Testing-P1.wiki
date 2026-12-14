# Implementación y decisiones de diseño

## 1. Arquitectura del proyecto

La aplicación se ha desarrollado utilizando Java 17 y Maven, separando las responsabilidades correspondientes a la lógica de negocio y la presentación.

Esta separación permite probar el cálculo del precio independientemente de la entrada y salida de datos por consola.

## 2. Estructura del código fuente

```text
src/main/java/iso2/testing/p1/
    dominio/
        CalculadoraAparcamiento.java
    presentacion/
        App.java
        Consola.java
```

## 3. Descripción de las clases

### 3.1. CalculadoraAparcamiento

Es la clase responsable de la lógica de negocio.

Su método `calcularPrecio(LocalDateTime entrada, LocalDateTime salida)` recibe las fechas de entrada y salida y devuelve el importe de la estancia expresado en euros.

Sus principales responsabilidades son:

- Validar que las fechas no sean nulas.
- Comprobar que la salida no sea anterior a la entrada.
- Calcular la duración de la estancia.
- Descontar los minutos gratuitos.
- Aplicar la tarifa y el importe máximo diario.

### 3.2. Consola

Gestiona la interacción con el usuario.

Utiliza Scanner para leer los datos y DateTimeFormatter con ResolverStyle.STRICT para validar las fechas introducidas.

Sus métodos principales son:

- `leerFecha(String mensaje)`.
- `mostrar(String mensaje)`.

### 3.3. App

Coordina la ejecución del programa, solicita las fechas, invoca a la calculadora y presenta el resultado.

También gestiona las excepciones relacionadas con las fechas inválidas y los errores de validación de la lógica de negocio.

## 4. Reglas de negocio

| Regla | Descripción |
|---|---|
| R01 | Los primeros 30 minutos son gratuitos. |
| R02 | Cada minuto adicional tiene un coste de 0,05 €. |
| R03 | El máximo por bloque diario facturable es de 20 €. |
| R04 | Las fechas no pueden ser nulas. |
| R05 | La salida no puede ser anterior a la entrada. |

## 5. Decisiones de diseño

### DD01. Representación de las fechas

Se utiliza LocalDateTime para representar los instantes de entrada y salida.

### DD02. Validación de parámetros

Las fechas nulas y las salidas anteriores a la entrada provocan una IllegalArgumentException.

### DD03. Minutos gratuitos

Los primeros 30 minutos se descuentan una única vez por estancia.

### DD04. Cómputo de minutos

Se contabilizan minutos completos utilizando Duration.toMinutes().

### DD05. Aplicación del máximo diario

El importe máximo se aplica sobre bloques de 1440 minutos facturables, una vez descontados los minutos gratuitos.

### DD06. Precisión monetaria

Los cálculos se realizan internamente en céntimos para evitar errores de precisión durante las operaciones. El resultado se convierte finalmente a euros.

### DD07. Utilización de constantes

Las tarifas, los minutos gratuitos y el máximo diario se representan mediante constantes para facilitar el mantenimiento.

### DD08. Separación de responsabilidades

La lógica de negocio se mantiene independiente de la interfaz de consola, facilitando la implementación de pruebas unitarias.

## 6. Principios de diseño aplicados

- **Responsabilidad única:** cada clase tiene una finalidad diferenciada.
- **Alta cohesión:** las operaciones relacionadas se agrupan dentro de la misma clase.
- **Bajo acoplamiento:** la calculadora no depende de la interfaz de usuario.
- **Testabilidad:** el método de cálculo puede probarse directamente con distintos parámetros.

## 7. Compilación y ejecución

Compilar el proyecto:

```bash
mvn clean compile
```

Ejecutar la aplicación:

```bash
java -cp target/classes iso2.testing.p1.presentacion.App
```

## 8. Código fuente

- [CalculadoraAparcamiento.java](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/blob/main/src/main/java/iso2/testing/p1/dominio/CalculadoraAparcamiento.java)
- [Consola.java](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/blob/main/src/main/java/iso2/testing/p1/presentacion/Consola.java)
- [App.java](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/blob/main/src/main/java/iso2/testing/p1/presentacion/App.java)

[[Home]]