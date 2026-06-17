# 👋 ¡Hola! Soy Jorkaef Jaramillo Lizana

<div align="center">
  <img src="https://img.shields.io/badge/Economics-International-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Data-Analytics-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/7mo-Ciclo-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
</div>

---

## 🧑‍💻 Sobre mí

Estudiante de **Economía Internacional (7mo ciclo)** en la UNMSM, con una fuerte orientación al **análisis de datos**, la **automatización de procesos** y la **inteligencia de negocios**. Combino mi formación en economía con habilidades técnicas en:

- **SQL** (consultas complejas, Window Functions, CTEs, vistas)
- **Power BI** (dashboards interactivos, DAX, modelado de datos)
- **Excel Avanzado** (macros, VBA, tablas dinámicas, Power Query)
- **JavaScript** (Vanilla JS, APIs, desarrollo frontend)
- **Python** (básico, análisis de datos)

Me apasiona usar la tecnología para transformar datos en **insights accionables** que impulsen la toma de decisiones estratégicas.

---

## 📂 Índice de Proyectos

| # | Proyecto | Tecnologías | Estado |
|---|----------|-------------|--------|
| 1 | [Análisis de Aprobación de Préstamos Bancarios](#-proyecto-1-análisis-de-aprobación-de-préstamos-bancarios) | Power BI, DAX, Power Query | ✅ Completado |
| 2 | [Análisis de Datos Globales COVID-19](#-proyecto-2-análisis-de-datos-globales-covid-19) | SQL, Window Functions, CTEs | ✅ Completado |
| 3 | [Bridge Pitch](#-proyecto-3-bridge-pitch) | JavaScript, Vercel, Gemini API | ✅ Completado |

---

## 📊 Proyecto 1: Análisis de Aprobación de Préstamos Bancarios

> *Dashboard interactivo en Power BI para análisis de 45,000 solicitudes de préstamos*

<div align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge" />
</div>

### 📋 Descripción

Dashboard desarrollado en **Power BI** que analiza **45,000 solicitudes de préstamos bancarios** para identificar patrones de aprobación, evaluar factores de riesgo crediticio y comprender el comportamiento de los solicitantes.

Este tablero permite a las instituciones financieras tomar **decisiones basadas en datos** al visualizar indicadores clave de rendimiento y factores de riesgo de manera clara e intuitiva.

### 🎯 Objetivos del Proyecto

- Analizar los patrones de aprobación y rechazo de préstamos
- Comprender el impacto del puntaje crediticio, ingreso y nivel educativo en las decisiones de préstamo
- Identificar segmentos de solicitantes de alto y bajo riesgo
- Proporcionar un resumen ejecutivo para la toma de decisiones

### 📈 Indicadores Clave (KPIs)

| Indicador | Valor |
|---|---|
| 📝 Total de Solicitudes | 45,000 |
| ✅ Préstamos Aprobados | 10,000 |
| ❌ Préstamos Rechazados | 35,000 |
| 📊 Tasa de Aprobación | 22.2% |
| 💰 Monto Total de Préstamos | $431,242,090 |

### 📊 Características del Dashboard

- 🏠 **Préstamos aprobados por propiedad de vivienda** — Gráfico de barras horizontales
- 🍩 **Total de solicitudes por estado del préstamo** — Gráfico de dona
- 📊 **Puntuación de crédito vs aprobación de préstamo** — Gráfico de barras apiladas
- 💵 **Ingreso vs monto del préstamo** — Gráfico de dispersión
- 🎯 **Monto total de préstamos por propósito** — Gráfico de columnas
- 🔍 **Filtros interactivos** — Segmentadores por género y perfil de cliente

### 💡 Hallazgos Clave

1. **La tasa de aprobación general es del 22.2%**, indicando un proceso de evaluación crediticia riguroso
2. **Los solicitantes con puntajes crediticios más altos** tienen tasas de aprobación significativamente mayores
3. **El propósito del préstamo influye en el monto solicitado**: educación y emprendimiento presentan los montos más altos
4. **El tipo de vivienda impacta en la aprobación**: los solicitantes que alquilan representan el mayor volumen de solicitudes
5. **El ingreso por sí solo no garantiza la aprobación**; el historial crediticio y los impagos previos son factores determinantes

### 🛠️ Tecnologías Utilizadas

| Herramienta | Uso |
|---|---|
| **Power BI Desktop** | Creación del dashboard y visualizaciones interactivas |
| **DAX** | Medidas calculadas y columnas calculadas |
| **Power Query** | Transformación y limpieza de datos |
| **CSV** | Fuente de datos original |

### 📁 Ver Proyecto

🔗 [Repositorio completo](https://github.com/Jorkaloper/Analisis-de-Aprobacion-de-Prestamos-Bancarios)

---

## 🦠 Proyecto 2: Análisis de Datos Globales COVID-19

> *Análisis de impacto y vacunación usando SQL con 600,000+ registros*

<div align="center">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Window%20Functions-important?style=for-the-badge" />
  <img src="https://img.shields.io/badge/CTEs-important?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge" />
</div>

### 📋 Descripción

Importé y procesé un dataset de la OMS con más de **600,000 registros** para analizar el impacto y avance de vacunación en Perú y Sudamérica. Desarrollé consultas complejas aplicando **Window Functions, JOINs y agregaciones** para calcular métricas móviles y porcentajes acumulados de población vacunada.

### 🎯 Objetivos del Proyecto

- Procesar y limpiar un dataset masivo de datos epidemiológicos
- Calcular métricas de vacunación por país y región
- Identificar patrones y tendencias en la campaña de vacunación
- Preparar los datos para su uso en herramientas de visualización

### 🛠️ Tecnologías Utilizadas

| Herramienta | Uso |
|---|---|
| **Microsoft SQL Server** | Base de datos y ejecución de consultas |
| **Window Functions** | Cálculo de métricas móviles y acumuladas |
| **CTEs (Common Table Expressions)** | Organización de consultas complejas |
| **Tablas Temporales y Vistas** | Optimización y reutilización de datos |

### 📁 Ver Proyecto

🔗 [Repositorio completo](https://github.com/Jorkaloper/SQL-Covid-Data-Exploration)

---

## 🌉 Proyecto 3: Bridge Pitch

> *Herramienta web para acelerar presentaciones técnicas*

<div align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini%20API-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Prompt%20Engineering-important?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge" />
</div>

### 📋 Descripción

Desarrollé una herramienta web para acelerar presentaciones técnicas usando **Vanilla JavaScript** y desplegada en **Vercel**. Implementé un cuestionario interactivo y un endpoint serverless integrado con la **API de Gemini**, demostrando conocimientos prácticos en **Prompt Engineering**, resolución de problemas y arquitectura de software.

### 🎯 Objetivos del Proyecto

- Crear una herramienta interactiva para estructurar presentaciones técnicas
- Integrar IA generativa a través de la API de Gemini
- Desplegar una aplicación funcional en producción
- Demostrar habilidades de desarrollo frontend y arquitectura serverless

### 🛠️ Tecnologías Utilizadas

| Herramienta | Uso |
|---|---|
| **Vanilla JavaScript** | Lógica de la aplicación y manipulación del DOM |
| **Vercel** | Despliegue y hosting de la aplicación |
| **Gemini API** | Integración de IA para generar contenido |
| **Prompt Engineering** | Diseño de instrucciones efectivas para la IA |

### 📁 Ver Proyecto

🔗 [Repositorio completo](https://github.com/Jorkaloper/bridge-pitch)

---

## 🛠️ Tecnologías y Herramientas

<div align="center">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
</div>

---

## 📫 Conecta conmigo

<div align="center">
  <a href="https://www.linkedin.com/in/jorkaef-jaramillo-lizana-03639b2a0">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:jetjaramillolizana@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/Jorkaloper">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</div>

---

## 📈 GitHub Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Jorkaloper&show_icons=true&theme=github_dark&hide_border=true" />
  <br />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jorkaloper&layout=compact&theme=github_dark&hide_border=true" />
</div>

---

<div align="center">

⭐ ***¡Explora mis repositorios y no dudes en contactarme!*** ⭐

</div>
