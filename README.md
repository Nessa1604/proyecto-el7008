# Detección de anomalías industriales

Proyecto del curso **EL7008 Procesamiento Avanzado de Imágenes** 

Reproducción y extensión de **PatchCore**:

> K. Roth, L. Pemula, J. Zepeda, B. Schölkopf, T. Brox, P. Gehler,
> *Towards Total Recall in Industrial Anomaly Detection*, CVPR 2022.

- **Parte 1:** PatchCore implementado desde cero y evaluado en 5 categorías de MVTec AD (bottle, hazelnut, screw, carpet, leather), comparado con el paper y con [anomalib](https://github.com/open-edge-platform/anomalib).
- **Parte 2:** cambio del extractor por DINOv2 (ViT-S/14 con registers) y dataset propio de galletas con defectos.
- **Parte 3:** tasa de coreset (1/10/25 %), comparación con PaDiM y entrenamiento con pocas imágenes normales (1/5/10/50).
- **Demo:** inspección en vivo de galletas no vistas, con score y mapa de anomalía.

## Estructura del repositorio

```
notebooks/        Los 4 notebooks de Colab (todo el código está en las celdas)
results/          CSV con todos los números del informe
figures/          Figuras del informe (PNG)
datos/
  galletas_raw/             Fotos originales del dataset propio (HEIC)
    good/ crater/ manchada/ mordida/ rota/
  galletas_anotaciones.json Máscaras de los defectos (formato COCO)
```

## Requisitos

- **Google Colab con GPU T4** (*Entorno de ejecución → Cambiar tipo de entorno → T4 GPU*).
- **Google Drive**: los notebooks leen los datos y guardan los resultados en `MyDrive/el7008/`.
- Las librerías se instalan dentro de cada notebook (entre ellas, anomalib 2.7.0 en el 02 y pillow-heif en el 04).

## Preparación de los datos

Crear en Google Drive la carpeta `MyDrive/el7008/datasets/` con este contenido:

1. **MVTec AD:** descargar `mvtec_anomaly_detection.tar.xz` desde https://www.mvtec.com/research-teaching/datasets/mvtec-ad y dejarlo en `MyDrive/el7008/datasets/mvtec/`. Los notebooks lo extraen al disco de Colab.
2. **Galletas:** copiar la carpeta `datos/galletas_raw/` de este repo a `MyDrive/el7008/datasets/galletas_raw/` y el archivo `datos/galletas_anotaciones.json` a `MyDrive/el7008/datasets/galletas_anotaciones.json`.

Si se trabaja desde una carpeta compartida de otra cuenta, crear un **acceso directo llamado `el7008` en Mi unidad** con permiso de Editor.

## Cómo reproducir los resultados

Abrir cada notebook en Colab y ejecutar todas las celdas en el orden que vienen. Correr los notebooks en orden 01, 02, 03 y 04.

Los resultados se guardan en `MyDrive/el7008/resultados_final/` y las figuras en `MyDrive/el7008/figuras_final/` (PNG y PDF). Las copias de esos archivos están en `results/` y `figures/`.

Cada configuración se guarda en su CSV apenas termina. Si el CSV ya existe, el notebook lo lee en vez de recalcular, así que una desconexión de Colab no hace perder lo ya calculado. Para recalcular una tabla desde cero, borrar su CSV.

### Dataset propio (galletas)

- Galletas cuadradas de salvado sobre una hoja blanca, fotografiadas con un iPhone fijo.
- Preparación (notebook 04): lectura HEIC con `pillow-heif` y corrección de orientación EXIF, recorte cuadrado centrado, 1024 px, división al azar con semilla 0.
- División: `train/good` 60 · `test/good` 15 · `test/{crater, manchada, mordida, rota}` 6 cada una.
- Máscaras: polígonos dibujados en [makesense.ai](https://www.makesense.ai) y exportados en formato COCO (24 imágenes con defecto).

### Demo

1. Correr las secciones 0 y 1 del notebook 04 (si `demo_dino224.pt` ya existe, no hace falta correr el resto).
2. Subir las fotos nuevas a la carpeta `MyDrive/el7008/demo/` (solo archivos sueltos, sin subcarpetas).
3. Ejecutar las dos celdas de la demo: la primera carga el modelo y la segunda analiza todas las fotos de la carpeta.
El resultado es una grilla con cada foto, su mapa de anomalía, el score y la decisión NORMAL / DEFECTO (umbral 48.97), y se guarda como `demo_AAAAMMDD_HHMM.png` y `.csv`.
