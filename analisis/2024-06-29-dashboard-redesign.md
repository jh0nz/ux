# Dashboard Redesign — Kole Jain

[Video](https://www.youtube.com/watch?v=Yr2uIcFZDDQ) · [FIG local](../figma/2024/2024-06-29-dashboard-redesign.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y atribuciones del modelo no se han contrastado independientemente.

> **Nota editorial:** La observación sobre «Receive» y «Direct Debits» se refiere a la coherencia de los controles en la tarjeta del ejemplo. No tomarla como regla universal de banca: validar qué operaciones admite el producto real.

## 1. Tesis

Kole Jain argumenta que los dashboards populares de Dribbble suelen verse atractivos a primera vista, pero carecen de sentido lógico y utilidad práctica al inspeccionarlos en detalle. Para solucionarlo, rediseña el tablero desde cero depurando elementos redundantes, corrigiendo la coherencia financiera de cada tarjeta y reorganizando los módulos según su prioridad de uso.

## 2. Decisiones de diseño (orden cronológico)

### 01:02 — Conversión del encabezado en barra lateral

- **Problema:** El encabezado ocupa demasiada altura, recorta módulos importantes bajo el pliegue (fold) y repite elementos (dos buscadores, título «Financial Dashboard», micrófono de dictado, fecha y saludo).

- **Cambio:** Eliminar lo superfluo y mover logo, botón de colapsar, buscador, equipo (añadiendo compañeros a Dwayne Tatum), Add Widget y Settings a una barra lateral izquierda colapsable.

- **Motivo:** Liberar espacio superior y evitar anunciar que es un tablero financiero cuando debería resultar evidente.

- **Evidencia visible:** Pasa de una cabecera horizontal ancha a un panel vertical izquierdo con versión colapsada estrecha.

### 02:18 — Depuración y fusión de widgets sueltos

- **Problema:** De las 12 tarjetas iniciales, varias no aportan valor o están fragmentadas (13 Days, el cuestionario inferior, System Lock y Growth rate aislados).

- **Cambio:** Suprimir 13 Days y el cuestionario; integrar System Lock en la tarjeta bancaria y Growth rate dentro de Annual profits.

- **Motivo:** 13 Days resulta incomprensible, la encuesta es voluminosa sin aportar valor real y las métricas sueltas pertenecen a módulos mayores.

- **Evidencia visible:** Desaparecen las tarjetas huérfanas y disminuye la fragmentación visual del tablero.

### 03:00 — Rediseño de tarjeta VISA a Active Cards

- **Problema:** Una tarjeta de crédito muestra un selector Direct Debits y un botón Receive.

- **Cambio:** Renombrar a Active Cards, cambiar Direct Debits por Lock Card, quitar Receive, usar diseño de tarjeta visual (inspirado en Wise, con marca de agua «№» y Send Funds), sustituir la tarifa mensual por Minimum Payment ($25.00) y Payment Due (Oct 13), y añadir acceso a More cards.

- **Motivo:** Una tarjeta de crédito no puede recibir dinero ni depósitos directos, y necesita controles reales de bloqueo y vencimiento.

- **Evidencia visible:** Pasa de una caja blanca plana a una tarjeta roja con datos de pago reales y carrusel.

### 04:06 — Etiquetado de Annual profits

- **Problema:** Los círculos concéntricos ($14K a $4K) carecen de etiquetas y duplican datos de los mini-gráficos de Growth rate y comparativa anual.

- **Cambio:** Etiquetar cada nivel (Revenue, Gross Profit, Operating Income, Net Income) con píldoras de variación anual (+36% Y/Y, -2% Y/Y, etc.) y eliminar los otros dos gráficos.

- **Motivo:** Sin etiquetas los números no significan nada y mostrar el crecimiento aparte resulta repetitivo.

- **Evidencia visible:** Los círculos incorporan categorías contables y porcentajes laterales; los dos gráficos contiguos desaparecen.

### 05:15 — Reconstrucción del Activity manager

- **Problema:** El icono de minimizar es inviable en menor tamaño, «$43.20 USD» tiene barras decorativas con puntos de navegación diminutos, y Business plans carece de contexto.

- **Cambio:** Cambiar minimizar por All Activities; transformar «$43.20» en Fraud Alert (alerta, fecha y ubicación «Caracas, Venezuela»); rotar 90° Business plans hacia Bankloan Approved ($100,000 USD y fecha de pago).

- **Motivo:** Los puntos diminutos y barras sin contexto son inutilizables frente a alertas y préstamos operativos reales.

- **Evidencia visible:** Barras decorativas y menú vertical cambian a tarjetas informativas accionables junto a Wallet Verification.

### 06:18 — Expansión de My tasks y gráfico en Revenue & Expenses

- **Problema:** Show my Tasks oculta los pendientes tras un clic, y el bloque de ingresos/gastos ($23,194.80 y $8,145.20) carece de gráfico.

- **Cambio:** Expandir el botón a My tasks (dos tarjetas con plazos, estado Urgent/Non-urgent, filtros, Add Task, All Tasks) y añadir un gráfico de barras bilateral (naranja arriba para ingresos, gris abajo para gastos) en Revenue & Expenses.

- **Motivo:** Las tareas clave deben verse sin clics previos y los montos financieros importantes requieren apoyo visual.

- **Evidencia visible:** Un botón solitario pasa a módulo ancho superior; las cifras apiladas ganan un gráfico comparativo.

### 07:24 — Grilla por prioridad y Line of Credit

- **Problema:** Al ordenar los módulos por prioridad (Alta arriba/izquierda, Media, Baja) queda un hueco inferior y falta información crediticia.

- **Cambio:** Crear Line of Credit con un gráfico circular (Amount Borrowed $3,275.33 y Remaining Credit $46,724.67), omitiendo el pago de intereses y dejando un menú de tres puntos.

- **Motivo:** Faltaba pensamiento financiero en el diseño original y la representación gráfica define la UX.

- **Evidencia visible:** El espacio vacío inferior derecho queda ocupado por el anillo de crédito.

## 3. Reglas para una futura skill UI/UX

Si el propósito de una aplicación resulta obvio por su contenido, haz que la interfaz prescinda de títulos genéricos descriptivos (como «Financial Dashboard»), porque anunciar lo evidente desperdicia espacio superior valioso. (Explícita, 01:11)

Si organizas múltiples módulos en una grilla, haz una clasificación previa por frecuencia e importancia ubicando lo crítico arriba a la izquierda, porque los datos de consulta esporádica (como inversiones en Main Stocks) no deben desplazar las funciones esenciales bajo el pliegue. (Explícita, 00:43, 03:47 y 05:10)

Si diseñas gráficos de líneas temporales (como Main Stocks), haz trazos rectos con opacidad constante sobre grillas de referencia en lugar de suavizar curvas o desvanecer extremos, porque curvar y difuminar líneas de datos distorsiona su lectura real. (Explícita, 04:39)

Si adaptas conceptos visuales de portafolio a un producto real, haz una auditoría de lógica de negocio sobre cada etiqueta, botón y selector antes de maquetar, porque los diseños puramente estéticos suelen incluir acciones imposibles o redundantes. (Inferida, 00:11 y 03:01)

Si presentas métricas cuantitativas clave o proporciones acumuladas, haz una representación gráfica proporcional en lugar de mostrar solo texto plano, porque la visualización de datos define el éxito o fracaso de la experiencia de usuario del tablero. (Explícita, 06:51 y 08:06)
