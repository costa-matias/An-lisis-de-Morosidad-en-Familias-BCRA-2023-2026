# Análisis de la evolucion de morosidad en Familias – BCRA 2023-2026

## Flujo de trabajo
- Extracción → Limpieza → Análisis → Visualización → Informe

## Objetivo
Analizar la evolución del riesgo crediticio en las familias argentinas entre 2023 y 2026 a partir de los datos oficiales del Informe sobre Bancos del Banco Central de la República Argentina (BCRA). El análisis busca identificar el momento en que el deterioro de la cartera se volvió estructural, qué productos específicos concentran el mayor nivel de impago y cuál es la magnitud real del problema expresada en pesos, cruzando estos hallazgos con el impacto macroeconómico del período (devaluación, inflación alta, tasas de interés reales positivas y aumento de la desocupación). 

## Fuentes de datos
- Informe sobre Bancos — Informes
- Organismo: Banco Central de la República Argentina (BCRA). 
- Período analizado: Enero 2023 — Marzo 2026 (frecuencia mensual). 
- Fuente oficial: https://www.bcra.gob.ar/

## Herramientas utilizadas
- **Excel / Power Query**:
  - Conversión de meses a filas (Unpivot) y fusión de tablas (Merge) para la consolidación de la serie histórica en una única tabla de hechos con más de 500 registros.
  - Creación de la columna Saldo_irregular_valor para calcular el dinero real en riesgo.
- **Python**:
  - Análisis exploratorio y exploración visual del dataset.
  - Manipulación de datos utilizando las librerías Pandas, Matplotlib y Seaborn.
- **Power BI**:
  - Modelado de datos implementando un Modelo en Estrella (Star Schema) para la conexión entre tablas de Hechos y Dimensiones.
  - Desarrollo de lógica analítica mediante medidas DAX para lograr un comportamiento dinámico en el reporte.
  - Dashboard dinámico para la obtención de información al detalle.


## Gráficos destacados

![Dashboard de Morosidad en familias](images/foto1.png)
![Morosidad de Cartera Total](images/foto2.png)
![Morosidad por producto](images/foto3.png)
![Saldo Irregular](images/foto4.png)
![Monto financiado por producto](images/foto5.png)

## Informe completo
Podés ver el informe completo del proyecto en formato PDF:  
[Informe de Morosidad en el Crédito a Familias - BCRA](reports/Informe%20Morosidad%20en%20el%20Cr%C3%A9dito%20a%20Familias%20Argentinas.pdf)

**Autor:**  
**Matías Costa**  
Data Analyst | Estudiante de Licenciatura en Informática  
Año: 2026
