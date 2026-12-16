# SGI-CRIS · Identidad Visual Oficial

<p align="center">
  <img src="./assets/isotipo/sgi-cris-isotipo-256.png" alt="SGI-CRIS Isotipo Oficial" width="180" />
</p>

<h3 align="center">SGI-CRIS · Sistema de Gestión de la Investigación</h3>
<p align="center">
  <em>Current Research Information System · Innovación, conocimiento y conectividad global</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Identidad-SGI--CRIS-0B1E3D?style=for-the-badge" alt="Identidad SGI-CRIS" />
  <img src="https://img.shields.io/badge/Formatos-PNG%20%7C%20WebP-008B8B?style=for-the-badge" alt="Formatos PNG y WebP" />
  <img src="https://img.shields.io/badge/Tipograf%C3%ADa-Plus%20Jakarta%20Sans%20%2B%20Inter-00A896?style=for-the-badge" alt="Tipografía Oficial" />
</p>

---

Repositorio maestro de la **identidad visual, paleta cromática, variantes del isotipo, tipografías recomendadas y maqueta interactiva** de **SGI-CRIS** (*Sistema de Gestión de la Investigación*).

> **Maqueta Interactiva:** Abre [`index.html`](./index.html) en cualquier navegador (o publícalo con GitHub Pages) para probar en vivo los lockups horizontal y vertical, alternar entre modo claro/oscuro, cambiar entre 10 combinaciones tipográficas y copiar códigos HEX/CSS con un clic.

---

## 1. Galería de Variantes del Isotipo

Todos los archivos están disponibles en **PNG** (alta resolución con transparencia RGBA) y **WebP** (optimizado para aplicaciones web).

| Color Oficial | Monocromo Azul Navy | Monocromo Blanco | Monocromo Teal |
| :---: | :---: | :---: | :---: |
| <img src="./assets/isotipo/sgi-cris-isotipo-128.png" alt="Color Oficial" width="100" /> | <img src="./assets/monocromo/sgi-cris-monocromo-navy.png" alt="Monocromo Navy" width="100" /> | <img src="./assets/monocromo/sgi-cris-monocromo-blanco.png" alt="Monocromo Blanco" width="100" /> | <img src="./assets/monocromo/sgi-cris-monocromo-teal.png" alt="Monocromo Teal" width="100" /> |
| `sgi-cris-isotipo.webp` | `sgi-cris-monocromo-navy.webp` | `sgi-cris-monocromo-blanco.webp` | `sgi-cris-monocromo-teal.webp` |

| Monocromo Esmeralda | Variante Cobalto Ciencia | Monocromo Grafito | Favicon / App Icon |
| :---: | :---: | :---: | :---: |
| <img src="./assets/monocromo/sgi-cris-monocromo-esmeralda.png" alt="Monocromo Esmeralda" width="100" /> | <img src="./assets/variantes/sgi-cris-cobalto.png" alt="Variante Cobalto" width="100" /> | <img src="./assets/monocromo/sgi-cris-monocromo-grafito.png" alt="Monocromo Grafito" width="100" /> | <img src="./assets/favicon/sgi-cris-favicon-192.png" alt="Favicon 192" width="90" /> |
| `sgi-cris-monocromo-esmeralda.webp` | `sgi-cris-cobalto.webp` | `sgi-cris-monocromo-grafito.webp` | `sgi-cris-favicon-192.png` |

---

## 2. Paleta de Colores Institucional

Los tokens oficiales están definidos en [`tokens-identidad.css`](./tokens-identidad.css) y [`tokens-identidad.json`](./tokens-identidad.json).

