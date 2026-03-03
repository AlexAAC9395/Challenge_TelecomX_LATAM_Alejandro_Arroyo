# Challenge_TelecomX_LATAM_Alejandro_Arroyo
# 📊 Análisis de Evasión de Clientes (Churn) - TelecomX

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.5%2B-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-yellow)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-red)

## 📋 Descripción del Proyecto

Este proyecto realiza un análisis exhaustivo de la evasión de clientes (churn) para la empresa TelecomX, una compañía de telecomunicaciones. El objetivo es identificar los factores clave que influyen en la decisión de los clientes de cancelar el servicio y proporcionar recomendaciones estratégicas basadas en datos para reducir la tasa de evasión.

### 🎯 Objetivos Principales

- Analizar la tasa actual de evasión de clientes
- Identificar perfiles de clientes con mayor probabilidad de churn
- Determinar variables críticas asociadas a la cancelación
- Proporcionar insights accionables para retención de clientes
- Desarrollar visualizaciones que faciliten la interpretación de resultados

## 🚀 Características

- **Carga automática de datos** desde API/JSON
- **Limpieza y preprocesamiento** de datos
- **Análisis exploratorio** completo con visualizaciones
- **Estudio de variables categóricas** vs churn
- **Análisis de variables numéricas** y su correlación
- **Matriz de correlación** para identificar factores clave
- **Generación de informes** automáticos
- **Recomendaciones estratégicas** basadas en datos

## 📁 Estructura del Proyecto


## 🔧 Instalación y Configuración

### Prerrequisitos

- Python 3.8 o superior
- pip (gestor de paquetes de Python)
- Google Colab o Jupyter Notebook

# Instalar dependencias
pip install pandas numpy matplotlib seaborn jupyter

pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.5.0
seaborn>=0.12.0
jupyter>=1.0.0

💻 Uso del Proyecto
En Google Colab (Recomendado)
Abre Google Colab

Sube el notebook TelecomX_Analysis.ipynb

Ejecuta las celdas en orden secuencial

Los resultados se mostrarán directamente en el notebook

En Jupyter Notebook Local

# Iniciar Jupyter Notebook
jupyter notebook

# Abrir el archivo TelecomX_Analysis.ipynb
# Ejecutar todas las celdas

Ejecucion Rapida

# Ejemplo mínimo para cargar y analizar datos
import pandas as pd

# Cargar datos
url = "https://raw.githubusercontent.com/alura-cursos/challenge2-data-science-LATAM/refs/heads/main/TelecomX_Data.json"
df = pd.read_json(url)

# Ver primeras filas
print(df.head())

📊 Funcionalidades Principales
1. Carga de Datos
2. # Carga automática desde API
df = pd.read_json("URL_DATOS")

2. Limpieza de Datos
Detección y manejo de valores nulos

Identificación de columnas con diccionarios

Conversión de tipos de datos

Eliminación de duplicados

3. Análisis Exploratorio
Estadísticas descriptivas

Visualizaciones de distribución

Análisis de churn por categorías

Correlaciones entre variables

4. Generación de Insights
Identificación de perfiles de riesgo

Factores más correlacionados con churn

Recomendaciones estratégicas

📈 Visualizaciones Incluidas
El proyecto genera automáticamente:

Gráficos de barras para distribuciones categóricas

Histogramas para variables numéricas

Boxplots comparativos por estado de churn

Matrices de correlación con heatmaps

Gráficos de pastel para proporciones

Pairplots para relaciones multivariables

🔍 Ejemplos de Resultados
Tasa de Evasión Detectada
📊 MÉTRICAS CLAVE DE EVASIÓN:
   • Tasa de evasión (Churn Rate): 27.3%
   • Clientes en riesgo: 273
   • Clientes activos: 727

   Factores de Mayor Correlación
   🎯 VARIABLES CON MAYOR CORRELACIÓN:
   • Tiempo_Contrato: -0.42 (negativa)
   • Monto_Mensual: 0.38 (positiva)
   • Reclamos: 0.35 (positiva)
   
   🛠️ Solución de Problemas Comunes
   Error: "unhashable type: 'dict'"
Este error ocurre cuando hay columnas con diccionarios. Solución:
# Identificar columnas problemáticas
columnas_dict = [col for col in df.columns if isinstance(df[col].iloc[0], dict)]
# Excluir estas columnas del análisis
df_analisis = df[[col for col in df.columns if col not in columnas_dict]]

Error de memoria con datasets grandes
# Cargar en chunks si es necesario
chunks = pd.read_json('datos.json', lines=True, chunksize=1000)
df = pd.concat(chunks)

📝 Estructura del Informe Generado
El informe automático incluye:

Introducción: Contexto y objetivos del análisis

Limpieza de Datos: Procesos realizados

Análisis Exploratorio: Hallazgos y visualizaciones

Conclusiones: Insights principales

Recomendaciones: Estrategias de retención

Métricas de Éxito: KPIs a monitorear

🤝 Contribuciones
Las contribuciones son bienvenidas. Por favor:

Fork el proyecto

Crea una rama (git checkout -b feature/NuevaCaracteristica)

Commit cambios (git commit -m 'Agrega nueva característica')

Push a la rama (git push origin feature/NuevaCaracteristica)

Abre un Pull Request

📄 Licencia
Este proyecto está bajo la Licencia MIT - ver el archivo LICENSE para más detalles.

✨ Autores
Mucio Alejandro Arroyo Cabrera - Análisis y Desarrollo - @Alex Arroyo

🙏 Agradecimientos
Alura Latam por el desafío y los datos proporcionados

Comunidad de data science por las herramientas y recursos
