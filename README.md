# Telecom X — ETL + EDA

## Telecom X - Análisis de Evasión de Clientes
 Has sido contratado como asistente de análisis de datos en Telecom X y formarás parte del proyecto "Churn de Clientes". La empresa enfrenta una alta tasa de cancelaciones y necesita comprender los factores que llevan a la pérdida de clientes. Tu desafío será recopilar, procesar y analizar los datos, utilizando Python y sus principales bibliotecas para extraer información valiosa. A partir de tu análisis, el equipo de Data Science podrá avanzar en modelos predictivos y desarrollar estrategias para reducir la evasión. <br>
 *¿Qué vas a practicar?* <br>
 - ✅ Importar y manipular datos desde una API de manera eficiente. 
 - ✅ Aplicar los conceptos de ETL (Extracción, Transformación y Carga) en la preparación de los datos. 
 - ✅ Crear visualizaciones estratégicas para identificar patrones y tendencias. 
 - ✅ Realizar un Análisis Exploratorio de Datos (EDA) y generar un informe con insights relevantes. 



## 📦 Contenidos
- `TelecomX.ipynb`: Notebook principal con **Extracción → Transformación → Carga y EDA → Informe**.
- `telecomx_clean.csv`: Se genera al ejecutar el notebook (dataset limpio).
- `requirements.txt`: Dependencias mínimas sugeridas.




## ▶️ Cómo ejecutar
1. Abre el notebook en Jupyter o Google Colab.
2. Ejecuta las celdas en orden (arriba → abajo).
3. Los gráficos se generan con **matplotlib** (un gráfico por celda, sin estilos de color específicos).
4. Al final tendrás un CSV limpio exportado como `telecomx_clean.csv`.

## 🔗 Fuente de datos
- JSON público del desafío (GitHub):  
  `https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json`

## 🧹 Transformaciones incluidas
- Trimming/normalización básica de texto en categóricas.
- Mapeo de **Sí/No → 1/0** cuando corresponde.
- Conversión segura de `TotalCharges` (si existe) a numérico.
- Eliminación de duplicados e **imputación simple** de nulos (mediana en numéricas, `'desconocido'` en categóricas).
- Creación de **`Cuentas_Diarias = MonthlyCharges / 30`** detectando la columna mensual de forma flexible.

## 📊 EDA incluido
- Distribución de **churn**.
- Tasa de **churn por variables categóricas** (baja cardinalidad).
- **Boxplots** de numéricas vs churn.
- **Matriz de correlación** de numéricas y top correlaciones con churn.

## 📝 Informe
El notebook incluye una sección de informe con plantillas para las siguientes secciones:

Introducción: contextualiza el análisis y define el objetivo de estudiar el churn.

Limpieza y Transformación de Datos: revisión de nulos, duplicados, normalización de variables y creación de nuevas columnas.

EDA (Análisis Exploratorio de Datos): exploración de distribuciones, tasas de churn por variables categóricas y numéricas, correlaciones y visualizaciones clave.

Conclusiones e Insights: hallazgos principales sobre factores que influyen en el churn.

Recomendaciones: acciones sugeridas para reducir la cancelación de clientes y mejorar la retención.



## ✅ Requisitos
Consulta `requirements.txt`. En Colab viene prácticamente todo preinstalado.
