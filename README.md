# Segmentación Estratégica de Clientes (Modelo RFM)

Proyecto de aprendizaje no supervisado desarrollado en **Python** sobre datos transaccionales de retail (*FreshMart*, `Retail_Invoices.xlsx`) para identificar perfiles de compra y diseñar estrategias de fidelización y marketing personalizado.

## Objetivo
Transformar un registro histórico a nivel de boleta en perfiles de comportamiento por cliente, descubriendo segmentos accionables que permitan optimizar campañas comerciales y retención.

## Metodología
- **Calidad de datos y EDA:** Revisión de valores faltantes, anomalías, distribuciones y correlaciones sobre más de 22.000 registros de boletas.
- **Ingeniería de características (RFM):** Agregación de la granularidad desde boleta (`InvoiceNo`) a cliente (`CustomerId`) calculando **Recencia**, **Frecuencia** y **Monto** (*price_total*), junto con sus transformaciones y escalamiento.
- **Modelado de Clustering:** Implementación y comparación de **K-Means** y **Clustering Jerárquico Aglomerativo**, determinando el número óptimo de clústeres.
- **Evaluación y Negocio:** Validación numérica de la calidad de los clústeres, visualización de los segmentos y caracterización descriptiva orientada a acciones de marketing.

## Tecnologías Utilizadas
`Python` • `Pandas` • `NumPy` • `Scikit-Learn` • `Matplotlib` • `Seaborn` • `Jupyter Notebook`
