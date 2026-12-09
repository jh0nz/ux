# UI Elements — prueba piloto

- **Fuente:** [video de Kole Jain](https://www.youtube.com/watch?v=gKM6b2EnW1k) · [FIG local](../figma/2024/2024-06-18-ui-elements.fig)
- **Método:** video de YouTube adjuntado directamente en Google AI Studio; Gemini 4 Hydrogen.
- **Nota:** respuesta del modelo. Las marcas son aproximadas y no se contrastaron independientemente con el video.

Aquí tienes el análisis fiel del video de Kole Jain, basado en su narración (audio) y contrastado con lo que muestra en pantalla.

1) Tesis y propósito

Tesis central: Muchos diseños populares (como los que se encuentran en Dribbble o se copian de grandes empresas) resultan visualmente atractivos, pero fallan en usabilidad, jerarquía, contraste y claridad funcional cuando se aplican a productos reales.

Propósito: Recorrer 9 elementos críticos de UI partiendo de ejemplos defectuosos (propios y de terceros) para corregirlos paso a paso y mejorar tanto su estética (UI) como su usabilidad práctica (UX), enfocándose especialmente en diseño visual y flujos de trabajo en Figma.

2) Desglose cronológico (dicho vs. mostrado)
00:00 – 00:25 | Introducción

Lo dicho: Plantea el escenario típico de olvidar la barra de navegación al terminar una app, buscar la primera en Dribbble y pegarla sin más; advierte que, más allá de los colores, tiene muchos fallos. Presenta el objetivo de mejorar 9 elementos críticos en UI y UX. (Menciona un enlace gratuito al final, que se omite por ser promocional).

Lo mostrado: Pantallas de una app oscura de tareas (Recurring Tasks, Reminders, Notifications) con un círculo señalando "No Nav Bar!", el autor actuando sorprendido frente a su monitor, navegación por Dribbble, una app social amarilla con barra flotante y esa barra pegada de forma incompatible sobre la app oscura.

00:25 – 01:55 | 1. Barra de pestañas móvil (Mobile Tab Bar)

Lo dicho: La barra tomada de Dribbble es atractiva pero poco práctica:

El botón central + sobresale demasiado cuando el usuario utiliza casi siempre las demás pestañas. Propone bajarlo, quitarle el círculo y alinear todos los iconos.

Señala una falta grave de contraste en los iconos inactivos (y destaca que en las tarjetas del diseño original ni siquiera se percibe que tienen distinto color de fondo). Dado que ya existe un estado activo claro (icono relleno), los inactivos no deben ser casi invisibles.

Cambia el + por un icono dentro de un círculo delineado para poder darle un estado activo relleno, y sugiere reemplazar el icono de perfil por la foto del usuario si subió una. Los estados activos son un buen lugar para usar el color de marca.

Aunque el espaciado es bueno, separa ligeramente los iconos para ampliar el área táctil.

Permite añadir etiquetas oscuras y legibles si los iconos son ambiguos (comparando Instagram, sin etiquetas, frente a Apple Music, con ellas).

Adapta la barra a modo oscuro con transparencia y desenfoque (blur).

Lo mostrado: Barra blanca redondeada con botón + amarillo elevado y pestañas gris muy tenue. Animación en Figma bajando el +, guías de alineación horizontal, oscurecimiento de iconos inactivos, + rodeado de círculo negro en estado activo, foto de avatar en Profile, icono Home en morado, recuadros punteados ampliando las zonas clicables, etiquetas (Home, Trending, Post, Reels, Profile), comparativa real de Instagram vs. Apple Music, y aplicación final en modo oscuro con fondo translúcido desenfocado.

01:56 – 03:12 | 2. Gráficos (Charts)

Lo dicho: Sobre un panel financiero saturado de elementos, aísla una tarjeta pequeña de gráfico (Main Stocks) que "se ve bien, pero funcionalmente apesta":

Si debe mantenerse pequeña, exige al menos líneas horizontales de cuadrícula y marcadores de valor para entender las fluctuaciones.

Pide desactivar el suavizado curvo de la línea, calificándolo de "mala tendencia" porque dificulta saber dónde está exactamente el punto real del dato.

Critica el desvanecimiento (fade out) de los extremos, especialmente en los datos más recientes, porque da la sensación de ocultar qué pasa con el dinero.

