# AI Startups — Kole Jain

[Video](https://youtu.be/If7iCPDy2vk) · [FIG local](../figma/2025/2025-08-08-ai-startups.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## (1) Tesis

Aunque las interfaces de startups de IA parecen casi idénticas, las mejores destacan porque transforman simples cuadros de texto en espacios de trabajo transparentes, controlables y rápidos. El diseño efectivo en IA reduce la fricción de interacción, expone el proceso del sistema y otorga control directo al usuario.

## (2) Decisiones de diseño

~00:21–01:49 — Prompt box como panel de control

- **Problema:** Un campo de entrada simple se desborda con textos largos, carece de contexto y puede percibirse lento.

- **Cambio:** Abrir directo en un prompt box central (ChatGPT y Gemini eliminan su landing page) e integrar vistas previas de PDF/imágenes (Claude), compresión de código pegado (Replit), chips de modo (brainstorm, data, email), conectores de herramientas, divulgación progresiva (Advanced mode, Token cost) y cargas fluidas (puntos en Notion AI, estrella en Claude).

- **Motivo:** Logra prueba inmediata, mantiene limpieza above the fold y da confianza de que la IA comprende la intención.

- **Evidencia visible:** En 00:58–01:03 (Replit), el código extenso pegado pasa a una tarjeta compacta etiquetada «Pasted».

~01:51–02:45 — Historial recuperable y memoria visible

- **Problema:** Sin búsqueda ni contexto, el historial parece un «cesto de basura»; además, muchas herramientas esconden la memoria persistente en ajustes o la omiten.

- **Cambio:** Listar chats con vista previa de la primera línea, borrado y buscador (ChatGPT), vincular generaciones al bloque fuente (Notion AI) y construir un modal Saved Memories con medidor de espacio, borrado múltiple y botón + Add a memory.

- **Motivo:** La recuperabilidad vuelve útil el historial; mostrar la memoria permite al usuario controlar qué hechos recuerda la IA.

- **Evidencia visible:** En 02:29–02:34 el modal habilita selección múltiple (Delete Selected); en 02:42–02:44 Gemini esconde esto en Settings → Saved info.

~02:47–03:21 — Edición IA en línea (Inline AI editing)

- **Problema:** Solicitar ajustes puntuales desde el chat general añade fricción y obliga a regenerar toda la respuesta.

- **Cambio:** Resaltar texto o código para abrir un cuadro compacto contextual (Improve en Claude, Checks en Lex.page, acciones bajo párrafos en Notion AI o Debug code, Explain snippet y Refactor function con atajos en el componente propio).

- **Motivo:** Es rápido, contextual y se siente como una revisión en tiempo real en lugar de una regeneración.

- **Evidencia visible:** En 02:51–02:56 (Claude), seleccionar código del artefacto abre un campo en línea con el botón Update.

~03:50–04:25 — Rastro de investigación (Research trail)

- **Problema:** Mostrar solo la respuesta final convierte a la IA en una caja negra que parece inventar datos.

- **Cambio:** Exponer pasos, documentos consultados y fuentes (Perplexity, Glean) y simular en el componente propio tres fases animadas: Searching Docs..., Extracting quotes... y Drafting answer....

- **Motivo:** Proyecta inteligencia, demuestra respaldo en material real, hace sentir a la IA como colaboradora y luce visualmente atractivo.

- **Evidencia visible:** En 04:14–04:22 los tres pasos aparecen progresivamente desplegando etiquetas Querying y Reading.

~04:26–05:08 — Retroalimentación en espera y skeleton loading

- **Problema:** Los usuarios odian esperar sin retroalimentación.

- **Cambio:** Mostrar el razonamiento (Show Thinking en Gemini), transmitir texto palabra por palabra (ChatGPT, Notion AI) y usar marcadores con efecto shimmer (Relume y componente propio).

- **Motivo:** Convierte la espera en anticipación y hace que la interfaz se sienta viva trabajando junto al usuario.

- **Evidencia visible:** En 04:46–04:58 (Relume) y 05:00–05:07, los bloques shimmer se reemplazan exactamente por texto, imágenes y botones finales.

~05:09–05:42 — Indicadores de confianza

- **Problema:** Las salidas de IA aparentan certeza incluso cuando no son seguras.

- **Cambio:** Inspirado en Amazon Comprehend, añadir bajo la respuesta una píldora clicable (High Confidence) que abre el AI Confidence Meter (78 %, barra de nivel y Report).

- **Motivo:** Contrarrestar la falsa seguridad de las respuestas.

- **Evidencia visible:** En 05:33–05:39, clicar la píldora despliega el popover detallado.

~05:43–06:16 — Estética dark soft glass

- **Problema:** No explicado como fallo de usabilidad.

- **Cambio:** Tarjetas oscuras (vistas en GitHub) diseñadas en Figma con transparencia, gradiente sutil, desenfoque de fondo, borde de 1 px, sombra interna suave y un shimmer animado en el borde.

- **Motivo:** Proyectar supremacía tecnológica y un efecto cristal de lujo (luxury glass effect).

## (3) Reglas para una futura skill UI/UX

Si diseñas una aplicación enfocada en prueba inmediata mediante prompts, haz que el acceso principal abra directo en el prompt box omitiendo la landing page, porque elimina pasos intermedios y acelera la primera interacción (Inferida — ~00:30–00:46).

Si el usuario pega fragmentos largos de código o adjunta documentos en el prompt, haz que la interfaz los convierta en tarjetas colapsables o vistas previas, porque evita que invadan el hilo y mantiene legible el control del chat (Explícita — ~00:52–01:03).

Si el usuario necesita ajustar una parte puntual de un contenido generado, haz emerger un cuadro contextual con acciones breves y atajos de teclado sobre la selección, porque evita regenerar toda la salida desde el chat principal (Explícita — ~02:47–03:21).

Si comunicas certeza de un modelo de IA, haz visible una etiqueta resumida en píldora y reserva el porcentaje numérico para un popover bajo demanda, porque informas el nivel de confianza sin recargar la lectura (Inferida — ~05:33–05:42).
