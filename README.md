# Del PBI a la Bolsa · Monitor macrofinanciero del Perú (2016–2025)

Dashboard en Power BI que conecta tres niveles de la economía peruana: el **PBI por sectores**, la **bolsa de Lima** y la **rentabilidad de cinco empresas líderes**. Responde una pregunta central: **¿la bolsa peruana se adelanta al ciclo del PBI?**

![Portada](01_portada.png)

## Respuesta corta

Sí, en ≈ 1 trimestre, sobre todo en los choques grandes. En 2016–2025, la correlación entre el crecimiento del PBI y el retorno del IGBVL es **0,28** en el mismo trimestre, sube a **0,60** cuando la bolsa va 1 trimestre antes y cae a **0,17** con 2 trimestres. Alrededor de la pandemia (2019–2023) llega a **0,85**. En tiempos normales, la relación se debilita.

## Páginas del informe

| Página | Pregunta que responde |
|---|---|
| Estructura del PBI | ¿Qué sectores pesan más en la economía? |
| Crecimiento del PBI | ¿Cuánto crece la economía y quién lo explica? |
| Bolsa vs PBI | ¿La bolsa anticipa al ciclo económico? |
| Rentabilidad empresarial (DuPont) | ¿Qué explica el ROE de cada empresa? |
| Hallazgos | Qué aprendimos y con qué límites |

![Estructura del PBI](02_estructura_pbi.png)
![Crecimiento del PBI](03_crecimiento_pbi.png)
![Bolsa vs PBI](04_bolsa_vs_pbi.png)
![DuPont](05_dupont.png)
![Hallazgos](06_hallazgos.png)

## Hallazgos

1. **La bolsa anticipa al PBI en ≈ 1 trimestre, sobre todo en los choques.** El IGBVL cayó en 2020-T1 y el PBI recién en 2020-T2. Fuera de los choques la relación es débil: entre 2016-T4 y 2025-T4 la bolsa se multiplicó 2,8 veces y el PBI creció 20,8 %.
2. **Más peso de Servicios, mismos grandes bloques.** Manufactura (–1,3 pp) y Minería e Hidrocarburos (–1,2 pp) perdieron peso; Servicios (+1,1 pp), Agropecuario (+0,8 pp) y Construcción (+0,6 pp) lo ganaron. El bloque no primario se mantuvo entre 68 % y 70 % del PBI.
3. **El bloque no primario explica el ciclo.** En la caída de 2020 (–10,9 %) Servicios restó 5,2 pp; en el rebote de 2021 (+13,4 %) aportó 5,9 pp.
4. **El BCRP tendió a sobreestimar el crecimiento.** En 6 de los 9 años entre 2017 y 2025, el PBI creció menos que la proyección de diciembre del BCRP.
5. **Mismo ROE, motores distintos.** En 2025 Alicorp tuvo el ROE más alto (33,9 %) por apalancamiento (8,1x); Buenaventura (19,3 %) por margen (45,2 %); InRetail (14,6 %) por rotación de activos. El ROE de las empresas no sigue al ciclo de su sector.

## Datos y fuentes

| Fuente | Datos | Frecuencia |
|---|---|---|
| [BCRP – BCRPData](https://estadisticas.bcrp.gob.pe/estadisticas/series/) | PBI por sectores (millones de S/ de 2007), índices de la BVL | Trimestral / mensual |
| BCRP – Reporte de Inflación de diciembre | Proyección de crecimiento del PBI del año siguiente | Anual |
| [SMV](https://www.smv.gob.pe) | Estados financieros consolidados de Alicorp, Buenaventura, Credicorp, InRetail y Unacem | Anual, 2016–2025 |

El IGBVL usado es el **S&P/BVL Peru General Index** (antes IGBVL), según la serie publicada por el BCRP.

## Modelo de datos

![Modelo de datos](07_modelo.png)

Modelo **constelación**: tres tablas de hechos que comparten dos dimensiones.

| Tabla | Tipo | Contenido |
|---|---|---|
| `Fac-Pbi` | Hechos | PBI por sector y trimestre |
| `Fac-BVL` | Hechos | Índices de la BVL por trimestre |
| `Fac-EEFF` | Hechos | Cuentas de estados financieros por empresa y año |
| `Dim_fecha` | Dimensión | Calendario con año, trimestre y periodo |
| `Dim_sector` | Dimensión | Sector y tipo de sector (primario, mixto, no primario) |
| `Proyecciones` | Apoyo | Proyecciones de crecimiento del BCRP |

## Medidas DAX destacadas

| Medida | Técnica |
|---|---|
| `PBI YoY %`, `PBI YTD` | Inteligencia de tiempo (`SAMEPERIODLASTYEAR`, `TOTALYTD`) |
| `Contribución pp` | `CALCULATE` + `ALL(Dim_sector)` para el aporte de cada sector al crecimiento |
| `Participación %`, `Cambio pp` | `ALL` / `ALLSELECTED` y variables (`VAR … RETURN`) |
| `PBI Base 100`, `IGBVL Base 100` | Ventana móvil de 4 trimestres (`DATESINPERIOD`) y `REMOVEFILTERS` |
| `Retorno IGBVL YoY % (1T antes)` | Rezagos con `DATEADD` |
| `Correlación 1T antes` | Correlación de Pearson con `ADDCOLUMNS`, `SUMX` y `AVERAGEX` |
| `Desfase de la Bolsa` | Parámetro de campos para elegir el rezago |
| `ROE DuPont` | Margen neto × rotación de activos × apalancamiento |
| `PBI YoY Sector Empresa` | `TREATAS` para llevar el sector de cada empresa al PBI |

## Limitaciones

Muestra corta (2016–2025) y una sola empresa por sector. Los estados financieros son anuales y el PBI trimestral; Buenaventura reporta en US$ y Credicorp es un banco, por lo que sus ratios se comparan con cautela. 2026 se excluye por estar incompleto. Las correlaciones son descriptivas, no prueban causalidad.

## Cómo abrirlo

1. Descarga `Del_PBI_a_la_Bolsa.pbix`
2. Ábrelo con [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito)
3. Navega con los botones de la portada (en Power BI Desktop: **Ctrl + clic**)

## Autor

**Julio Jefferson Rios Briceño** · Economía, UNMSM · Diciembre 2026
