# Regularización de cubos Sentinel-2 para análisis fenológico

[Repositorio en GitHub](https://github.com/Zelaznog-J/regularization-EOdatacubes){ .md-button .md-button--primary }
[Abrir notebook en Google Colab](https://colab.research.google.com/github/Zelaznog-J/regularization-EOdatacubes/blob/main/regularizacion_cubos_datos_v2.ipynb){ .md-button }

## Resumen

El proyecto transforma adquisiciones irregulares de Sentinel-2 Collection 1 L2A en un cubo espacio-temporal regular para análisis fenológico y aprendizaje automático. Consulta escenas desde Element84 Earth Search v1 mediante STAC y permite seleccionar el área de estudio de forma interactiva; el ejemplo está centrado en Chillán Viejo, Región de Ñuble.

![Comparación de mapas NDVI de verano e invierno en el área de estudio](img/eodatacubes-ndvi.png)

| Aspecto | Detalle |
| --- | --- |
| Fuente | Sentinel-2 Collection 1 L2A, catálogo Element84 Earth Search v1 |
| Grilla | UTM 18S (EPSG:32718), resolución de 10 m |
| Regularización temporal | Mediana cada 16 días, interpolación lineal y suavizado Savitzky–Golay |
| Variables | Bandas B02, B03, B04, B08 y B11; índices NDVI y NDMI |
| Herramientas | Python, STAC, odc-stac, xarray, Dask y scikit-learn |

## Flujo de trabajo

1. Selección interactiva del área de interés y consulta de escenas por período y nubosidad.
2. Armonización de las bandas en una grilla UTM común, calibración de reflectancia y enmascaramiento con la banda SCL.
3. Cálculo de NDVI y NDMI, seguido de composiciones temporales de 16 días, interpolación y suavizado.
4. Exploración de mapas y series por píxel, validación del cubo y preparación de estructuras secuenciales y tabulares.
5. Zonificación fenológica no supervisada con K-Means y comparación de las firmas medias de NDVI por clase.

## Resultados y uso

El notebook produce un cubo xarray con dimensiones `(time, y, x)`, además de estructuras para modelos secuenciales y tabulares. La zonificación agrupa los píxeles en cinco clases fenológicas y permite contrastar sus mapas con las firmas temporales de NDVI.

El cuaderno principal está preparado para ejecutarse en Google Colab y también puede usarse localmente con las dependencias geoespaciales instaladas. Los parámetros de área, fechas, nubosidad y frecuencia temporal pueden ajustarse para cada análisis.

!!! warning "Consideraciones"
    La disponibilidad de escenas depende del catálogo STAC y las nubes pueden dejar períodos con poca observación. La interpolación y el suavizado reconstruyen la serie temporal; conviene revisar su efecto antes de interpretar cambios fenológicos.
