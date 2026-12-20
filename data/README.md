# Clustering de imágenes OCT con embeddings de ResNet50, ViT-L16 y SwinV2

Proyecto del **Reto 2 de Aprendizaje Automático (APAU) · Grupo 3**.
Autores: Alejandro Lavín, Guillermo Arregui, Victor Gracia y Mateo Garrido.

## ¿De qué trata?

La tomografía de coherencia óptica (OCT) genera cortes transversales de la retina que los especialistas usan para detectar alteraciones como líquido, quistes o drusas. Etiquetar miles de estas imágenes a mano es costoso, así que este proyecto explora una pregunta sencilla:

> **Si no tenemos etiquetas, ¿qué estructura encontramos en un conjunto de 5600 imágenes OCT usando solo aprendizaje no supervisado?**

Para responderla se parte de los *embeddings* (vectores numéricos que resumen cada imagen) extraídos con tres redes preentrenadas, y se comparan técnicas de clustering y de reducción de dimensionalidad sobre ellos.

| Extractor | Tipo | Dimensión del embedding |
|---|---|---|
| ResNet50 | CNN | 2048 |
| ViT-L16 | Vision Transformer | 1024 |
| SwinV2 | Vision Transformer jerárquico | 1024 |

> Este trabajo es académico y exploratorio. Las descripciones visuales de los grupos no constituyen un diagnóstico clínico.

## ¿Para qué sirve?

- Ver **cuántos grupos naturales** hay en los datos y qué algoritmo los recupera mejor.
- Comprobar si **los Transformers producen mejores representaciones que una CNN** clásica para agrupar imágenes médicas.
- Disponer de un flujo reproducible (escalado → PCA → clustering → validación) que se puede reutilizar con otros embeddings.
- Servir de ejemplo de cómo validar un clustering **sin etiquetas reales**: métricas internas, estabilidad, concordancia entre modelos e inspección visual.

## Qué se hace en el notebook

El notebook `clustering_APAU.ipynb` está organizado en los cuatro puntos del reto:

1. **Comparativa de estrategias de agrupamiento y elección de k.** Se comparan K-Means, jerárquico (Ward, Average, Complete), GMM y HDBSCAN. Para elegir k se usan el método del codo, Silhouette, Calinski-Harabasz, Davies-Bouldin, BIC del GMM y el dendrograma.
2. **Análisis de representaciones (CNN frente a Transformers).** Varianza explicada, cohesión y separación de clusters, concordancia entre modelos (ARI) y visualización con UMAP.
3. **Reducción de dimensionalidad.** Cuántas componentes PCA hacen falta y comparación de PCA, UMAP y t-SNE (trustworthiness, vecinos conservados, sensibilidad a parámetros).
4. **Validación e interpretación.** Silhouette por imagen, estabilidad frente a la semilla, acuerdo con HDBSCAN, inspección visual de las imágenes de cada cluster y análisis de casos atípicos.

## Resultados principales

- **k = 8** es el número de grupos que señalan de forma coherente el codo, Silhouette, Davies-Bouldin y el dendrograma. Con ese valor salen grupos equilibrados de unas 700 imágenes (5600 / 8). HDBSCAN, sin conocer k, también encuentra 8 grupos con ViT-L16 y SwinV2.
- **K-Means** es el método elegido: iguala o supera al resto en calidad, es el más rápido y es estable incluso con ResNet50.
- **PCA con 7 componentes** conserva el 93-94 % de la varianza y da el mismo agrupamiento que el espacio original, con un coste mucho menor.
- **Los Transformers separan mejor los grupos** que ResNet50 (Silhouette ≈ 0,82-0,84 frente a 0,45). Aun así, los tres modelos coinciden en la mayor parte de la partición (ARI entre 0,92 y 0,96).
- **Validación:** con ViT-L16, el resultado no cambia entre 10 semillas (ARI = 1,0) y coincide con HDBSCAN en las imágenes que este agrupa. Cuatro de los ocho clusters son muy sólidos; los otros cuatro son más cercanos entre sí y concentran las imágenes de frontera.
- **Limitaciones:** no hay etiquetas clínicas con las que contrastar los grupos, y la inspección visual se hizo sobre muestras pequeñas por cluster. Algunos grupos parecen reflejar también diferencias de adquisición (marcadores, inclinación del corte) y no solo patología.

## Estructura del repositorio

```
.
├── notebooks/
│   └── clustering_APAU.ipynb   # análisis completo
├── data/                       # embeddings (CSV) e imágenes originales (ver data/README.md)
├── images/                     # figuras generadas por el notebook
├── requirements.txt
└── README.md
```

## Cómo reproducirlo

1. **Clona el repositorio** e instala las dependencias (se recomienda un entorno virtual y Python 3.10 o superior):

   ```bash
   git clone <URL-del-repositorio>
   cd image_clustering_oct_apau
   pip install -r requirements.txt
   ```

2. **Descarga los datos.** Los CSV de embeddings (`embeddings_resnet50.csv`, `embeddings_vitl16.csv`, `embeddings_swinv2.csv`) no están en GitHub por su tamaño. Sigue las instrucciones de [`data/README.md`](data/README.md) y colócalos en `data/`. Para visualizar las imágenes originales de cada cluster (punto 4) también hace falta descomprimir `data.zip` dentro de `data/`.

3. **Abre y ejecuta el notebook** desde la carpeta `notebooks/` (las rutas son relativas: `../data` y `../images`):

   ```bash
   jupyter notebook notebooks/clustering_APAU.ipynb
   ```

   También funciona en Google Colab: el notebook monta Drive y espera los datos en `MyDrive/OCT/data`.

Todo el análisis usa `random_state = 42`, por lo que los resultados son reproducibles. La ejecución completa tarda unos minutos, sobre todo por t-SNE y UMAP.

## Tecnologías

Python · NumPy · pandas · scikit-learn · SciPy · UMAP · matplotlib · seaborn · Plotly · Pillow
