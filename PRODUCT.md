# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Líderes y animadores de jóvenes de iglesia (`JÓVENES IBB`) que coordinan juegos grupales, competencias por equipos y dinámicas en vivo tanto en reuniones bajo techo (con poca o mucha luz) como en campamentos al aire libre de día o de noche. La pantalla principal la opera y consulta directamente el líder/animador en su laptop, tablet o celular para llevar el control ágil del evento (con Modo TV opcional si decide proyectar).

## Product Purpose

Centralizar en una sola herramienta rápida y sin conexión la conducción de juegos grupales: gestionar puntajes por equipos (de 2 a 6 equipos en múltiplos de 10 puntos), configurar rondas y resolver empates de forma justa, editar juegos con preguntas/respuestas o ideas de retos, controlar tiempos con cronómetro y sortear palabras o participantes en un randomizador sin repeticiones.

## Positioning

Aplicación web de un solo archivo (`index.html`), cero dependencias de servidor y sin configuración previa, pensada específicamente para el ritmo real de campamentos y noches de jóvenes: carga instantánea, operación con una mano o atajos de teclado en plena actividad, y transición inmediata entre juego libre, trivia con cronómetro, desempates decisivos y presets reutilizables.

## Operating Context

- **Iluminación mixta / multiusos:** Estética oscura suave en azul medianoche y púrpura crepuscular con contraste alto (`≥5.8:1`) para operar cómodamente sin fatiga visual.
- **Operación en vivo:** El animador cambia puntajes rápido mientras dirige al grupo; cuando el juego incluye preguntas, el botón superior de Cronómetro se desactiva automáticamente porque la sección de Preguntas ya integra su propio temporizador.
- **Contenido dinámico:** Cada partida puede usar títulos/descripciones tipo cartel limpio (sin elementos decorativos que se monten encima del texto), listas de preguntas con temporizador y revelación de respuesta, tarjetas de ideas marcables, historial de rondas y sorteos en el randomizador.

## Capabilities and Constraints

- Todo debe residir en un único archivo estático `index.html` apto para abrirse localmente o servirse desde GitHub Pages.
- Conservar compatibilidad total con los datos guardados en `localStorage` bajo las claves `marcador-juegos` y `marcador-custom-presets`.
- Mantener todas las funcionalidades actuales: sistema de presets (fábrica + personalizados + exportar/importar JSON), incremento de puntajes de 10 en 10, deshacer, desempate fiable (muerte súbita o puntos + bono de ronda + empates parciales), meta de rondas configurable, cronómetro universal (bloqueado automáticamente cuando hay preguntas con cronómetro integrado), sonidos Web Audio con silencio, confeti, Modo TV, íconos por equipo y atajos de teclado.
- No fabricar estadísticas, métricas o testimonios ficticios.

## Brand Commitments

- Nombre de la aplicación: **Coliseo** (con sello institucional **JÓVENES IBB**)
- Idioma: **Español**
- Estética solicitada por el dueño del producto: base oscura suave en tonos azul medianoche y púrpura crepuscular (`#080B1A`, `#111632`, `#2E5AD9`, `#6648D6`, `#A5B4FC`), fondo animado sutil estilo aurora boreal que dé identidad especial sin opacar textos ni controles, y cero elementos gráficos superpuestos sobre textos o pills.
- Equipos diferenciados por color fijo (hasta 6 equipos) e íconos editables.

## Product Principles

1. **Legibilidad todo-terreno sin fatiga:** Contraste alto con tonos oscuros suaves en azul y púrpura para sesiones largas sin deslumbramiento.
2. **Cero fricción ni duplicidad:** Si ya hay preguntas activas con temporizador integrado, el botón superior de Cronómetro queda inhabilitado para evitar confusiones.
3. **Cartel limpio sin superposiciones:** Ningún adorno decorativo ni badge flotante invade títulos, párrafos o cápsulas de estado.
4. **Autosuficiencia local:** Un solo archivo HTML autosuficiente sin depender de APIs externas ni conexión estable durante un campamento.
