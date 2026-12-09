# Vibe Coded SaaS — Kole Jain

[Video](https://youtu.be/PDcQJOPby1k) · [FIG local](../figma/2026/2026-02-11-vibe-coded-saas.fig)

Resumen generado en Google AI Studio con el video adjunto. Las marcas de tiempo y las atribuciones no se cotejaron independientemente.

## Tesis

Las aplicaciones creadas con vibe coding resuelven bien la lógica, pero delatan su origen con clichés visuales —emojis, paletas estridentes, KPIs repetidos y diseños recargados— que dañan usabilidad y confianza. Kole Jain rediseña LinkGuard quitando relleno de la IA y aplicando criterios profesionales de iconografía, color, jerarquía y presentación.

## Decisiones de diseño

### 00:18 – Iconografía de interfaz

Problema → Cambio → Motivo: Botones y tarjetas usan emojis → Se cambian por iconos de interfaz (Phosphor Icons o Lucide) → Mejora al instante la apariencia.

Antes/después: Emojis en «Analytics», «QR Code» y «Delete» pasan a iconos monocromáticos en «Your Active Links».

### 00:39 – Paleta y micro-charts

Problema → Cambio → Motivo: Fondo azul con colores brillantes de IA y KPIs con iconos → Fondo verde oscuro, KPIs sin iconos y tarjetas anchas («Total Clicks», «Click Rate») con micro-charts → Aporta datos útiles y color mediante gráficos en vez de botones.

Antes/después: Cuatro KPIs pequeños pasan a dos tarjetas con líneas de tendencia.

### 01:25 – Sidebar, tarjetas y modal

Problema → Cambio → Motivo: Sidebar con clics en «Teams» y perfil circular degradado; tarjetas saturadas; flyout «Create New Link» espacioso → Se quitan métricas del sidebar, se añade «Analytics», la cuenta pasa a popover «My Account», botones a triple-dot menu y flyout a modal → Evita datos irrelevantes, despeja tarjetas y el modal acomoda dominio, descripción y chips (Password, Targeting, Expiration).

Antes/después: Panel lateral sustituido por modal y filas minimalistas.

### 03:24 – Settings y planes

Problema → Cambio → Motivo: Tarjeta «Choosing the Right Plan» sin función y 5 planes confusos («Standard» $2 vs. «Hobby» $3) → Pasa a «Settings» («Usage», «Billing», «Account»), se borra la tarjeta inútil, «Usage» usa donut charts, cae «Hobby», «Business» pasa a «Enterprise (Custom)» y destaca el precio tachado con mejoras incrementales → Quita relleno, escala con pestañas y prioriza el costo (patrón Resend/Supabase).

Antes/después: Cinco planes pasan a cuatro columnas más campos de pago.

### 04:52 – Analítica y landing page

Problema → Cambio → Motivo: Analítica repetitiva y landing con iconos genéricos en «Trust & Security First» → Se añade toggle Aggregate/Individual, iconos en «Sources»/«Browsers», mapa con «Demographics», tarjetas inclinadas y capturas de la app en la landing → Permite comparar enlaces, enriquece datos y eleva la conversión.

Antes/después: Barras simples pasan a mapa sombreado y capturas del modal de contraseña.

## Reglas para una skill UI/UX

Si una vista de IA tiene tarjetas sin acción o repite KPIs en varias páginas, haz que se eliminen y centralicen en su sección, porque solo añaden ruido (explícita, 01:15, 03:28).

Si un flyout tiene pocos campos y mucho vacío, haz que pase a modal con opciones avanzadas colapsadas, porque optimiza el espacio (explícita, 02:05).

Si tarjetas o menús acumulan botones secundarios, haz que se agrupen en triple-dot menus, popovers o pestañas, porque reduce fricción visual al escalar (inferida, 01:44, 04:42).

Si diseñas precios o landing pages SaaS, haz explícita la mejora incremental por plan y cambia iconos genéricos por capturas reales, porque genera confianza y conversión (explícita, 04:29, 05:52).
