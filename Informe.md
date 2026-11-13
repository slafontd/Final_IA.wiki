# AIRE IA
## Sistema inteligente para el análisis de la calidad del aire en el Valle de Aburrá

**Informe técnico del proyecto**

**Autor:** Santiago Lafont Díaz  
**Asignatura:** Introducción a la Inteligencia Artificial
**Fecha:** 13 de noviembre de 2026

---

# 1. Planteamiento del problema

La contaminación atmosférica representa un desafío ambiental y de salud pública, especialmente en zonas urbanas como el Valle de Aburrá. Uno de los contaminantes de mayor interés es el material particulado fino PM2.5, cuyas partículas pueden penetrar profundamente en el sistema respiratorio.

AIRE IA se desarrolla como una herramienta académica para facilitar la consulta, visualización y análisis de mediciones de PM2.5 mediante técnicas de inteligencia artificial.

El objetivo principal es integrar un modelo de aprendizaje automático con un agente conversacional basado en un modelo de lenguaje, para consultar información ambiental, generar estimaciones experimentales de categorías de contaminación y recuperar conocimiento documental relacionado con la calidad del aire.

# 2. Datos y metodología de aprendizaje automático

## 2.1. Fuente y preparación de los datos

Se utilizaron mediciones de PM2.5 exportadas desde SISAIRE-AMVA para la estación **Parque Biblioteca Fernando Botero – Medellín, San Cristóbal**.

Características del conjunto de datos:

- **Fuente:** SISAIRE-AMVA.
- **Estación:** Parque Biblioteca Fernando Botero.
- **Ubicación:** Medellín, San Cristóbal.
- **Variable principal:** PM2.5.
- **Unidad:** µg/m³.
- **Periodo:** 1 de enero de 2025 al 28 de febrero de 2026.
- **Registros:** 415.
- **Frecuencia:** Diaria.
- **Número de estaciones:** 1.

Los datos fueron transformados a formato CSV para su procesamiento mediante Python y Pandas.

Las variables de temperatura, humedad y viento no estaban disponibles en el archivo original, por lo que se conservaron vacías y no se generaron valores artificiales.

## 2.2. Modelo de aprendizaje automático

Se implementó un modelo de regresión logística mediante Scikit-learn para estimar la categoría de PM2.5 correspondiente al día siguiente.

Las variables predictoras se construyen a partir del historial de mediciones e incluyen:

- Mediciones anteriores de PM2.5.
- Promedios móviles de tres y siete días.
- Variaciones entre mediciones consecutivas.
- Variables temporales derivadas de la fecha.

La evaluación utiliza una separación cronológica de los datos: 80 % para entrenamiento y 20 % para prueba.

También se implementó un modelo baseline de persistencia para comparar los resultados del clasificador.

## 2.3. Resultados del modelo

Los resultados obtenidos durante la ejecución del proyecto fueron:

- **Accuracy del modelo:** 0.915.
- **Accuracy del baseline:** 0.854.
- **F1 macro:** 0.478.
- **Ejemplos temporales:** 408.
- **Entrenamiento:** 326.
- **Prueba:** 82.

El modelo obtuvo una exactitud superior al baseline. Sin embargo, el F1 macro de 0.478 evidencia dificultades para reconocer algunas categorías, posiblemente relacionadas con el desbalance en la distribución de clases.

Por esta razón, los resultados deben interpretarse como una evaluación experimental y no como una garantía de precisión predictiva.

# 3. Diseño del agente inteligente y arquitectura RAG

## 3.1. Arquitectura general

AIRE IA integra tres componentes principales:

1. Un dashboard desarrollado con Streamlit para visualizar las mediciones y los resultados del modelo.
2. Un agente conversacional conectado a Groq mediante una API compatible con OpenAI.
3. Un sistema de recuperación aumentada por generación (RAG) para recuperar contexto documental.

El modelo de lenguaje configurado es:

`openai/gpt-oss-20b`

La arquitectura permite que el agente interprete preguntas en lenguaje natural y utilice herramientas especializadas para consultar información y ejecutar predicciones.

## 3.2. Herramientas del agente

El agente dispone de dos herramientas principales.

### get_pm25

