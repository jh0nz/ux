# Sidebar Tutorial — Kole Jain

[Video](https://youtu.be/NtZeYmTMuo4) · [FIG local](../figma/2025/2025-04-10-sidebar-tutorial.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas y las atribuciones no se cotejaron independientemente.

## (1) Tesis

El tutorial demuestra cómo diseñar y animar en Figma un sidebar interactivo sin código, dividiendo el flujo en una barra lateral sencilla y tarjetas emergentes con estética minimalista. La fluidez de las transiciones se construye duplicando frames por cada microestado y configurando disparadores nativos de prototipado con Smart Animate.

## (2) Decisiones en orden cronológico

### 00:49 – Sombra en tarjetas emergentes

- **Problema:** Separar visualmente los pop-ups del fondo claro.

- **Cambio:** Aplicar un Drop shadow gris muy claro (#EBEBEB al 100%, Y: 6, Blur: 12) en lugar de negro transparente.

- **Motivo:** no explicado.

### 01:18 – Control de opacidad en estado hover

- **Problema:** Ocultar el rectángulo de selección sobre Quick actions en el estado inicial.

- **Cambio:** Poner al 0% la opacidad general en la sección Appearance en vez de modificar la opacidad del Fill.

- **Motivo:** no explicado.

### 03:11 – Entrada del menú de acciones

- **Problema:** El menú desplegable (Post a job opening, etc.) aparecía únicamente por cambio de opacidad.

- **Cambio:** Desplazar unos píxeles hacia abajo el grupo transparente del menú en el frame previo.

- **Motivo:** Lograr una animación de deslizamiento hacia arriba (slide up).

- **Evidencia:** Antes solo se revelaba; después asciende suavemente al hacer clic.

### 03:55 – Transición de Integrations a Search

- **Problema:** Evitar un desvanecimiento brusco al pasar del menú Integrations al panel con buscador.

- **Cambio:** Copiar el nombre de capa (Rectangle 2213) del botón Integrations y asignarlo al rectángulo de Search.

- **Motivo:** Smart Animate busca nombres idénticos entre frames para animarlos como un mismo elemento; si difieren, aplica fade out/in.

- **Evidencia:** El rectángulo inferior sube y se ensancha hasta convertirse en el campo Search.

### 04:52 – Etiquetas en iconos de integraciones

- **Problema:** Los iconos de la cuadrícula carecen de etiquetas visibles.

- **Cambio:** Añadir un tooltip oscuro sobre el icono (ej. Notion) con opacidad 0 y desplazado abajo en el frame previo, más un relleno blanco hueso en el icono bajo While hovering.

- **Motivo:** Mostrar una etiqueta descriptiva al pasar el cursor.

- **Evidencia:** Antes solo se veían logos; después surge la descripción flotante al hacer hover.

### 06:08 – Estado de foco en Notion

- **Problema:** Resaltar la integración elegida antes de conectarla.

- **Cambio:** Aplicar borde amarillo (#FFB300) al rectángulo de Notion y duplicar detrás otro rectángulo con Layer blur de 24.

- **Motivo:** Crear un estado de foco (focus state) claro.

### 09:36 – Deslizamiento del sello de verificación

- **Problema:** Evitar que el icono de check sobre Notion aparezca solamente con fade.

- **Cambio:** Agrupar el check con un rectángulo del tamaño del icono usando Use as mask, y sacar el check de esa máscara en el frame de carga previo.

- **Motivo:** Conseguir que el check se deslice hacia adentro.

- **Evidencia:** Tras autenticar, el sello negro emerge recortado desde la esquina inferior izquierda de la tarjeta.

## (3) Reglas para una futura skill UI/UX

### 00:38 (Inferida): «Si diseñas interfaces dentro de una paleta compacta de blancos y grises claros, haz uso de contornos muy sutiles alrededor de tarjetas y controles, porque mantienen la separación visual sin saturar de color».

### 04:10 (Explícita): «Si necesitas transformar la posición o forma de un elemento entre pantallas con Smart Animate, haz que sus capas tengan exactamente el mismo nombre, porque de lo contrario Figma los asumirá como objetos distintos y los desvanecerá».

### 07:07 (Inferida): «Si revelas un icono dentro de un botón al hacer hover (como en Connect), haz que en el estado inicial esté escalado (K) a menor tamaño, superpuesto al texto y con opacidad 0, porque así brota sin saltos bruscos mientras el texto se reacomoda».

### 07:48 (Explícita): «Si simulas un indicador de carga giratorio sin código, haz una secuencia de frames duplicados alternando rotaciones de 180°, enlazados con After delay (300ms) y curva Custom spring (Stiffness 550, Damping 40), porque produce un giro continuo y elástico».
