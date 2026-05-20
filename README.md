# Mítico — Web

Landing page de **Mítico · Pizza & Cocktail Bar**, en Miramar (Buenos Aires).
Pizza estilo napolitana y coctelería de autor. Abierto viernes y sábados de 20 a 2hs. Take Away y delivery.

🔗 **En vivo:** https://mitico-web.vercel.app
📋 **Carta:** https://mitico-carta.vercel.app

---

## Qué es

Sitio estático de **un solo archivo HTML**, sin build ni dependencias. Todo el CSS y el JS están inline dentro de [`index.html`](index.html). Para verlo basta con abrir el archivo en cualquier navegador.

## Estructura

```
.
├── index.html            # Página completa (HTML + CSS + JS inline)
├── assets/
│   └── instagram/        # profile.jpg + post-1..12.jpg (hero y galería)
├── CLAUDE.md             # Notas del proyecto para trabajar con Claude Code
└── README.md
```

## Secciones

- **Hero** — presentación + perfil de Instagram integrado.
- **Filosofía** (`#filosofia`) — lo clásico, hecho perfecto.
- **Galería** (`#galeria`) — el feed de Instagram.
- **Stats** — métricas del local.
- **Ritual** (`#ritual`) — cómo visitarnos.
- **Footer** — contacto y enlace a la carta.

## Desarrollo

No requiere servidor ni instalación:

1. Cloná el repo.
2. Abrí `index.html` en el navegador.
3. Editá `index.html` y recargá para ver los cambios.

### Diseño

- **Paleta** (variables CSS en `:root`): verde `#1F3D2E`, dorado `#C4963A`, crema `#E8DDC4`, tinta `#0A0F0C`.
- **Tipografías:** Cormorant Garamond, Playfair Display, Inter (Google Fonts).
- Responsive, mobile-first.

### Imágenes

Las fotos viven en `assets/instagram/`. Para actualizarlas, reemplazá los archivos conservando los nombres (`profile.jpg`, `post-1.jpg` … `post-12.jpg`).

## Deploy

Desplegado en **Vercel** desde la rama `main`. Cada push a `main` actualiza producción automáticamente.

## Roadmap

Reconstruir la página de punta a punta sobre esta base, reutilizando el contenido y las imágenes actuales.