Si se puede agrandar, recomienda mover el título, eliminar el botón de porcentaje (que asume lleva a un gráfico mayor) y añadir líneas verticales con marcas temporales.

Para cambiar el rango de tiempo, sugiere un desplegable si falta espacio o botones separados.

Si se trata de ingresos de negocio y no acciones, aconseja superponer el periodo anterior (ej. mes previo en gris) e incluir una leyenda si no es lo bastante intuitivo.

Lo mostrado: Financial Dashboard claro con múltiples tarjetas. Zoom a la tarjeta Main Stocks ($ 16,073.49, + 9.3%) con una línea curva naranja difuminada en ambos extremos. Se agregan líneas horizontales con valores (1k, 2k, 3k), la curva se convierte en trazos rectos quebrados y opacos, la tarjeta se amplía, se quita la píldora del botón dejando + 9.3% como texto bajo el monto, se suman líneas verticales (8, 15, 22, 29), fila superior de selectores (1D, 1W, 1M, 6M, 1Y, YTD, 2Y, 5Y, 10Y, ALL), cambio de título a Business Income, línea gris secundaria y leyenda (Jan / Feb).

03:13 – 04:31 | 3. Tarjetas de interfaz (UI Cards)

Lo dicho: Reconoce que Dribbble sí hace bien las tarjetas, así que usa un diseño antiguo propio ("muy malo") para corregirlo:

Cambia la foto y mejora los márgenes de imagen y texto; reduce el tamaño del párrafo, usa una fuente moderna y redondea las esquinas para un aspecto más amigable.

Sobre el botón de llamada a la acción (CTA): si hay muchas tarjetas repetidas, no hace falta botón porque toda la tarjeta es el enlace (indicándolo con una flecha que aparece al pasar el cursor). Si hay una acción específica (como "Try it out"), sí debe incluirse el botón.

Como efecto "extra elegante" (inspirado en algunos álbumes de Apple Music), propone que la imagen ocupe unos 3/4 de la tarjeta con un degradado suave de abajo hacia arriba para colocar el texto encima.

Advierte el límite de ese efecto: la tarjeta con degradado sobre la imagen solo funciona con ciertas fotos y colores, mientras que la tarjeta con la imagen separada arriba siempre funciona.

Lo mostrado: Tarjetas de Dribbble (azul y blanca sobre intereses/cifrado). Tarjeta antigua del autor (rectángulo blanco afilado, casa en la selva, texto centrado y enlace gris diminuto "Learn More"). Corrección con foto de persona en hamaca, texto alineado a la izquierda en sans-serif, fila de tres tarjetas con flecha diagonal superior derecha al hacer hover, luego tarjeta única con botón durazno "Try it out", construcción del degradado blanco suave sobre la imagen de 3/4, captura de Apple Music (álbum SOS de SZA) y comparativa lado a lado entre la tarjeta estándar (izquierda) y la de degradado (derecha).

04:32 – 05:41 | 4. Tarjetas de precios (Pricing Cards)

Lo dicho: Críticas para SaaS y hechas a menudo de forma deficiente:

Parte de una tarjeta "más o menos aceptable" y sube el botón de compra arriba de la lista; como eso rompe la jerarquía visual, le quita el relleno sólido y lo deja solo con borde (stroke).

Sustituye las viñetas por marcas de verificación (✓) y añade un guion (—) para mostrar lo que el plan no incluye.

Agrega nombre del plan y breve descripción (bromeando con que no es buen copywriter).

Añade la aclaración del precio mensual real si no se paga anual, para que el usuario no se sienta engañado.

Para separar precios de características (como hace Hostinger), en lugar de una línea divisoria literal, usa una versión con opacidad reducida del color primario como fondo diferenciador.

Cambia el texto del botón por uno más orientado a la acción.

Lo mostrado: Web de Hostinger con 3 planes y divisores horizontales. Tarjeta inicial blanca ($15/mo, 4 viñetas, botón morado "Purchase"). Transformación paso a paso: botón sube y pasa a contorno morado, viñetas pasan a ✓ más — 24/7 support, título "Basic plan", subtítulo, nota "$20/mo if billing monthly", fondo morado muy claro en la mitad superior separando el bloque blanco inferior de características, y texto del botón cambiado a "Start building". Comparativa final antes/después.

05:42 – 06:40 | 5. Stickers (insignias decorativas)

