# Generalización de modelos entrenados con datos sintéticos para estados afectivo-cognitivos en español

Repositorio con los datos, prompts y código experimental del estudio sobre clasificación de seis estados afectivo-cognitivos y pragmáticos en textos breves de estudiantes en español (*Comprensión*, *Confusión*, *Frustración*, *Desmotivación*, *Neutral* y *Fuera de contexto*).

## Autores
* Cristhian Lovon Huallpa — Universidad Nacional de Moquegua
* Gabriel Mendoza Catari — Universidad Nacional de Moquegua
* Estrella D. Velasquez — Universidad Nacional de Moquegua
* Euler Tito Chura — Universidad Nacional de Moquegua
* Victor Yana-Mamani — Universidad Nacional de Moquegua

## Contenido del repositorio
* **`6_CLASES_DATA_SINTETICA_BY_CLAUDE.csv`**: Corpus sintético de 4,200 textos en español (700 por clase) generados con Claude Opus 5.5 (Anthropic) en cuatro estilos de escritura (`formal`, `abreviado`, `informal`, `con errores ortográficos`).
* **`DATASET_378_CON_AUTOREPORTE.csv`**: Corpus externo de 378 respuestas reales recolectadas de estudiantes de Ingeniería de Sistemas e Informática (UNAM), anotadas a ciegas por cuatro evaluadores independientes (`E1`–`E4`) con etiqueta de consenso (`CLASIFICACION`) y etiqueta secundaria de `AUTOREPORTE`.
* **`PROMPTS PARA CLAUDE PARA GENERACION DE DATA SINTETICA.xlsx`**: Plantillas de prompts utilizadas para generar los textos sintéticos por categoría.
* **`BILSTM_PHASE1_REEVALUATION_v11.ipynb`**: Cuaderno experimental (Google Colab) con el preprocesamiento, agrupación por similitud coseno ($\ge 0.70$), particiones estratificadas por grupo, expansión ortográfica, entrenamiento y evaluación de BiLSTM, LSTM, GRU y TF-IDF + SVM lineal, análisis bootstrap con corrección de Holm, calibración por temperatura, abstención selectiva, análisis de claves léxicas y estudio de ablación.

## Requisitos y ejecución
* **Entorno utilizado:** Google Colab (CPU), Python 3.13.18, TensorFlow 2.21.0 (Keras 3.13.2), scikit-learn 1.6.1, NumPy 2.4.6 y pandas 2.2.3.
* **Cómo ejecutar:**
  1. Abrir `BILSTM_PHASE1_REEVALUATION_v11.ipynb` en Google Colab.
  2. Subir los archivos CSV al entorno de trabajo o ajustar las rutas de entrada en las primeras celdas.
  3. Verificar que `SMOKE_TEST = False` esté activo para ejecutar el experimento completo.
  4. Seleccionar **Entorno de ejecución > Ejecutar todo** (*Runtime > Run all*).
