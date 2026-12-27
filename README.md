# Práctica 4: Detección de Matrículas y Reconocimiento Óptico de Caracteres (OCR vs VLM)

**Autor:** Mencey Montesdeoca Álamo  
**Asignatura:** Visión por Computador  

---

## Descripción
Este repositorio contiene el desarrollo de la cuarta práctica de Visión por Computador, enfocada en la implementación de un sistema completo de detección de matrículas y la evaluación comparativa del reconocimiento óptico de caracteres (OCR) mediante un enfoque clásico frente a un modelo de lenguaje multimodal (Vision-Language Model).

---

## Tareas Desarrolladas

### Tarea 1: Entrenamiento y Detección de Matrículas con YOLOv11
- **Descripción:** Implementación de un modelo de detección de objetos basado en arquitecturas ultraligeras para la localización precisa de matrículas en vehículos.
- **Metodología y Funcionamiento:** 
  - Uso de la arquitectura **YOLOv11n** (`yolo11n.pt`) configurada para la tarea de detección de cajas delimitadoras.
  - Estructuración y validación de un dataset personalizado compuesto por imágenes de vehículos con sus respectivas etiquetas formateadas para YOLO.
  - Configuración y entrenamiento local en entornos de Anaconda (`VC_P4`), gestionando la concurrencia y variables de entorno de OpenMP (`KMP_DUPLICATE_LIB_OK`).
- **Resultado:**
  Está en el video Demo_YOLO.mp4

---

### Tarea 2: Extracción de Texto: PaddleOCR (Clásico) vs SmolVLM (Multimodal)
- **Descripción:** Lectura de los caracteres de las matrículas con dos enfoques distintos.
- **Metodología y Funcionamiento:**
  - **PaddleOCR:** Sistema clásico optimizado para la localización y reconocimiento secuencial de texto de manera local y ligera.
  - **SmolVLM:** Evaluación de un modelo multimodal (VLM) ejecutado para interpretar de forma directa y semántica la imagen del vehículo.

---

### Tarea 3: Evaluación de Rendimiento e Inferencia en Vídeo
- **Descripción:** Análisis comparativo del tiempo de inferencia y la precisión en la lectura de caracteres entre ambos sistemas, e integración del sistema en vídeo.
- **Metodología y Funcionamiento:**
  - Integración del pipeline completo en vídeo: detección de la matrícula mediante YOLO y envío del recorte al motor de OCR.
  - Ampliación de la comparativa respecto a la versión anterior: de 10 imágenes a 66 con PaddleOCR y 43 con SmolVLM. En la comparativa, los modelos reciben la imagen completa, no el recorte de la matrícula.
  - Sincronización del almacenamiento de archivos pesados y secuencias de vídeo mediante **Git LFS** (*Large File Storage*) en el repositorio.
- **Métricas:**
  - **Precisión:** porcentaje de matrículas leídas exactamente igual que la real (aciertos / total de imágenes × 100).
  - **Latencia:** tiempo medio de procesamiento por imagen, en segundos, ejecutando en CPU.
- **Resultados sobre las mismas 43 imágenes:**

  | Modelo | Aciertos | Precisión | Latencia media |
  |---|---|---|---|
  | **PaddleOCR** | 27 / 43 | **62,79 %** | 20,36 s |
  | **SmolVLM-500M-Instruct** | 2 / 43 | 4,65 % | **13,86 s** |

  Sobre el total de 66 imágenes, PaddleOCR obtiene una precisión del **65,15 %** y una latencia media de **18,16 s**.

- **Conclusión:** PaddleOCR es claramente más preciso. SmolVLM es algo más rápido, pero en la mayoría de las imágenes no llega a leer la matrícula. Se utilizó la versión pequeña del modelo (500M), a resolución reducida y con la imagen completa, donde la matrícula ocupa muy pocos píxeles. Para leer matrículas, PaddleOCR es la mejor opción de las dos.
- **Datos:**
  Están en el archivo llamado Comparacion.csv

---

## Requisitos y Ejecución

### Dependencias
Para ejecutar correctamente los scripts y cuadernos de esta práctica se requieren las siguientes librerías de Python:
- `ultralytics` (YOLOv11)
- `paddleocr` y `paddlepaddle`
- `transformers` y `torch` (para SmolVLM)
- `opencv-python` (`cv2`)
- `numpy` (`np`)
- `pandas` (`pd`)
- `ipykernel` e `ipywidgets`

### Utilización de IA
1. Mejorar rendimiento OCR
   A la hora de utilizar el PaddleOCR, me iba a muy bajo rendimiento, por lo cuál utilicé la IA para tener una solución la cuál es hacer que el PaddleOCR solo detecte cada N frames, lo cuál me ayudó mucho con el rendimiento.
2. Comprender el funcionamiento de los tracks_id.
   A la hora de realizar la forma en como los vehículos, personas... se mueven a cualquier dirección y los tracks_id(o el tracking), le pedí ayuda a la IA, ya que el tracking era algo que no comprendí.
