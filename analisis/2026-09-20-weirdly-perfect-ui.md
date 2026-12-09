# Weirdly Perfect UI — Kole Jain

[Video](https://youtu.be/neE6wOuBIP8) · [FIG local](../figma/2026/2026-09-20-weirdly-perfect-ui.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## (1) Tesis

Nadie lee una interfaz completa; el usuario llega con una pregunta y caza visualmente la respuesta. Por ello, los bordes, la diferenciación, los gráficos y el contraste no buscan embellecer la pantalla, sino volverla más rápida de escanear.

## (2) Decisiones

### 01:10–01:32 — Tarjeta de perfil (Alexandra Joy)

- **Problema → Cambio:** Botones desalineados u ocultos en un menú → Se mueven los iconos y Profile junto al avatar bajo un banner superior nuevo, y se estiran Send offer y Message hasta los márgenes.

- **Motivo:** En UI compactas cada pieza debe apoyar dos o más bordes; fabricar un borde superior ordena sin ocultar controles.

- **Evidencia:** Cuatro botones centrados pasan a alinearse bajo el banner y los dos inferiores tocan los bordes.

### 02:13–02:42 — Checklist de ancho completo

- **Problema → Cambio:** Texto largo indiferenciado difícil de recorrer aun añadiendo espacio en blanco → Se insertan avatares (Jeff, Alex), agrupación por fecha (Tomorrow, Next week) y horarios a la derecha.

- **Motivo:** Diferenciar el contenido permite encontrar cualquier tarea en cerca de un segundo y hace que la densidad juegue a favor.

- **Evidencia:** Seis líneas uniformes pasan a bloques separados por encabezados y anclas visuales.

### 03:21–03:56 — Tarjeta Expense report

- **Problema → Cambio:** Añadir comparativas en texto (vs $6,231 +57%) y un tooltip vuelve la pantalla más difícil de leer → Se reemplazan por barras horizontales comparativas con detalle bajo el cursor.

- **Motivo:** Los diagramas se comprenden al instante sin leer, evitando sacrificar legibilidad por querer explicar más.

- **Evidencia:** Tres cifras apiladas pasan a pares de barras con eje horizontal.

### 06:23–07:07 — Panel de ajustes (Safe)

- **Problema → Cambio:** Todos los chips predeterminados (Suggest only, Blank only, Stale > 30d, etc.) son azules y nada resalta → Se tornan grises los predeterminados dejando azul solo Suggest only.

- **Motivo:** El énfasis nace del contraste con los elementos vecinos; el color debe señalar cambios o prioridad.

- **Evidencia:** Cinco chips azules pasan a cuatro grises y uno azul.

### 07:22–07:54 — Dashboard Sales CRM

- **Problema → Cambio:** Tarjetas dentro de contenedores generan bordes duplicados y tres radios apilados → Se disuelven las tarjetas laterales usando una línea de columna y secciones (Rep Details, Activity).

- **Motivo:** El borde de columna cumple la función organizadora de la tarjeta sin ruido visual.

- **Evidencia:** Desaparecen los recuadros en la columna derecha y quedan filas agrupadas por encabezados.

## (3) Reglas para una futura skill UI/UX

Si elementos de distinta altura rompen el apilamiento de una lista o tarjeta, haz una sublínea o añade un cierre superior (como un banner), porque restaurar bordes continuos estructura el contenido sin esconder acciones (explícita, 01:16–01:50).

Si una barra de acciones usa iconos ambiguos, haz explícita su función mediante ubicación contextual o visuales universales en vez de depender de tooltips, porque sin reconocimiento inmediato el usuario adivina mientras espera (explícita, 03:58–04:16).

Si una fila densa incluye enlaces o categorías, haz que adopten convenciones familiares (subrayado azul) o chips con icono, porque comunican sin lectura previa y permiten cambiar etiquetas directo sin menús (explícita, 04:17–04:29).

Si un panel o menú tiene demasiados acentos de color, haz neutros los estados base y colorea únicamente excepciones o llamadas prioritarias, porque la jerarquía visual es relativa al entorno (explícita, 06:45–07:07).
