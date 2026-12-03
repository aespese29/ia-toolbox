# Prompts de la demo · Copilot se ha flipado

Prompts utilizados en la demo (Excel y PowerPoint), listos para copiar y reutilizar. Datos de ejemplo en [`Demo_Donaciones_ONG_ficticia.xlsx`](Demo_Donaciones_ONG_ficticia.xlsx) (hojas `Donaciones_Oct` y `Donaciones_Nov`, datos ficticios).

## 1 · Solo chat — Excel

Copilot analiza y explica, pero no modifica el archivo. Vídeo: [`01-solo-chat.mp4`](videos/01-solo-chat.mp4)

**Prompt 1**

```text
Revisa la hoja Donaciones_Oct y dime qué problemas de calidad de datos encuentras. No cambies nada todavía.
```

**Prompt 2**

```text
¿Cómo lo arreglarías tú, paso a paso?
```

## 2 · Editar con Copilot — Excel

Cambia a *Permitir edición* (o a *Plan* para ver los pasos antes). Usa la skill predeterminada `@clean-data`. Vídeo: [`02-editar-copilot.mp4`](videos/02-editar-copilot.mp4)

**Prompt 1 · limpieza**

```text
@clean-data Limpia la hoja Donaciones_Oct: elimina los duplicados, unifica el formato de fecha y los nombres de provincia, convierte los importes a número y resalta en amarillo las filas sin importe. Al terminar, dime qué has cambiado.
```

**Prompt 2 · resumen**

```text
Crea una hoja llamada Resumen_Oct con una tabla dinámica del importe total por Campaña y por Canal, y un gráfico de columnas con el total por Campaña.
```

## 3 · Convertirlo en skill — Excel

Con `@skill-builder`, a partir de la conversación (o grabando la tarea). Revisa nombre, descripción y pasos antes de guardar. Vídeo: [`03-convertir-skill.mp4`](videos/03-convertir-skill.mp4)

**Prompt**

```text
@skill-builder Convierte lo que acabamos de hacer (la limpieza de datos y la hoja de resumen con la tabla dinámica y el gráfico) en una skill llamada limpieza-donaciones. Debe trabajar siempre sobre la hoja activa y crear la hoja de resumen con el mismo formato.
```

**Prompt de ajuste (si hace falta)**

```text
Cambia la skill para que trabaje siempre sobre la hoja activa y no sobre la hoja Donaciones_Oct.
```

## 4 · Reutilizar la skill — Excel

Cambia a la hoja `Donaciones_Nov` e invoca la skill con `@` o desde el menú de skills. Vídeo: [`04-uso-skill.mp4`](videos/04-uso-skill.mp4)

**Prompt**

```text
@limpieza-donaciones Aplícala sobre la hoja activa.
```

## 5 · PowerPoint — Editar con Copilot

Del Excel limpio a la presentación para el patronato. Vídeo: [`05-ppt.mp4`](videos/05-ppt.mp4)

**Prompt 1 · crear** (sustituye `[referencia al libro de la demo]` por la referencia al archivo)

```text
Crea una presentación de 5 diapositivas para el patronato a partir de [referencia al libro de la demo]: portada, cifras clave de octubre, donaciones por campaña y canal, incidencias de datos que hemos corregido y próximos pasos. Estilo limpio y notas del orador en cada diapositiva.
```

**Prompt 2 · skill predeterminada «Revisar esta presentación»**

```text
Revisa esta presentación y dime cómo mejorar la historia diapositiva a diapositiva.
```
