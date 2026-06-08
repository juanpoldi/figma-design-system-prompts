# Prompt: Crear librería de variables en Figma basada en Tailwind

## Objetivo

Crear en el archivo de Figma activo una librería de variables (tokens)
usando los valores de Tailwind CSS como referencia.
El resultado servirá como base de un design system escalable con soporte
para modos Light y Dark.

---

## Fase 0 — Inspección previa

Antes de crear nada, inspecciona el archivo activo:
- Lista las páginas existentes.
- Lista las colecciones de variables existentes.
- Lista los estilos de texto existentes.

Muéstrame el resultado y espera mi confirmación antes de continuar.

---

## Fase 1 — Colecciones de variables

Crea las siguientes colecciones en este orden estricto.
No pases a la siguiente hasta que valides la anterior conmigo.

---

### 1A. Colección: Primitives
**Modos:** `Value` (una sola modalidad)
**Scope en todas las variables de esta colección:** ninguno (`[]`).
Las primitivas deben quedar ocultas en el panel de diseño
y ser accesibles solo como alias desde las colecciones semánticas.

#### Grupo: color/base
Escala completa de grises de Tailwind (slate).
`color/base/50` → `color/base/950`

#### Grupo: color/primary
Paleta `blue` de Tailwind, escala completa.
`color/primary/50` → `color/primary/950`

#### Grupo: color/secondary
Paleta `violet` de Tailwind, escala completa.
`color/secondary/50` → `color/secondary/950`

#### Grupos semánticos
Escalas completas:
- `color/error/*` → paleta `red`
- `color/success/*` → paleta `green`
- `color/warning/*` → paleta `amber`
- `color/notification/*` → paleta `sky`

#### Grupo: spacing
Valores en px (no en rem). Escala de Tailwind.
`spacing/0` (0), `spacing/1` (4), `spacing/2` (8), `spacing/3` (12),
`spacing/4` (16), `spacing/5` (20), `spacing/6` (24), `spacing/8` (32),
`spacing/10` (40), `spacing/12` (48), `spacing/16` (64),
`spacing/20` (80), `spacing/24` (96)

#### Grupo: radius
Valores en px.
`radius/none` (0), `radius/sm` (2), `radius/md` (6), `radius/lg` (8),
`radius/xl` (12), `radius/2xl` (16), `radius/3xl` (24), `radius/full` (9999)

#### Grupo: stroke
Valores en px.
`stroke/0` (0), `stroke/1` (1), `stroke/2` (2), `stroke/4` (4), `stroke/8` (8)

#### Grupo: icon-size
Valores en px.
`icon-size/xs` (12), `icon-size/sm` (16), `icon-size/md` (20),
`icon-size/lg` (24), `icon-size/xl` (32)

#### Grupo: breakpoint
Valores en px.
`breakpoint/xs` (0), `breakpoint/sm` (640), `breakpoint/md` (768),
`breakpoint/lg` (1024), `breakpoint/xl` (1280), `breakpoint/2xl` (1536)

#### Grupo: font-size
Valores en px (convertidos desde rem de Tailwind, base 16px).
`font-size/xs` (12), `font-size/sm` (14), `font-size/md` (16),
`font-size/lg` (18), `font-size/xl` (20), `font-size/2xl` (24),
`font-size/3xl` (30), `font-size/4xl` (36), `font-size/5xl` (48)

#### Grupo: line-height
Valores numéricos (multiplicadores, no px).
`line-height/none` (1), `line-height/tight` (1.1), `line-height/snug` (1.2),
`line-height/normal` (1.5), `line-height/relaxed` (1.7), `line-height/loose` (2)

#### Grupo: font-weight
Valores numéricos.
`font-weight/regular` (400), `font-weight/medium` (500),
`font-weight/semibold` (600), `font-weight/bold` (700)

**Nota importante sobre tipografía:**
`font-size` y `line-height` se pueden bindear directamente a propiedades
de texto en Figma. `font-weight` como variable numérica NO es bindeable
a propiedades de texto en la versión actual de Figma — créala igualmente
como referencia documental con scope `[]`.
`font-family` no se crea como variable.

---

### 1B. Colección: Color
**Modos:** `Light` y `Dark`
**Propósito:** variables semánticas con alias a Primitives, con valores
diferenciados por modo.

**Scope por grupo:**
- Backgrounds: `FRAME_FILL`, `SHAPE_FILL`
- Text: `TEXT_FILL`
- Borders: `STROKE_COLOR`
- Semánticos: todos los anteriores según contexto

#### Backgrounds
| Variable | Light | Dark |
|---|---|---|
| `color/bg/default` | `base/50` | `base/950` |
| `color/bg/subtle` | `base/100` | `base/900` |
| `color/bg/muted` | `base/200` | `base/800` |
| `color/bg/primary` | `primary/600` | `primary/500` |
| `color/bg/secondary` | `secondary/600` | `secondary/500` |

#### Text
| Variable | Light | Dark |
|---|---|---|
| `color/text/default` | `base/900` | `base/50` |
| `color/text/subtle` | `base/500` | `base/400` |
| `color/text/muted` | `base/400` | `base/600` |
| `color/text/inverted` | `base/50` | `base/900` |
| `color/text/primary` | `primary/700` | `primary/300` |
| `color/text/secondary` | `secondary/700` | `secondary/300` |

#### Borders
| Variable | Light | Dark |
|---|---|---|
| `color/border/default` | `base/200` | `base/800` |
| `color/border/strong` | `base/400` | `base/600` |
| `color/border/primary` | `primary/500` | `primary/400` |

