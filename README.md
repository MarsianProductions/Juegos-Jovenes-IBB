# 📋 Historial de Cambios

## [3.0.0] - 2026-12-02
### 👑 Rebranding a «Coliseo» y Renovación Visual con Aurora Boreal
- Renombrado oficial de la aplicación de *Juegos Jóvenes IBB* a **Coliseo**, conservando la insignia `JÓVENES IBB` en recuadro limpio sin trazo (solo color de relleno) junto al titular principal.
- Nueva paleta nocturna suave de alto contraste basada en azul medianoche (`#080B1A`), superficies índigo (`#111632` / `#0A0E22`), azul océano (`#2E5AD9`), púrpura crepuscular (`#6648D6`) y lavanda suave (`#A5B4FC`).
- Nuevo fondo animado **Aurora Boreal** en capas GPU (`auroraFlowA`, `auroraFlowB`, `auroraFlowC`) con respeto automático a `prefers-reduced-motion`.
- Tipografía actualizada con **Bricolage Grotesque** (títulos, cartel y marcadores con `tabular-nums`) y **Figtree** (controles y lectura rápida).
- Renovación del **cartel del juego activo**: presentación limpia en degradado azul-púrpura con cápsula de progreso integrada (`Ronda X · Meta Y`), eliminando ornamentos superpuestos sobre el texto o las etiquetas.

### ⏱️ Renovación: Cronómetro Circular HUD y Modo «Contratiempo»
- Rediseño del cronómetro a **Anillo Circular HUD** con progreso SVG continuo y alerta visual en los últimos 10 segundos (`¡ÚLTIMOS 10s!`), unificado tanto en el **Cronómetro de prueba** como en el cronómetro integrado de **Preguntas disponibles**.
- Tiempos predeterminados renovados para reuniones de jóvenes: **10s**, **30s**, **45s**, **1:00** y **1:30**, junto a botones de ajuste rápido (`+15s` / `−15s`) y controles manuales `Min` / `Seg`.
- Nuevo modo **«Contratiempo»** (casilla junto a `↺ Reiniciar`): añade **milisegundos** en tiempo real (`.000 ms`) al anillo circular y calcula el tiempo exacto transcurrido (`TIEMPO X.XXXs`) al pausar o detener para medir con precisión qué equipo completó el reto más rápido.
- Nuevo **Cronómetro de prueba** universal accesible desde la cabecera (tecla `T`) con pausa y reanudación (`Pausar` / `Reanudar`).
- Bloqueo inteligente en cabecera: cuando el juego tiene preguntas cargadas (que ya activan su propio cronómetro), el botón superior `Cronómetro` queda deshabilitado automáticamente para evitar duplicar relojes.

### ⚡ Renovación: Sistema de Desempate Fiable («Duelo Decisivo»)
- Validación estricta ante empates en `0` puntos: si los equipos empatan sin anotar puntos (`0` vs `0`), no se habilita un desempate falso.
- Dos modalidades de resolución dentro del modal: competencia punto a punto (validando un ganador único mayor a cero) o selección directa mediante `🏆 Ganó el reto` en la tarjeta ganadora.
- Manejo de empates parciales en duelos múltiples (p. ej. 3 → 2 líderes) con botón `⚡ Solo entre líderes` y reinicio rápido de contadores mediante `🔄 Reiniciar puntos`.
- Bono de desempate configurable en rondas (`Sumar bono de desempate al ganador`), oculto automáticamente en el empate final del juego, y persistencia del campeón tras resolver un empate final.

### 🎯 Renovación: Sistema de Puntajes y Meta de Rondas
- Nuevo selector **«Puntos por victoria»** con **4 modos directos**: **1**, **5**, **10** y **100 puntos por victoria**, actualizando en vivo los botones (`± 1`, `± 5`, `± 10`, `± 100`) y el bono de desempate.
- Marcadores con escala tipográfica adaptativa (`.wide-score` desde `100` y `.ultra-score` desde `10000`) y animaciones suaves de acierto y puntaje flotante posicionadas por encima de los dígitos sin cubrirlos.
- Nuevo selector de **meta de rondas** (`1`, `2`, `3` o `5` rondas) en el historial para habilitar la premiación final del juego.

### 📦 Nuevo: Sistema de Presets (Fábrica, Personalizados e Importar/Exportar)
- Selector de presets en la pantalla principal (`Puntajes`) con 2 presets de fábrica listos para usar: **🏕️ Desafío de Campamento** (5 equipos, `10` pts) y **⚔️ Duelo Directo (1 vs 1)** (2 equipos, `100` pts).
- Guardado de partidas actuales como presets personalizados en `localStorage` (`marcador-custom-presets`), con eliminación individual y conservación garantizada ante *Reiniciar todo*.
- Importación y exportación en `.json` (todos los presets guardados o el juego actual listo para compartir entre dispositivos).

