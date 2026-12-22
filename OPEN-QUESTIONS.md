# Preguntas abiertas

## Cambió con el diseño nuevo (confirmar con Katy)

- **Caza de codorniz:** antes figuraba como "no publicar"; ahora es una de las dos ofertas de la web (página propia, con vuelos privados desde Sarasota y Palm Beach). Confirmar que es lo que quieren y que las guías y reservas de caza están resueltas.
- **Fechas de temporada:** la página dice "14 nov 2026 a 28 feb 2027" (bobwhite) y "1 oct a 31 mar" (reservas con licencia). Quedan viejas después de febrero 2027; actualizar cada año.
- **Casamientos y eventos:** el diseño los ofrece ("boutique weddings"). Antes era una pregunta abierta si estaban permitidos.
- **Contacto:** el diseño usa `manager@whisperingpineslodge.co`; la versión anterior tenía `management@`. Confirmar cuál está activo.
- **Formulario:** abre el correo del visitante (mailto); no queda registro ni llega a Harmonica OS. Si se quiere medir leads, conectarlo al panel (`/api/forms/whisperingpines`, falta cargarlo en `harmonica-os/lib/sites.ts`).
- **"Built by a master builder for his own family":** sale del brief; no está en Airbnb ni en el sitio viejo de WordPress.
- **Granja de flores y hongos:** se presenta como "por venir". Actualizar cuando abra.
- **Fotos:** ¿hay permiso de uso de la sesión profesional? Las del diseño nuevo son un subconjunto; la galería de 36 fotos de la versión anterior (rama `fase-2-recorrido`) no se migró.

## Para conectar

- **Dominio:** `whisperingpineslodge.co` sigue en el WordPress. Pasarlo a Vercel (ver README) y reenviar `sitemap.xml` en Search Console. Hasta entonces el sitio nuevo vive en `whispering-pines-theta.vercel.app` con `noindex`.
- **Medición:** activar Web Analytics en el proyecto de Vercel.
- **Imágenes viejas:** las de `wp-content/uploads/` dejan de existir al cambiar de sitio y no tienen equivalente para redirigir. Pierden su lugar en Google Imágenes.

## Para los dueños (seguridad, no es texto para la web)

- Airbnb indica que el detector de monóxido no está informado y la casa tiene chimenea.
