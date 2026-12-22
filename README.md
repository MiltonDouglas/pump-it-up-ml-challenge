# ML Challenge: Pump it Up

Grupo 8. Machine Learning, Máster Universitario en Inteligencia Artificial (Universidad Europea).

Competencia de DrivenData: [Pump it Up: Data Mining the Water Table](https://www.drivendata.org/competitions/7/pump-it-up-data-mining-the-water-table/). Hay que predecir si una bomba de agua de Tanzania funciona, funciona pero necesita reparación o no funciona (`status_group`): clasificación supervisada con tres clases.

## Estructura

```
data/            instrucciones para descargar los datos (los CSV no se suben al repositorio)
notebooks/       notebooks del proyecto, numerados en orden de ejecución
results/         figuras y métricas
requirements.txt librerías y versiones
```

## Cómo empezar

1. Descargar los datos siguiendo [data/README.md](data/README.md).
2. Instalar las librerías: `pip install -r requirements.txt`.
3. Ejecutar los notebooks en orden. En Colab hay que subir los CSV a la sesión.

## Notebooks

| Notebook | Contenido | Responsable |
|---|---|---|
| 01_eda.ipynb | Comprensión del problema y análisis exploratorio | Milton |
| 02_Preprocesamiento.ipynb | Nulos, ceros que son nulos, nombres y columnas repetidas | Paula |
| 03_variables_clustering.ipynb | Variables nuevas, codificación, escalado y clustering | Luis |
| 04_modelado.ipynb | Modelos, comparativa y ajuste de hiperparámetros | Pablo |
| 05_evaluacion.ipynb | Métricas por clase, matriz de confusión y análisis de errores | Adrián |

## Criterios propuestos

- Semilla 42.
- Validación cruzada estratificada con 5 folds.
- Métricas: accuracy y F1 macro.
- Imputar, codificar y escalar dentro de un `Pipeline`.
- El archivo de test solo se usa para el envío final.

## Resultados

Modelo final: **Random Forest ajustado** (codificación ordinal y clustering con k = 14).

| Métrica (validación cruzada, 5 folds) | Valor |
|---|---|
| Accuracy | 0,813 ± 0,003 |
| F1 macro | 0,692 |
| Baseline (clase mayoritaria) | 0,543 |

Puntuación en DrivenData (test): **0,8210** de accuracy, equipo Grupo 8 UE, 22/12/2026.

El F1 de cada clase es 0,851 en `functional`, 0,813 en `non functional` y 0,413 en `functional needs repair`, que es la más difícil de predecir.
