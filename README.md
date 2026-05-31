# Loan Default Prediction — DS I

Proyecto de Data Science Nivel I orientado a predecir el incumplimiento
de préstamos usando técnicas de análisis exploratorio y Machine Learning.

## Objetivo

Identificar las características clave de clientes que incumplen préstamos
y construir un modelo predictivo que permita estimar la probabilidad de
incumplimiento a partir de variables personales y del crédito.

## Hallazgos Principales

- La correlación entre ingreso y tasa de interés es insignificante
- Las tasas de incumplimiento varían según el propósito del préstamo
- Clientes con préstamos educativos muestran mayor riesgo de default
- La propiedad de vivienda y la duración del empleo influyen en el incumplimiento

## Modelos Entrenados

| Modelo | Accuracy | Precisión | Recall |
|---|---|---|---|
| Regresión Logística | 86% | 78% | 49% |
| Random Forest | 86% | 74% | 60% |

Random Forest fue seleccionado como modelo final por su mejor balance
entre precisión y recall, crítico en contextos de riesgo crediticio.

## Metodología

1. Análisis exploratorio de datos (EDA)
2. Feature selection con SelectKBest
3. Entrenamiento de modelos de clasificación
4. Evaluación con métricas: accuracy, precisión, recall
5. Análisis de distribución de probabilidades de incumplimiento

## Herramientas

- Python (pandas, numpy, matplotlib, seaborn, scikit-learn)
- Google Colab
- Jupyter Notebook

## Estructura del Proyecto

notebooks/
  01_loan_default_analysis.ipynb
data/
  raw/    <- dataset original (no incluido en el repo)

## Nota

Los archivos de datos no se incluyen en este repositorio.

## Autor
William Correa — https://github.com/WillCorrea10
