# Every UI Concept — Kole Jain

[Video](https://youtu.be/EcbgbKtOELY) · [FIG local](../figma/2026/2026-03-14-every-ui-concept.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## (1) Tesis

Kole Jain sostiene que diseñar buenas interfaces exige dominar principios visuales básicos para comunicar estructura, jerarquía y acciones sin depender de instrucciones escritas. Al combinar espaciado intencional, tipografía contenida, color funcional, profundidad y estados interactivos, cualquier diseño plano se transforma en un producto intuitivo y claro.

## (2) Decisiones cronológicas

### 00:11 — Menú (Drinks, Food, Dessert)

Problema → cambio → motivo: Tres ítems sueltos no muestran relación ni estado → agrupa Drinks y Food en un contenedor, rodea Drinks con una píldora blanca y atenúa Dessert → el autor explica que estos significantes comunican relación, selección e inactividad sin redactar instrucciones.

Antes/después: Pasa de tres etiquetas planas a un selector segmentado con Dessert en gris fuera del grupo.

### 00:47 — Tarjeta de pedido (Burrito Bowl)

Problema → cambio → motivo: Los datos lucen como hoja de cálculo → agrega icono/foto, agranda en negrita el ítem arriba, mueve $32.45 en azul arriba a la derecha, achica fecha/hora y cambia From/To por pines con línea punteada → el contraste (tamaño, posición, color) crea jerarquía y los iconos muestran el trayecto sin texto extra.

Antes/después: De siete filas tipo tabla a una tarjeta escaneable centrada en producto, precio y ruta.

### 03:45 — Titular en landing (Tight knit team...)

Problema → cambio → motivo: El encabezado se percibe demasiado suelto → reduce el letter-spacing entre -2% y -3% y baja el line-height a 110%–120% → según el autor, este ajuste vuelve el texto grande profesional al instante.

Antes/después: Las líneas separadas se compactan en un titular sólido.

### 05:52 — Tarjeta en modo oscuro (Bluetooth Speaker)

Problema → cambio → motivo: El borde claro contrasta demasiado, falta profundidad y el chip new brilla en exceso → atenúa el borde, aclara la tarjeta sobre el fondo, baja saturación/brillo del chip y ajusta la jerarquía del texto → al no existir sombras oscuras útiles, aclarar superficies da profundidad y bajar acentos evita contrastes bruscos.

Antes/después: Desaparecen el contorno marcado y el verde neón del chip.

### 08:16 — Botón de copiar (hello@kolejain.com)

Problema → cambio → motivo: Tener estados hover y clic no confirma si se copió el correo → desliza un chip oscuro con check verde que dice Copied! → esta microinteracción confirma que la acción se completó.

Antes/después: Al pulsar, el correo da paso temporalmente a la insignia Copied!.

### 08:41 — Tarjeta sobre nieve (Hit the slopes this winter)

Problema → cambio → motivo: El texto blanco se pierde y un overlay completo oscurece toda la foto → aplica un gradiente lineal inferior (y progressive blur opcional) → permite lucir la imagen arriba y vuelve legible el texto abajo.

Antes/después: De letras ilegibles o foto apagada a un esquiador nítido arriba con texto claro debajo.

## (3) Reglas para una futura skill UI/UX

### 02:51 — Si espacias secciones con múltiplos de 4px, haz menor la distancia entre elementos acoplados (ej. de 32px a 16px), porque agrupar visualmente lo relacionado refuerza la jerarquía manteniendo consistencia escalable. (Explícita)

### 04:15 — Si diseñas un dashboard en vez de una landing page, haz que la escala tipográfica no supere 24px, porque la mayor densidad de información exige un rango de tamaños compacto. (Explícita)

### 05:26 — Si aplicas colores de acento en alertas, inputs o chips, haz que respondan a significados semánticos (azul confianza, rojo urgencia/peligro, amarillo advertencia, verde éxito), porque el color debe significar y no solo decorar. (Explícita)

### 06:26 — Si añades sombras en modo claro, haz que las tarjetas usen menor opacidad y mayor desenfoque que los popovers, porque el contenido flotante requiere más elevación sin que la sombra sea lo primero que se note. (Explícita)

### 07:36 — Si diseñas botones o campos de entrada, haz visibles todos sus estados (default, hover, pressed, disabled y loading en botones; focus, error, warning en inputs), porque toda interacción del usuario exige una respuesta clara. (Explícita)
