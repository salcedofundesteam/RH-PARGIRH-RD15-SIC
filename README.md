# RH-PARGIRH: Modelo Lógico Hidroclimático para la Resiliencia Hídrica en RD

Proyecto desarrollado en el marco del Samsung Innovation Campus - RD15 Grupo 3

## 1\. Visión General del Proyecto

RH-PARGIRH es un modelo analítico diseñado para abordar uno de los desafíos más críticos para la gestión del agua en la República Dominicana: la extrema escasez de datos históricos de caudal de los ríos. Ante la imposibilidad de analizar series de tiempo completas, este proyecto propone una solución innovadora: la construcción de un "Caudal Lógico".

Este "gemelo digital" del comportamiento de los ríos se genera a partir de 74 años de datos climáticos completos (1950-2023), permitiendo, por primera vez, un análisis histórico robusto y continuo del riesgo hídrico (sequía e inundación) para cuencas vitales como el Yaque del Norte y la Ozama-Isabela.


## 2\. Metodología: Un Enfoque de "Caja de Cristal"

A diferencia de los modelos de "caja negra" de Machine Learning, nuestro enfoque se basa en la estadística clásica y la lógica causal para garantizar que cada paso del proceso sea transparente, auditable y esté fundamentado en principios físicos.

La metodología se divide en dos fases científicas:

**Fase de Calibración (Laboratorio: Yaque del Norte)**

  * [cite\_start]Se construye el modelo de "Caudal Lógico" utilizando datos climáticos nacionales. [cite: 28]
  * [cite\_start]Se valida y calibra este modelo comparándolo contra los datos reales (aunque fragmentados) disponibles para el Río Yaque del Norte, asegurando que nuestra simulación se comporte de manera similar a la realidad observada. [cite: 28]

**Fase de Aplicación (Descubrimiento: Ozama-Isabela)**

  * [cite\_start]Una vez calibrado, el modelo se utiliza como un "instrumento" para generar la primera serie de tiempo histórica y plausible para la cuenca Ozama-Isabela, de la cual no se encontraron datos de caudal disponibles. [cite: 28]

### Fórmulas del Modelo

El "Caudal Lógico" es el resultado de un balance hídrico modelado en tres pasos:

  * [cite\_start]**Recarga Acumulada (Efecto Esponja):** Modela la inercia de la cuenca. [cite: 28]
    `Recarga = Media Móvil de 3 meses de la Precipitación (con 1 mes de rezago)`
  * [cite\_start]**Estrés Térmico (Efecto Sol):** Modela la pérdida de agua por evapotranspiración. [cite: 28]
    `Estrés = Temperatura Máxima * Constante de Calibración`
  * [cite\_start]**Caudal Lógico (Balance Final):** [cite: 28]
    `Caudal Lógico = Recarga Acumulada - Estrés Térmico`

-----

## 3\. Fuentes de Datos

  * **Datos Climáticos:** Reanálisis ERA5 (1950-2023), gestionado por el ECMWF. [cite\_start]Proporciona una cobertura completa de variables como precipitación y temperatura para todo el territorio nacional. [cite: 28]
  * **Datos Hidrológicos:** Global Runoff Data Centre (GRDC). [cite\_start]Proporciona los datos de caudal reales, aunque incompletos, utilizados para la calibración del modelo. [cite: 28]
  * [cite\_start]**Datos Geográficos:** Metadatos de las estaciones del GRDC, utilizados para el mapeo y la contextualización de las cuencas. [cite: 28]


## 4\. Cómo Utilizar este Repositorio

**Clonar el Repositorio:**

```
git clone https://github.com/JeremyBourdier/RH-PARGIRH.git
```

**Explorar el Análisis:** El notebook principal (`Jeremy_RD_15_Grupo_3_RH_PARGIHT.ipynb`) contiene todo el proceso de limpieza, análisis exploratorio (EDA), modelado y visualización.

**Datos:**

  * [cite\_start]Los datos crudos se encuentran en la carpeta `/rawdata`. [cite: 28]
  * [cite\_start]Los datos limpios y unificados generados durante el análisis están en `/cleandata`. [cite: 28]



## 5\. Integrantes del Equipo

  * Jeremy Bourdier Estrella
  * Wandrys Ferrand Guzman
  * Johán Manuel Vicente Beroa
  * Randolf Valdimir Martinez Beltre
  * Jesus Alcantara Mejia
