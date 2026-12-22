# Whispering Pines Estate

Web de la casa en Thomasville, GA (whisperingpineslodge.co). HTML estático, sin build. Es el diseño nuevo que entregó Katy (zip `whispering-pines-website-upload`).

La versión anterior (Next.js + GSAP, recorrido de entrada y galería de 36 fotos) quedó en la rama `fase-2-recorrido`.

## Estructura

- `public/`: lo que se publica. `index.html`, `family-lodge.html`, `quail-hunting-weekend.html`, `404.html`, `robots.txt`, `sitemap.xml` e `images/`.
- `vercel.json`: sin framework, publica `public/`. Redirecciones y cabeceras (ver abajo).
- `OPEN-QUESTIONS.md`: lo que falta confirmar.
- `direccion/`, `originales/`: material de la versión anterior (`originales/` no está en git).

## Probar y subir

```bash
npx serve public          # o: python -m http.server -d public
vercel deploy             # copia de prueba
vercel deploy --prod      # producción del proyecto
```

## SEO (mantener)

Título, descripción, canonical, Open Graph y JSON-LD de cada página vienen del diseño y no se tocaron. Se sumaron `og:locale` y `twitter:title/description/image`.

El sitio anterior era un WordPress con Yoast. Para no perder lo indexado, `vercel.json` redirige (301):

| Antes (WordPress) | Ahora |
| --- | --- |
| `/book/`, `/inquire/` | `/#inquire` |
| `/2025/05/30/thankfully-theres-thomasville/` | `/#journal` (la nota quedó como sección) |
| `/thank-you/`, `/category/uncategorized/`, `/author/katy/`, `/feed/` | `/` |
| `/sitemap_index.xml` y los sitemaps de Yoast | `/sitemap.xml` |
| `www.` | sin `www` |

Las copias en `*.vercel.app` salen con `X-Robots-Tag: noindex`, así que no compiten con el dominio.

## Medición

`/_vercel/insights/script.js` (Vercel Web Analytics). Hay que activar Web Analytics en el proyecto; sin eso no registra nada y no rompe la página.

## Al pasar el dominio

1. Agregar `whisperingpineslodge.co` y `www` al proyecto en Vercel.
2. Cambiar el DNS (Cloudflare) del WordPress actual a Vercel.
3. Probar las redirecciones de la tabla y reenviar `sitemap.xml` en Search Console.
