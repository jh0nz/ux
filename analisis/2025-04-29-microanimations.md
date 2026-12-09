# Microanimations — Kole Jain

[Video](https://youtu.be/ld1zhQMXxXU) · [FIG local](../figma/2025/2025-04-29-microanimations.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas y las atribuciones no se cotejaron independientemente.

## 1. Tesis

Se pueden crear microinteracciones fluidas en Figma sin talento ni paciencia excepcionales, combinando máscaras, retardos y curvas de animación personalizadas. Estas interacciones elevan la calidad percibida de una interfaz al dar respuesta visual, ahorrar espacio y mantener al usuario entretenido.

## 2. Decisiones en orden cronológico

### 00:22 — Botón con texto deslizante

Problema → Cambio → Motivo: Olvidar los estados del botón y elegir colores aleatorios → usar un Mask group con doble texto que se desliza hacia arriba en hover y reducir el tamaño con While pressing → evita lidiar con distintos colores y funciona muy bien.

- **Evidencia:** Pasa de tres botones estáticos oscuros con signos ? a "Book a call" elevando su texto al pasar el cursor y encogiéndose al pulsar.

### 01:17 — Atajos de teclado con teclas sustitutas

Problema → Cambio → Motivo: Los atajos se olvidan fácil y Figma no permite vincular Command ni Shift → iluminar los bordes secuencialmente sustituyéndolas por X y A en Key/Gamepad, cerrando con check verde y confeti → hacer más memorable el atajo y sortear la limitación de Figma.

- **Evidencia:** Las teclas grises pasan a bordes iluminados en azul, morado y naranja hasta mostrar la confirmación verde.

### 02:38 — Etiqueta de nombre con rebote en avatares

Problema → Cambio → Motivo: Avatares pequeños sin identificación y animaciones rígidas → píldora inclinada con Auto layout (Shift A, radio 100), oculta abajo a 0% de opacidad, animada en hover con Smart animate (Custom, 500ms, Stiffness 636, Damping 24) → identificar miembros al hacer hover con un salto elástico.

Evidencia (03:16): Comparativa lado a lado entre la aparición plana (izquierda) y el rebote de "Adam" (derecha).

### 03:41 — Shimmer stroke con botón de pausa

Problema → Cambio → Motivo: El brillo sobre el contorno recorre los lados cortos más rápido que los bordes superior e inferior → contorno (Subtract de dos rectángulos) enmascarado sobre un Ellipse rotatorio con degradado Angular, más botón de pausa/reproducción → dar control por si molesta la velocidad desigual.

Evidencia (04:13): Tarjeta oscura con trazo brillante giratorio y control circular de pausa/play en la esquina inferior derecha.

### 04:43 — Tooltips con retardo

Problema → Cambio → Motivo: Muchos iconos en la barra lateral sin espacio para etiquetas fijas → disparador Mouse enter con retardo de 1000ms y Mouse leave para salir, con Smart animate (Custom, 414ms, Stiffness 720, Damping 29) → mostrar la etiqueta solo tras un segundo completo de hover y añadir rebote.

- **Evidencia:** El icono del rayo permanece limpio al pasar rápido y despliega la píldora negra "Quick actions" tras esperar un segundo.

### 06:32 — Descarte en pila de tarjetas

Problema → Cambio → Motivo: Ocultar solo la tarjeta frontal rompe la sensación de profundidad → rotar la tarjeta superior hasta 0% de opacidad mientras las traseras escalan y descienden → ocupar el espacio vacío para simular que avanzan hacia el frente.

- **Evidencia:** Al deslizar "TollTwo Inc.", la tarjeta amarilla de monedas aumenta de escala y baja al primer plano.

### 07:45 — Reemplazo de texto tachado en Upgrade

Problema → Cambio → Motivo: Mostrar límites Pro tachando el valor previo (como hace Dub) desagrada al autor → al hacer hover sobre "Upgrade to Pro", "20" desaparece y entra deslizando "500" en verde → lograr una interacción más cuidada sin tachaduras.

- **Evidencia:** Frente al 1K tachado del ejemplo de Dub, "3 / 20" cambia limpiamente a "3 / 500".

## 3. Reglas para una futura skill UI/UX

### 01:54 — Inferida: «Si diseñas notificaciones toast para actualizaciones, haz que transicionen por estados internos (barra de carga y éxito con partículas) mediante After delay y On click, porque ofrece una experiencia más interactiva y atractiva que solo deslizar la tarjeta hacia arriba.»

### 05:12 — Explícita: «Si necesitas explicar conceptos de un titular sin añadir palabras ni ocupar espacio fijo con imágenes, haz que aparezcan gráficos flotantes con While hovering sobre las frases clave, porque muestras de qué trata el texto sin recargar la pantalla.»

### 05:42 — Explícita: «Si debes incluir formularios inevitables pero aburridos, haz una barra de progreso animada enmascarando el trazo con un rectángulo deslizante entre pasos, porque mantiene al usuario interesado.»

### 07:05 — Explícita: «Si una barra de búsqueda resulta grande, torpe y estorba, haz que se comprima en un icono de lupa que se expanda con On click y After delay, porque ahorra espacio y aprovecha el clic para crear interacción.»
