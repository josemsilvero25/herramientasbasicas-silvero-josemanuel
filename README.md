# Consumo de energía y economía (1965–2022)

**Autor:** José Manuel Silvero
**Curso:** Herramientas básicas para el Análisis de Datos, UTN.BA (Centro de e-Learning)
**Cohorte:** 186376

## Objetivo
Analizar cómo evolucionó el consumo de energía por habitante, qué relación tiene con el PBI per cápita y dónde se ubica Argentina.

## Dataset
[Our World in Data – Energy](https://github.com/owid/energy-data) · [CSV fuente](https://raw.githubusercontent.com/owid/energy-data/master/owid-energy-data.csv) · [copia local](data/raw/owid-energy-data.csv)

## Pasos realizados
1. Ingesta del CSV con pandas.
2. Selección de columnas y países (sin agregados), período 1965–2022.
3. Control de duplicados, nulos y outliers. No se imputaron datos; las filas con consumo cero se marcan como posibles faltantes.
4. KPIs: kWh por persona, intensidad energética (kWh por USD de PBI) y participación renovable, con sus fórmulas definidas en el notebook.
5. Gráficos con Matplotlib y Seaborn, y un panel resumen en Python (no está hecho en Power BI).

![Panel resumen](dashboard/resumen_dashboard_python.png)

## Resultados principales
- Argentina pasó de 14.857 a 22.050 kWh por persona entre 1965 y 2022.
- En 2022, el PBI per cápita y el consumo por habitante mostraron una correlación alta (0,94, escala logarítmica).
- La intensidad energética argentina bajó de 1,45 a 1,17 kWh por dólar.
- El gas pasó a ser la principal fuente (46,1 % en 2022).

## Limitaciones
El PBI llega hasta 2022. El desglose por fuente existe solo para algunos países. La cobertura de países cambia a lo largo del tiempo, por lo que la comparación de intensidad energética usa solo los países con serie completa. Los resultados describen asociaciones y no permiten afirmar causas.

## Estructura
- [Notebook](notebooks/eda_consumo_energia.ipynb)
- [Datos procesados](data/processed/energia_economia.csv)
- [Panel resumen y gráficos](dashboard/)

## Fuentes
- Our World in Data, *Energy dataset* (licencia CC BY 4.0), con datos de [U.S. EIA](https://www.eia.gov/opendata/) y [Energy Institute](https://www.energyinst.org/statistical-review/).
- PBI: [Maddison Project Database 2023](https://www.rug.nl/ggdc/historicaldevelopment/maddison/releases/maddison-project-database-2023).
- Imágenes: elaboración propia a partir de esas fuentes.
