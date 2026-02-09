# Análisis de Churn de Clientes – Telecomunicaciones

## Descripción general

Este proyecto presenta un **Análisis Exploratorio de Datos (EDA)** sobre un dataset de clientes de telecomunicaciones, con el objetivo de identificar patrones y factores asociados a la **cancelación del servicio (churn)** y transformarlos en **insights accionables de negocio**.

El análisis está diseñado como un **proyecto de portafolio para un rol de Analista de Datos**, con énfasis en limpieza de datos, análisis exploratorio, visualización y conclusiones orientadas a la toma de decisiones.

---

## Objetivo de negocio

* Comprender el comportamiento de churn de los clientes
* Identificar variables clave asociadas a la cancelación del servicio
* Proporcionar insights basados en datos para apoyar **estrategias de retención de clientes**

---

## Dataset

* **Nombre:** Telco Customer Churn Dataset
* **Observaciones:** 7,043 clientes (7,032 después de limpieza)
* **Variables:** 21 columnas

### Tipos de variables

* **Categóricas:** Contract, InternetService, PaymentMethod, Partner, Dependents, SeniorCitizen, PaperlessBilling, entre otras
* **Numéricas:** tenure, MonthlyCharges, TotalCharges
* **Variable objetivo:** Churn (Yes / No)

---

## Estructura del proyecto

```
customer-churn-analysis/
│
├── data/
│   └── telco_churn.csv
│
├── notebooks/
│   └── 01_eda_telco_churn.ipynb
│
├── .gitignore
└── README.md
```

📓 **Notebook principal:** `notebooks/01_eda_telco_churn.ipynb`

---

## Flujo de análisis

### 1. Preparación de datos

* Revisión de estructura y tipos de datos
* Conversión de `TotalCharges` a formato numérico
* Eliminación de registros inválidos o inconsistentes

### 2. Análisis de la variable objetivo (Churn)

* Transformación de Churn a variable binaria
* Análisis de distribución y desbalance de clases

### 3. Análisis de variables numéricas

* Estadísticas descriptivas de tenure, MonthlyCharges y TotalCharges
* Comparación de variables numéricas entre clientes con y sin churn
* Visualización mediante histogramas y boxplots

### 4. Análisis de variables categóricas

Análisis de tasa de churn por:

* Tipo de contrato
* Servicio de internet
* Método de pago
* SeniorCitizen
* Partner y Dependents
* PaperlessBilling

Las tasas de churn se calcularon como el promedio de la variable binaria objetivo y se visualizaron mediante gráficas de barras.

---

## Resultados clave

* Aproximadamente **26.6% de los clientes presentan churn**, lo que indica un problema relevante de retención.
* El churn se concentra principalmente en clientes con **baja antigüedad (tenure)**, especialmente en los primeros meses.
* Los clientes que cancelan el servicio presentan **cargos mensuales más altos**.
* Los **contratos Month-to-month** muestran la mayor tasa de churn, mientras que los contratos de largo plazo reducen significativamente el riesgo.
* El servicio de **Fiber optic** está asociado a una mayor tasa de churn en comparación con DSL.
* El método de pago **Electronic check** presenta la mayor proporción de churn.
* Los clientes **Senior Citizen**, sin Partner y sin Dependents, presentan mayor probabilidad de cancelar el servicio.
* El uso de **Paperless Billing** también se asocia con mayores niveles de churn.

---

## Recomendaciones de negocio

* Implementar **estrategias de retención temprana** enfocadas en los primeros meses del cliente.
* Incentivar la migración de clientes con contratos **Month-to-month** hacia contratos de mayor duración.
* Revisar precios, calidad del servicio y experiencia del cliente en **Fiber optic**.
* Promover métodos de pago automáticos para reducir el churn asociado a **Electronic check**.
* Diseñar campañas específicas para **segmentos de alto riesgo** (clientes senior, sin vínculos familiares).
* Evaluar ofertas iniciales con **cargos mensuales más bajos** para mejorar la retención temprana.

---

## Tecnologías utilizadas

* Python
* Pandas
* Matplotlib
* Jupyter Notebook
* Visual Studio Code

---

## Próximos pasos

* Feature engineering
* Construcción de modelos predictivos de churn
* Evaluación de modelos y métricas de desempeño

---

## Autor Adrian Ville 

Proyecto desarrollado como parte de un **portafolio de Analista de Datos**, enfocado en análisis práctico y toma de decisiones basada en datos.
