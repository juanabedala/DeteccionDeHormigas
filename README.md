# 🐜 Detección Georreferenciada de Hormigas Cortadoras en Viñedos (YOLOv8 + Raspberry Pi)

Sistema de visión artificial ejecutado en el borde (*Edge AI*) sobre **Raspberry Pi** para la detección automatizada y mapeo georreferenciado de actividad de hormigas cortadoras en viñedos, utilizando un modelo personalizado entrenado con **YOLOv8**.

---

## 🌱 Problema Agronómico y Solución
* **El Problema:** Las hormigas cortadoras representan una de las plagas más destructivas en viticultura, capaces de defoliar plantas rápidamente. El monitoreo manual en grandes superficies es lento y suele llevar a aplicaciones generalizadas de productos fitosanitarios.
* **La Solución:** Un sistema embarcado en campo que captura imágenes georreferenciadas, detecta la presencia y actividad de hormigas mediante visión por computadora, y genera archivos **KML** compatibles con Sistemas de Información Geográfica (SIG / Google Earth) para realizar **manejo sitio-específico** (aplicación localizada solo en los focos detectados).

---

## 🗂️ Dataset Publicado (Banco de Imágenes)

El banco de imágenes utilizado para entrenar y validar el modelo de visión artificial es de acceso abierto y se encuentra publicado en **Mendeley Data**:

* 🔗 **Acceso al dataset:** [Banco de imágenes de hormigas cortadoras en viñedos - Mendeley Data](https://data.mendeley.com/datasets/b243r463d2/1)

---

## 🛠️ Flujo de Trabajo y Scripts del Repositorio

El proyecto cubre todo el ciclo de vida del dato, desde el entrenamiento hasta la generación del mapa de prescripción/detección:

1. **Preparación de Dataset y Entrenamiento:**
   * `extraeFotogramasDeVideo.py`: Extrae fotogramas individuales a partir de grabaciones de video en campo para construir el dataset de entrenamiento.
   * `trainCondaJupyterNotebook.txt`: Documentación y comandos de configuración del entorno Conda / Jupyter Notebook utilizado para entrenar el modelo **YOLOv8**.
2. **Captura e Inferencia en Campo (Raspberry Pi):**
   * `grabaImagenConPosicionGPS.py`: Captura fotografías del terreno vinculando simultáneamente las coordenadas obtenidas por el módulo GPS.
   * `infiereImagenGuardaJSON.py`: Ejecuta la inferencia con el modelo YOLOv8 entrenado sobre las imágenes capturadas y almacena los resultados (detecciones, confianza y metadatos espaciales) en formato estructurado **JSON**.
3. **Generación de Mapas (GIS):**
   * `deJSONaKML.py`: Procesa los archivos JSON con las detecciones positivas y los convierte a formato **KML** para visualizar los focos de actividad directamente sobre el mapa del viñedo.

---

## 💻 Hardware y Tecnologías
* **Hardware en Campo:** Raspberry Pi + Cámara + Módulo GPS.
* **Inteligencia Artificial:** Ultralytics YOLOv8 (Detección de objetos).
* **Lenguaje y Librerías:** Python, OpenCV, JSON, generación de KML.

---

## 🚀 Uso Básico

### 1. Requisitos previos
Asegúrate de tener instalado Python 3.8+ y las dependencias principales en tu Raspberry Pi o entorno de trabajo:
```bash
pip install ultralytics opencv-python
