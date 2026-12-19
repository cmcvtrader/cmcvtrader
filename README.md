# CMCV Trader

Web profesional de Maximiliano Castillo (Maxi): webs para negocios locales por 199 € / 200 $ — diseño + dominio + hosting 1 año. Costa Blanca y toda España. Contacto comercial por WhatsApp: 635 55 80 42.

Proyecto centralizado en este repositorio desde el 19 de diciembre de 2026. Los repos antiguos (`web199`, `h`) quedan como histórico; todo lo nuevo se publica aquí. Pastelería y calculadora son proyectos aparte y no viven en este repo.

## Estructura

| Ruta | Qué es |
|---|---|
| `/` (`index.html`, `proyecto.html`, `sobre-mi.html`) | Web principal |
| `/landing/` | Landing de la oferta web 199 € |
| `/blog/` | Blog para negocios locales (5 entradas) |
| `/brief/` | Formulario de brief: recoge datos del cliente y abre WhatsApp con las respuestas |
| `/go/ig/`, `/go/x/`, `/go/fb/`, `/go/in/` | Enlaces cortos de las bios de Instagram, X, Facebook y LinkedIn; redirigen a la landing con UTM |
| `/admin/` | Panel privado de leads (login Supabase, `noindex`, sin enlaces públicos) |

Publicado hoy en GitHub Pages: https://cmcvtrader.github.io/cmcvtrader/
Dominio propio en decisión: `cmcvtrader.es` (DonDominio) y/o `cmcvtrader.com` (Cloudflare), hosting previsto Cloudflare Pages.

## Stack

- HTML/CSS/JS estático, sin build. El blog es salida generada de Hugo: si se regenera desde la fuente local, revisar que no se pierdan los ajustes manuales (SEO, Umami, iconos).
- **Leads**: Supabase (proyecto cmcvtrader's Project), tabla `leads` — nombre, email, empresa, reto, estado, origen. Se revisan en `/admin/` con el usuario de Supabase Auth.
- **Medición**: Umami Cloud (UE, sin cookies) en las páginas públicas, con evento `clic-whatsapp`. Nada de tracker en `/admin/` ni en `/go/`.
- **Enlaces externos**: siempre con UTM (`utm_source` plataforma, `utm_medium` formato, `utm_campaign` web199 o tema del artículo). Sin UTM en enlaces internos.

## Reglas de contenido

- Diseño crema/dorado; alternar piezas claras, invertidas oscuras y foto con velo. Nada monocromático.
- No vivir solo del 199: pilares de autoridad digital, internet/conectividad sin nombrar DIGI, negocio local, emprendimiento y tecnología Venezuela–España (solo buenas noticias de tecnología y oportunidad, nada de política). La oferta, una de cada tres piezas.
- Cada entrada del blog lleva imagen de portada y lanzamiento el mismo día en X, Instagram y LinkedIn a distintas horas, sin ráfagas.
- Instagram/Facebook (@cmcvtrader y página CMCV MKT) se programa siempre por Meta Business Suite; @cmaximiliano comparte para llevar tráfico.
- Nada de venta se publica sin OK de Maxi pieza a pieza. Siempre con imagen.

## Pendiente

- Comprar dominio y migrar a Cloudflare Pages con Search Console y sitemap único.
- Que el formulario de brief guarde también el lead en Supabase, además de abrir WhatsApp.
- Google Ads solo después de medir con Umami y con OK de presupuesto.
