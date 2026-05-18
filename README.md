# Modelos de regresión y aprendizaje automático para la predicción de las ciudades atractivas para el talento
Bienvenido/a al repositorio oficial de mi Trabajo de Fin de Grado (TFG). Este proyecto aplica técnicas avanzadas de Ciencia de Datos e Inteligencia Artificial para auditar, predecir y simular la competitividad de las principales metrópolis del mundo.

El objetivo principal de este trabajo es abrir la "caja negra" del desarrollo urbano, transformando indicadores macroeconómicos y sociales abstractos en predicciones matemáticas fiables para entender qué factores convierten a una ciudad en un imán para el talento y el capital.

- Objetivos y Alcance
El ecosistema de una ciudad se ha dividido y modelado en tres dimensiones fundamentales:

Attractiveness (Atractivo Humano): Capacidad de la ciudad para retener talento y ofrecer calidad de vida.

Magnetism (Magnetismo Estructural): Fortaleza de su infraestructura tecnológica, histórica y de Smart City.

Profitability (Rentabilidad Corporativa): Grado de seguridad y atractivo para la inversión y los negocios.

- Características Principales del Proyecto
Este repositorio documenta el ciclo de vida completo del dato, estructurado en las siguientes fases clave:

1. Modelado Predictivo (Machine Learning)
Entrenamiento y evaluación competitiva de múltiples algoritmos para predecir las métricas urbanas. Los modelos campeones integrados en el sistema final son:

Regresión Lineal Múltiple (óptimo para el Magnetismo por su inercia estructural).

Random Forest (óptimo para el Atractivo Humano).

XGBoost (óptimo para la Rentabilidad por su capacidad para detectar "umbrales de riesgo").

2. Transparencia e Interpretabilidad (Explainable AI - SHAP)
En lugar de conformarnos con modelos opacos, se ha implementado el marco analítico SHAP (SHapley Additive exPlanations) para aislar el impacto de cada variable. Descubrimientos clave:

El poder adquisitivo (Net Purchase Power) es el motor exponencial del atractivo social.

La seguridad civil (Safe Cities Index) es un requisito innegociable ("efecto escalón") para el capital corporativo.

3. Sistema de Soporte a la Decisión (DSS) y Simulación
El núcleo funcional del proyecto. Un entorno de simulación dinámico programado en Python que incluye tres módulos:

Backtesting (Consistencia Histórica): Reconstrucción de la evolución histórica de las ciudades (2020-2025) para validar la sensibilidad temporal local de los algoritmos.

Proyección de Tendencias (2026): Extrapolación de la inercia reciente de la ciudad para anticipar su crecimiento natural y detectar inminentes "saltos" en su competitividad.

Stress Testing (Análisis What-If): Simulación de escenarios macroeconómicos adversos bajo el principio Ceteris Paribus. Permite inyectar "Cisnes Negros" (como hiperinflación o crisis de seguridad) y observar el efecto cascada sobre la ciudad.

Tecnologías y Librerías Utilizadas
Lenguaje: Python 3.x

Manipulación de Datos: pandas, numpy

Visualización: matplotlib, seaborn

Machine Learning: scikit-learn, xgboost

Interpretabilidad (XAI): shap

Estructura del Repositorio

/notebook: Cuaderno interactivo (Jupyter) con el Análisis Exploratorio (EDA), entrenamiento de modelos y análisis SHAP.

/src: Scripts de Python que contienen el código fuente del Sistema de Soporte a la Decisión (DSS) y los módulos de simulación.

/results: Gráficas generadas por el simulador (proyecciones y pruebas de estrés de las ciudades de ejemplo).

✒️ Autoría y Reconocimientos
Este repositorio complementa la memoria escrita de mi Trabajo de Fin de Grado. El código se publica en abierto con fines académicos, de divulgación y para fomentar el uso de la Inteligencia Artificial Ética y Transparente en la planificación de las ciudades del futuro.
