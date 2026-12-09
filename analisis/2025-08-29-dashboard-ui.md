# Dashboard UI — Kole Jain

[Video](https://youtu.be/B7k5rOgmOGY) · [FIG local](../figma/2025/2025-08-29-dashboard-ui.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## (1) Tesis

Un buen dashboard se construye imponiendo una jerarquía estricta sobre una columna vertebral clara (el sidebar) y mostrando en la pantalla principal solo lo prioritario para el usuario. Además, su usabilidad depende de asignar cada acción al patrón adecuado —popovers, modals, toasts, nuevas páginas u optimistic UI— evitando fricción visual y esperas innecesarias.

## (2) Decisiones de diseño

### 00:57 – Jerarquía y agrupación en el Sidebar

- **Problema:** El crecimiento de enlaces de navegación aumenta la carga cognitiva.

- **Cambio:** Agrupar los enlaces por relevancia, desplazar Settings y Help Center al fondo, anidar subsecciones (Customers) en un desplegable con indicador activo rectangular y aprovechar el espacio libre inferior para una notificación (Partners affiliate program).

Motivo del autor: Reducir la carga cognitiva y apartar las opciones de uso poco frecuente.

- **Evidencia visible:** Antes, lista plana; después, bloques agrupados, submenú desplegable y tarjeta inferior fija.

### 02:35 – Tipografía compacta y grilla estricta

- **Problema:** Muchos dashboards parecen un cajón vaciado en pantalla y copian escalas tipográficas de landing pages.

- **Cambio:** Compactar tamaños de texto (h1 de 20px hasta h5 de 10px frente a h1 de 125px en landing) y estructurar el área principal en una grilla estricta de 2 columnas y 2 filas.

Motivo del autor: Aprovechar casi todo el espacio disponible y priorizar arriba lo más importante (gestión de enlaces) y abajo las métricas clave.

### 03:11 – Lista sin bordes individuales y Bulk Actions

- **Problema:** Bordear cada enlace añade desorden y una lista estática impide gestionar datos con eficacia.

- **Cambio:** Apilar los enlaces en una lista limpia (favicon, enlace corto/real, antigüedad, descripción breve y clics) y añadir una microinteracción que habilita checkboxes y el botón contextual Bulk Actions al seleccionar varios elementos.

Motivo del autor: Reducir el desorden visual, facilitar el empty state («No links yet») y permitir acciones masivas.

- **Evidencia visible:** Antes, la cabecera solo mostraba Display y Settings; después, al marcar filas aparece Bulk Actions.

### 03:40 – Gráficas convencionales frente a formatos raros

- **Problema:** Los gráficos atípicos o rebuscados resultan incomprensibles para cualquier usuario.

- **Cambio:** Implementar una gráfica de líneas con cuadrícula, ejes numéricos, resumen (Total clicks: 352) y selector temporal (1d 1w 1m 6m 1y), junto a una gráfica de barras con favicons y pestañas para Clicks, Signups y Conversions.

Motivo del autor: Lograr gráficos simples, informativos y estéticos al mismo tiempo.

### 04:48 – Popover, Modal, Toast o nueva página según contexto

- **Problema:** Mostrar información sin poder actuar ni recibir confirmación vuelve limitado el dashboard.

- **Cambio:** Usar Popover no bloqueante para ajustes simples (Display), Modal bloqueante para crear enlaces (New Link), Toasts para confirmar cambios o alertar errores sin tapar la pantalla, y una página nueva con botón Back / breadcrumb al abrir un enlace existente.

Motivo del autor: Ajustar el bloqueo y permanencia según la complejidad del contexto y confirmar cambios realizados dentro de un modal.

### 07:44 – Optimistic UI en acciones destructivas

- **Problema:** Esperar la confirmación del servidor genera pausas incómodas antes de que desaparezca un enlace borrado.

- **Cambio:** Al pulsar Delete Link, eliminar el enlace al instante de la interfaz asumiendo que la petición tendrá éxito.

Motivo del autor: Conseguir un dashboard rápido (snappy) sin pausas visuales.

- **Evidencia visible:** Antes, menú con Delete Link en la vista de detalle; después, regreso inmediato a la lista sin el enlace.

## (3) Reglas para una futura skill UI/UX

Si diseñas un sidebar potencialmente colapsable, haz que cada enlace tenga un icono reconocible y un título corto, porque permite colapsarlo con claridad y añadir contadores o chips como «New» (explícita, 00:46).

Si construyes listas o tablas funcionales, haz separación visual mediante espacio, líneas o color e integra búsqueda, filtros y ordenamiento, porque las transforma de listas pasivas en herramientas interactivas (explícita, 06:09).

Si diseñas tarjetas (Cards) según el tema visual, haz márgenes amplios y usa contornos (outlines) en dark mode o color de fondo en light mode, porque evita que el contenido se vea apretado (explícita, 06:36).

Si necesitas añadir vistas relacionadas sin saturar el sidebar ni perder contexto, haz uso de Tabs dentro de la página o modal, porque organiza distintas vistas en el mismo espacio (explícita, 06:59).

Si incorporas interactividad en gráficas, haz que el hover revele el valor puntual o atenúe las barras inactivas, porque enfoca la lectura del dato sin saturar la vista en reposo (inferida, 07:34).
