# 📊 Análisis Estratégico de Ventas en E-commerce (TPI — Business Intelligence)

Proyecto Final Integrador desarrollado bajo el rol de **DataWise Consulting** para una empresa de retail/supermercado online con operación multirregional en Argentina. El objetivo del proyecto fue transformar datos transaccionales aislados en un modelo consolidado, un tablero interactivo y recomendaciones estratégicas orientadas a maximizar ingresos y optimizar el inventario.

🔗 **Enlaces del Proyecto:**
* 📈 **[Dashboard Interactivo en Looker Studio](https://datastudio.google.com/u/0/reporting/311f9436-9ea5-452a-a386-2320ab32ed4a/page/JJuDG)**
* 📑 **[Carpeta Completa en Google Drive](https://drive.google.com/drive/folders/1r9d-Xx7_rJpnG8PD354Iepv4O8x-B3YL?usp=sharing)**

---

## 🎯 Problema de Negocio
La compañía contaba con registros operativos distribuidos en 5 fuentes sin integrar, lo que impedía:
* Conocer la facturación neta real frente a órdenes pendientes o canceladas.
* Identificar estacionalidad, categorías líderes y productos de mayor rotación.
* Evaluar el desempeño por región geográfica y las preferencias en medios de pago.

---

## 🛠️ Arquitectura de Datos y Proceso ETL (Google Sheets)
Se diseñó un **modelo relacional en estrella** integrando 5 tablas originales (`Ventas`, `Clientes`, `Productos`, `Métodos de Pago` y `Categorías`):
1. **Limpieza y Calidad de Datos:** Eliminación de **29 registros duplicados** (pasando de 3.029 filas crudas a **3.000 transacciones únicas**) y normalización de formatos numéricos en precios unitarios.
2. **Consolidación y Modelado:** Cruce de dimensiones mediante `BUSCARV`, cálculo de facturación por línea (`Cantidad × Precio_Unitario`) y segmentación por estado de orden (`Completa`, `Pendiente`, `Cancelada`).
3. **Estadística Descriptiva:** Cálculo de métricas mensuales (media, mediana y desviación estándar) sobre operaciones efectivas.

---

## 📌 KPIs Principales (Ventas Completadas)

| Métrica | Valor | Detalle |
| :--- | :---: | :--- |
| **Ingresos Totales Efectivos** | **$87.729,89** | 84,1% de las órdenes registradas |
| **Transacciones Completadas** | **2.523** | Sobre un total de 3.000 órdenes únicas |
| **Ticket Promedio** | **$34,77** | Por operación completada |
| **Ingresos Pendientes de Cobro** | **$14.985,96** | 467 órdenes en estado *Pendiente* |
| **Ventas Canceladas** | **$387,34** | 10 órdenes canceladas |

---

## 🔍 Principales Hallazgos

### 1. Evolución Temporal y Estacionalidad
* **Promedio mensual:** $7.310,82 | **Mediana:** $7.730,65 | **Desviación estándar:** $2.299,81.
* **Picos de demanda:** **Diciembre ($8.868,51)** y **Marzo ($8.837,72)** marcan los máximos anuales impulsados por festividades e inicio del ciclo escolar/otoño.
* **Anomalía detectada:** Enero registra $255,98 debido a que la captura histórica de datos inició el 31/01/2024; entre febrero y diciembre la operación mantiene un piso estable superior a $7.000 mensuales.

### 2. Categorías y Productos Estrella
* **Concentración del 56,6% en 3 categorías:** **Carnicería ($23.482,51 / 26,8%)**, **Lácteos ($13.374,94 / 15,2%)** y **Congelados ($12.808,33 / 14,6%)** lideran la facturación.
* **Top 3 Productos:** *Asado* ($7.596,96), *Pizza congelada* ($4.696,80) y *Queso rallado* ($4.442,13).

### 3. Distribución Regional y Medios de Pago
* **Desempeño geográfico:** **Buenos Aires** concentra el **36,5%** ($32.039,01), seguida por **Centro** ($16.819,73 / 19,2%) y **Patagonia** ($15.577,79 / 17,8%). **NOA** presenta la menor participación ($2.226,87 / 2,5%).
* **Medios de pago:** **Mercado Pago** ($26.326,25 / 30,0%) y **Transferencia** ($22.053,22 / 25,1%) representan más de la mitad de los ingresos, mientras que **Tarjeta de Crédito** alcanza solo el **8,8%** ($7.702,69).

---

## 💡 Recomendaciones Estratégicas
1. **Recuperación de ingresos retenidos ($14.985,96):** Implementar flujos automatizados de recordatorio de pago (email/WhatsApp) para convertir las 467 órdenes en estado *Pendiente*.
2. **Planificación de stock y combos:** Asegurar abastecimiento prioritario en *Carnicería, Lácteos y Congelados* previo a marzo y diciembre, creando packs promocionales alrededor de productos ancla como el *Asado*.
3. **Impulso a Tarjeta de Crédito y expansión regional:** Ofrecer cuotas sin interés con tarjeta para elevar el ticket promedio ($34,77) y lanzar campañas de envío bonificado en **NOA y NEA** para reducir la dependencia comercial de Buenos Aires.

---

## 🧰 Herramientas Utilizadas
* **Google Sheets:** Limpieza, normalización ETL, modelado relacional y estadística descriptiva.
* **Looker Studio:** Diseño de dashboard interactivo con filtros dinámicos por región, método de pago y categoría.
* **Google Slides & Docs:** Documentación técnica y storytelling ejecutivo.

---
**Autora:** Abril Salgado Vaccarezza — *Licenciatura en Ciencia de Datos*
