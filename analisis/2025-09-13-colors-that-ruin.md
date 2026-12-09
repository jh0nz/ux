# Colors That Ruin — Kole Jain

[Video](https://youtu.be/EOcY3hPMQkk) · [FIG local](../figma/2025/2025-09-13-colors-that-ruin.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## 1. Tesis

El diseño cromático efectivo en UI no busca exhibir muchos colores, sino construir un balance neutral y una jerarquía clara mediante tonos contenidos. El color debe usarse intencionalmente —adaptando la paleta de marca si hace falta— para guiar la atención, asegurar accesibilidad y comunicar estados o riesgos.

## 2. Decisiones de diseño

### 00:18–01:06 | Tarjetas de Recently Modified

- **Problema → Cambio:** Cada tarjeta tenía un color distinto (azul, verde, rojo, naranja), fallando casi todas las pruebas WCAG y compitiendo entre sí; tras probar el morado de marca (que saturaba un elemento secundario), pasaron a fondo blanco y texto negro.

- **Motivo:** Menos es más con el color; evita fallos de accesibilidad y protagonismo indebido.

- **Evidencia:** De tarjetas multicolor con fallos WCAG visibles a tarjetas blancas legibles.

### 01:07–01:22 | Iconos inferiores (Move, Files, Shared, Profile)

- **Problema → Cambio:** Tenían colores variados sin función práctica. Pasaron a negro neutro, dejando morado solo la pestaña activa (Move), y se limpiaron otros colores decorativos.

- **Motivo:** Los iconos deben ser símbolos reconocibles sin color; este debe comunicar estado y aportar claridad.

- **Evidencia:** De cuatro iconos de colores a tres neutros y uno activo morado.

### 01:35–02:34 | Fondo general y bordes de tarjetas

- **Problema → Cambio:** El degradado amarillo arena distraía y añadir otro relleno para separar tarjetas creaba desorden (clutter). Se cambió a fondo gris neutro con toque morado y bordes simples en tarjetas.

- **Motivo:** Lograr «balance neutral» para que el fondo retroceda, dé aire a los elementos y evite capas extra.

- **Evidencia:** De degradado amarillo a fondo gris sutil con tarjetas de borde fino.

### 02:36–03:04 | Barra de almacenamiento (Storage)

- **Problema → Cambio:** Variar la opacidad del morado de marca se veía soso. Se rotó el morado en la rueda cromática para añadir análogos (azul, rosa) y un complementario (amarillo brillante).

- **Motivo:** Enriquecer una paleta limitada manteniendo cohesión visual.

- **Evidencia:** Segmentos diferenciados en azul, morado, rosa y amarillo.

### 04:07–04:45 | Jerarquía con grises (Open Cloud y Detail Record)

- **Problema → Cambio:** Abusar de blanco y negro puros aplanaba la jerarquía. Se usó gris oscuro en metadatos, etiquetas y bordes, y gris o morado oscuro en lugar de negro puro.

- **Motivo:** Usar menos blanco y negro puros jerarquiza el contenido según importancia.

- **Evidencia:** Subtítulos («2.4 MB • Docs») y etiquetas más tenues que los títulos.

### 04:55–05:38 | Modo oscuro (Dark mode)

- **Problema → Cambio:** Invertir el modo claro dejaba bordes débiles, texto morado y logo saturado. Se aclararon bordes y tarjetas, se usó gris claro en texto general, blanco puro en datos clave (Open Cloud, «460GB») y se desaturó el logo.

- **Motivo:** Los tonos oscuros requieren mayor separación entre sí, el gris reduce fatiga visual y el modo oscuro exige paleta propia.

- **Evidencia:** Comparativa entre inversión directa (05:02) y versión ajustada (05:35).

### 05:39–06:53 | Acciones destructivas y clic móvil

- **Problema → Cambio:** Remove y el modal Delete Project? en morado no alertaban peligro, y las tarjetas móviles carecían de respuesta táctil. Se cambió lo destructivo a rojo y se oscureció el gris al pulsar tarjetas.

- **Motivo:** La usabilidad en acciones irreversibles prima sobre la marca, y el tono oscuro simula pulsación.

- **Evidencia:** Remove y modal en rojo; tarjeta oscurecida al clic (06:48).

## 3. Reglas para una skill UI/UX

Si un color de marca sobre botones con texto blanco falla el contraste WCAG, haz un ajuste oscureciéndolo o usando un color complementario legible, porque la accesibilidad prima sobre la marca. (Explícita — 03:05–03:15)

Si aplicas la regla 60-30-10 en pantallas coloridas, haz que el 60 % sea dominante, 30 % secundario y 10 % acento, porque evita que los tonos compitan por atención. (Inferida — 00:29–00:51)

Si un aviso no implica pérdida de datos (como una notificación), haz flexible usar el color de marca en vez de rojo, porque el rojo debe reservarse para acciones destructivas. (Explícita — 06:00–06:12)

Si diseñas estados de botones (hover, active, disabled), haz variantes del color base —más claro en hover, más oscuro al pulsar y desaturado al deshabilitar—, porque comunican estado sin elementos extra. (Explícita — 06:17–06:40)
