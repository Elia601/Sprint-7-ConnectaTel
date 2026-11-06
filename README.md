# 📊 ConnectaTel – Análisis de Clientes y Comportamiento de Uso

## Descripción del proyecto
Este proyecto analiza el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones con presencia en Latinoamérica, utilizando información registrada hasta el año 2024.

El objetivo principal es explorar, limpiar y analizar los datos de clientes y consumo para identificar patrones de uso, problemas de calidad de datos, comportamientos atípicos y segmentos de clientes, con el propósito de generar insights que apoyen la toma de decisiones comerciales.

El análisis integra información de planes contratados, características de los usuarios y uso real de los servicios de llamadas y mensajes.

## 🎯 Objetivos
- Explorar la estructura y calidad de los datos.
- Identificar valores nulos, sentinels y datos inconsistentes.
- Detectar y tratar fechas fuera del periodo de análisis.
- Construir métricas de consumo por cliente.
- Analizar la distribución de llamadas y mensajes.
- Identificar y evaluar valores atípicos (outliers).
- Segmentar clientes según su nivel de uso y edad.
- Comparar el comportamiento de los clientes de los planes Básico y Premium.
- Identificar oportunidades comerciales para mejorar la oferta de planes.
- Generar recomendaciones orientadas a retención y segmentación de clientes.

## 📦 Datos utilizados
El proyecto utiliza tres datasets principales, que ya vienen en el entorno de trabajo y se leen así en el notebook:

| Dataset | Descripción |
| --- | --- |
| `/datasets/plans.csv` | Información de los planes disponibles, incluyendo precio mensual, minutos, mensajes, GB y costos adicionales. |
| `/datasets/users_latam.csv` | Información de los clientes: edad, ciudad, fecha de registro, plan contratado y fecha de churn. |
| `/datasets/usage.csv` | Registro del uso de los servicios: llamadas y mensajes, fechas, duración y longitud de mensajes. |

**Principales dimensiones**
- Plans: 2 planes y 8 variables.
- Users: 4,000 clientes y 8 variables.
- Usage: 40,000 registros y 6 variables.

> Estos datasets no están subidos a este repositorio porque ya vienen en la carpeta `/datasets/` del entorno de trabajo. Solo tienes que abrir el notebook y correrlo.

## 🛠️ Tecnologías y herramientas
- Python
- Pandas – Manipulación y transformación de datos.
- NumPy – Operaciones y segmentación.
- Matplotlib – Visualización.
- Seaborn – Visualización estadística.
- Jupyter Notebook / Google Colab – Desarrollo y documentación del análisis.
- GitHub – Control de versiones y presentación del proyecto.

## 🔍 Proceso de análisis

### 1. Exploración de datos
Se cargaron los tres datasets y se revisaron dimensiones, columnas, tipos de datos, valores nulos, valores únicos, estadísticas descriptivas y posibles inconsistencias.

### 2. Calidad y limpieza de datos
Entre los principales hallazgos:
- `age` contenía el sentinel -999.
- `city` contenía valores nulos y el sentinel "?".
- `churn_date` presentaba un alto porcentaje de valores nulos debido a clientes que permanecían activos.
- `usage.date` contenía registros sin fecha válida.
- `users.reg_date` contenía 40 registros con año 2026, fuera del periodo de análisis.
- `duration` y `length` presentaban valores nulos estructurales dependiendo del tipo de servicio.

Los nulos de `duration` y `length` no fueron imputados, ya que corresponden al comportamiento esperado: las llamadas tienen duración, mientras que los mensajes tienen longitud.

### 3. Construcción del perfil de cliente
Se creó una tabla de perfil por usuario integrando `users` con las métricas agregadas de `usage`.

Para cada cliente se calcularon:
- `cant_mensajes`
- `cant_llamadas`
- `cant_minutos_llamada`

### 4. Segmentación de clientes

**Segmentación por nivel de uso**
- **Bajo uso:** Menos de 5 llamadas y menos de 5 mensajes
- **Uso medio:** Menos de 10 llamadas y menos de 10 mensajes
- **Alto uso:** Resto de los usuarios

**Segmentación por edad**
- **Joven:** Menores de 30 años
- **Adulto:** Menores de 60 años
- **Adulto mayor:** 60 años o más

## 💡 Principales hallazgos

**Distribución de planes**
- 64.9% Básico
- 35.1% Premium
Esto representa una oportunidad para analizar qué usuarios del plan Básico presentan patrones de consumo que podrían justificar una migración hacia Premium.

**Comportamiento de llamadas y mensajes**
La mayoría de los clientes presenta un consumo moderado: aproximadamente 3 a 8 mensajes y aproximadamente 2 a 7 llamadas. No se observa una separación contundente entre Básico y Premium únicamente por cantidad de llamadas o mensajes.

**Minutos de llamadas**
La mediana se encuentra alrededor de 19.78 minutos, mientras que algunos usuarios alcanzan aproximadamente 155.69 minutos. Estos usuarios representan un segmento de especial interés por su elevado nivel de consumo.

**Outliers**
Los valores extremos identificados no deben eliminarse automáticamente: mensajes hasta 17, llamadas hasta 15, minutos hasta aproximadamente 155.69 minutos. Fueron considerados comportamientos válidos de clientes intensivos y potencialmente valiosos, por lo que se conservaron.

## 📈 Insights de negocio
La edad por sí sola no parece determinar la elección del plan. Tanto Básico como Premium están presentes en los diferentes grupos de edad.

En cambio, el comportamiento de consumo ofrece señales más útiles. Los clientes con alto nivel de uso, especialmente con elevado consumo de minutos, pueden representar una oportunidad para migración hacia Premium, retención, ofertas personalizadas y diseño de nuevos planes.

## ✅ Recomendaciones
1. **Segmentar por comportamiento:** Utilizar el consumo real como criterio principal, en lugar de depender únicamente de variables demográficas.
2. **Identificar clientes de alto consumo:** Crear campañas específicas para usuarios con elevado consumo de minutos, llamadas o mensajes.
3. **Impulsar la migración a Premium:** Identificar clientes Básico cuyo consumo indique que podrían obtener mayor valor de un plan Premium.
4. **Evaluar un plan intermedio:** La existencia de un grupo importante de usuarios con consumo medio podría justificar un producto intermedio entre Básico y Premium.
5. **Fortalecer la calidad de datos:** Implementar reglas de validación para evitar valores como -999, ? y fechas fuera del periodo de análisis.

## 🎯 Conclusión
El análisis de ConnectaTel demuestra que los datos de consumo pueden utilizarse para comprender mejor el comportamiento de los clientes y detectar oportunidades comerciales. Aunque la mayor parte de la base pertenece al plan Básico, existe un grupo de usuarios con niveles de consumo significativamente superiores que puede representar una oportunidad para migración, retención y personalización.

La segmentación basada en comportamiento de consumo puede proporcionar información más accionable que una segmentación basada únicamente en edad.

## 📁 Estructura del repositorioSprint-7-ConnectaTel/
│
├── notebooks/
│   └── S7_Version_Estudiante_Project_ConnectaTel.ipynb
│
└── README.mdjavascript
## ▶️ Cómo reproducir el análisis
1. Abre `notebooks/S7_Version_Estudiante_Project_ConnectaTel.ipynb` en Google Colab o Jupyter.
2. Asegúrate de que los datasets estén en `/datasets/`.
3. Ejecuta las celdas en orden.

## 👩‍💻 Autora
Elia601 - Proyecto desarrollado como parte del Sprint 7 – Análisis de Datos, aplicando técnicas de exploración, limpieza, análisis estadístico, visualización y segmentación de clientes con Python.
