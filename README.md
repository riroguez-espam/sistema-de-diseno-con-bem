# Sistema de Diseño — Proyecto Airbnb (BEM + Tokens CSS)

## Archivos del entregable
- **Tokens:** `airbnb/build/css/tokens.css`
- **Componentes (BEM):** `airbnb/build/css/components.css` (`.btn`, `.card`, `.field`)
- **Estilos base y layout:** `airbnb/build/css/app.css`
- **Página HTML:** `airbnb/index.html`

---

## Tabla de Tokens

| Nombre | Valor | Para qué se usa |
| :--- | :--- | :--- |
| `--color-primary` | `#FF385C` | Color principal de marca y hover en botón primario |
| `--color-primary-hover` | `#BD1E59` | Fondo del botón primario (contraste AA) y texto destacado |
| `--color-primary-soft` | `#e8505b` | Acento suave de marca |
| `--color-secondary` | `#166E6F` | Color secundario y contorno de foco visible (`:focus-visible`) |
| `--color-surface` | `#FFFFFF` | Superficie principal (tarjetas, buscador, botones claros) |
| `--color-surface-alt` | `#f3f3f3` | Superficie alternativa (fondo del footer) |
| `--color-surface-hover` | `#F0F0F0` | Fondo de estado hover y botones deshabilitados |
| `--color-border` | `#cecece` | Bordes y separadores |
| `--color-text` | `#000000` | Texto principal |
| `--color-text-muted` | `#686868` | Texto secundario e inputs |
| `--color-text-inverse` | `#FFFFFF` | Texto sobre fondos oscuros o primarios |
| `--color-error` | `#D93025` | Estado de error en campos de formulario |
| `--color-success` | `#137A42` | Estado de éxito |
| `--font-family` | `"Lexend", sans-serif` | Tipografía principal del sitio |
| `--text-xs` | `1.2rem` (`12px`) | Etiquetas, botones pequeños y mensajes de error |
| `--text-sm` | `1.4rem` (`14px`) | Enlaces del footer e inputs |
| `--text-base` | `1.6rem` (`16px`) | Tamaño base de texto |
| `--text-md` | `1.8rem` (`18px`) | Descripciones y subtítulos de tarjetas |
| `--text-lg` | `2rem` (`20px`) | Títulos de tarjetas, párrafos y botones grandes |
| `--text-xl` | `2.4rem` (`24px`) | Encabezados `h3` |
| `--text-2xl` | `3.2rem` (`32px`) | Encabezados `h2` |
| `--text-3xl` | `4rem` (`40px`) | Encabezados `h1` |
| `--font-light` | `300` | Peso ligero |
| `--font-normal` | `400` | Peso normal |
| `--font-bold` | `700` | Negrita en botones y títulos |
| `--font-black` | `900` | Peso extra fuerte en etiquetas y navegación |
| `--leading-tight` | `1.2` | Altura de línea compacta (botones) |
| `--leading-normal` | `1.5` | Altura de línea general en encabezados |
| `--space-1` | `4px` | Espaciado mínimo y grosor de foco |
| `--space-2` | `8px` | Espaciado pequeño |
| `--space-3` | `12px` | Padding vertical en botones/campos |
| `--space-4` | `16px` | Espaciado base |
| `--space-5` | `20px` | Padding y separación en componentes |
| `--space-6` | `24px` | Espaciado medio-grande |
| `--space-7` | `32px` | Padding horizontal en botón primario |
| `--space-8` | `40px` | Altura de botón primario y padding amplio |
| `--space-9` | `48px` | Espaciado grande |
| `--radius-sm` | `1rem` (`10px`) | Radio pequeño (imágenes de experiencias, botón anfitrión) |
| `--radius-md` | `2rem` (`20px`) | Radio mediano (tarjetas, imágenes de lugares, botón buscar) |
| `--radius-lg` | `3rem` (`30px`) | Radio grande (botón búsqueda flexible) |
| `--radius-full` | `9999px` | Radio completo tipo píldora (buscador y campos) |
| `--shadow-sm` | `0px 3px 7px 0px #686868` | Elevación suave (buscador y hover de botones) |
| `--shadow-md` | `0px 6px 20px rgba(0, 0, 0, 0.4)` | Elevación media (hover en campos del buscador) |

---

## Trabajo en pareja
- **Participantes:** Geovanny Ríos y Alex Vázquez.
- **Base definida en pareja:**
  - Estructura de `tokens.css` en `:root` con las 5 categorías (color, tipografía, espaciado en múltiplos de 4, border radius y sombras).
  - Lista de componentes base: botón (`.btn`), tarjeta (`.card`) y campo de formulario (`.field`), con sus estados (`normal`, `hover`, `focus-visible`, `disabled`, `error`).
  - Convención BEM (`bloque__elemento--modificador`).
- **Personalización en esta entrega (Geovanny Ríos):**
  - Ajuste de tokens al tema **Airbnb** (`#FF385C` / `#BD1E59`, tipografía `Lexend`, radios redondeados/pill y elevaciones del buscador).
  - Personalización de componentes con variantes propias (`.btn--primary`, `.btn--light`, `.btn--host`, `.card__img--md`, `.card__img--sm`, `.field`) aplicados en `airbnb/index.html`.
