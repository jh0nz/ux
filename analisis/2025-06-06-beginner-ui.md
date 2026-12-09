# Beginner UI — Kole Jain

[Video](https://youtu.be/AH_ugxmLeUM) · [FIG local](../figma/2025/2025-06-06-beginner-ui.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas y las atribuciones no se cotejaron independientemente.

## (1) Tesis

El diseño amateur se delata por la fricción en los flujos, la inconsistencia entre componentes y efectos que anteponen lo ornamental a la claridad. Al rediseñar una aplicación de recetas, Kole Jain demuestra que una interfaz pulida se logra eliminando ruido visual, sistematizando el espaciado y ofreciendo retroalimentación clara al interactuar.

## (2) Decisiones cronológicas

### 00:30 – Cubrir salidas en el flujo

- **Problema → Cambio:** La pantalla de alergias solo tenía seis opciones fijas; se añadió Search ingredients y Skip → arriba.

- **Motivo:** Sin buscador ni opción de omitir, el usuario siente fallos del flujo al instante.

- **Evidencia visible:** Aparecen la barra de búsqueda y el enlace Skip → junto a las seis tarjetas.

### 01:19 – Suavizar degradados y sombras

- **Problema → Cambio:** Start exploring usaba degradado azul-verde y Need To Try sombras duras; se pasó el botón a verde sólido y la sombra a gris claro (#D3D3D3, desenfoque 30, Y 3) o se quitó.

- **Motivo:** El exceso de efectos satura; menos ruido visual produce mejor diseño.

- **Evidencia visible:** Botón en color plano y tarjetas sin contornos oscuros.

### 02:05 – Aplicar cuadrículas y Auto Layout

- **Problema → Cambio:** Bloques apretados y chips (450 cals, Save) desalineados; se usaron cuadrículas (3 y 2 columnas), más espacio vertical en Coconut Pancakes y Auto Layout sin Vertical trim.

- **Motivo:** Dar aire agrupa naturalmente en móvil y da control exacto de márgenes.

- **Evidencia visible:** Mayor separación vertical en la receta y chips alineados dentro de la tarjeta.

### 02:55 – Estandarizar componentes y radios

- **Problema → Cambio:** Buscadores distintos y botones Skip → y ← Back dispares; se igualaron los buscadores, se fijó radio de 10 px en piezas pequeñas y se unificaron Skip y Back.

- **Motivo:** Estilizar distinto piezas equivalentes luce aficionado; estilos y variables cohesionan el diseño.

- **Evidencia visible:** Skip y Back comparten forma de píldora y tamaño.

### 03:44 – Unificar iconos y sustituir texto

- **Problema → Cambio:** Faltaba icono en tarjetas (Save en texto) y las categorías mezclaban estilos; se cambió Save por un marcador, se añadió icono de calorías y se unificaron en SVG desde una librería.

- **Motivo:** Sin iconos se lee más y se navega lento; estilos uniformes facilitan escanear.

- **Evidencia visible:** Desaparece Save en texto y las categorías comparten grosor.

### 05:05 – Retirar flechas y trazos redundantes

- **Problema → Cambio:** Había flechas verdes en carruseles y bordes oscuros en categorías y filtro; se quitaron flechas y trazos, atenuando el botón.

- **Motivo:** En móvil basta deslizar; bordes y flechas añaden ruido innecesario.

- **Evidencia visible:** Carruseles y categorías quedan limpios sin flechas ni contornos negros.

### 05:39 – Indicar respuesta interactiva

- **Problema → Cambio:** Start exploring y guardar no daban respuesta; el botón pasa a gris al clic (o carga) y guardar rellena el marcador poniendo un punto rojo en la barra inferior.

- **Motivo:** Evitar dudas sobre si se pulsó y confirmar dónde se guardó la receta.

- **Evidencia visible:** Botón gris tras clic y punto rojo sobre el marcador inferior.

## (3) Reglas para una futura skill UI/UX

Si usas iconos sin texto poco obvios en la navegación, haz uso de tooltips iniciales, porque orientan sin recargar la interfaz permanente (Explícita, 04:27).

Si mezclas estilos de iconos en una app, haz que pertenezcan a zonas y funciones distintas, porque separarlos evita que parezca inconsistencia (Explícita, 04:36).

Si diseñas gráficos de barras, haz uso de eje vertical con escala y una barra por período real, porque barras decorativas sin escala impiden leer métricas (Explícita, 06:38).

Si diseñas acciones con posible latencia o estados secundarios, haz explícitos los estados de carga y confirmación en los componentes, porque sin respuesta el usuario duda si funcionó (Inferida, 05:47).
