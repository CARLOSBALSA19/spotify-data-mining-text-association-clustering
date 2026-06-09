# Minería de Datos en Spotify: Reglas de Asociación, NLP y Clustering Avanzado

Este proyecto constituye el desarrollo e implementación práctica de técnicas avanzadas de Minería de Datos y Métodos Estadísticos sobre un dataset de Spotify (`spotify_dataset.csv`) con más de **827.000 registros**. El objetivo es descubrir patrones ocultos de consumo musical mediante el análisis de las relaciones entre usuarios, canciones, playlists y las letras de las canciones.

## Stack Tecnológico & Técnicas
* **Análisis de Datos Masivos:** Limpieza, filtrado y preprocesamiento de >800k filas.
* **Modelado Estadístico & Minería:** Reglas de Asociación (Algoritmo Apriori).
* **Procesamiento de Lenguaje Natural (NLP):** Tokenización, lematización, CountVectorizer, matrices TF-IDF, Grafos de correlación de palabras y Análisis de Sentimientos.
* **Conexión a APIs:** Extracción automatizada de letras de canciones en inglés.
* **Machine Learning No Supervisado (Clustering):** K-Means, Clustering Jerárquico Aglomerativo.
* **Reducción de Dimensionalidad & Visualización:** TruncatedSVD (LSA), PCA y t-SNE (Alineación con distancia Coseno).

---

## Estructura y Bloques del Proyecto

### 1. Preprocesamiento y Análisis Exploratorio (EDA)
* Filtrado masivo de datos por clúster de usuarios y limpieza de ruido estructural (nulos, comillas, espacios).
* Identificación de patrones de distribución de reproducciones (detección de *outliers* de usuarios con más de 13.000 escuchas).

### 2. Reglas de Asociación (Market Basket Analysis)
* **Nivel Canciones:** Construcción de matrices de transacciones independientes combinando canción-artista para evitar reglas triviales. Aplicación del algoritmo Apriori optimizando hiperparámetros (Soporte: 0.04, Confianza: 96%, Lift: 24.6) para eliminar redundancias y mapear la dominancia de consumo (ej. comportamiento de oyentes de *Daft Punk*).
* **Nivel Artistas & Playlists:** Extracción de reglas (Soporte: 0.08) representadas mediante grafos interconectados que revelan ecosistemas y fusiones de géneros (Pop/Rap).

### 3. Minería de Texto (NLP) en Títulos y Letras
* **Análisis de Playlists vs. Canciones:** Estudio semántico contrastando el lenguaje funcional/descriptivo de las listas frente al carácter narrativo/emocional de los temas mediante matrices documento-término y clústeres jerárquicos de palabras.
* **Análisis de Letras (Pop vs. Rap):** Integración con API externa para la extracción de letras en inglés. Comprobación de la Ley de Zipf en contextos artísticos. 
* **Modelado Semántico y Co-ocurrencia:** Mapeo de vecindades de palabras (asociación de "love-dead" en Pop y "yeah-money" en Rap).
* **Análisis de Sentimientos:** Clasificación y comparación del tono de las composiciones, concluyendo una mayor carga de polaridad negativa en el género urbano/rap.

### 4. Reducción Dimensional y Clustering de Artistas
Modelado de la similitud cultural de la audiencia mediante matrices binarias artista-usuario (>7.700 artistas filtrados):
* **Optimización frente a la dispersión (*Sparsity*):** La aplicación directa de K-Means y PCA sobre la matriz original generaba un efecto "embudo" debido a la alta dispersión.
* **Pipeline Avanzado:** Se resolvió aplicando normalización de vectores fila (aproximación a la Distancia Coseno), reducción dimensional con **TruncatedSVD (50 componentes)**, re-ajuste con K-Means y proyección local con **t-SNE**.
* **Enfoque Jerárquico Aglomerativo:** Demostró una superioridad interpretativa frente a K-Means, capturando nichos específicos con alta fineza cultural: subgrupos de habla hispana, rap urbano, rock clásico internacional e indie/folk.
