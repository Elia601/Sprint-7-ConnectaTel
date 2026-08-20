# Sprint-7-ConnectaTel
# 📊 ConnectaTel – Análisis de Clientes y Comportamiento de Uso

##  Descripción del proyecto

Este proyecto analiza el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones con presencia en Latinoamérica, utilizando información registrada hasta el año **2024**.

El objetivo principal es explorar, limpiar y analizar los datos de clientes y consumo para identificar **patrones de uso, problemas de calidad de datos, comportamientos atípicos y segmentos de clientes**, con el propósito de generar insights que apoyen la toma de decisiones comerciales.

El análisis integra información de planes contratados, características de los usuarios y uso real de los servicios de llamadas y mensajes.

---

##  Objetivos

* Explorar la estructura y calidad de los datos.
* Identificar valores nulos, sentinels y datos inconsistentes.
* Detectar y tratar fechas fuera del periodo de análisis.
* Construir métricas de consumo por cliente.
* Analizar la distribución de llamadas y mensajes.
* Identificar y evaluar valores atípicos (outliers).
* Segmentar clientes según su nivel de uso y edad.
* Comparar el comportamiento de los clientes de los planes Básico y Premium.
* Identificar oportunidades comerciales para mejorar la oferta de planes.
* Generar recomendaciones orientadas a retención y segmentación de clientes.

---

##  Datos utilizados

El proyecto utiliza tres datasets principales:

| Dataset           | Descripción                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------- |
| `plans.csv`       | Información de los planes disponibles, incluyendo precio mensual, minutos, mensajes, GB y costos adicionales. |
| `users_latam.csv` | Información de los clientes: edad, ciudad, fecha de registro, plan contratado y fecha de churn.               |
| `usage.csv`       | Registro del uso de los servicios: llamadas y mensajes, fechas, duración y longitud de mensajes.              |

### Principales dimensiones

* **Plans:** 2 planes y 8 variables.
* **Users:** 4,000 clientes y 8 variables.
* **Usage:** 40,000 registros y 6 variables.

---

##  Tecnologías y herramientas

* **Python**
* **Pandas** – Manipulación y transformación de datos.
* **NumPy** – Operaciones y segmentación.
* **Matplotlib** – Visualización.
* **Seaborn** – Visualización estadística.
* **Jupyter Notebook / Google Colab** – Desarrollo y documentación del análisis.
* **GitHub** – Control de versiones y presentación del proyecto.

---

##  Proceso de análisis

El proyecto se desarrolló siguiendo un flujo de trabajo de análisis de datos:

### 1. Exploración de datos

Se cargaron los tres datasets y se revisaron:

* dimensiones;
* columnas;
* tipos de datos;
* valores nulos;
* valores únicos;
* estadísticas descriptivas;
* posibles inconsistencias.

### 2. Calidad y limpieza de datos

Se identificaron diferentes problemas de calidad.

Entre los principales hallazgos:

* `age` contenía el sentinel **-999**.
* `city` contenía valores nulos y el sentinel **"?"**.
* `churn_date` presentaba un alto porcentaje de valores nulos debido a clientes que permanecían activos.
* `usage.date` contenía registros sin fecha válida.
* `users.reg_date` contenía **40 registros con año 2026**, fuera del periodo de análisis.
* `duration` y `length` presentaban valores nulos estructurales dependiendo del tipo de servicio.

Los nulos de `duration` y `length` no fueron imputados, ya que corresponden al comportamiento esperado de los diferentes tipos de registros: las llamadas tienen duración, mientras que los mensajes tienen longitud.

---

##  Construcción del perfil de cliente

Se creó una tabla de perfil por usuario integrando la información de `users` con las métricas agregadas de `usage`.

Para cada cliente se calcularon:

* `cant_mensajes`
* `cant_llamadas`
* `cant_minutos_llamada`

Esto permitió pasar de registros individuales de uso a una perspectiva centrada en el **comportamiento de cada cliente**.

---

##  Segmentación de clientes

Se desarrollaron dos criterios de segmentación.

### Segmentación por nivel de uso

Los clientes fueron clasificados como:

| Segmento      | Criterio                                    |
| ------------- | ------------------------------------------- |
| **Bajo uso**  | Menos de 5 llamadas y menos de 5 mensajes   |
| **Uso medio** | Menos de 10 llamadas y menos de 10 mensajes |
| **Alto uso**  | Resto de los usuarios                       |

### Segmentación por edad

