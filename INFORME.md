📊 Análisis de Churn — TelecomX

Este proyecto analiza la cancelación de clientes (churn) en la compañía de telecomunicaciones TelecomX. Se exploran patrones de comportamiento y variables que influyen en la permanencia o abandono de los clientes, con el objetivo de generar insights accionables para mejorar la retención.

1. Introducción

El churn representa la pérdida de clientes y es crítico para la planificación estratégica.
El dataset contiene 7.267 filas × 21 columnas, con información de clientes, servicios contratados, tipo de contrato y facturación.
Todos los registros están completos (0 nulos) y no existen duplicados exactos.

Columnas clave:

Cliente: customerID, gender, SeniorCitizen, Partner, Dependents

Servicios: PhoneService, MultipleLines, InternetService, OnlineSecurity, TechSupport, StreamingTV, StreamingMovies, etc.

Contrato y facturación: Contract, PaymentMethod, MonthlyCharges, TotalCharges

2. Limpieza y Transformación de Datos

Se limpiaron customerID y columnas de tipo Yes/No → 1/0

TotalCharges convertido a numérico

Creada nueva columna Cuentas_Diarias = MonthlyCharges / 30

Se eliminaron duplicados exactos: 0 filas

Nulos restantes: 0

Además, se creó Servicios_Activos, contando la cantidad de servicios contratados por cada cliente.

3. Análisis Exploratorio de Datos (EDA)
Distribución general de churn

Churn = 1: ~2.000 clientes

Churn = 0: ~5.000 clientes

Variables categóricas más asociadas a churn
Variable	Observación
gender	Femenino: 0.25; Masculino: 0.20
Partner	Sin pareja: 0.33; Con pareja: 0.20
Dependents	Sin dependientes: 0.30; Con dependientes: 0.15
PhoneService	Sí: 0.25; No: 0.20
MultipleLines	Sí: 0.25; No: 0.23; No phone service: 0.23
InternetService	Fiber: 0.40; DSL: 0.20; No: 0.10

Insight: clientes con fibra óptica o sin pareja presentan mayor probabilidad de churn, mientras que tener dependientes o servicios básicos reduce el riesgo.

Variables numéricas relevantes
Variable	Rango	Mediana churn=0	Mediana churn=1
tenure	0–70	35	10
MonthlyCharges	20–120	70	80
Cuentas_Diarias	0.5–4	2.3	2.8
Servicios_Activos	0–7	3	4

Insight: clientes que abandonan tienen menor antigüedad (tenure), facturación mensual y número de cuentas diarias más altas, y suelen contratar más servicios.

Correlación con churn
Variable	Correlación
tenure	-0.3441
Cuentas_Diarias	0.1899
MonthlyCharges	0.1899
SeniorCitizen	0.1467
Servicios_Activos	0.19

Insight: la antigüedad reduce la probabilidad de churn, mientras que mayor facturación y más servicios incrementan ligeramente el riesgo.

4. Conclusiones e Insights

Clientes con baja antigüedad, sin pareja, sin dependientes y con contrato de fibra óptica presentan mayor riesgo de churn.

Facturación mensual alta y mayor cantidad de servicios activos se asocian a churn moderadamente mayor.

Clientes más antiguos son más leales.

Variables clave para modelar churn: tenure, Cuentas_Diarias, Servicios_Activos, MonthlyCharges, Partner, Dependents.

5. Recomendaciones

Fidelización de clientes jóvenes: enfocarse en contratos mes a mes y clientes con fibra.

Intervención temprana: monitorear clientes con alta facturación y múltiples servicios para detectar señales de abandono.

Mejorar la experiencia de servicio: soporte técnico, facturación y servicios de valor agregado para reducir la pérdida de clientes.