#### Error
| Variable | Light | Dark |
|---|---|---|
| `color/error/bg` | `error/50` | `error/950` |
| `color/error/text` | `error/700` | `error/300` |
| `color/error/border` | `error/300` | `error/700` |
| `color/error/solid` | `error/600` | `error/500` |

#### Success
Mismo patrón que error usando la escala `success`.

#### Warning
Mismo patrón que error usando la escala `warning`.

#### Notification
Mismo patrón que error usando la escala `notification`.

---

### 1C. Colección: Spacing
**Modos:** `Value`
**Scope:** `GAP`, `HORIZONTAL_PADDING`, `VERTICAL_PADDING`
Variables semánticas con alias a Primitives/spacing.

| Variable | Alias |
|---|---|
| `spacing/none` | `spacing/0` |
| `spacing/xs` | `spacing/1` (4px) |
| `spacing/sm` | `spacing/2` (8px) |
| `spacing/md` | `spacing/4` (16px) |
| `spacing/lg` | `spacing/6` (24px) |
| `spacing/xl` | `spacing/8` (32px) |
| `spacing/2xl` | `spacing/12` (48px) |
| `spacing/3xl` | `spacing/16` (64px) |

---

### 1D. Colección: Radius
**Modos:** `Value`
**Scope:** `CORNER_RADIUS`
Variables semánticas con alias a Primitives/radius.

| Variable | Alias |
|---|---|
| `radius/none` | `radius/none` |
| `radius/sm` | `radius/sm` |
| `radius/md` | `radius/md` |
| `radius/lg` | `radius/lg` |
| `radius/xl` | `radius/xl` |
| `radius/2xl` | `radius/2xl` |
| `radius/full` | `radius/full` |

---

### 1E. Colección: Stroke
**Modos:** `Value`
**Scope:** `STROKE_WIDTH`
Variables semánticas con alias a Primitives/stroke.

| Variable | Alias | Uso |
|---|---|---|
| `stroke/none` | `stroke/0` | Sin borde |
| `stroke/thin` | `stroke/1` | Borde estándar |
| `stroke/base` | `stroke/2` | Borde destacado |
| `stroke/thick` | `stroke/4` | Borde fuerte |
| `stroke/heavy` | `stroke/8` | Borde muy grueso |

---

### 1F. Colección: Icon Size
**Modos:** `Value`
**Scope:** `WIDTH_HEIGHT`
Variables semánticas con alias a Primitives/icon-size.

`icon-size/xs`, `icon-size/sm`, `icon-size/md`, `icon-size/lg`, `icon-size/xl`

---

### 1G. Colección: Breakpoints
**Modos:** `Value`
**Scope:** `[]` (sin scope, solo referencia documental)
Variables semánticas con alias a Primitives/breakpoint.

`breakpoint/xs`, `breakpoint/sm`, `breakpoint/md`,
`breakpoint/lg`, `breakpoint/xl`, `breakpoint/2xl`

---

### 1H. Colección: Typography
**Modos:** `Value`
**Propósito:** variables de tamaño de texto y line-height bindeables
a propiedades de texto en Figma.

#### Font size
**Scope:** `FONT_SIZE`
Variables semánticas con alias a Primitives/font-size.

| Variable | Uso previsto |
|---|---|
| `font-size/caption-xs` | Caption pequeño |
| `font-size/caption-sm` | Caption estándar |
| `font-size/body-sm` | Cuerpo pequeño |
| `font-size/body-md` | Cuerpo estándar |
| `font-size/body-lg` | Cuerpo grande |
| `font-size/heading-h6` | H6 |
| `font-size/heading-h5` | H5 |
| `font-size/heading-h4` | H4 |
| `font-size/heading-h3` | H3 |
| `font-size/heading-h2` | H2 |
| `font-size/heading-h1` | H1 |

Cada variable apunta al alias correspondiente en Primitives/font-size.

#### Line height
**Scope:** `LINE_HEIGHT`
Variables semánticas con alias a Primitives/line-height.

| Variable | Alias |
|---|---|
| `line-height/heading-tight` | `line-height/tight` |
| `line-height/heading-snug` | `line-height/snug` |
| `line-height/body-normal` | `line-height/normal` |
| `line-height/body-relaxed` | `line-height/relaxed` |
| `line-height/caption` | `line-height/normal` |

#### Font weight
**Scope:** `[]` (no bindeable en Figma, solo referencia documental)
Variables con alias a Primitives/font-weight.

`font-weight/regular`, `font-weight/medium`,
`font-weight/semibold`, `font-weight/bold`

---

### Code syntax (Web) — aplicar a todas las variables

Formato: `var(--nombre)` en kebab-case.
Ejemplos:
- `var(--color-bg-primary)`
- `var(--spacing-md)`
- `var(--radius-lg)`
- `var(--font-size-heading-h1)`
- `var(--line-height-body-relaxed)`

---

## Validación final

Cuando termines todas las fases:
1. Lista todas las colecciones creadas con número de variables por colección.
2. Confirma que todos los alias apuntan a variables existentes sin referencias rotas.
3. Confirma que todos los scopes están asignados correctamente.
4. Confirma que el code syntax Web está definido en todas las variables.
5. Avísame si hay algún token que no se pudo crear y por qué.

---

## Restricciones

- Crea solo lo que está especificado. Sin colecciones ni variables extra.
- Respeta el orden de fases. Muéstrame un resumen al terminar cada colección
  y espera mi confirmación antes de continuar con la siguiente.
- Usa `use_figma` de forma estrictamente secuencial. Nunca dos llamadas en paralelo.
- No crees Text Styles. Solo variables.
