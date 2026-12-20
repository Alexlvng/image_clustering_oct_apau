# Datos del proyecto

Los archivos CSV con los *embeddings* extraídos no se almacenan directamente en GitHub debido a su tamaño.

Puedes descargar los tres archivos necesarios desde el siguiente enlace de Google Drive (acceso de solo lectura):

[Descargar CSV de embeddings (ResNet50, ViT-L16 y SwinV2)](https://drive.google.com/drive/folders/1RISeKiKT4Pqbv7z2MDTOF9Vv-mKbQbw0?usp=drive_link)

Una vez descargados, colócalos dentro de esta carpeta `data/` con sus nombres originales:
- `embeddings_resnet50.csv`
- `embeddings_vitl16.csv`
- `embeddings_swinv2.csv`

Además, para reproducir el flujo completo desde cero, entrenar/ejecutar los extractores de características y visualizar las imágenes originales de cada cluster, es necesario descargar y descomprimir el archivo `data.zip` disponible en esa misma carpeta de Drive dentro de este directorio `data/`.
