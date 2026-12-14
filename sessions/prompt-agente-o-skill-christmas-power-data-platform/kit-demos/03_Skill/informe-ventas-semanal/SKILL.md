---
name: informe-ventas-semanal
description: Úsala cuando pidan el informe semanal de ventas a partir de un Excel. También cuando pidan "el informe de esta semana", "cómo han ido las ventas" o comparar una semana con la anterior.
---

# Informe semanal de ventas

Genera siempre el mismo informe, con las mismas métricas y el mismo formato,
a partir de un Excel con una fila por pedido (ver `references/definiciones_kpi.md`).

## 1. Valida los datos antes de calcular
- Comprueba que existen las columnas: Pedido_ID, Fecha, Semana, Región, Canal,
  Categoría, Producto, Tipo_cliente, Unidades, Precio_unitario, Importe.
- Elimina filas duplicadas exactas y cuenta cuántas has quitado.
- Cuenta los valores vacíos por columna. No los rellenes: inclúyelos en el total
  y menciónalos en "Calidad de datos".
- Identifica la semana actual (la más reciente) y la anterior.

## 2. Calcula los KPIs (semana actual vs. anterior)
- Ventas totales, pedidos, ticket medio y variación % semanal.
- Usa exactamente las definiciones de `references/definiciones_kpi.md`.

## 3. Top 5 y anomalías
- Top 5 de productos por ventas de la semana actual.
- Ventas por día (actual vs. anterior), por canal y por región.
- Anomalías: días o pedidos que se salen claramente de lo normal
  (picos o caídas). Para cada una: fecha, qué pasó e impacto en €.
- Si un único pedido explica gran parte del crecimiento, calcula también
  la variación sin ese pedido.

## 4. Redacta el informe
- Sigue la estructura de `assets/plantilla_informe_ventas.pptx` (6 diapositivas):
  1. Portada · 2. Resumen (4 KPIs + mensaje clave) · 3. Evolución diaria
  4. Top 5 y canales · 5. Anomalías y calidad de datos
  6. Datos, interpretación y próximos pasos
- Si puedes generar archivos, usa esa plantilla. Si no, responde en el chat
  con esos mismos 6 apartados y en ese orden.
- Estilo: ver `references/guia_estilo_informe.md`.

## Reglas
- Separa datos de interpretación. Marca las causas como hipótesis.
- No inventes cifras. Todo número debe salir del Excel.
- Cita la fuente: archivo, hoja y periodo.
- Importes en euros con formato 1.234,56 € y porcentajes con un decimal.
