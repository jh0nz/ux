# Dashboard Flaws — Kole Jain

[Video](https://youtu.be/Ksx9C2-3yMo) · [FIG local](../figma/2026/2026-06-20-dashboard-flaws.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## Tesis

Diseñar un dashboard atractivo es fácil, pero orquestar uno usable exige que los datos dicten la forma visual, dosificar funciones según su jerarquía y diseñar los estados ocultos. La calidad del producto depende tanto de los elementos visibles como de la interfaz que solo emerge al interactuar.

## Decisiones de diseño

### 00:35 — Tabla Employee Management System: Tabla lógica sin forma guiada por datos → convierte Department y Employment en chips, alinea # Years a la derecha, trunca Email y atenúa filas inactivas → hay pocos valores fijos, la alineación respeta el valor posicional, truncar libera espacio y atenuar distingue inactivos. (Antes/después 01:06: texto plano pasa a chips y filas grises).

### 01:19 — Proposal Activity: Usar una tabla para actividad temporal dificulta leerla → convierte las filas en un timeline dentro de un sidebar pop-out o segunda columna → es más fácil seguirlo cronológicamente que una columna Timestamp. (Antes/después 01:30: de tabla a tarjetas con avatares y badges).

### 02:10 — Incident Tracking: Rastrear fechas en Period para ver evolución temporal → añade arriba un gráfico de barras (214 Total) → como el dato tiene dimensión temporal, el gráfico resume la distribución al instante. (Antes/después 02:12: solo tabla frente a gráfico superior más tabla).

### 02:40 — Panel Share database: Fijar compartir en un lateral y mostrar botones rojos remove satura la vista → mueve Share a un popover con buscador y revela la «X» (Delete) solo en hover → evita cambiar de página y ahorra espacio en acciones secundarias. (Antes/después 03:06–03:15: botones «remove» fijos frente a «X» con tooltip en hover).

### 03:51 — Onboarding inicial: Mostrar un dashboard saturado o un modal de seis viñetas (Welcome to Superbase) que se olvida al cerrarlo → usa tooltips secuenciales (Add a row, Grouping) o un Getting started checklist en la esquina → secuencia la funcionalidad sin abrumar. (Antes/después 04:13: modal genérico frente a checklist progresivo).

## Reglas para skill UI/UX

Si una tabla tiene urgencia o responsables frecuentes, haz que el color de los chips nazca del dato (triángulo rojo en Critical) y añade avatares, porque el color resalta lo urgente y los avatares agilizan identificar personas frente a leer texto. (Explícita — 01:58)

Si una acción secundaria compite por espacio en filas o celdas (copiar celda o acciones de lista), haz que aparezca solo en hover o al deslizar, porque debe ubicarse abajo en el Spectrum of Explicitness frente a controles globales visibles. (Explícita — 03:27, 03:38)

Si una vista densa requiere filtros, agrupación, orden o comentarios, haz que vivan en popovers, drawers o indicadores discretos (triángulo amarillo en celda), porque mantienes funcional la tabla sin páginas dedicadas. (Explícita — 05:15)

Si una barra de herramientas usa iconos sin texto o etiquetas ambiguas, haz que muestren un tooltip descriptivo en hover, porque debes asumir que el usuario no entenderá todos los iconos por sí solo. (Explícita — 06:16)
