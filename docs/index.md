# Proyectos

[← Volver al portafolio](https://zelaznog-j.github.io/)

Casos de análisis geoespacial con el razonamiento y las decisiones detrás de cada resultado, no solo el producto final.

## Regularización de cubos Sentinel-2 para análisis fenológico

Flujo reproducible que armoniza imágenes Sentinel-2 en una grilla de 10 m, calcula NDVI y NDMI, y regulariza las series cada 16 días para explorar la fenología y preparar datos para aprendizaje automático.

[Ver resumen →](regularization-eodatacubes/index.md) · [Repositorio en GitHub](https://github.com/Zelaznog-J/regularization-EOdatacubes) · [Abrir notebook en Colab](https://colab.research.google.com/github/Zelaznog-J/regularization-EOdatacubes/blob/main/regularizacion_cubos_datos_v2.ipynb)

## Área quemada y severidad del incendio Penco–Lirquén con Sentinel-2

Estimación de la superficie quemada y su severidad en enero de 2026 con escenas Sentinel-2 consultadas por STAC, dNBR corregido, umbral de Otsu y validación con focos VIIRS: 5 392 ha en la comuna de Penco. Python, xarray, Dask y GeoPandas.

[Ver resumen →](incendio-penco/index.md) · [Repositorio en GitHub](https://github.com/Zelaznog-J/incendio-penco-sentinel2)

## Precipitación en Chile 2000–2025 con ERA5

Agregación temporal y espacial de 26 años de precipitación diaria ERA5, con índices de extremos tipo ETCCDI y tendencias por zona y ciudad. Python, xarray, Dask y GeoPandas.

[Ver resumen →](precipitacion-era5/index.md) · [Repositorio en GitHub](https://github.com/Zelaznog-J/exploring-era5-chile)

## Temperatura en Chile 2000–2025 con ERA5

Agregación de 26 años de temperatura diaria ERA5 (media, máxima y mínima), con índices de extremos tipo ETCCDI, grados-día y tendencias por zona y ciudad. Python, xarray, Dask y flox.

[Ver resumen →](temperatura-era5/index.md) · [Repositorio en GitHub](https://github.com/Zelaznog-J/exploring-era5-chile)

## Límites administrativos de Chile con Overture Maps

Extracción de país, regiones, provincias y comunas desde Overture Maps, consultando GeoParquet en S3 con DuckDB y exportando por nivel a GeoJSON y GeoPackage. Python, DuckDB y GeoPandas.

[Ver resumen →](overture/index.md) · [Repositorio en GitHub](https://github.com/Zelaznog-J/adm_bounds_overture)

## Límites administrativos reutilizables con FieldMaps

Notebook que consulta ~180 mil polígonos remotos de FieldMaps con DuckDB y exporta a GeoJSON los límites de cualquier país o región, con selección interactiva y sin editar consultas. Python, DuckDB, GeoPandas y Lonboard.

[Ver resumen →](fieldmaps/index.md) · [Repositorio en GitHub](https://github.com/Zelaznog-J/fieldmaps_boundaries)
