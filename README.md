# Predicción de la satisfacción de pasajeros de una aerolínea

Proyecto final de Ciencia de Datos: notebook integral de clasificación binaria, desde la carga de datos hasta las conclusiones de negocio.

**Autora:** Egle Martinelli

## Problema

Una aerolínea quiere saber qué pasajeros quedan satisfechos y cuáles no (neutrales o insatisfechos), y qué factores del servicio influyen más, para priorizar mejoras.

- **Tipo de problema:** clasificación binaria supervisada.
- **Clase 1:** pasajero satisfecho. **Clase 0:** neutral o insatisfecho.
- **Hipótesis de negocio:** los pasajeros de la clase 0 se interpretan como clientes en riesgo de no volver a elegir la aerolínea. El dataset mide satisfacción, no abandono.

## Datos

- **Fuente:** [Airline Passenger Satisfaction (Kaggle)](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction), archivo `train.csv`.
- **Tamaño:** 103.904 pasajeros y 24 columnas (datos demográficos, tipo de viaje, clase, distancia, demoras y 14 valoraciones de servicio en escala de 1 a 5).
- El notebook carga el archivo desde este repositorio, por lo que no requiere descargas manuales.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Proyecto_final_Satisfaccion_Aerolinea.ipynb` | Notebook con todo el análisis |
| `train.csv` | Dataset utilizado |
| `README.md` | Este documento |

## Estructura del notebook

1. **Definición del problema y carga de datos:** contexto, objetivo, fuente y diccionario de variables.
2. **Limpieza y EDA:** diagnóstico de nulos, duplicados y ceros ("no aplica"), y 7 gráficos interpretados (balance del target, edad, clase y tipo de viaje, tipo de cliente, outliers, valoración por servicio y correlaciones).
3. **Preprocesamiento:** selección de variables, codificación (ordinal y One-Hot), partición 80/20 estratificada, imputación y escalado calculados solo con entrenamiento para evitar fuga de datos.
4. **Modelado y evaluación:** Regresión Logística (modelo base) y Random Forest con `GridSearchCV`, comparados con Accuracy, Precision, Recall, F1, AUC, matriz de confusión y curva ROC. Incluye importancia de variables y una verificación de la selección de variables.
5. **Conclusiones y recomendaciones:** hallazgos, acciones para el negocio y limitaciones.

## Resultados principales (conjunto de prueba)

| Modelo | Accuracy | Precision | Recall | F1-Score | AUC |
|---|---|---|---|---|---|
| Regresión Logística | 0,8848 | 0,8673 | 0,8669 | 0,8671 | 0,9523 |
| Random Forest | 0,9576 | 0,9665 | 0,9345 | 0,9502 | 0,9925 |

- El **Random Forest** fue superior en todas las métricas. Detecta al 97,5 % de los pasajeros no satisfechos, frente al 89,9 % de la Regresión Logística.
- **Variables más influyentes:** embarque online, wifi a bordo, tipo de viaje y clase.
- **Perfil del pasajero:** en viajes personales la satisfacción es baja en las tres clases (8,7 % a 12,2 %), y los clientes leales están satisfechos con más frecuencia que los desleales (47,7 % frente a 23,7 %).
- Las demoras y la ubicación del gate casi no se asocian con la satisfacción en estos datos.

## Limitaciones

- Las valoraciones de servicio y la satisfacción se recogen en la misma encuesta, por lo que el modelo no funciona como alerta previa a ella.
- Satisfacción no es abandono: "cliente en riesgo" es una interpretación.
- Los resultados describen asociaciones, no causalidad.
- La fuente no especifica la aerolínea, el período ni el criterio de "cliente leal"; la distancia de vuelo se asume en millas.

## Cómo ejecutarlo

**Ejecución:** el notebook se lee directamente en GitHub (con todas las salidas guardadas). Para ejecutarlo en una computadora local:

```bash
git clone https://github.com/egle06/proyecto-final-satisfaccion-aerolinea.git
cd proyecto-final-satisfaccion-aerolinea
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Proyecto_final_Satisfaccion_Aerolinea.ipynb
```

## Tecnologías

Python, pandas, NumPy, matplotlib, seaborn y scikit-learn.