Consulta la última medición disponible de PM2.5 para una estación determinada.

La herramienta permite recuperar:

- Nombre de la estación.
- Fecha de la medición.
- Concentración de PM2.5.
- Categoría de referencia.
- Información de los registros disponibles.

### predict_category

Ejecuta el modelo de Machine Learning para estimar la categoría de PM2.5 del día siguiente utilizando el historial disponible de la estación.

Esta herramienta necesita un mínimo de siete mediciones para construir las variables temporales requeridas por el modelo.

Las herramientas permiten que el agente consulte y procese información del proyecto, en lugar de depender exclusivamente del conocimiento general del modelo de lenguaje.

## 3.3. Recuperación aumentada por generación (RAG)

Se implementó un sistema RAG utilizando TF-IDF para recuperar fragmentos relevantes del corpus documental:

`docs/corpus_calidad_aire.md`

Cuando el usuario realiza una pregunta documental, el sistema busca información relacionada y proporciona el contexto recuperado al modelo de lenguaje para elaborar una respuesta.

El corpus contempla información sobre:

- Definición del material particulado PM2.5.
- Principales fuentes de contaminación.
- Efectos sobre la salud.
- Clasificación de la calidad del aire.

Este componente permite complementar las respuestas del modelo de lenguaje con información documental relacionada con el proyecto.

# 4. Tecnologías utilizadas

Las principales tecnologías utilizadas durante el desarrollo fueron:

- **Python:** lenguaje principal del proyecto.
- **Streamlit:** desarrollo de la interfaz web y el dashboard.
- **Pandas:** procesamiento y manipulación de datos.
- **NumPy:** operaciones numéricas.
- **Scikit-learn:** entrenamiento y evaluación del modelo de aprendizaje automático.
- **Plotly:** construcción de visualizaciones interactivas.
- **Groq API:** acceso al modelo de lenguaje.
- **OpenAI Python SDK:** comunicación con la API compatible con OpenAI.
- **TF-IDF:** recuperación de información documental.
- **Git y GitHub:** control de versiones y almacenamiento del código fuente.

# 5. Resultados y pruebas funcionales del agente

Se realizaron pruebas funcionales para verificar la interacción entre el agente conversacional, las herramientas de consulta, el modelo predictivo y el sistema RAG.

Las pruebas incluyeron tres escenarios principales.

## 5.1. Prueba de consulta de mediciones

Se realizó la siguiente consulta:

"Consulta la última medición de PM2.5 de la estación Parque Biblioteca Fernando Botero".

El agente identificó la estación solicitada, pero en la ejecución documentada informó que no disponía de registros recientes de PM2.5 para esa estación.

Esto permitió identificar la importancia de verificar la disponibilidad y correspondencia de los datos de cada estación antes de ejecutar una consulta.

## 5.2. Prueba de predicción

Se realizó la siguiente solicitud:

"Predice la categoría de PM2.5 para el día siguiente en la estación Parque Biblioteca Fernando Botero".

El agente indicó que necesitaba al menos siete mediciones de la estación para construir las variables temporales requeridas.

Como no disponía de suficientes registros para esa estación en la consulta realizada, no generó una predicción.

Este comportamiento evita generar estimaciones sin contar con el historial mínimo requerido por el modelo.

## 5.3. Prueba del sistema RAG

Se realizó la siguiente consulta:

"Explica qué es el PM2.5, sus principales fuentes y sus efectos sobre la salud utilizando la documentación disponible".

El agente generó una respuesta organizada que incluyó:

- Definición del PM2.5.
- Principales fuentes de contaminación.
- Efectos sobre el sistema respiratorio y cardiovascular.
- Clasificación de la calidad del aire.
- Referencias documentales.

Esta prueba permitió verificar la recuperación de información del corpus y su utilización en la generación de respuestas.

## 5.4. Evidencia de las pruebas funcionales

La siguiente evidencia corresponde a la ejecución de las tres pruebas funcionales en el chat de AIRE IA.

**Figura 1. Pruebas funcionales del agente conversacional AIRE IA.**

<img width="1917" height="700" alt="image" src="https://github.com/user-attachments/assets/31392d63-7bc7-41b1-bc9a-dbba3972cfca" />

