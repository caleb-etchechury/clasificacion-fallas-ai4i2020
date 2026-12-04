# Clasificación de fallas de maquinaria (AI4I 2020)

*Machine failure classification with Random Forest, from an industrial maintenance point of view. Learning project, synthetic data.*

## Por qué este proyecto

En una experiencia de trabajo vi problemas repetidos en unas piezas a los que no les pusimos atención: pensamos que eran los operadores. Después resultó que una flecha cardán, en la zona de un rodamiento, tenía un desfase en sus ángulos. Tardamos mucho en corregirlo y se tuvo que retrabajar todo.

Desde entonces me interesa cómo detectar antes las señales de un problema. Este proyecto es un ejercicio de aprendizaje sobre eso. **No modela ese caso**: el dataset no incluye vibración ni alineación.

## Datos

[AI4I 2020 Predictive Maintenance Dataset](https://doi.org/10.24432/C5HS5C), UCI Machine Learning Repository, licencia CC BY 4.0. Son 10,000 registros **sintéticos**, con 339 fallas (3.39 %).

## Qué hice

1. Separé 80 % para entrenar y 20 % para probar, conservando la proporción de fallas.
2. Entrené un Random Forest con pesos balanceados.
3. Agregué tres variables físicas: diferencia de temperatura, potencia mecánica y desgaste por par.
4. Comparé niveles de alarma según el costo de revisar contra el costo de parar.

No usé como entradas las columnas del tipo de falla (TWF, HDF, PWF, OSF, RNF), porque revelan la respuesta.

## Resultados

Validación en 5 partes sobre los datos de entrenamiento, con alarma al 50 %:

| Modelo | Fallas detectadas | Alarmas correctas |
|---|---|---|
| Lecturas originales | 66 % | 73 % |
| Con variables físicas | 83 % | 90 % |

Datos de prueba (2,000 registros, 68 fallas), con variables físicas:

| Alarma | Fallas detectadas | Falsas alarmas |
|---|---|---|
| 50 % | 56 | cerca de 5 |
| 30 % | 58 | 27 |

El nivel de 30 % se eligió con cifras de costo **inventadas** (revisión de 0.25 h, paro de 4 h) y la ventaja sobre 50 % es muy pequeña.

## Limitaciones

- Los datos son sintéticos. Varias fallas se generan con reglas basadas en las mismas magnitudes que agregué, por eso ayudan tanto. No se debe esperar la misma mejora en una máquina real.
- No hay historial en el tiempo: se clasifica cada registro, no se predice cuándo fallará.
- El análisis de costo supone que toda falla detectada se logra evitar.

## Cómo ejecutarlo

Abrir el notebook en Google Colab y ejecutar las celdas en orden.

## Autor

Caleb Raymundo Mercado Etchechury, Ingeniero en Mantenimiento Industrial. [LinkedIn](https://www.linkedin.com/in/caleb-etchechury)

Proyecto de aprendizaje desarrollado con apoyo de Claude (IA).
