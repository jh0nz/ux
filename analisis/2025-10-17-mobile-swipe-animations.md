# Mobile Swipe Animations — Kole Jain

[Video](https://youtu.be/14h1VnkQvIc) · [FIG local](../figma/2025/2025-10-17-mobile-swipe-animations.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## (1) Tesis

Kole Jain sostiene que las interacciones de deslizamiento convierten una interfaz móvil en una experiencia al aprovechar los límites reducidos de la pantalla y dar continuidad física a la navegación. Para lograrlo, estructura el diseño en navegación dentro de página, entre páginas y gestos de acción, equilibrando fluidez visual con claridad de uso.

## (2) Decisiones cronológicas

### 00:28–00:45 — Curvas con inercia en tarjetas deslizables

- **Problema:** Deslizar tarjetas apiladas con curvas rígidas se siente artificial.

- **Cambio:** Abrir la curva (easing) para dar rebote e inercia a las tarjetas cripto (Ethereum, Solana, Bitcoin).

- **Motivo:** Imita cómo aceleran y desaceleran los objetos reales, aportando naturalidad y definiendo el tono visual.

Evidencia antes/después: Tarjetas rígidas verticales y horizontales (00:31) frente a deslizamiento con inercia (00:36) y comparativa de curvas (LINEAR frente a GENTLE o QUICK, 00:41).

### 01:02–01:19 — Inclinación 3D e indicadores magnéticos

- **Problema:** Los carriles planos y los puntos de paginación que solo cambian de tono resultan aburridos.

- **Cambio:** Inclinar (skew) las tarjetas laterales hacia los bordes y aplicar un efecto elástico magnético a los puntos inferiores.

- **Motivo:** Simula un anillo tridimensional de tarjetas y mejora la experiencia con un indicador más expresivo.

Evidencia antes/después: Tarjetas planas (01:02) y puntos estáticos (01:12) frente a tarjetas inclinadas en perspectiva y punto que se estira al deslizar (01:17).

### 01:24–01:48 — Efecto horizonte y carrete circular (Nothing)

- **Problema:** Explorar múltiples perfiles y modos dentro de una misma pantalla reducida.

- **Cambio:** Tratar los bordes laterales como un horizonte que encoge avatares al acercarse, combinándolo con deslizamiento circular y un panel inferior clicable o deslizable (Average / Individually).

- **Motivo:** Evoca un carrete de datos accesible con el dedo y ofrece doble vía de uso.

Evidencia antes/después: Esquema de encogimiento en el borde (01:27) aplicado al selector circular de Nothing (01:33).

### 02:50–03:26 — Expansión orgánica entre páginas (Classlist)

- **Problema:** Cambiar de página mediante un clic que desliza la vista lateralmente resulta pobre.

- **Cambio:** Deslizar hacia arriba la pestaña negra (See more details) expande la tarjeta a pantalla completa, desvanece el contenido hacia arriba y remata con un ajuste elástico superior.

- **Motivo:** Sigue la dirección del gesto para volver la transición natural.

Evidencia antes/después: Corte lateral básico con flecha atrás (02:50) frente a expansión ascendente con rebote elástico (02:58–03:18).

### 03:30–03:58 — Botón dual y círculos envolventes en onboarding

- **Problema:** Limitar un flujo de bienvenida a un botón estático que desliza diapositivas.

- **Cambio:** Hacer el botón clicable o deslizable, expandiendo un círculo gigante de fondo en la dirección del gesto para envolver la entrada de la siguiente vista.

- **Motivo:** Acompañar la dirección del gesto y envolver la transición la hace fluida.

Evidencia antes/después: Vista normal del flujo y vista alejada mostrando los círculos gigantes (03:45–03:55).

### 04:01–04:13 — Continuidad de hero image (Tasty!)

- **Problema:** Deslizar una página nueva completa rompe la continuidad visual y las transiciones anteriores son complejas.

- **Cambio:** Al abrir una receta (Coconut Pancakes, Fresh Caesar Salad), su miniatura circular hace zoom hasta convertirse en la hero image de la ficha.

- **Motivo:** Crea continuidad espacial y vuelve la navegación más uniforme.

Evidencia antes/después: Miniatura circular en la lista (04:01) ampliándose directamente en la cabecera (04:03).

### 04:25–05:31 — Gestos en listas, descarte de popovers y confirmaciones (Resend)

- **Problema:** Usar botones + ralentiza añadir contactos, y los botones simples facilitan clics accidentales en acciones críticas.

- **Cambio:** Deslizar filas hacia Invite List (con menú long press opcional), descartar popovers hacia abajo moviendo el fondo (05:04) y exigir deslizamiento completo en Slide to send y Slide To Buy.

- **Motivo:** Agiliza flujos frecuentes una vez descubierto el gesto, mantiene respaldo visible para usuarios no iniciados y evita clics accidentales en acciones críticas o irreversibles. Sobre el retroceso del fondo al abrir el popover, solo señala que potencia el efecto (no explicado).

- **Evidencia antes/después:** Botón + (04:28) frente a deslizamiento hacia Invite List (04:30) y menú long press (Add, Delete, Archive, 04:39); botones en el popover de Inbox (05:01) y barras deslizantes Slide to send en Resend (05:19) y Slide To Buy en tarjeta cripto (05:27).

## Reglas para una futura skill UI/UX

Si animas tarjetas o transiciones interactivas → usa curvas con rebote e inercia en vez de easing lineal → porque los objetos reales aceleran y desaceleran, aportando naturalidad y tono. (Explícita, 00:45)

Si implementas gestos de deslizamiento para listas, cambios de modo o cierre de popovers → mantén botones o menús por long press equivalentes → porque quienes aún no conocen el gesto necesitan opciones visibles. (Explícita, 01:51, 04:38, 05:00)

Si abres un popover inferior descartable deslizando hacia abajo → aplica zoom out y descenso ligero al fondo (y movimiento inverso al cerrar) → porque refuerza la jerarquía espacial entre capas. (Inferida, 05:04)

Si diseñas confirmaciones de alto impacto o irreversibles → sustituye el botón simple por un deslizador de recorrido completo → porque reduce activaciones accidentales frente a un clic directo. (Explícita, 05:17–05:31)
