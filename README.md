# Segmentación de Clientes y Patrones de Compra — Aprendizaje No Supervisado

Proyecto de **Machine Learning no supervisado** orientado a identificar segmentos de clientes y patrones de compra conjunta (venta cruzada) a partir de transacciones reales de comercio electrónico (*Online Retail*, GBP). El flujo sigue criterios de auditoría de datos y aseguramiento de calidad: **limpieza trazable**, **ingeniería RFM extendida**, **reducción dimensional con PCA**, **comparación entre K-Means y GMM** y **reglas de asociación con Apriori validadas temporalmente**.

## Problema y enfoque

En retail digital no existen etiquetas previas de tipo de cliente; el objetivo es transformar registros transaccionales en segmentos accionables y reglas de recomendación confiables:

1. **Unidad cliente (PCA + Clustering):** agrupar hábitos de consumo usando seis métricas RFM extendidas.
2. **Unidad factura (Apriori):** descubrir combinaciones de productos comprados en la misma cesta y comprobar si las reglas persisten en el tiempo.

## Datos y auditoría de limpieza

Se utilizó el dataset `Online Retail.xlsx` (comercio basado en Reino Unido, 37 países, fecha de referencia `10/12/2011`), verificando su integridad con huella **SHA-256**.

| Etapa | Registros | Eliminados |
| :--- | :---: | :---: |
| Original | 541,909 | 0 |
| Campos esenciales válidos (sin `CustomerID` nulo) | 406,829 | 135,080 |
| Sin duplicados exactos | 401,604 | 5,225 |
| Ventas positivas sin cancelaciones (`Quantity > 0`, `UnitPrice > 0`) | 392,692 | 8,912 |
| Códigos de mercancía estándar (`^[0-9]{5}[A-Z]*$`) | 391,150 | 1,542 |
| Factura con cliente único | **391,150** | 0 |

El dataset limpio concentra **4,334 clientes**, **18,402 facturas** y **3,659 productos**.

> Por tamaño (~23.7 MB) y buenas prácticas, `Online Retail.xlsx` no se incluye en el repositorio. Referencia del estudio base: [MDPI (2023)](https://www.mdpi.com/2813-2203/2/4/42).

## Ingeniería de características y PCA

Se construyeron 6 variables por `CustomerID` (`Recency`, `Frequency` por facturas distintas, `Monetary`, `TotalQuantity`, `UniqueProducts` y `AverageTicket`), aplicando `log1p(x)` y `StandardScaler` para reducir asimetría.

- **PCA (`n_components=2`, `svd_solver="full"`):** conserva el **83.27 %** de la varianza total (`PC1`: **65.86 %**, dominada por gasto y cantidad; `PC2`: **17.41 %**, ticket y recencia), con un error cuadrático medio de reconstrucción de **0.1673**.

## Resultados: K-Means vs. GMM

Ambos modelos evaluaron $k \in [2, 8]$ sobre los mismos componentes PCA (`seed=42`, mínimo `2 %` de clientes por grupo), seleccionando **$k = 2$** por mayor coeficiente de silueta.

| Métrica | K-Means (`k=2`) | GMM (`k=2`) |
| :--- | :---: | :---: |
| **Silueta** *(mayor es mejor)* | **0.4376** | 0.3790 |
| **Davies-Bouldin** *(menor es mejor)* | **0.8446** | 0.9683 |
| **Calinski-Harabasz** *(mayor es mejor)* | **4,493.29** | 3,215.37 |
| **Grupo mínimo (%)** | 44.39 % | 46.33 % |
| **ARI medio** *(estabilidad entre semillas)* | 0.9884 | **0.9997** |

### Perfiles de clientes (medianas — K-Means)

| Segmento | Clientes | Recencia (días) | Frecuencia (facturas) | Gasto (£) | Ticket promedio (£) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **G0 — Clientes frecuentes / alto valor** | 1,924 | 22.0 | 5.0 | **1,837.60** | 373.18 |
| **G1 — Clientes ocasionales / menor recencia** | 2,410 | 100.0 | 1.0 | 324.70 | 210.41 |

*Lectura:* **K-Means** ofrece la mejor separación geométrica en el espacio PCA (y muy alta estabilidad), mientras que **GMM** logra una consistencia casi perfecta entre semillas (`ARI = 0.9997`). Los segmentos orientan estrategias diferenciadas de fidelización y reactivación, sin implicar causalidad sobre compras futuras.

## Reglas de asociación (Apriori) y validación temporal

Se ordenaron las **18,402** facturas cronológicamente: **14,721 (80 %)** para descubrimiento y **3,681 (20 %)** para comprobación temporal posterior (desde el `27/10/2011`).

- Parámetros: `min_support=0.02`, `min_confidence=0.35`, `min_lift > 1.0`, `max_itemset_len=3`.
- Se obtuvieron **85 reglas** en descubrimiento; **17 (20.00 %)** mantienen los tres umbrales en el periodo posterior.

| Regla | Soporte | Confianza | Lift | Soporte (prueba) | Confianza (prueba) | Lift (prueba) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `22697 + 22699 → 22698` | 2.32 % | 71.40 % | **22.08** | 1.30 % | 77.42 % | **35.62** |
| `22698 → 22697 + 22699` | 2.32 % | 71.85 % | **22.08** | 1.30 % | 60.00 % | **35.62** |
| `22697 → 22698 + 22699` | 2.32 % | 56.62 % | 22.05 | 1.30 % | 55.17 % | 35.02 |
| `22698 + 22699 → 22697` | 2.32 % | **90.48 %** | 22.05 | 1.30 % | **82.76 %** | 35.02 |

*(Productos: `22697` GREEN, `22698` PINK y `22699` ROSES REGENCY TEACUP AND SAUCER — fuerte asociación de colección, no causalidad.)*

## Estructura del repositorio

```text
retail-customer-segmentation/
├── README.md
├── requirements.txt
├── .gitignore
├── tareas_fc_grupo_5_final (1).py
└── Tareas-FC-Grupo-5.pdf
```

## Cómo ejecutarlo

1. Instala las dependencias:

```bash
pip install -r requirements.txt
```

2. Coloca `Online Retail.xlsx` en la carpeta raíz de trabajo y ejecuta:

```bash
python "tareas_fc_grupo_5_final (1).py"
```

El script genera automáticamente las tablas en CSV y figuras (`fig1.png`–`fig5.png`) dentro de `resultados_retail_grupo5/`.