Lo dicho: No son el elemento más común, pero los usa para romper diseños encajonados (boxy layouts) y aportar información:

Explica cómo crearlos en Figma: herramienta Estrella (Star) de 12 puntas, ajustar radio y redondear esquinas.

Recomienda tipografías display peculiares y detalla acabados: contorno interior, texto circular alrededor (usando el plugin To Path de Figma) y una sombra paralela (drop shadow) sólida sin desenfoque, con un tono más oscuro del color del sticker y ligeramente desplazada.

Invita a experimentar con formas, colores, patrones o un efecto caleidoscopio (especialmente útil en interfaces oscuras). (Menciona otro tutorial suyo sobre cómo crear el efecto caleidoscopio).

Lo mostrado: Portafolio de diseñador con sticker rosa ondulado (8 1/2). Grabación en Figma configurando estrella de 12 puntas (Ratio y Radius), relleno rosa, número 12 (mostrando Barriecito brevemente antes de cambiar a una serif), trazo interior, página del plugin To Path en Figma Community, texto circular "— years' experience —", ajustes de Drop shadow (Blur: 0, X: 3, Y: 3, opacidad 100%, tono magenta oscuro) y montaje rápido de múltiples estilos de stickers incluyendo uno metálico/holográfico ("KALEIDOSCOPE").

06:41 – 07:49 | 6. Modales de registro (Sign Up Modals)

Lo dicho: Elemento con mucha menos libertad creativa y mal resuelto por principiantes. Aunque su ejemplo inicial no luce mal estéticamente, dice que es "terrible":

Error principal: usar las etiquetas como placeholders dentro de los campos; si el usuario está a mitad de escribir y olvida qué campo era, la etiqueta ya desapareció. Solución: mover las etiquetas arriba del campo para que sean siempre visibles.

Rellenar los campos vacíos con ejemplos reales para mostrar el formato esperado antes de escribir.

Añadir un subtítulo ("Create your account") para diferenciar registro de inicio de sesión, y un enlace inferior por si ya tiene cuenta (Login).

Dar más aire vertical entre etiqueta y campo; afirma seguir religiosamente una cuadrícula de 4 píxeles en este tipo de modales.

Suavizar visualmente los campos añadiendo un fondo blanco roto (off-white) y bajando la opacidad del borde al 40%. Señala que es adaptable a más campos o a un modal de login.

Lo mostrado: Diseño de Dribbble (Edumentor). Modal inicial "Get Started" con campos Name, Email, Password y texto "Must be 8 characters min.". Demostración escribiendo "Kol???" en Name tras desaparecer la palabra Name. Luego se suben las etiquetas, se agregan ejemplos internos (Kole Jain, example@gmail.com, puntos de contraseña), subtítulo, enlace inferior "Already have an account? Login", mayor espaciado y ajuste de relleno/borde de los inputs.

07:50 – 08:55 | 7. Pies de página (Footers)

Lo dicho: Suelen quedar mal porque no se piensan y los diseñadores copian pies de página gigantes de referentes como Apple o Linear con 4 o 5 columnas, sin considerar que su web probablemente no tiene 23 enlaces.

Propone un diseño simple y elegante asumiendo entre 3 y 5 enlaces: enlaces centrados en fila, logo arriba, redes sociales centradas abajo, copyright a la izquierda y créditos a la derecha.

Si la web sí supera ~5 enlaces, habrá que usar otra distribución (como columnas), pero la mayoría no necesita pies enormes que lucen vacíos con apenas 6 enlaces.

Destaca que también funciona muy bien en modo oscuro.

Lo mostrado: Scroll hasta el footer extenso de Apple y el de Linear (enumerando del 1 al 23 sus enlaces). Construcción de un footer blanco compacto con logo "Brick UI" centrado, 4–5 enlaces horizontales, 4 iconos sociales, © 2035 Brick UI a la izquierda y Designed by You a la derecha. Comparativa con un footer de 3 columnas casi vacío que se ve desbalanceado, y versión final en modo oscuro.

08:56 – 10:00 | 8. Chips

Lo dicho: Elemento práctico para navegación tipo migas de pan (breadcrumbs, como en Linear) y sugerencias interactivas (búsquedas populares).

Aunque parecen fáciles (fondo + texto), tienen trampa: si el fondo es muy ajustado luce mal, y si es muy alto se convierte en un botón.

