# Análisis y Predicción de la Pérdida de Clientes en el Gimnasio Model Fitness


## Descripción del Proyecto
Este proyecto de ciencia de datos tiene como objetivo principal abordar el problema de la **pérdida de clientes (churn)** en la cadena de gimnasios Model Fitness. La tarea principal consistió en **predecir la probabilidad de que un cliente abandone la empresa** y en identificar las características de los **usuarios más propensos a irse**. El análisis busca proporcionar a la gerencia una estrategia de retención de clientes basada en datos concretos.

## Objetivos del Análisis
* **Predecir la pérdida de clientes:** Construir un modelo de clasificación binaria para predecir si un cliente cancelará su membresía en el próximo mes.
* **Segmentar a los clientes:** Identificar y describir las características de los grupos de clientes más destacados (clústeres).
* **Analizar factores clave:** Determinar qué variables impactan más en la decisión de un cliente de irse.
* **Elaborar recomendaciones:** Proponer una estrategia de retención basada en los hallazgos para mejorar la atención al cliente y reducir la rotación.

## Herramientas y Metodología
-   **Lenguaje:** Python
-   **Librerías de Python:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`
-   **Técnicas de Análisis:**
    -   **Análisis Exploratorio de Datos (EDA):** Detección de valores atípicos y análisis de distribuciones.
    -   **Modelado Predictivo:** Regresión Logística y Bosque Aleatorio para clasificación binaria.
    -   **Clustering:** Algoritmo K-means para segmentación de usuarios.
    -   **Análisis Estadístico:** Matriz de correlación y análisis de varianza.

## Fases del Proyecto

### 1. Análisis Exploratorio de Datos (EDA)
* Se realizó un análisis inicial del dataset para comprender la distribución de las características.
* Se compararon los valores promedio y las distribuciones de las variables para los grupos de clientes que se quedaron (churn = 0) y los que se fueron (churn = 1), identificando diferencias significativas.
* Se construyó una matriz de correlación para visualizar la relación entre las características, lo cual sirvió de base para la selección de variables en el modelo predictivo.

### 2. Construcción del Modelo de Predicción de Abandono
* Los datos fueron divididos en conjuntos de entrenamiento y validación.
* Se entrenaron dos modelos de clasificación: Regresión Logística y Bosque Aleatorio.
* Se evaluó el rendimiento de ambos modelos utilizando métricas clave como **exactitud, precisión y recall** en el conjunto de validación, lo que permitió seleccionar el modelo de mejor desempeño.

### 3. Creación de Clústeres de Usuarios
* Se estandarizaron los datos para asegurar la correcta ejecución del algoritmo de clustering.
* Se utilizó el algoritmo **K-means** para segmentar a los clientes en clústeres, basándose en el dendrograma para determinar el número óptimo de grupos.
* Se analizaron los valores promedio de las características de cada clúster para construir "retratos de usuario" que describen los perfiles típicos de cada segmento.
* Se calculó la tasa de pérdida para cada clúster, identificando los grupos más propensos a la cancelación y los más leales.

## Conclusiones y Recomendaciones de Negocio

* **Factores Clave de Abandono:** La frecuencia de visitas semanales y el tiempo de vida (Lifetime) del cliente son los factores más predictivos de la cancelación.
* **Grupos de Riesgo:** El clúster X, compuesto por usuarios nuevos con membresías de corto plazo, muestra la mayor propensión a la cancelación.
* **Estrategia de Retención:** Implementar un plan de seguimiento para nuevos clientes, ofreciendo sesiones de orientación personalizadas y promociones en las primeras semanas para aumentar su frecuencia de visita.
* **Oportunidades de Venta:** Los clientes con un mayor Lifetime son más propensos a gastar en servicios adicionales; podrían ser un grupo objetivo para productos premium.

---
**Desarrollado por:** Johjan Danilo Mendivelso Espinosa
**Perfil de LinkedIn:** https://www.linkedin.com/in/johjan-espinosa/
