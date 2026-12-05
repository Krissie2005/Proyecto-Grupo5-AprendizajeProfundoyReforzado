# Grupo 5 --- Reconocimiento y clasificación de foraminíferos

**Universidad de Guayaquil · Paralelo 6-2**\
**Asignatura:** Aprendizaje Profundo y Reforzado\
**Fecha:** 5 de diciembre de 2026

Este repositorio contiene nueve notebooks organizados en tres etapas
---preprocesamiento, réplica y propuesta alternativa--- para clasificar
imágenes de foraminíferos en los niveles binario, género y especie.

## 1. Estructura del proyecto

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Etapa              Binario                                               Género                                           Especie
  ------------------ ----------------------------------------------------- ------------------------------------------------ --------------------------------------------------
  Preprocesamiento   `00A_Dataset_Binario_Grupo5.ipynb`                    `00B_Dataset_Genero_Grupo5.ipynb`                `00C_Dataset_Especies_Grupo5.ipynb`

  Réplica ResNet50   `01_Replica_Binario_ResNet50_Grupo5.ipynb`            `03_Replica_Genero_ResNet50_Grupo5.ipynb`        `05_Replica_Especies_Resnet50_Grupo5.ipynb`

  Propuesta          `02-propuesta-densenet201-binario-grupo5 (1).ipynb`   `04_Propuesta_Genero_mobilenetv2_Grupo5.ipynb`   `06_Propuesta_Especies_Densenet201-Grupo5.ipynb`
  alternativa                                                                                                               
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 2. Entorno de ejecución y versiones

Los notebooks fueron preparados para ejecutarse principalmente en
**Kaggle Notebooks**, con Internet habilitado. Se recomienda activar una
GPU disponible para reducir el tiempo de inferencia y entrenamiento.

Versiones registradas en los notebooks de género y especie:

-   Python: **3.13.16**
-   TensorFlow: **2.21.0**
-   Keras: **3.13.2**
-   Semilla aleatoria: **0**
-   Tamaño de entrada: **224 × 224 píxeles**, RGB
-   Partición de validación: **20 %**
-   Librería de entrenamiento de las réplicas: **MiSo**, instalada sin
    dependencias (`--no-deps`) y acompañada de adaptaciones de
    compatibilidad para Keras 3.

Los notebooks binarios registran un kernel Python 3.10 en sus metadatos;
sin embargo, las versiones efectivas de TensorFlow y Keras deben
verificarse en la salida de las celdas de diagnóstico del entorno. No se
debe asumir que el kernel declarado equivale a la versión de Python de
la sesión remota de Kaggle.

Las versiones de paquetes del entorno pueden cambiar con el tiempo. Para
una reproducción controlada, registrar en la ejecución las versiones que
imprimen los notebooks y utilizar, en lo posible, el mismo entorno de
Kaggle.

## 3. Fuente de datos

Los cuadernos utilizan el registro público de Zenodo:

-   **Registro:** https://zenodo.org/records/18310748
-   **DOI:** `10.5281/zenodo.18310748`
-   **Archivo principal:** `All images.zip` (imágenes WebP).

El repositorio público no incluye el XML privado con las anotaciones
individuales originales. Por este motivo, los cuadernos de
preprocesamiento reconstruyen las etiquetas mediante los modelos ONNX y
los catálogos taxonómicos distribuidos en el registro.

## 4. Orden recomendado para reproducir el proyecto

Ejecutar los notebooks en este orden. Se recomienda usar la opción **Run
All** y esperar a que cada etapa termine antes de iniciar la siguiente.

### Paso 1. Preparar los conjuntos de datos

1.  Abrir `00A_Dataset_Binario_Grupo5.ipynb` y ejecutar todas las
    celdas. Descarga las imágenes y `model.onnx`, aplica la
    clasificación binaria, organiza las imágenes en las carpetas de
    clase y las convierte a JPG.
