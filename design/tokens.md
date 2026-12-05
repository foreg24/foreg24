# Sistema de diseño — Perfil de GitHub

Estética minimalista inspirada en Apple: mucho espacio en blanco, tipografía limpia y **un solo color de acento**.

---

## 1. Color

### Modo claro (`assets/light/`)

| Token          | Valor     | Uso                                   |
| -------------- | --------- | ------------------------------------- |
| `bg`           | `#FFFFFF` | Fondo general del SVG                 |
| `surface`      | `#F5F5F7` | Tarjetas, contenedores                |
| `text`         | `#1D1D1F` | Titulares y texto principal           |
| `text-muted`   | `#6E6E73` | Texto secundario, subtítulos, meta    |
| `border`       | `#D2D2D7` | Bordes y separadores (1px)            |
| `accent`       | `#0071E3` | Enlaces, énfasis puntual, indicadores |

### Modo oscuro (`assets/dark/`)

| Token          | Valor     | Uso                                   |
| -------------- | --------- | ------------------------------------- |
| `bg`           | `#000000` | Fondo general del SVG                 |
| `surface`      | `#1C1C1E` | Tarjetas, contenedores                |
| `text`         | `#F5F5F7` | Titulares y texto principal           |
| `text-muted`   | `#86868B` | Texto secundario, subtítulos, meta    |
| `border`       | `#38383A` | Bordes y separadores (1px)            |
| `accent`       | `#2997FF` | Enlaces, énfasis puntual, indicadores |

**Reglas**
- El acento se usa con moderación: un elemento destacado por bloque, nunca como fondo de áreas grandes.
- Sin degradados ni sombras pesadas; la jerarquía la marcan el espacio y el peso tipográfico.
- Cada SVG existe en dos versiones con el **mismo nombre de archivo** en `light/` y `dark/`; solo cambian los colores.

---

## 2. Tipografía

Familia: **Inter**.

| Rol        | Peso    | Letter-spacing | Notas                          |
| ---------- | ------- | -------------- | ------------------------------ |
| Titular    | 600–700 | `-0.02em`      | Tamaños grandes, tracking ajustado |
| Cuerpo     | 400     | `0`            | Texto corrido, descripciones   |
| Secundario | 400     | `0`            | Color `text-muted`             |

**Pila de respaldo:** `Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif`

---

## 3. Radios

| Elemento                         | Radio      |
| -------------------------------- | ---------- |
| Tarjetas / contenedores grandes  | `18–24px`  |
| Elementos pequeños (chips, tags, botones) | `12px` |

---

## 4. Animación

- **Solo** fade (`opacity 0 → 1`) + `translateY` de **8–12px** hacia su posición final.
- Duración: **600–900ms**.
- Curva: `ease-out`.
- Escalonado opcional entre elementos (p. ej. 80–120ms de `animation-delay`).
- Sin bucles infinitos, rebotes, rotaciones ni escalas.
- Usar `animation-fill-mode: both` para que el estado inicial no parpadee.

```css
@keyframes rise {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}
.reveal { animation: rise 750ms ease-out both; }
```

---

## 5. Restricciones técnicas de GitHub

Estas reglas aplican a **todo** el proyecto:

1. **README sin CSS ni JS.** Solo Markdown y HTML básico (`<p align>`, `<img>`, `<picture>`, `<a>`, `<table>`, etc.). Los atributos `style` y `<style>` se eliminan.
2. **Claro/oscuro con `<picture>`:**
   ```html
   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="assets/dark/hero.svg">
     <img alt="Descripción" src="assets/light/hero.svg">
   </picture>
   ```
3. **Fuentes en SVG:** un SVG cargado como `<img>` **no puede** cargar recursos externos (ni Google Fonts ni `@import`). Opciones:
   - Incrustar Inter como `@font-face` en base64 (WOFF2), con **subset limitado a los caracteres usados** en ese SVG, o
   - Convertir el texto a `<path>` (sin dependencia de fuente; añadir `<title>`/`aria-label` para accesibilidad).
4. **Animaciones CSS dentro del SVG sí funcionan** (`<style>` interno al SVG). Usarlas con moderación y siguiendo la sección 4.
5. Respetar `prefers-reduced-motion` dentro del SVG:
   ```css
   @media (prefers-reduced-motion: reduce) { .reveal { animation: none; } }
   ```

---

## 6. Estructura

```
assets/light/   SVGs modo claro
assets/dark/    SVGs modo oscuro (mismos nombres que light/)
assets/images/  Imágenes rasterizadas (PNG/WebP)
design/         Sistema de diseño
README.md       Perfil
```
