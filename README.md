# 🚕 Análisis de Preferencias de Pasajeros e Impacto del Clima en Viajes
### Zuber — Chicago, Illinois

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## 📋 Descripción del proyecto

Análisis de datos para **Zuber**, una nueva empresa de viajes compartidos lanzada en Chicago. El objetivo fue identificar patrones en el comportamiento de los pasajeros, comparar el desempeño de los competidores en el mercado y evaluar el impacto de las condiciones climáticas en la duración de los viajes.

El proyecto combina análisis exploratorio de datos con una prueba de hipótesis estadística para responder preguntas de negocio concretas.

---

## 🎯 Preguntas clave

- ¿Qué empresas de taxis dominan el mercado de Chicago y por qué?
- ¿En qué barrios se concentra la mayor demanda de viajes?
- ¿Afectan las condiciones climáticas (lluvia) la duración de los viajes?

---

## 🗂️ Estructura del análisis

### Paso 4 — Análisis Exploratorio de Datos (EDA)
1. Carga e inspección de los datasets (`project_sql_result_01.csv`, `project_sql_result_04.csv`)
2. Validación de tipos de datos
3. Identificación de los 10 principales barrios por finalizaciones de viaje
4. Visualización: Top 10 empresas de taxis y Top 10 barrios

### Paso 5 — Prueba de Hipótesis
1. Carga del dataset de viajes con condiciones climáticas (`project_sql_result_07.csv`)
2. Definición de hipótesis nula y alternativa
3. Ejecución de prueba t de Student para muestras independientes
4. Conclusiones e interpretación del valor p

---

## 🔧 Herramientas utilizadas

| Herramienta | Uso |
|---|---|
| Python | Lenguaje principal del análisis |
| Pandas | Manipulación y limpieza de datos |
| Matplotlib / Seaborn | Visualización de datos |
| SciPy (stats) | Prueba t de Student |
| SQL | Consultas previas para obtener los datasets |

---

## 📊 Visualizaciones

### Gráfico 1 — Top 10 empresas de taxis por número de viajes
![Top 10 Empresas](https://dataanalystwil.github.io/Top%2010%20Empresas%20Viajes.png)

### Gráfico 2 — Top 10 barrios por promedio de finalizaciones
![Top 10 Barrios](https://dataanalystwil.github.io/Top%2010%20Barrios%20Chicago.png)

---

## 💡 Conclusiones principales

### Mercado de empresas
- **Flash Cab** domina el mercado con el doble de viajes que su competidor más cercano (Taxi Affiliation Services)
- La concentración del mercado en pocas empresas indica barreras de entrada altas para nuevos competidores

### Demanda geográfica
- La demanda se concentra en **The Loop, River North y Streeterville** — zonas de trabajo, hoteles y turismo
- El éxito de una empresa de transporte en Chicago depende de su presencia en barrios del centro y zonas comerciales

### Impacto del clima
- **Se rechaza la hipótesis nula** — el valor p obtenido es significativamente menor a 0.05
- El clima sí afecta la duración de los viajes: los sábados lluviosos los viajes desde The Loop al Aeropuerto O'Hare son estadísticamente más largos
- El clima afecta el tráfico, reduce la velocidad promedio y aumenta la demanda simultánea de servicios

---

## 📁 Archivos del repositorio

| Archivo | Descripción |
|---|---|
| `zuber_chicago_analisis.ipynb` | Notebook completo del análisis |
| `README.md` | Documentación del proyecto |

---

## 🔗 Enlaces

[![Portafolio](https://img.shields.io/badge/Ver_Portafolio-0d1b2a?style=for-the-badge&logo=github&logoColor=white)](https://dataanalystwil.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wilma-cruz-74279822)

---

*Proyecto desarrollado como parte del programa de certificación en Análisis de Datos — TripleTen*
