# Definiciones de KPI

| KPI | Fórmula | Formato |
|---|---|---|
| Ventas totales | Suma de Importe | 1.234,56 € |
| Pedidos | Nº de Pedido_ID distintos | 1.234 |
| Unidades | Suma de Unidades | 1.234 |
| Ticket medio | Ventas totales / Pedidos | 12,34 € |
| Variación semanal | Ventas semana actual / Ventas semana anterior − 1 | +12,3 % |
| Peso de canal | Ventas del canal / Ventas totales | 45 % |

Reglas de cálculo
- Calcula siempre después de quitar duplicados exactos.
- Las filas con Región vacía cuentan en los totales; en el desglose por región
  aparecen como "Sin región".
- Un pedido es anómalo si su importe supera 10 veces el ticket medio de la semana.
- Un día es anómalo si sus ventas, o las de un canal, se desvían más de un 50 %
  de la media de ese día de la semana o de los días cercanos.
