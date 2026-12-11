# Modelo de Machine Learning para detectar transacciones anómalas y prevenir el fraude con tarjetas en entidades financieras

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Reily20241198/ml-fraude-tarjetas-entidades-financieras/blob/main/notebooks/Capitulo_IV_Deteccion_Fraude_ML.ipynb)

Prueba de concepto de la tesis de grado del programa de **Tecnólogo en Seguridad Informática**, línea de investigación **ciberseguridad e inteligencia artificial** (sector financiero).

**Autores:** [nombres del equipo] · **Institución:** [universidad] · **Asesor:** [nombre]

## Objetivo

Diseñar un modelo de Machine Learning capaz de detectar transacciones anómalas asociadas al fraude con tarjetas, comparando algoritmos supervisados y no supervisados bajo desbalance extremo de clases, y explicando las decisiones del modelo con SHAP.

## Datos

Conjunto público *Credit Card Fraud Detection* (Machine Learning Group de la ULB y Worldline), disponible en [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) y en OpenML (id 1597).

- 284,807 transacciones, 492 fraudes (0.1727 %).
- Variables V1 a V28 (anonimizadas con PCA) y `Amount`. La versión de OpenML no incluye `Time`.
- El notebook descarga el dataset automáticamente desde OpenML; si existe un `creditcard.csv` local, usa ese archivo. **El CSV no se incluye en este repositorio.**

## Metodología

1. Exploración de datos (EDA): 0 nulos, 9,144 duplicados eliminados.
2. División estratificada 70/30 (entrenamiento: 192,964 filas y 331 fraudes; prueba: 82,699 filas y 142 fraudes).
3. Escalado de `Amount` con `RobustScaler`, ajustado solo con el entrenamiento.
4. Balanceo solo sobre el entrenamiento: ponderación de clases y SMOTE.
5. Modelos: Regresión Logística, Random Forest, XGBoost e Isolation Forest (no supervisado).
6. Optimización de XGBoost con búsqueda aleatoria (validación cruzada de 3 particiones, métrica AUC-PR) y ajuste del umbral sin usar el conjunto de prueba.
7. Evaluación con precisión, recall, F1-score, AUC-ROC y AUC-PR; validación cruzada de 5 particiones.
8. Explicabilidad con SHAP y prueba de concepto de puntuación de transacciones nuevas.

## Resultados (conjunto de prueba: 82,699 transacciones, 142 fraudes)

| Modelo | Precisión | Recall | F1 | AUC-ROC | AUC-PR |
|---|---|---|---|---|---|
| XGBoost (pesos) | 0.8750 | 0.7887 | 0.8296 | 0.9721 | 0.8309 |
| Random Forest (pesos) | 0.9286 | 0.7324 | 0.8189 | 0.9512 | 0.8198 |
| XGBoost optimizado (umbral 0.5) | 0.8296 | 0.7887 | 0.8087 | 0.9707 | 0.8077 |
| XGBoost optimizado + umbral ajustado (0.968) | 0.9286 | 0.7324 | 0.8189 | 0.9707 | 0.8077 |
| XGBoost + SMOTE | 0.6494 | 0.7958 | 0.7152 | 0.9617 | 0.7919 |
| Regresión Logística + SMOTE | 0.0586 | 0.8944 | 0.1101 | 0.9681 | 0.6811 |
| Regresión Logística (pesos) | 0.0642 | 0.9014 | 0.1199 | 0.9726 | 0.6772 |
| Isolation Forest (no supervisado) | 0.2029 | 0.1972 | 0.2000 | 0.9458 | 0.1151 |

El mejor modelo por F1-score fue **XGBoost con ponderación de clases**: detectó 112 de 142 fraudes y generó 16 falsas alarmas entre 82,557 transacciones legítimas. Validación cruzada (AUC-PR medio): Regresión Logística 0.730, Random Forest 0.838, XGBoost optimizado 0.847.

> Con solo 142 fraudes en la prueba, las diferencias entre los modelos de ensamble son pequeñas y no concluyentes.

## Cómo reproducirlo

1. Haz clic en el botón **Abrir en Colab** de arriba.
2. Ejecuta **Entorno de ejecución > Ejecutar todo** (tarda unos 15 a 30 minutos).
3. Las figuras y tablas se guardan en la carpeta `evidencias/` del entorno de Colab; descárgalas desde el panel de archivos.

Para ejecutarlo en local: `pip install -r requirements.txt` y abre el notebook con Jupyter.

## Estructura

```
├── notebooks/
│   └── Capitulo_IV_Deteccion_Fraude_ML.ipynb   # Experimento completo
├── evidencias/                                 # Figuras y tablas de resultados
├── requirements.txt
└── README.md
```

## Limitaciones

- Los datos son públicos, europeos, de 2013 y con variables anonimizadas; no provienen de entidades financieras dominicanas.
- Es una prueba de concepto, no un sistema listo para producción.
- La prueba contiene pocos fraudes, por lo que no se realizó una prueba estadística formal entre modelos.

## Referencias principales

- Machine Learning Group, ULB y Worldline. *Credit Card Fraud Detection* (Kaggle).
- Niu, X., Wang, L., & Yang, X. (2019). *A comparison study of credit card fraud detection: Supervised versus unsupervised*. arXiv:1904.10604.
- Popova, I., & Gardi, H. A. A. (2025). *Credit card fraud detection*. arXiv:2509.15044.
- Superintendencia de Bancos de la República Dominicana. *Informes de riesgo operacional 2023, 2024 y 2025*.

## Uso

Proyecto académico. Los resultados son de carácter experimental.