2.  Abrir `00B_Dataset_Genero_Grupo5.ipynb` y ejecutar todas las celdas.
    Aplica el filtro binario y la clasificación con `model_genus.onnx`,
    usando `network_info_genus.xml` para organizar las imágenes en 20
    géneros.
3.  Abrir `00C_Dataset_Especies_Grupo5.ipynb` y ejecutar todas las
    celdas. Aplica el filtro binario y la clasificación con
    `model_species.onnx`, usando `network_info_species.xml` para
    organizar las imágenes en las carpetas de especie.

Los cuadernos de preprocesamiento generan archivos JPG y ZIP en el
espacio de trabajo de Kaggle (`/kaggle/working`). Cuando el notebook de
entrenamiento utiliza un dataset publicado o agregado como entrada de
Kaggle, primero se debe publicar o adjuntar el ZIP generado y actualizar
la ruta del dataset en la celda de configuración del notebook
correspondiente.

### Paso 2. Ejecutar las réplicas ResNet50

4.  Ejecutar `01_Replica_Binario_ResNet50_Grupo5.ipynb`.
5.  Ejecutar `03_Replica_Genero_ResNet50_Grupo5.ipynb`.
6.  Ejecutar `05_Replica_Especies_Resnet50_Grupo5.ipynb`.

En cada cuaderno, comprobar que la ruta de entrada apunta al dataset
correcto y que Kaggle detecta el acelerador disponible. Las réplicas
configuran semilla `0`, validación del `20 %` y arquitectura ResNet50
mediante transferencia de aprendizaje (`resnet50_tl`). En los niveles
taxonómicos se utiliza `min_count = 10`; por ello, en especie se
excluyen las clases con menos de diez imágenes.

### Paso 3. Ejecutar las propuestas alternativas

7.  Ejecutar `02-propuesta-densenet201-binario-grupo5 (1).ipynb` para la
    propuesta binaria con DenseNet201.
8.  Ejecutar `04_Propuesta_Genero_mobilenetv2_Grupo5.ipynb` para la
    propuesta de género con MobileNetV2.
9.  Ejecutar `06_Propuesta_Especies_Densenet201-Grupo5.ipynb` para la
    propuesta de especie con DenseNet201.

Estas propuestas permiten comparar las arquitecturas alternativas con
sus respectivas réplicas. Mantener la misma fuente de datos y partición
cuando se realice la comparación.

## 5. Parámetros principales

  -----------------------------------------------------------------------
  Parámetro               Réplicas ResNet50       Propuestas alternativas
  ----------------------- ----------------------- -----------------------
  Semilla                 `0`                     `0`

  Validación              `0.20`                  `0.20`

  Entrada                 `224 × 224 × 3`         `224 × 224 × 3`

  Binario                 `batch_size = 64`;      Revisar configuración
                          `min_count = 10`        del notebook
                                                  DenseNet201

  Género                  `min_count = 10`;       MobileNetV2:
                          arquitectura            `batch_size = 32`,
                          `resnet50_tl`           entrenamiento en dos
                                                  fases

  Especie                 `min_count = 10`;       DenseNet201,
                          arquitectura            `min_count = 10`
                          `resnet50_tl`           
  -----------------------------------------------------------------------

En MobileNetV2 se aplica aumento de datos (volteos, rotación, zoom y
contraste), una primera fase con la base preentrenada congelada y una
segunda fase de ajuste fino de las últimas 40 capas convolucionales,
manteniendo congeladas las capas BatchNormalization.

## 6. Compatibilidad con Keras 3

Las réplicas basadas en MiSo incluyen adaptaciones de compatibilidad
porque algunas interfaces del paquete corresponden a Keras 2, mientras
que el entorno usado en Kaggle dispone de Keras 3. Entre los ajustes
presentes en los notebooks se encuentran la redirección de
`Model.fit_generator` hacia `Model.fit`, la adaptación de `Optimizer.lr`
y de funciones de lectura/escritura de la tasa de aprendizaje, además de
ajustes para acceder a salidas de capas y guardar modelos.

