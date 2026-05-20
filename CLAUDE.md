# Mítico — Web

Landing page de **Mítico · Pizza & Cocktail Bar** (Miramar, Buenos Aires).
Pizza estilo napolitana y coctelería de autor. Viernes y sábados de 20 a 2hs.

## Estado actual

- Sitio estático de un solo archivo: [index.html](index.html).
- Sin build, sin dependencias. Todo el CSS/JS está inline en `index.html`.
- Imágenes reales en [assets/instagram/](assets/instagram/) (perfil + 12 posts).
- Desplegado en Vercel: https://mitico-web.vercel.app
- La carta vive en un proyecto aparte: https://mitico-carta.vercel.app

## Estructura

```
index.html              # Página completa (HTML + CSS + JS inline)
assets/instagram/       # profile.jpg + post-1..12.jpg usados en hero y galería
```

## Secciones del sitio

Hero · Filosofía (`#filosofia`) · Galería del feed (`#galeria`) · Stats · Ritual / cómo visitarnos (`#ritual`) · Footer.

## Diseño

- Paleta (variables CSS en `:root`): verde `#1F3D2E`, dorado `#C4963A`, crema `#E8DDC4`, tinta `#0A0F0C`.
- Tipografías: Cormorant Garamond, Playfair Display, Inter (Google Fonts).
- Responsive, mobile-first.

## Cómo trabajar

- Editar `index.html` directamente. Abrir en navegador para previsualizar (no requiere servidor).
- Mantener solo datos reales del negocio — no inventar info.
- Para cambiar fotos: reemplazar archivos en `assets/instagram/` conservando los nombres.

## Próximos pasos (a futuro)

Reconstruir la página de punta a punta sobre esta base, reutilizando contenido e imágenes actuales.
