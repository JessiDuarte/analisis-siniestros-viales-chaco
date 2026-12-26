# Análisis de siniestros viales con participación de motocicletas en Chaco

## Descripción

Proyecto de análisis de datos y aprendizaje automático orientado al estudio de siniestros viales con participación de motocicletas en la provincia del Chaco.

El objetivo es identificar patrones históricos por departamento y franja horaria, y explorar modelos predictivos que permitan reconocer combinaciones con posible alta concentración de siniestros en el año siguiente.

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Tipo de aprendizaje automático

Se utiliza **aprendizaje automático supervisado**, mediante un problema de clasificación binaria.

A partir de datos históricos, los modelos buscan identificar combinaciones de departamento y franja horaria que podrían presentar una alta concentración de siniestros en el año siguiente.

La variable objetivo indica si la cantidad de siniestros alcanza o supera un umbral definido a partir de los datos de entrenamiento.

## Proceso de trabajo

1. Carga y validación de datos.
2. Filtrado de registros correspondientes a Chaco y motocicletas.
3. Limpieza y preparación de datos.
4. Construcción de un panel por departamento, año y franja horaria.
5. Definición de la variable objetivo para el año siguiente.
6. Separación de datos de entrenamiento y prueba respetando el orden temporal.
7. Entrenamiento y comparación de modelos.
8. Evaluación e interpretación de resultados.

## Modelos utilizados

- Dummy Classifier como modelo de referencia.
- Regresión Logística.
- K-Nearest Neighbors (KNN).
- Regla tradicional basada en el promedio histórico.

## Datos

El proyecto utiliza el conjunto de datos `SAT-MV-BU.csv`.


## Alcance del proyecto

El análisis busca identificar patrones y posibles zonas y franjas horarias de mayor concentración de siniestros con participación de motocicletas. No pretende predecir accidentes individuales ni establecer relaciones de causalidad.

