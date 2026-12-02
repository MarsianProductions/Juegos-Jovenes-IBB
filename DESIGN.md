---
name: Coliseo
description: Sistema visual nocturno en azul medianoche y púrpura crepuscular con aurora boreal animada sutil y cartel limpio para conducción en vivo de juegos por equipos (Jóvenes IBB).
colors:
  midnight-canvas: "#080B1A"
  slate-indigo: "#111632"
  abyss-deep: "#0A0E22"
  starlight-ink: "#F2F4FF"
  lavender-muted: "#B9C3EC"
  indigo-line: "#2D366B"
  ink-dark: "#090C1C"
  periwinkle-soft: "#A5B4FC"
  royal-purple: "#6648D6"
  ocean-blue: "#2E5AD9"
  aurora-sky: "#7DD3FC"
  crimson-alert: "#B82E4C"
  navy-action: "#1B2452"
typography:
  display:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "3.45rem"
    fontWeight: 800
    lineHeight: 1.04
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "2.55rem"
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "1.38rem"
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Figtree, system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: "0em"
  label:
    fontFamily: "Figtree, system-ui, -apple-system, sans-serif"
    fontSize: "0.84rem"
    fontWeight: 800
    lineHeight: 1.3
    letterSpacing: "0em"
rounded:
  sm: "10px"
  md: "13px"
  lg: "18px"
  xl: "20px"
  pill: "99px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "18px"
  lg: "24px"
  xl: "32px"
components:
  button-primary:
    backgroundColor: "{colors.ocean-blue}"
    textColor: "{colors.starlight-ink}"
    rounded: "{rounded.md}"
    padding: "14px 28px"
  button-secondary:
    backgroundColor: "{colors.navy-action}"
    textColor: "{colors.starlight-ink}"
    rounded: "{rounded.sm}"
    padding: "9px 14px"
  button-danger:
    backgroundColor: "{colors.crimson-alert}"
    textColor: "{colors.starlight-ink}"
    rounded: "{rounded.sm}"
    padding: "9px 14px"
  poster-banner:
    backgroundColor: "#191E48"
    textColor: "{colors.starlight-ink}"
    rounded: "{rounded.xl}"
    padding: "26px 32px"
  team-card:
    backgroundColor: "{colors.slate-indigo}"
    textColor: "{colors.starlight-ink}"
    rounded: "{rounded.lg}"
    padding: "22px 20px"
---

# Design System: Coliseo · Jóvenes IBB

## Overview

**Creative North Star: "Arena Nocturna bajo Aurora Azul-Púrpura"**

El sistema visual usa una base oscura suave en azul medianoche (`#080B1A`) y paneles en índigo profundo (`#111632` / `#0A0E22`) animados por cortinas lentas de aurora boreal en azul cielo (`#3B6CE2` / `#60A5FA`), púrpura crepuscular (`#7C3AED` / `#4F46E5`) y un destello sutil cian-lavanda (`#2DD4BF` / `#A78BFA`).

El foco principal es mantener comodidad visual prolongada sin tonos chillones ni ornamentos que se superpongan sobre textos o cápsulas, conservando contraste WCAG AA `≥ 5.8:1` en toda la interfaz y deshabilitando el cronómetro rápido superior cuando existen preguntas activas con su propio reloj.

**Key Characteristics:**
- Lienzo `#080B1A` con bandas animadas de aurora boreal suaves en azul y púrpura (`z-index: -1`).
- Cartel real oscuro limpio en degradado azul-violeta (`#191E48` -> `#271E54`) con borde `#5F68C9`, libre de elementos decorativos flotantes encima de textos o pills.
- Botones opacos suaves de alto contraste: azul océano `#2E5AD9` (`5.86:1`), púrpura real `#6648D6` (`6.06:1`), acción secundaria `#1B2452` (`14.78:1`) y alerta `#B82E4C` (`5.94:1`), todos con texto blanco puro `#FFFFFF`.
- Identidad dual limpia en cabecera: sello estampado `JÓVENES IBB` en lavanda suave (`#A5B4FC`, texto `#090C1C`) junto al titular `Coliseo`.

## Colors

### Primary
- **Midnight Canvas** (`#080B1A`): Lienzo base profundo y sereno.
- **Ocean Blue** (`#2E5AD9`): Botones principales de confirmación (`Finalizar ronda`, `Iniciar`, `Guardar`, `Elegir al azar`) y estado activo de `Sonido` / `Cronómetro`.
- **Royal Purple** (`#6648D6`): Pestaña seleccionada, `Finalizar juego`, `Randomizar`, `+ Agregar pregunta`, botón de desempate y toasts.
- **Periwinkle Soft** (`#A5B4FC`): Sello `JÓVENES IBB`, borde de foco accesible (`outline: 3px solid #A5B4FC`), cronómetros, valores numéricos y meta del cartel.

### Secondary
- **Navy Action** (`#1B2452`): Botones de utilidad (`Modo TV`, `Atajos`, `Deshacer`, `−`) con borde `#465599` y texto `#FFFFFF`.
- **Crimson Alert** (`#B82E4C`): Acciones destructivas (`Reiniciar todo`, eliminar pregunta/idea/preset) con texto `#FFFFFF` (5.94:1).

### Neutral
- **Slate Indigo / Abyss Deep** (`rgba(17, 22, 50, .88)` / `#0A0E22`): Superficies de tarjetas de equipo, editor, barra unificada de controles y campos de entrada.
- **Starlight Ink / Lavender Muted** (`#F2F4FF` / `#B9C3EC`): Texto principal y secundario calibrado para lectura nocturna cómoda.
- **Indigo Line** (`#2D366B`): Divisores estructurales de `2px` entre segmentos y filas.

## Elevation & Depth

Elevación limpia con sombras neutras (`rgba(0, 0, 0, .30–.45)`) sin halos de neón ni tiras `inset` laterales/inferiores, respetando `prefers-reduced-motion: reduce`.
