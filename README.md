# Polynomial Calculator

A desktop calculator for polynomials, made with Java 21 and JavaFX.

It can add, subtract, multiply, divide (with remainder), differentiate and integrate.

## Run

You need JDK 21.

```bash
sh mvnw javafx:run
```

## Test

```bash
sh mvnw test
```

There is one JUnit test for each of the six operations.

## Structure

- `model`: `Monomial` and `Polynomial`. A polynomial is a sorted map from degree to term.
- `controller`: reads the input and shows the result

The full write-up is in [README.pdf](README.pdf).