En la captura se observan las consultas realizadas, las respuestas del agente y el resultado de la recuperación documental.

La evidencia permite identificar tanto las funcionalidades implementadas como las limitaciones encontradas durante las pruebas.

Se observa que el sistema RAG genera una respuesta documental, mientras que las herramientas de consulta y predicción informan cuando no disponen de los registros necesarios.

# 6. Limitaciones

El proyecto presenta las siguientes limitaciones:

- El conjunto de datos corresponde únicamente a una estación de monitoreo.
- Las mediciones tienen frecuencia diaria y cubren un periodo limitado.
- No se dispone de variables meteorológicas en el archivo utilizado.
- El F1 macro evidencia oportunidades de mejora en la clasificación.
- El modelo requiere un historial mínimo de mediciones para generar predicciones.
- La disponibilidad de registros puede variar entre estaciones.
- El agente depende de la disponibilidad del servicio externo de Groq y de una API Key válida.
- La recuperación documental depende del contenido disponible en el corpus utilizado.

# 7. Conclusiones

El desarrollo de AIRE IA permitió integrar técnicas de aprendizaje automático, modelos de lenguaje y recuperación documental en una aplicación funcional orientada al análisis de la calidad del aire.

El proyecto demuestra la integración de un modelo de clasificación, un agente LLM con herramientas y un sistema RAG dentro de una interfaz interactiva.

Las pruebas permitieron comprobar la recuperación de información documental y detectar limitaciones relacionadas con la disponibilidad de mediciones históricas para las herramientas de consulta y predicción.

Como futuras mejoras se propone incorporar más estaciones de monitoreo, ampliar el conjunto de datos, incluir variables meteorológicas cuando estén disponibles y mejorar el desempeño del modelo mediante nuevas estrategias de evaluación.

AIRE IA constituye un prototipo académico y experimental. Sus resultados no sustituyen los sistemas oficiales de monitoreo, las alertas emitidas por las autoridades ambientales ni las recomendaciones de profesionales de la salud.

# 8. Repositorio y ejecución

**Repositorio GitHub:**

https://github.com/slafontd/Final_IA

## 8.1. Requisitos

- Python 3.10 o superior.
- Visual Studio Code.
- Conexión a internet.
- Una API Key de Groq para habilitar el agente conversacional.

## 8.2. Clonar el repositorio

```bash
git clone https://github.com/slafontd/Final_IA.git
cd Final_IA
```

## 8.3. Crear el entorno virtual

```bash
python -m venv .venv
```

En Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

## 8.4. Instalar las dependencias

```bash
pip install -r requirements.txt
```

## 8.5. Configurar las variables de entorno

Crear un archivo `.env` en la raíz del proyecto y configurar:

```env
GROQ_API_KEY=tu_clave_api
GROQ_MODEL=openai/gpt-oss-20b
```

La clave API es privada y no debe publicarse en GitHub.

## 8.6. Ejecutar la aplicación

```bash
streamlit run app.py
```

La aplicación se abrirá en el navegador y permitirá visualizar las mediciones, consultar las herramientas disponibles e interactuar con el agente AIRE IA.

---

# 9. Declaración de uso de inteligencia artificial generativa

Durante el desarrollo de AIRE IA se utilizaron herramientas de inteligencia artificial generativa como apoyo para la programación, estructuración del proyecto, revisión de código, resolución de errores y documentación técnica.

La inteligencia artificial también forma parte del sistema desarrollado mediante la integración de un modelo de lenguaje conectado a Groq, que permite responder preguntas en lenguaje natural y utilizar herramientas para consultar mediciones, ejecutar predicciones y recuperar información documental.

El desarrollo, integración, ejecución y revisión de los componentes del proyecto se realizaron mediante trabajo práctico en Python, Visual Studio Code y GitHub.

La utilización de estas herramientas tuvo como finalidad apoyar el proceso de desarrollo y aprendizaje, sin reemplazar la verificación de los resultados obtenidos.

---

**Nota final:** AIRE IA es un proyecto académico y experimental. Las estimaciones generadas por el modelo no constituyen pronósticos oficiales, alertas ambientales ni recomendaciones médicas.