| Segmento         | Criterio           |
| ---------------- | ------------------ |
| **Joven**        | Menores de 30 años |
| **Adulto**       | Menores de 60 años |
| **Adulto mayor** | 60 años o más      |

Estas segmentaciones permiten analizar a los clientes desde una perspectiva demográfica y, principalmente, desde su **comportamiento real de consumo**.

---

##  Principales hallazgos

### Distribución de planes

La base de clientes está compuesta principalmente por usuarios del plan **Básico**:

* **64.9% Básico**
* **35.1% Premium**

Esto representa una oportunidad para analizar qué usuarios del plan Básico presentan patrones de consumo que podrían justificar una migración hacia Premium.

### Comportamiento de llamadas y mensajes

La mayoría de los clientes presenta un consumo moderado:

* aproximadamente **3 a 8 mensajes**;
* aproximadamente **2 a 7 llamadas**.

No se observa una separación contundente entre Básico y Premium únicamente por cantidad de llamadas o mensajes.

### Minutos de llamadas

Los minutos de llamadas presentan una mayor dispersión.

La mediana se encuentra alrededor de **19.78 minutos**, mientras que algunos usuarios alcanzan aproximadamente **155.69 minutos**.

Estos usuarios representan un segmento de especial interés para ConnectaTel debido a su elevado nivel de consumo.

---

##  Outliers

Los valores extremos identificados no deben eliminarse automáticamente.

En particular:

* mensajes: hasta **17**;
* llamadas: hasta **15**;
* minutos de llamadas: hasta aproximadamente **155.69 minutos**.

Los valores extremos de consumo fueron considerados **comportamientos válidos**, ya que pueden representar clientes intensivos y potencialmente valiosos.

Por ello, los outliers se conservaron para evitar perder información relevante para estrategias comerciales y de retención.

---

##  Insights de negocio

El análisis muestra que la **edad por sí sola no parece determinar la elección del plan**. Tanto Básico como Premium están presentes en los diferentes grupos de edad.

En cambio, el comportamiento de consumo ofrece señales más útiles para identificar oportunidades comerciales.

Los clientes con **alto nivel de uso**, especialmente aquellos con un elevado consumo de minutos de llamadas, pueden representar una oportunidad para:

* migración hacia Premium;
* estrategias de retención;
* ofertas personalizadas;
* diseño de nuevos planes;
* identificación de clientes de alto valor.

---

##  Recomendaciones

### 1. Segmentar por comportamiento

Utilizar el consumo real de llamadas y mensajes como criterio principal para personalizar ofertas, en lugar de depender únicamente de variables demográficas.

### 2. Identificar clientes de alto consumo

Crear campañas específicas para usuarios con elevado consumo de minutos, llamadas o mensajes.

### 3. Impulsar la migración a Premium

Identificar clientes Básico cuyo comportamiento de consumo indique que podrían obtener mayor valor de un plan Premium.

### 4. Evaluar un plan intermedio

La existencia de un grupo importante de usuarios con consumo medio podría justificar el análisis de un producto intermedio entre Básico y Premium.

### 5. Fortalecer la calidad de datos

Implementar reglas de validación para evitar valores como `-999`, `?` y fechas fuera del periodo de análisis.

---

##  Conclusión

El análisis de ConnectaTel demuestra que los datos de consumo pueden utilizarse para comprender mejor el comportamiento de los clientes y detectar oportunidades comerciales.

Aunque la mayor parte de la base pertenece al plan Básico, existe un grupo de usuarios con niveles de consumo significativamente superiores que puede representar una oportunidad para **migración de planes, retención y personalización de ofertas**.

Uno de los principales aprendizajes del proyecto es que la segmentación basada en **comportamiento de consumo** puede proporcionar información más accionable que una segmentación basada únicamente en edad.

De esta manera, el análisis permite transformar datos de clientes y uso en **insights orientados a decisiones comerciales**, contribuyendo al diseño de estrategias de crecimiento y retención para ConnectaTel.

---

## Estructura del repositorio

```text
Sprint-7-ConnectaTel/
│
├── notebooks/
│   └── S7_Version_Estudiante_Project_ConnectaTel.ipynb
│
├── README.md
│
└── data/
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
```

---

##  Autor

**Elia601**

Proyecto desarrollado como parte del **Sprint 7 – Análisis de Datos**, aplicando técnicas de exploración, limpieza, análisis estadístico, visualización y segmentación de clientes con Python.
