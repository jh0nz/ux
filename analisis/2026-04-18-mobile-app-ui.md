# Mobile App UI — Kole Jain

[Video](https://youtu.be/Gfsd8NNuD9g) · [FIG local](../figma/2026/2026-04-18-mobile-app-ui.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## (1) Tesis

Diseñar para móvil exige replantear la arquitectura de escritorio, pues el espacio táctil reducido y una tipografía igual o mayor impiden encoger los diseños. Para lograr fluidez, se requieren flujos unidireccionales, pantallas de propósito único, tarjetas sin doble anidamiento, acciones contextuales, gestos y estados vacíos útiles.

## (2) Decisiones en orden cronológico

### 00:30 – Reemplazo del sidebar: El sidebar amplio no cabe en móvil → Consolidar 3–5 enlaces en una barra inferior flotante con botón + separado (72×48px), o convertirlo en pantalla de inicio con notas recientes, contadores a la derecha y buscador abajo (como Notion) → Permite objetivos >44px para dedos gruesos o evita desequilibrar listas largas. Evidencia: De barra lateral pasa a barra flotante (00:35) y lista con contadores verdes (01:15).

### 01:39 – Escala y dirección única: Encoger fuentes y mantener la cuadrícula bidimensional (2 columnas × 3 filas) → Conservar o subir la escala (17px base en iOS frente a 13px en macOS) y limitar cada sección a un solo eje → Preserva la legibilidad en pantallas pequeñas, donde no cabe expandirse en dos direcciones. Evidencia: Comparación frente a Spotify (01:42) y notas pasando de cuadrícula a lista vertical o fila horizontal (02:32–02:35).

### 03:13 – Sin doble anidamiento de tarjetas: Anidar tarjetas dentro de otra tarjeta contenedora → Retirar el contenedor exterior y agrupar usando espacio en blanco (whitespace) → Evita el relleno sobre relleno (padding on padding), que apelmaza el contenido. Evidencia: Desaparece el recuadro gris exterior en Website Redesign (03:17–03:26).

### 03:43 – Pantallas dedicadas y bottom sheets: El editor incluía notas recientes o plantillas arriba, y elegir plantilla llevaba a otra página → Dejar el editor exclusivo para escribir y abrir Templates en un bottom sheet → Cumple una función por pantalla sin sacar al usuario de su contexto. Evidencia: Se eliminan bloques superiores y el selector desliza desde abajo (03:46–04:17).

### 06:28 – Estados vacíos guiados y con salida: Tres tarjetas vacías iniciales y búsquedas fallidas con solo "Please try again" → Estado vacío completo señalando el + con un popover ("Quick Start"); en búsquedas sin resultados, mostrar ilustración, sugerencia ("Did you mean 'Sprint'?") y botón "Start a New Note" → Simplifica el primer uso y ofrece salida ante fallos. Evidencia: Guía central con flecha curva al + (06:39–06:44).

## (3) Reglas para una skill UI/UX

Si usas gestos (swipe para volver/buscar) o bottom sheets, haz que el fondo se desplace (~35%) o haga zoom sincronizado y educa al usuario, porque suaviza transiciones y hace fiables los gestos ocultos. (Explícita, 05:18–05:41)

Si aplicas pulsación larga (long press) en tarjetas, haz que el fondo se difumine y el ítem haga ligero zoom junto al menú, porque emula el clic derecho centrando la atención. (Explícita, 05:47–05:56)

Si el usuario entra a editar o abre un bottom sheet, haz que la navbar desaparezca para mostrar solo acciones contextuales (formato, compartir o confirmar/cerrar), porque el espacio limitado impide controles persistentes. (Explícita, 06:03–06:21)

Si muestras tarjetas de vista previa dentro de una pantalla con scroll vertical principal, haz que esa fila sea desplazable horizontalmente, porque evita alargar en exceso la página. (Inferida, 02:31–02:39)