**Importante:** ejecutar las celdas de instalación y compatibilidad en
el orden original. No omitir los parches ni instalar versiones
adicionales de TensorFlow/Keras a mitad de la ejecución, ya que podrían
cambiar el entorno esperado por MiSo.

## 7. Resultados y artefactos

Al terminar cada notebook, conservar:

-   El notebook ejecutado con sus salidas visibles.
-   Las métricas de evaluación (Accuracy, Precision, Recall y F1-Score).
-   Matriz de confusión y reporte por clase, cuando se generen.
-   Curvas de entrenamiento y validación.
-   Modelo guardado (`.keras` u otro formato producido por el notebook).
-   CSV, logs y ZIP del conjunto procesado.

Los notebooks de género y especie contienen salidas de ejecución usadas
para el informe del grupo. **Los notebooks de entrenamiento binario
fueron entregados sin las salidas finales guardadas**; por tanto, para
obtener y reportar sus métricas es necesario volver a ejecutarlos. No
deben atribuirse al Grupo 5 métricas binarias tomadas del artículo o
estimadas a partir del código.

## 8. Consideraciones metodológicas

-   En el flujo binario, `model.onnx` asigna las clases Microfósiles y
    Fragmentos. Estas etiquetas son **pseudoetiquetas generadas por un
    modelo**, no anotaciones independientes hechas manualmente por
    especialistas.
-   En género y especie, el filtrado jerárquico utiliza `model.onnx`
    para conservar los ejemplares intactos y después el modelo ONNX
    taxonómico para asignar las categorías.
-   El catálogo de especie parte de 44 clases. Al entrenar con
    `min_count = 10`, las ejecuciones documentadas quedan en 42 clases
    efectivas y 10.993 imágenes.
-   Las comparaciones con el estudio original deben interpretarse
    considerando que el conjunto público no contiene las anotaciones XML
    individuales originales y que el grupo reconstruyó las etiquetas
    mediante inferencia.

## 9. Solución de problemas

-   **No se encuentra el dataset:** adjuntar el ZIP generado como
    entrada del notebook de Kaggle y actualizar la variable `ruta_datos`
    o la ruta equivalente.
-   **No aparece GPU:** comprobar la configuración del acelerador en
    Kaggle. Los notebooks ONNX pueden recurrir a CPU si CUDA no está
    disponible, aunque el procesamiento será más lento.
-   **Error de dependencias o Keras:** reiniciar la sesión, ejecutar las
    celdas de instalación y compatibilidad en orden y verificar las
    versiones impresas.
-   **Almacenamiento insuficiente:** revisar el espacio disponible antes
    de extraer `All images.zip`. En el notebook binario se puede limitar
    el número de imágenes por clase mediante `MAX_IMAGENES_POR_CLASE`;
    si se modifica, documentar que se trabajó con un subconjunto.
-   **Resultados diferentes:** verificar semilla, partición, versiones
    de librerías, dataset exacto y disponibilidad de GPU. El hardware y
    las versiones pueden afectar el tiempo y, en algunos casos, los
    resultados.

## 10. Integrantes

-   Echeverria Montenegro, Kristel Elizabeth
-   Lamilla Cobeña, Leandro Javier
-   Marcillo Moncayo, Elvis Alejandro
-   Veliz Ozaeta, Jazmany Arturo

## Referencias

Thiam, A., et al. (2026). *Automated recognition of Meso-Cenozoic
foraminifera from Senegalese sedimentary deposits using convolutional
neural networks*. PeerJ. https://pubmed.ncbi.nlm.nih.gov/42376048/

Thiam, A., et al. (2026). *Automated recognition of Meso-Cenozoic
foraminifera from Senegalese sedimentary deposits using convolutional
neural networks* \[Conjunto de datos y modelos\]. Zenodo.
https://zenodo.org/records/18310748