### 📺 Nuevo: Modo TV, Íconos por Equipo, Control de Sonido y Atajos
- **Modo TV / Proyector** (tecla `M`): oculta controles de edición, barra superior y pestañas para proyectar únicamente el cartel y los marcadores en pantalla amplia (`1320px`), con botón flotante y `Escape` para salir.
- **Íconos editables por equipo**: selector visual con `16` emojis (o sin ícono) por tarjeta, reflejado también en historial, desempates y ganador.
- **Interruptor de Sonido** en cabecera (tecla `S`) para silenciar o activar los efectos Web Audio procedurales (`plus`, `minus`, `tick`, `pick`, `alarm`, `win`) más confeti en canvas.
- **Atajos de teclado** con diálogo de ayuda (`Atajos`): `1`–`6` para sumar, `Shift + 1`–`6` para restar, `Z` / `Ctrl+Z` deshacer, `Espacio` sortear en Randomizador, `T` cronómetro, `M` Modo TV y `S` sonido.

### ✏️ Renovación: Editor de Juego y Estudio Randomizador
- Renovación de la pestaña **Juego** en formato de estudio de dos columnas con contadores de preguntas e ideas y tarjetas de retos marcables con verificación visual (`✓`).
- **Auto-enfoque directo** al pulsar `+ Agregar pregunta` o `+ Agregar idea`: posiciona el cursor automáticamente en el nuevo campo vacío para escribir sin clics adicionales.
- Renovación del **Randomizador**: escenario dividido con panel de fichas visuales del banco de palabras (`Word Pool`) mostrando cuáles ya salieron y cuáles quedan disponibles, botones rápidos *Cargar ideas de muestra* y *Vaciar lista*, y separación entre `Elegir al azar` (sin repeticiones hasta completar ciclo) y `Randomizar` (libre).

### 🛠️ Correcciones, Compatibilidad y Seguridad
- Recuperación segura frente a datos corruptos en `localStorage` (`safeParse`) y normalización automática de configuraciones heredadas.
- Protección en botón `Deshacer` para no registrar operaciones nulas cuando el equipo ya está en `0` puntos.
- Sistema de notificaciones flotantes (`toast`) y limpieza integral de estados al cambiar de preset o reiniciar partida.

---

## [2.0.0] - 2026-10-14
### ⚡ Nuevo: Sistema de Desempate («Duelo Decisivo»)
- Botón automático «⚡ Desempate» al registrar empate en rondas o juego final.
- Modal exclusivo que aísla solo a los equipos empatados con contadores dedicados (+ / −) desde 0.
- Opciones ante persistencia de empate: «Dejar en empate» o «Volver a decidir (reiniciar)».

### 👥 Distribución Geométrica de Equipos (Desktop y Tablet)
- Reorganización visual a un máximo de 3 equipos por fila:
  - 6 equipos: 2 filas ordenadas de 3 equipos.
  - 5 equipos: Fila de 3 arriba y 2 equipos abajo centrados en los intersticios.
  - 4 equipos: Fila de 3 arriba y el equipo 4 centrado debajo del equipo 2.
  - 3 equipos: Fila completa de 3 equipos.
  - 2 equipos: Tarjetas equilibradas y centradas.
- En celulares (pantallas ≤ 680px) se mantiene la vista de 1 columna vertical.

### 🎨 Contraste, Tipografía y Espaciado
- Texto de ideas y opciones en blanco puro (`#ffffff`), tamaño grande (`1.08rem`) y negrita (`800`) con sombra suave.
- Aumento de contraste global en textos secundarios (`#c9d5f0`, ratio > 9:1).
- Mayor espaciado vertical en el banner del juego, tarjetas de equipos y randomizador.

### 🛠️ Correcciones y Seguridad
- Persistencia de 6 equipos y colores únicos en `localStorage` (evita borrado o reinicio de nombres al cambiar la cantidad de equipos).
- Botón «↩ Deshacer» para revertir puntuaciones erróneas.
- Diálogos de confirmación al finalizar rondas y al reiniciar todo.

### 🔊 Audio procedural y Animaciones
- Alerta sonora triple (Web Audio API) al terminar el temporizador.
- Animación de ruleta y barra de carga sincronizada a 1.5s en el sorteo de palabras.
- Animación de puntos flotantes (`+1`, `-1`) centrada en cada equipo.
