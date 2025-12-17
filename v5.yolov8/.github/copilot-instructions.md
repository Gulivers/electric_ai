# Instrucciones para Copilot / Agentes — Dataset YOLOv8 de equipos eléctricos

Contexto rápido
- Este repositorio contiene un dataset pequeño para YOLOv8 y un cuaderno de entrenamiento: `yolov8_training.ipynb` (fuente canónica de comandos y ejemplos).
- Las anotaciones usan el formato YOLO en `train/labels/*.txt` y las imágenes están en `train/images/.`

Inicio rápido (comandos y ejemplos) 🔧
- Instalar dependencias (el notebook usa pip):
  - `%pip install ultralytics matplotlib seaborn pyyaml`
- Actualizar las rutas en `data.yaml` a rutas válidas en Linux (el archivo actualmente contiene rutas de Windows).
- Ejemplo de entrenamiento (igual que en el notebook):
```py
from ultralytics import YOLO
model = YOLO('yolov8n.pt')
results = model.train(data='data.yaml', epochs=100, imgsz=640, batch=16, name='yolov8_custom', project='runs/detect')
```
- Ejemplo de inferencia (imagen única / carpeta / vídeo / webcam):
```py
inference_model = YOLO('runs/detect/yolov8_custom/weights/best.pt')
# imagen única
results = inference_model.predict(source='image.jpg', conf=0.25)
# carpeta (batch)
results = inference_model.predict(source='train/images', conf=0.25, name='inference')
```

Dónde mirar (archivos de referencia) 📁
- `yolov8_training.ipynb` — contiene la pipeline completa: instalación, normalización de rutas, `train()`, `val()`, `predict()` y utilidades (exportar a JSON, `run_inference`).
- `data.yaml` — lista de clases (`names`), `nc` y rutas del dataset (ajustar para tu entorno).
- `train/images/` y `train/labels/` — imágenes y archivos de etiquetas YOLOv8 (un `.txt` por imagen).
- `runs/detect/<name>/args.yaml` — argumentos usados en la ejecución más reciente (fuente de verdad para hiperparámetros y dispositivo).
- Pesos del modelo: `runs/detect/<name>/weights/best.pt` y `last.pt`

Notas y peculiaridades del proyecto ⚠️
- `data.yaml` contiene rutas absolutas de Windows (por ejemplo, `c:\\Users\\hp\\Downloads\\v5.yolov8\\train\\images`) — actualiza a rutas válidas en tu entorno antes de entrenar.
- Si no existe una carpeta `valid`/`val`, el notebook configura `val` apuntando a `train/images` (advertencia: dataset pequeño — usa un split apropiado o validación cruzada).
- En `runs/detect/*/args.yaml` es común ver `device: cpu` por defecto; si tienes GPU, usa `device='cuda'` (o `0`) en entrenamiento/inferencia.
- El dataset es pequeño (~102 imágenes): las métricas pueden ser inestables; cuidado con overfitting y configuraciones de aumento (augmentation).

Convenciones y patrones a seguir 🔍
- Los artefactos de entrenamiento se guardan en `runs/detect/<name>/` (imágenes, gráficas, `args.yaml`, `weights/`). Usa estas rutas cuando escribas scripts que consuman los modelos.
- Preferir la API Python `ultralytics` (en vez del CLI) tal como muestra el notebook para reproducibilidad y control programático.
- No modifiques los archivos de etiqueta salvo para corregir errores; las etiquetas son archivos de texto YOLO (class x_center y_center width height normalizados).

Ejemplos útiles del repositorio
- Normalización de rutas: el snippet en `yolov8_training.ipynb` actualiza `data.yaml` a rutas absolutas relativas a `Path.cwd()`.
- Ejemplo de argumentos de entrenamiento: `batch=16, imgsz=640, epochs=100, amp=True, lr0=0.01` — ver `runs/detect/yolov8_custom/args.yaml`.
- Ubicación de salida de inferencia: `runs/detect/inference/` o `runs/detect/<name>/inference` según el `name` usado.

Tareas con las que un agente puede ayudar ✅
- Convertir los pasos del notebook en un `train.py` CLI que envuelva las mismas llamadas a `YOLO()` y que normalice `data.yaml` programáticamente.
- Añadir un `README.md` corto explicando cómo ejecutar entrenamiento e inferencia localmente (notas sobre GPU y configuración de `data.yaml`).
- Añadir un script de split/validación que cree una carpeta `valid/` con semilla reproducible.

Licencia y procedencia
- Los metadatos en `data.yaml` indican que el dataset fue exportado desde Roboflow (licencia: CC BY 4.0). Conserva la procedencia si modificas o redistribuyes los datos.

Si algo no queda claro o prefieres que enfoque en otra área (automatización, pruebas CI, o añadir scripts), dime qué expandir y lo adapto. 🙋‍♂️