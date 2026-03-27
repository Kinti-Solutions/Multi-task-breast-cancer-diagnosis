# Multi-Task Radiogenomic Fusion Network for Breast Cancer Diagnosis

Este repositorio contiene el Jupyter Notebook (`.ipynb`) que implementa la arquitectura y los experimentos detallados en el artículo: **"Multi-Task Radiogenomic Fusion Network: a 'second opinion' analysis for breast cancer diagnosis"**.

El proyecto propone una arquitectura radiogenómica híbrida que integra imágenes de mamografía 3D (tomosíntesis) con perfiles de biomarcadores moleculares mediante una estrategia de fusión tardía (*Late Fusion*) y un marco de Aprendizaje Multitarea (*Multi-Task Learning*). Su objetivo es funcionar como una herramienta de "segunda opinión" para reducir los falsos positivos y los procedimientos invasivos innecesarios.

---

## Características Principales de la Arquitectura

El modelo aborda el diagnóstico de cáncer de mama combinando datos fenotípicos y genotípicos:
1. **Visual Encoder (3D-CNN):** Una red neuronal convolucional 3D que procesa volúmenes estandarizados de mamografías (16x224x224) para extraer características espaciales y morfológicas.
2. **Clinical Encoder (MLP):** Un Perceptrón Multicapa que analiza y normaliza 9 biomarcadores clínicos esenciales (ej. receptores de estrógeno/progesterona, HER2, E-cadherina).
3. **Late Fusion Engine:** Unifica el vector de características de imagen (64) y el vector clínico (32) en un espacio latente compartido de 96 características con regularización *Dropout*.
4. **Multi-Task Strategy:** Optimiza tres tareas de forma simultánea:
   - **Clasificación de Malignidad (Principal):** Clasificación binaria (Benigno/Maligno).
   - **Estimación BI-RADS (Auxiliar 1):** Regresión lineal de la puntuación de riesgo.
   - **Diagnóstico de Patología (Auxiliar 2):** Clasificación multiclase del subtipo patológico.

---

## Estructura del Jupyter Notebook

El notebook está diseñado para ejecutarse secuencialmente y está dividido en las siguientes secciones clave:

*   **0-1. Configuración de Entorno:** Montaje de Google Drive e instalación de dependencias necesarias (PyTorch, OpenCV, pydicom, scikit-learn, etc.). Hardware configurado para aceleración por GPU.
*   **2. Procesamiento de Metadatos:** Extracción, limpieza y normalización de datos clínicos a partir de archivos CSV complejos para obtener los 9 biomarcadores de entrada y los objetivos (Targets).
*   **3. Segmentación y Preprocesamiento 3D:** Uso de `BreastTumorSegmentor` para leer archivos DICOM, separar el tejido mamario del fondo (Otsu binarization, dilatación) y estandarizar los volúmenes mediante interpolación trilineal.
*   **4. Dataset Radiogenómico:** Implementación del `DataLoader` de PyTorch para unificar las rutas de imágenes dinámicas con los datos moleculares escalados.
*   **5. Arquitectura del Modelo:** Definición de la clase `RadiogenomicsFusionModel` con los codificadores, la capa de fusión y las cabezas multitarea.
*   **6-7. Motor de Entrenamiento y Bucle Principal:** Optimización con Adam, validación cruzada y visualización de la convergencia de pérdidas durante 25 épocas.
*   **8. Validación Experimental:** Generación de métricas de desempeño, Matriz de Confusión, Curva ROC, y la visualización de reportes de "biopsia virtual" para pacientes individuales.
*   **9. Casos de Estudio Múltiples:** Búsqueda exhaustiva y generación de reportes visuales estilo *Paper* que contrastan el perfil biomolecular (gráfico de barras) con el corte central de la mamografía 3D.
*   **10. Análisis Exploratorio (EDA):** Visualizaciones estadísticas del dataset, incluyendo el balance de clases, distribución de BI-RADS y matriz de correlación radiogenómica.

---

## Resultados del Experimento

Entrenado con la base de datos *Romanian Dense Breast Mammography Collection (RDBMC)*, el modelo demostró una capacidad excepcional para discriminar tejido maligno, eliminando por completo los falsos positivos en el set de validación.

*   **Accuracy (Binario):** 90.43%
*   **AUC-ROC:** 0.894
*   **Precision:** 1.000 (0% Tasa de Falsos Positivos)
*   **Recall (Sensibilidad):** 0.718
*   **F1-Score:** 0.836