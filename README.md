# Delitos denunciados por municipio en Colombia
*Reported crime by municipality in Colombia*

[Español](#español) · [English](#english)

## Español

Datos abiertos de Aptología (https://www.aptologia.com), con licencia **CC BY 4.0**. Delitos denunciados por municipio en Colombia. Hay 290 estudios de origen y **cada fila trae `estudio_url`**, el enlace al estudio exacto en aptologia.com. El archivo `ESTUDIOS.csv` lista todos los estudios del repositorio con su título y periodo.

| Archivo | Contenido | Filas | Columnas |
|---|---|---|---|
| `data/delitos_por_municipio.csv` · `.parquet` | Delitos denunciados por municipio y tipo (12 meses) | 2,900 | `municipio`, `departamento`, `poblacion`, `delito`, `denuncias_12m`, `tasa_por_1000`, `tasa_nacional_por_1000`, `estudio_url`, `periodo` |

Cada tabla está en CSV (UTF-8) y en Parquet.

### Columnas
- `estudio_url`: URL del estudio exacto en aptologia.com / exact study URL on aptologia.com
- `periodo`: periodo de los datos / reference period
- `tasa_por_1000`: denuncias por 1.000 habitantes / reports per 1,000 inhabitants

### Metodología
Los precios salen de avisos públicos de arriendo y venta (precios pedidos, no de cierre). Se publican medianas, y una cifra solo aparece con al menos 30 avisos únicos (100 para ciudades y países en los indicadores generales). Detalle: https://www.aptologia.com/datos/metodologia

### Estudios de ejemplo
- https://www.aptologia.com/estudios/seguridad-delitos-por-habitante-abrego-colombia
- https://www.aptologia.com/estudios/seguridad-delitos-por-habitante-acacias-colombia
- https://www.aptologia.com/estudios/seguridad-delitos-por-habitante-acevedo-colombia
- https://www.aptologia.com/estudios/seguridad-delitos-por-habitante-aguachica-colombia
- https://www.aptologia.com/estudios/seguridad-delitos-por-habitante-aguazul-colombia

### Cómo citar
Fuente: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). Incluye el archivo `CITATION.cff`. Cuando uses una cifra, enlaza el `estudio_url` de su fila.

## English

Open data from Aptología (https://www.aptologia.com), licensed **CC BY 4.0**. Reported crime by municipality in Colombia. It draws on 290 source studies and **every row carries `estudio_url`**, the link to the exact study on aptologia.com. `ESTUDIOS.csv` lists every study in this repository with its title and period.

| File | Content | Rows |
|---|---|---|
| `data/delitos_por_municipio.csv` · `.parquet` | Reported crimes by municipality and type (12 months) | 2,900 |

Each table ships as CSV (UTF-8) and Parquet.

### Methodology
Prices come from public rent and sale listings (asking prices, not closing prices). Medians are published, and a figure only appears with at least 30 unique listings (100 for cities and countries in the general indicators). Details: https://www.aptologia.com/datos/metodologia

### How to cite
Source: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). See `CITATION.cff`. When you use a figure, link the `estudio_url` of its row.

Datos y estudios / Data and studies: https://www.aptologia.com/estudios