Diferencia clave frente a botones: los chips casi nunca usan el color del CTA principal y siempre son más delgados verticalmente.

Regla en Figma: usar siempre Auto Layout (Shift + A sobre el texto), redondear bordes y fijar el relleno (padding) vertical a la mitad o a un cuarto del relleno horizontal (ej. 20 px horizontal → 10 px o 5 px vertical).

Lo mostrado: Broma visual comparando papas fritas (Food Group) con chips de interfaz (Design Element). Ejemplos en proyectos propios (datos de rutas de montaña, etiquetas en portafolio), breadcrumbs de Linear y búsquedas populares. Comparativa entre chip beige demasiado estrecho, demasiado grande, y botón azul primario "Subscribe". Grabación en Figma escribiendo "This is a chip", pulsando Shift + A y configurando en el panel derecho relleno 20 horizontal y 10 → 5 vertical.

10:00 – 10:35 | 9. Carruseles (Carousels)

Lo dicho: Parte de un carrusel clásico con imagen y flechas blancas a los lados: al cambiar a una fotografía clara, las flechas dejan de verse por completo.

Añade puntos de navegación en la parte inferior para saber cuántas fotos hay, sobre un fondo oscuro con desenfoque (o bien debajo de la imagen).

Mueve las flechas abajo, junto a los puntos dentro de ese contenedor oscuro, garantizando legibilidad.

Como detalle adicional, sugiere alargar el punto activo para convertirlo en un temporizador visual del cambio de imagen. Aclara que sirve tanto en escritorio como en móvil.

Lo mostrado: Fotografía de cañón rocoso con flechas < > blancas en los bordes; cambio a fotografía de bosque con niebla blanca donde las flechas casi desaparecen. Regreso al cañón añadiendo fila de 5 puntos abajo, cápsula oscura translúcida detrás, flechas reubicadas dentro de la cápsula junto a los puntos, transformación del primer punto en barra alargada tipo temporizador y recorte vertical para vista móvil.

10:36 – 10:55 | Cierre

Lo dicho: Recuerda el enlace de acceso gratuito en la descripción, resume que se mejoraron 9 elementos en UI y UX y pide suscripción.

3) Principios aplicables, evidencia y límites

No sacrificar legibilidad por minimalismo estético (Contraste y visibilidad):

Evidencia en el video: Iconos inactivos en la barra móvil casi invisibles sobre blanco; flechas blancas del carrusel que desaparecen sobre una foto de niebla; texto en etiquetas de barra móvil.

Límite: El contraste de los controles no debe depender del fondo variable de una fotografía; si van encima de imágenes, necesitan un contenedor oscuro con desenfoque o ir fuera de la imagen.

Las ayudas visuales deben informar con precisión, no decorar ocultando datos:

Evidencia en el video: Desactivar curvas suavizadas y desvanecimientos en gráficos pequeños para no deformar picos ni ocultar los valores más recientes; añadir líneas de referencia y escalas.

Límite: Si el espacio es muy reducido, priorizar líneas de cuadrícula horizontales y marcadores mínimos antes que saturar; para selectores de tiempo, usar desplegable si no caben botones individuales.

Los estados e interacciones deben comunicar claramente su función y jerarquía:

Evidencia en el video: Bajar el botón + gigante de la tab bar para no distorsionar el uso real de las otras pestañas; cambiar el botón superior de la pricing card a contorno (outline) para no romper la jerarquía respecto al precio; distinguir chips de botones mediante altura vertical y evitando el color de CTA primario.

Límite: Omitir botones dentro de UI Cards solo aplica cuando hay muchas tarjetas repetidas donde toda la tarjeta funciona como enlace (apoyado con indicador en hover); si hay una acción única/específica, el botón explícito es necesario.

En formularios, la memoria del usuario no debe depender de placeholders:

Evidencia en el video: Mover etiquetas fuera/encima de los inputs porque los placeholders desaparecen al empezar a teclear, y usar estos últimos solo para ejemplos de formato.

Límite: El autor señala que para modales de registro/login sigue estrictamente una cuadrícula de 4 px para evitar que las etiquetas añadidas se sientan apretadas.

Adaptar la arquitectura de la información a la escala real del contenido:

