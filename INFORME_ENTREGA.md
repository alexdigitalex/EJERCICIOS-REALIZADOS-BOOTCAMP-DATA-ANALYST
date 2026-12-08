# Informe de Entrega · Proyecto 02 (`mtcars` — EDA Univariante)

## 1. Objetivo, unidad de observación y alcance
* **Objetivo:** realizar un análisis exploratorio de datos (EDA) univariante sobre el conjunto `mtcars` (`datos.csv` local) para comprender la estructura, calidad, escalas NOIR, distribución y límites de interpretación de sus variables.
* **Unidad de observación:** cada fila representa un modelo/ficha de vehículo (`32` observaciones en total).
* **Alcance:** análisis estrictamente univariante y descriptivo (sin inferencia causal, modelos predictivos ni contrastes estadísticos complejos).

## 2. Calidad de datos y clasificación NOIR
* Se revisaron estructura, tipos de datos, valores faltantes y posibles duplicados/singularidades en el CSV local.
* Las variables se clasificaron según su significado en escalas **NOIR** (distinguiendo códigos numéricos nominales como `am` de magnitudes físicas en escala de razón como `mpg` y `wt`).

## 3. Resultados univariantes clave
* **Transmisión (`am`):** distribución de frecuencias absolutas y porcentajes entre transmisión automática (`0`) y manual (`1`) sobre los 32 vehículos.
* **Rendimiento (`mpg`, millas/galón US):** media de **20,09**, mediana de **19,20**, mínimo **10,40**, máximo **33,90**, desviación típica **6,03** e `IQR` **7,38** (`Q1 = 15,42`, `Q3 = 22,80`).
* **Peso (`wt`, miles de libras):** media de **3,22**, mediana de **3,33**, mínimo **1,51**, máximo **5,42**, desviación típica **0,98** e `IQR` **1,03** (`Q1 = 2,58`, `Q3 = 3,61`).

## 4. Visualizaciones
* Gráfico de barras para `am` (recuento de vehículos por tipo de transmisión).
* Histograma para `mpg` (distribución en millas por galón US).
* Diagrama de caja y bigotes para `wt` (mediana, `IQR` y valores extremos en miles de libras).

## 5. Limitaciones y recomendación prudente
* Muestra histórica de 32 modelos en unidades US; no representa el parque actual ni permite conclusiones causales.
* Recomendación: usar los hallazgos como base descriptiva inicial y recabar datos recientes y contextualizados antes de tomar decisiones operativas o de flota.

## 6. Reproducibilidad y control de versiones
* Notebook ejecutable de principio a fin y commits progresivos en Git/GitHub reflejando el avance por hitos.
