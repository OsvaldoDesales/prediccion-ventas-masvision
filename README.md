# 📈 Predicción de ventas 2025 para Más Visión

> Modelo SARIMA con **1 % de error (MAPE)** en 2024, ≈75 % menos error que repetir el año anterior, y dashboard de 6 páginas en Power BI.

Proyecto de empresa aliada de la Profesión Científico de Datos (EBAC).
Autor: **Osvaldo Adrián Desales García**

![Dashboard](images/dashboard_resumen.jpeg)

## 🎯 Objetivo
Analizar las ventas 2022–2024 de Más Visión (red de ópticas) y predecir las ventas mensuales de 2025 para apoyar las metas comerciales por sucursal y por categoría.

## 🗂️ Datos
- 14,831 registros sucursal-mes (ene 2022 – dic 2024), 443 sucursales y 7 formatos (A–G).
- 4 categorías: Oftálmico, Solar, Lente de contacto y Otros.
- Hoja de descuentos mensuales por tipo de venta.
- ⚠️ Los datos pertenecen a una empresa aliada y **no se publican** (ver `data/README.md`).

## 🛠️ Herramientas
Python (pandas, NumPy, Matplotlib, Seaborn, statsmodels, scikit-learn) · Power BI · Jupyter

## 🔍 Proceso
1. **Limpieza y EDA** (`Etapa1_MasVision_Limpieza_EDA.ipynb`): diagnóstico de calidad, tratamiento de 21 registros con venta cero, integración de descuentos y detección de atípicos (de 9 a 17 columnas).
2. **Dashboard en Power BI**: 6 páginas interactivas (Resumen, Formatos, Categorías, Tendencia, Descuentos y simulador).
3. **Modelo predictivo** (`Etapa3_Prediccion_Ventas_2025_Machine_Learning.ipynb`): SARIMA(2,0,2)(1,0,0,12), entrenado con 2022–2023, probado en 2024 y reentrenado con todo el historial para predecir 2025. Incluye predicciones por categoría y por sucursal.

## 📊 Resultados

| Métrica (prueba 2024) | Valor |
|---|---|
| MAPE | 1.0 % |
| MAE | 288 |
| RMSE | 364 |
| R² | 0.62 |

- **Proyección 2025:** 363,234 ventas (+5.6 % vs 344,085 en 2024), con picos en noviembre y diciembre.
- **Por categoría:** error (MAPE 2024) entre 1.4 % y 2.8 %.
- **Por sucursal:** 407 sucursales con predicción individual; las 36 aperturas recientes (menos de 24 meses) usan el promedio de su formato.
- El 1 % corresponde al total de la red; por categoría el error es algo mayor.

![Predicción 2025](images/prediccion_2025.jpeg)

## 💡 Hallazgos principales
- La red **crece por aperturas** (399 → 443 sucursales), no porque cada sucursal venda más (66.7 → 67.2 por sucursal-mes). Sin aperturas, el crecimiento sería de ≈0.5–0.6 % anual.
- Noviembre y diciembre son los meses más fuertes.
- El formato F creció +11.1 % en 2024 y Solar es la categoría que más crece (+5.3 %).
- Un descuento de 50 % en Oftálmico se asocia con solo +1.1 % de venta por sucursal.

## ⚠️ Límites
- Solo 36 meses de historia y 12 de prueba.
- El modelo no conoce las aperturas futuras.
- Los datos no incluyen costos ni márgenes.

## 📁 Estructura del repositorio
- `Etapa1_...ipynb` y `Etapa3_...ipynb`: notebooks de limpieza/EDA y de predicción.
- `outputs/`: predicciones 2025 (total, por categoría y por sucursal).
- `presentaciones/`: presentaciones de resultados (PDF y PPTX).
- `images/`: capturas del dashboard y de las gráficas.
- `data/`: ver nota sobre los datos.

## ▶️ Cómo ejecutarlo
```bash
pip install -r requirements.txt
jupyter notebook
```
Coloca el archivo de datos en `data/` y ejecuta primero la Etapa 1 y luego la Etapa 3.

## 👤 Autor
Osvaldo Adrian Desales García