| Color | HEX | RGB | Rol Principal |
| :--- | :--- | :--- | :--- |
| **Azul Navy Institucional** | `#0B1E3D` | `11, 30, 61` | Wordmark `SGI-`, encabezados en modo claro, botones primarios |
| **Teal Principal** | `#008B8B` | `0, 139, 139` | Sufijo `-CRIS` en modo claro, enlaces activos, foco institucional |
| **Cyan Esmeralda** | `#00A896` | `0, 168, 150` | Conectividad, nodos de red, acentos interactivos |
| **Cyan Menta (Dark Mode)** | `#5EEAD4` | `94, 234, 212` | Sufijo `-CRIS` y acentos sobre fondos oscuros (`#141920`) |
| **Plata Metálico** | `#8E9AA6` | `142, 154, 166` | Líneas del globo, subtítulos, divisores y bordes sutiles |
| **Azul Cobalto Ciencia** | `#1D4ED8` | `29, 78, 216` | Gráficas analíticas, enlaces secundarios y estándares CERIF/ORCID |

### Realce sutil del isotipo en Modo Oscuro

Para mantener intactos los colores originales del isotipo sobre fondos oscuros (`#141920` / `#1C232D`), se aplica el siguiente filtro CSS:

```css
filter: drop-shadow(0 0 1px rgba(226, 232, 240, 0.35))
  drop-shadow(0 0 8px rgba(94, 234, 212, 0.16))
  brightness(1.08)
  contrast(1.04);
```

---

## 3. Tipografía Oficial y Variantes Compatibles

La dupla tipográfica **oficial y activa** en la plataforma web SGI-CRIS es **`Plus Jakarta Sans` + `Inter`**:

| Prioridad | Títulos / Wordmark | Cuerpo / Interfaz | Estilo |
| :--- | :--- | :--- | :--- |
| **Oficial (Activa)** | **Plus Jakarta Sans** | **Inter** | Moderna, institucional y de alta legibilidad |
| Alternativa 1 | **Outfit** | **Inter** | Geométrica vanguardista (dialoga con la esfera del logo) |
| Alternativa 2 | **Montserrat** | **Source Sans 3** | Editorial / universitaria para memorias y reportes PDF |
| Alternativa 3 | **Space Grotesk** | **IBM Plex Sans** | Científica y técnica para analítica CRIS y APIs |
| Alternativa 4 | **Poppins** | **Inter** | Corporativa moderna |
| Alternativa 5 | **Manrope** | **DM Sans** | Minimalista para dashboards y tablas de datos |
| Alternativa 6 | **Sora** | **Inter** | Tecnológica contemporánea |
| Alternativa 7 | **Raleway** | **Lato** | Académica elegante |
| Alternativa 8 | **Urbanist** | **Work Sans** | Digital y estilizada |
| Alternativa 9 | **Merriweather** | **Source Sans 3** | Clásica con serif para publicaciones y constancias |

---

## 4. Reglas Rápidas de Uso

- **Proporción original del isotipo:** `968 × 833 px` (relación `1.162 : 1`). Utilizar siempre `object-fit: contain` para evitar deformaciones.
- **Tamaño mínimo digital:** `28 × 24 px` en barras de navegación o footers; `16 × 16 px` exclusivamente en favicon cuadrado.
- **Área de respeto:** conservar un margen libre equivalente al menos al `20%` del ancho del isotipo alrededor del símbolo.
- **Convención del Wordmark:**
  - **Modo claro:** `SGI-` en `#0B1E3D` y `CRIS` en `#008B8B`.
  - **Modo oscuro:** `SGI-` en `#F1F5F9` y `CRIS` en `#5EEAD4`.

---

## 5. Estructura del Repositorio

```text
SGICRIS-IDENTIDAD/
├── index.html                        # Maqueta interactiva (Brand Kit)
├── README.md                         # Documentación principal del repositorio
├── MANUAL_IDENTIDAD_SGI_CRIS.md      # Guía rápida de identidad
├── tokens-identidad.css              # Variables CSS (colores, degradados, fuentes)
├── tokens-identidad.json             # Tokens estructurados en JSON
└── assets/
    ├── isotipo/                      # Isotipo oficial (original, 512, 256, 128) PNG y WebP
    ├── monocromo/                    # Navy, Blanco, Teal, Esmeralda y Grafito PNG y WebP
    ├── variantes/                    # Variante Cobalto Ciencia PNG y WebP
    └── favicon/                      # Íconos cuadrados 192, 64 y 32 PNG y WebP
```
