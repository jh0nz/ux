# Software colors — Kole Jain

[Video](https://youtu.be/66oOi9OLMCw) · [FIG local](../figma/2026/2026-01-08-software-colors.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## 1. Tesis

A diferencia de los sitios web tradicionales donde basta la regla 60-30-10, el diseño de productos complejos requiere estructurar el color en cuatro capas progresivas: base neutra, acento funcional, comunicación semántica y motor de temas. Sistematizar cada capa mediante escalas tonales elimina las conjeturas y permite adaptar la interfaz a cualquier contexto visual o interactivo.

## 2. Decisiones en orden cronológico

### 00:58 – Anclaje del sidebar y contornos de tarjetas en modo claro

- **Problema → Cambio:** Separar contenedores grandes y tarjetas sin que la interfaz luzca lavada ni recargada. En el sidebar se añade solo un 2 % de azul (#F9F9FB frente a #FFFFFF); en las tarjetas sobre fondo claro, se sustituye la sombra sutil o un borde negro fino por un borde de aproximadamente 85 % blanco.

- **Motivo:** Al ser un elemento grande, el sidebar solo necesita oscurecerse levemente; un borde al 85 % blanco define la arista sin dominar visualmente el diseño.

- **Evidencia visible:** Entre 01:31 y 01:44 (tarjeta Partners affiliate program en Kangaroo Inc.), el contenedor pasa de verse lavado con drop shadow a mostrar un límite nítido sin dureza visual.

### 02:20 – Escala cromática para el acento funcional

- **Problema → Cambio:** Pensar el color de marca como un tono aislado dificulta cubrir estados interactivos y temas. Se genera una rampa del 50 al 950 (con UI Colors), asignando 500 o 600 al color principal, 700 al hover y 400 o 500 a enlaces.

- **Motivo:** Trabajar con una escala resuelve estados de interacción y facilita seleccionar tonos adecuados al cambiar a modo oscuro.

### 03:25 – Duplicar la distancia entre neutros en modo oscuro

- **Problema → Cambio:** Invertir directamente la paleta clara hace que los fondos oscuros pierdan distinción. Se duplica la separación tonal entre capas neutras: de saltos de ~2 % en modo claro a 4–6 % en modo oscuro.

- **Motivo:** Los tonos oscuros se perciben más similares entre sí y exigen mayor distancia para diferenciarse igual que los claros.

- **Evidencia visible:** En 03:37 el dashboard invertido funde tarjetas y fondo; en 03:52, al estirar la escala (pasos de 4 %, 5 %, 3 % y 2 %), los bloques recuperan contraste estructural.

### 03:56 – Acento y elevación estricta en modo oscuro

- **Problema → Cambio:** Mantener el mismo tono de marca y la libertad de capas del modo claro rompe el contraste. En oscuro se usa 300 o 400 como color primario (hover en 400 o 500), se atenúa el texto, se aclaran los bordes y toda superficie elevada se vuelve más clara o recibe borde (como el search bar).

- **Motivo:** El modo oscuro no es flexible como el claro: las superficies elevadas siempre deben aclararse para mantener la jerarquía espacial.

### 04:58 – Paleta perceptual para gráficas con OKLCH

- **Problema → Cambio:** Los gráficos neutros o basados solo en la rampa de marca resultan monótonos, mientras que un espectro estándar hace que el verde parezca mucho más neón que el azul. Se configura una paleta en oklch.com fijando Lightness y Chroma, incrementando el Hue de 25 a 30 unidades por serie.

- **Motivo:** OKLCH se basa en la percepción humana del color, garantizando el mismo brillo percibido en todo el espectro.

- **Evidencia visible:** En 05:20 el gráfico circular («80% Coverage») cambia de tonos estridentes desparejos a segmentos visualmente uniformes.

### 05:39 – Motor de temas sistemático desde neutros

- **Problema → Cambio:** Evitar adivinar al convertir una interfaz neutra a un tema coloreado. Para cada neutro en hexadecimal dentro de OKLCH, se reduce Lightness en 0.03, se aumenta Chroma en 0.02 y se ajusta el Hue.

- **Motivo:** Estandariza con exactitud la conversión a cualquier tema (rojo, verde, azul) tanto en modo claro como oscuro.

- **Evidencia visible:** En 06:01 la escala neutra genera filas homogéneas en rosa, azul y morado, aplicadas después al dashboard completo (06:04–06:13).

## 3. Reglas para una futura skill UI/UX

Si vas a usar tarjetas blancas puras (#FFFFFF) en modo claro, haz que el fondo general no sea blanco puro (por ejemplo, 98–99 % blanco como Vercel o Linear), porque necesitas margen tonal para diferenciar las tarjetas del lienzo (Explícita, 01:28).

Si diseñas botones neutros en una aplicación, haz que su relleno sea más oscuro cuanto mayor sea su importancia (desde ghost buttons y multipropósito al 90–95 % blanco hasta botones negros con texto blanco), porque no explicado (Explícita, 01:45).

Si defines jerarquía de texto neutro en modo claro, haz que los encabezados importantes usen ~11 % blanco (#1C1C1C), el texto principal 15–20 % (#424242) y el subtexto 30–40 % (#727272), porque el autor reserva el tono más oscuro para encabezados importantes, sin explicar el porqué de cada porcentaje exacto (Explícita, 01:59).

Si muestras acciones destructivas (como borrar un proyecto) o estados de sistema (éxito, progreso, error), haz uso de colores semánticos (rojo, verde, amarillo) aunque contradigan tu color de marca, porque los colores comunican significado crítico por encima de la estética del sistema (Explícita, 04:35).
