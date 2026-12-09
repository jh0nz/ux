# Best software must lie — Kole Jain

[Video](https://youtu.be/S8DcTJm8pYM) · [FIG local](../figma/2026/2026-10-20-best-software-must-lie.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## 1. Tesis

El software moderno evita preguntar constantemente asumiendo qué busca el usuario y su nivel de certeza: espera, infiere o actúa primero con salida reversible. Estas suposiciones intercambian tiempo, certeza o confianza para reducir fricción, ocultando demoras o estados reales.

## 2. Decisiones de diseño

### 01:04 — Espera en clics competidores: En listas, un clic navega y doble clic edita en línea; esperar tras el primer clic evita navegar antes del segundo (como 700 ms en el AirPod). Motivo: la comodidad de editar sin salir de la lista justifica retrasar la acción primaria (02:09).

### 02:51 — Inferencia en submenús: Mover el puntero en diagonal cerraría el submenú al dejar el ítem padre; se traza un triángulo invisible evaluando velocidad (jQuery-menu-aim). Evidencia: en Linear (03:04), el cursor cruza desde «Status» hacia «In Progress» sin cerrar el panel; lento, cambia al ítem vecino. Motivo: seguir rutas naturales sin añadir espera.

### 04:06 — Gradiente de scroll al arrastrar: Al bajar una tarea en una lista larga, se muestra dónde caerá y el borde acelera gradualmente el scroll. Evidencia: una línea azul ubica «Submit tax filings» y el listado acelera cerca del borde (04:18). Motivo: mostrar la suposición en vez de forzar una decisión binaria.

### 05:26 — Actuar primero con «Undo»: Confirmar con modal frena al 99 % seguro; se borra al instante con toast «Undo» (o «Recently deleted» 30 días), como Gmail muestra «Message sent» reteniendo 5 s (05:59). Evidencia: desaparece el modal rojo «Delete task?» y surge «Task deleted | Undo» (05:39). Motivo: quitar fricción salvo error.

### 06:16 — Autoguardado e historial: Pulsar «Save changes» añade fricción; se eliminan «Cancel» y «Save changes» guardando automáticamente con «Version history». Evidencia: «Intelligence Settings» sustituye esos botones por «Saved 1m ago» y versiones previas (06:38). Motivo: ahorrar trabajo frecuente resolviendo excepciones con historial.

### 07:45 — Botones al soltar vs. menús al presionar: Actuar al presionar impide cancelar, pero esperar al soltar impide elegir en un gesto; botones (+ New task) actúan al soltar y menús (Delete v) abren al presionar. Evidencia: + New task dispara al soltar (07:46); Delete v abre al presionar y pasa a «Deleting in 3 days» al soltar (08:23). Motivo: expresar certeza antes de comprometerse.

## 3. Reglas para futura skill UI/UX

Si dos acciones sobre un elemento no compiten (seleccionar celda y editar), haz que la primaria responda al instante, porque no hay ambigüedad ([Explícita], 01:31).

Si el usuario ya esperó el primer tooltip, haz que los tooltips adyacentes aparezcan sin demora, porque indicó intención de explorar controles ([Explícita], 03:35).

Si una acción es irreversible o crítica (enviar dinero o correos masivos), haz que exija un modal de advertencia, porque no puede deshacerse tras ejecutarse ([Explícita], 06:54).

Si un desplegable abre al presionar junto a un botón que actúa al soltar, haz que se distingan visualmente, porque botones similares siguen reglas opuestas de cancelación ([Inferida], 08:18).

Si diseñas gestos continuos o selectores (Command+Tab), haz que reflejen la cercanía al compromiso y permitan cancelar antes de soltar, porque regulan certeza sin pasos extra ([Explícita], 08:36).