Evidencia en el video: Evitar footers multicolumna copiados de Linear o Apple (23+ enlaces) cuando el sitio solo tiene entre 3 y 6 enlaces, porque se ven vacíos y desproporcionados.

Límite: El footer horizontal centrado de una fila solo funciona hasta ~5 enlaces; si el proyecto requiere más, debe usarse otra estructura.

Validar efectos visuales frente a variabilidad de contenido:

Evidencia en el video: El degradado suave sobre 3/4 de imagen en UI Cards luce muy bien en ciertos casos (como portadas concretas de Apple Music), pero falla según los colores de la foto; contener la imagen en la parte superior siempre funciona.

4) Checklist para reutilizar en una futura skill UI/UX
A. Recomendaciones explícitas del autor

Tab bar móvil: Mantener todos los iconos alineados (sin botones centrales sobresalientes innecesarios), asegurar contraste legible en iconos inactivos y etiquetas, usar relleno o color de marca en el estado activo, ampliar el área táctil y agregar etiquetas si los iconos no son obvios.

Gráficos: Usar segmentos rectos (sin suavizado curvo), eliminar desvanecimientos en los datos recientes, incluir líneas de cuadrícula y marcadores de eje, mostrar periodo previo + leyenda cuando aporte contexto (ej. ingresos) y ofrecer cambio de rango temporal (botones o desplegable según espacio).

UI Cards: Cuidar márgenes y jerarquía tipográfica; evitar botones repetitivos en listas de tarjetas enlazables (usar flecha en hover) y reservar el botón para CTAs específicos; usar tarjeta con imagen superior contenida si el contenido fotográfico es variable.

Pricing Cards: Incluir nombre del plan, descripción y aclaración transparente de precios mensuales frente a anuales; usar ✓ y — para claridad de alcance; separar bloque de precio y lista con fondo sutil (baja opacidad del color primario) en vez de divisores rígidos; si el botón va arriba, usar estilo outline para no competir con el precio y usar verbos accionables.

Modales de registro/login: Colocar etiquetas siempre visibles por encima del campo; usar placeholders únicamente como ejemplos de dato; incluir subtítulo claro y enlace alternativo (Login/Sign up); mantener espaciado consistente en rejilla de 4 px y suavizar borde/fondo de los inputs.

Footers: Si hay entre 3 y 5 enlaces, usar una fila centrada con logo arriba, redes sociales debajo y créditos/copyright en los extremos; reservar las columnas múltiples para sitios con gran volumen de enlaces.

Chips: Construir con Auto Layout, mantener menor altura vertical que un botón, no usar el color de CTA primario y mantener el padding vertical en 1/2 o 1/4 del horizontal.

Carruseles: Incluir indicadores de cantidad de elementos (puntos o barra-temporizador) y agrupar las flechas junto a ellos sobre un fondo oscuro con desenfoque (o fuera de la imagen) para garantizar su lectura sobre cualquier foto.

Stickers (recurso decorativo/informativo): Usar para romper retículas rígidas con formas irregulares, tipografía display, trazos/textos curvos y sombras sólidas sin desenfoque en un tono más oscuro del mismo color.

B. Inferencias propias (no mencionadas explícitamente por el autor)

Cumplimiento medible de accesibilidad (WCAG): Aunque el autor insiste en el contraste (iconos inactivos, etiquetas, flechas sobre fotos), no menciona ratios numéricos (ej. mínimo 4.5:1 para texto normal y 3:1 para iconos/controles); conviene verificarlos objetivamente en la skill.

Estados interactivos y navegación por teclado: El autor muestra estados activos y hover con ratón (como la flecha en tarjetas), pero no cubre estados :focus-visible, mensajes de error/validación en formularios ni atributos aria-label para lectores de pantalla en carruseles o botones de solo icono.

Comportamiento responsive y desbordamiento de texto: Más allá de adaptar el carrusel a móvil y mencionar un desplegable en gráficos estrechos, conviene definir cómo colapsan o hacen wrap las pricing cards, los chips numerosos y los enlaces del footer en pantallas pequeñas o con textos largos (localización/idiomas).

Uso de stickers sin interferir con contenido clave: Al ser elementos que rompen la retícula, en implementación real debe controlarse su posicionamiento absoluto para que no tapen texto o áreas clicables en distintos anchos de pantalla.

thumb_up
thumb_down
2m45.4s
info
Google AI models may make mistakes, so double-check outputs.
