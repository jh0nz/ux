# Vibe Coder Tells — Kole Jain

[Video](https://youtu.be/NHOCPS1G1xw) · [FIG local](../figma/2026/2026-11-19-vibe-coder-tells.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## (1) Tesis

El software creado con vibe coding se delata porque la IA imita la apariencia promedio de su entrenamiento sin entender el propósito de cada elemento ni adoptar una postura de diseño. Superarlo exige definir criterio antes de usar prompts: qué priorizar, qué omitir, cómo absorber complejidad y cómo conectar vistas según el trabajo real.

## (2) Decisiones cronológicas

### 01:08–02:43 | Popover de cuenta (James Smith)

Problema → Cambio → Motivo: Mostraba el correo sin haber múltiples cuentas ni espacios y repetía Need help? junto al icono (i). Para un gestor de tareas se reemplaza por Set yourself as away, Pause notifications > y Switch workspace >, eliminando Need help? (y ajustando opciones si fuera software de código agéntico o diseño interior). El contenido debe responder a lo que espera el usuario allí, no copiar otras apps.

- **Evidencia:** De lista genérica (james@acme.com, Need help?) a acciones contextuales.

### 02:58–03:45 | Selector de fecha

Problema → Cambio → Motivo: Tres desplegables (DD, MM, YYYY) obligan a contar mentalmente para elegir fechas cercanas. Se sustituyen por un calendario mensual con campo de texto (Select a date...). Según la ley de Tesler, la complejidad pasa del usuario al creador.

- **Evidencia:** De tres desplegables aislados a cuadrícula mensual con entrada de texto.

### 03:54–04:54 | Flujo de onboarding

Problema → Cambio → Motivo: Un modal de tres diapositivas (Work seamlessly with your team, etc.) solo explica la app sin quitar fricción (Nielsen Norman Group midió 91 % de éxito con él frente a 94 % sin él). Se cambia por tres pasos reversibles (Organization setup, Workspace setup, Let's set up your first project) para adaptar el producto al usuario.

- **Evidencia:** De modal pasivo a configuración guiada de funciones, tema y primer proyecto.

### 05:38–07:13 | Enlaces y tarjeta hover en detalles de tarea

Problema → Cambio → Motivo: Cada prompt aísla páginas bajo la barra lateral; ver quién trabaja en Yearly Events desde una tarea (Organize design team offsite) exige cuatro clics y salir del contexto. Siguiendo a Wikipedia, Project y Owner se vuelven enlaces (>) y sobre Yearly Events > aparece una tarjeta con Status, tareas, Team y Assignees, respondiendo sin abandonar la tarea.

- **Evidencia:** De texto plano en Details a enlace directo con previsualización hover.

## (3) Reglas para una futura skill UI/UX

Si heredas elementos de otras apps sin función en tu flujo, haz una poda adaptándolos al dominio actual, porque copiar formas sin propósito añade ruido (Explícita, 02:21–02:43).

Si un control exige cálculo mental, haz que el componente absorba esa carga mediante vistas visuales o entrada directa, porque la complejidad corresponde al sistema (Explícita, 03:33–03:45).

Si diseñas el primer acceso, haz preguntas breves y editables para armar el espacio en vez de explicar pantallas, porque personalizar aporta valor real (Explícita, 04:26–04:54).

Si dos entidades están vinculadas en una vista, haz navegables sus atributos con un resumen hover acotado al contexto, porque evita perder el hilo en el menú global (Inferida, 06:37–07:09).

Si generas UI con IA, haz explícito qué priorizar y qué omitir antes del prompt, porque sin postura propia la IA impone un promedio genérico (Explícita, 07:39–08:35).
