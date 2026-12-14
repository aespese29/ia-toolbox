# Diccionario de datos · ventas_semana.xlsx

Tabla `Ventas` (hoja Ventas). Una fila por pedido.

| Campo | Descripción | Tipo |
|---|---|---|
| Pedido_ID | Identificador único del pedido | Texto |
| Fecha | Fecha del pedido | Fecha |
| Semana | Semana ISO (50 = 7–13 dic 2026 · 51 = 14–20 dic 2026) | Número |
| Región | Norte, Sur, Este, Centro, Islas | Texto |
| Canal | Tienda física, Online, Marketplace | Texto |
| Categoría | Dulces, Decoración, Regalos, Juegos | Texto |
| Producto | Nombre del producto | Texto |
| Tipo_cliente | Particular o Empresa | Texto |
| Unidades | Unidades del pedido | Número |
| Precio_unitario | Precio por unidad, IVA incluido (€) | Moneda |
| Importe | Unidades × Precio_unitario (€) | Moneda |

## KPIs
- **Ventas totales**: suma de Importe.
- **Pedidos**: número de Pedido_ID distintos.
- **Ticket medio**: Ventas totales / Pedidos.
- **Variación semanal**: (Ventas semana actual / Ventas semana anterior) − 1.
- **Unidades**: suma de Unidades.

Datos ficticios para la demo «Prompt, agente o skill» · Christmas Power Data Platform 2026.
