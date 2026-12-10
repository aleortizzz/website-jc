# JC Barandas — Sitio Web

Sitio web de presentación/portfolio para **JC Barandas**, una empresa dedicada a la fabricación e instalación de **barandas de acero inoxidable y vidrio templado**. Desarrollado por *Atemporal* (antes TizDigital).

## Objetivo del sitio

Landing page comercial pensada para captar clientes: muestra el trabajo de la empresa, genera confianza (testimonios, características, proyectos realizados) y termina en un formulario de contacto que deriva a WhatsApp o email.

## Estructura del sitio

- **[index.html](index.html)** — Página principal. Orden de secciones (reordenado en oct-2026 según el recorrido del usuario: qué hacen → trabajos → confianza → dudas → contacto):
  - `section-inicio` — Hero. H1 en dos líneas dentro del mismo `<h1>`: "Barandas de diseño" (frase pedida por el cliente) + "en vidrio templado y acero inoxidable, a medida en Zona Norte, CABA y GBA, con envíos al interior del país" (la segunda línea queda dentro del `<h1>` para no perder materiales y zona); debajo "También mamparas, cerramientos y espejos" + materiales y 3 tarjetas con solo el título (Medimos en tu obra · Plazo confirmado en el presupuesto · Garantía en todos los trabajos), sin texto debajo.
  - `section-productos` — "Qué hacemos": tarjetas con foto de los 5 modelos (link a cada página) + "También hacemos" (mamparas, cerramientos, espejos, cercos, rampas, puertas). Esas tarjetas llevan `data-interes` y al tocarlas preseleccionan el `<select id="interes">` del formulario.
  - `section-proyectos` — Carrusel (Swiper) con los 6 proyectos reales.
  - `section-especificaciones` — "Por qué elegirnos" (texto + 4 datos). El id se mantuvo por compatibilidad; el menú "Nosotros" ahora va a `/quienes-somos`.
  - `sobre-nosotros` — Reseñas de Google en carrusel (Swiper `.reviews-swiper`; con ≥1800px entran las 5 y Swiper bloquea el carrusel y oculta controles vía `.swiper-button-lock`). Todas las tarjetas miden lo mismo: el alto lo marca la reseña más larga de las normales y la de Adriana (la única larga) scrollea por dentro, sin definir el alto (`h-0 flex-auto overflow-y-auto` en su `<p>`; sin JS, se adapta solo al ancho). Si entra otra reseña larga, darle esas mismas clases. Link "Ver todas las opiniones en Google" a la ficha (`?cid=4381594547291201877`).
  - `section-como-trabajamos` — 4 pasos + "¿De qué depende el precio?" (no se publican precios).
  - `section-faq` — Preguntas frecuentes en dos columnas, `<details>` con apertura animada por WAAPI (200ms, ease-out fuerte) y una sola abierta a la vez; sin JS siguen funcionando. Respeta `prefers-reduced-motion`. Las mismas preguntas están en el schema `FAQPage` del `<head>`: si se cambia una pregunta o respuesta, cambiarla en los dos lugares.
  - `section-zonas` — "Dónde instalamos barandas": localidades y barrios cerrados en pills (los que tienen página de proyecto llevan link); cada lista cierra con una pill "consultá por tu zona →" que lleva al formulario. Las localidades también están en el `areaServed` del schema.
  - `section-contacto` — Lleva `scroll-mt-32` como las demás secciones, para que los botones que llevan al formulario (también los `/#section-contacto` de las otras páginas) no lo dejen tapado por el menú fijo. Formulario (nombre, interés, contacto, zona, mensaje) con envío por **WhatsApp** y **email**; mapa y "Cómo llegar" apuntan a la ficha de Google del negocio (no solo a la dirección).

- **[quienes-somos.html](quienes-somos.html)** — Página "Quiénes somos" (`/quienes-somos`), con hero propio (texto + fotos "Antes · JC Herrajes / Hoy · JC Barandas", no el banner de foto de las demás páginas), con "Visitanos / Nuestro taller" justo debajo del hero (la info práctica primero, la historia después), armada con material de la web vieja de **JC Herrajes** (backup `public_html.zip` en Descargas): historia de Carlos Justo (1987 NVG Mástiles → 1995 por su cuenta → 2002 taller propio en Beccar), línea de tiempo, bloque "¿Nos conocías como JC Herrajes?" con el logo viejo, barcos que equiparon (Volvo 70 Telefónica Azul, TP 52, Altamar 64, Dixon 73), fotos de archivo del taller de JC Herrajes en "Nuestra historia" (son para contar cómo empezaron), fábrica con foto del frente (`fabrica_frente.webp`, 900x690, recorte de foto del cliente) + mapa debajo + procesos (TODO: fotos del interior), las 6 obras. (Los logos de astilleros clientes se probaron y se sacaron: es info vieja y ya no hacen náutica.) Imágenes en `src/imgs/quienes_somos/` (son chicas, 430x250: no mostrarlas más grandes). Schema `AboutPage` con `alternateName: JC Herrajes`, `founder` y `foundingDate` (también en el schema del negocio de la home). Los "30 años" se presentan como oficio con el acero inoxidable (herrajes primero, barandas después), no como 30 años de barandas.

- **[modelos/](modelos/)** — Páginas de detalle de modelos de barandas (son las que aparecen en el desplegable "Modelos" del nav):
  - [vid_tem_bot.html](modelos/vid_tem_bot.html) — Barandas de Vidrio Templado y Botones (el más elegido)
  - [vid_tem_minipostes.html](modelos/vid_tem_minipostes.html) — Barandas de Vidrio Templado y Minipostes
  - [vid_tem_estructura.html](modelos/vid_tem_estructura.html) — Barandas de Vidrio Templado con Estructura de Acero Inoxidable
  - [barandas_exterior.html](modelos/barandas_exterior.html) — Barandas de Exterior de Acero Inoxidable y Vidrio
  - [otros.html](modelos/otros.html) — Pasamanos y Trabajos a Medida (con un "Catálogo" de 10 productos y su material)
  - Cada página: H1/título con "Barandas de…" (keyword), intro que explica cómo funciona el sistema, bloque "lo que tenés que saber" (ideal para / materiales / plazos y garantía) y "¿Cómo se cotiza?". Schema `Service` + `BreadcrumbList` vinculado al `@id` del negocio (`https://jcbarandas.com.ar/#negocio`, definido en el schema de la home).

- **[proyectos/](proyectos/)** — Casos de estudio de proyectos realizados:
  - _(`sanisidro.html` — era la plantilla base con fotos de stock, **eliminada** una vez que los 6 proyectos reales quedaron armados. La estructura que definía — hero, sobre el proyecto, materiales/detalles técnicos, galería, CTA — ya está replicada en las 6 páginas reales; usar cualquiera de ellas como base para nuevos proyectos. También se había descartado antes una `proyecto_template.html` alternativa.)_
  - [carilo.html](proyectos/carilo.html) — Primer proyecto real armado con este patrón: barandas de vidrio templado sin marco en balcones/terrazas de una vivienda en Cariló. Fotos en `src/imgs/proyecto_carilo/` (`carilo_banner.jpg` + `carilo_1.jpg` a `carilo_5.jpg`). De paso se corrigió, para esta página, un bug que venía de la plantilla en Materiales (tarjeta "Acero inoxidable" repetida dos veces) — acá son 3 categorías distintas (Vidrio templado / Acero inoxidable / Herrajes y fijaciones).
  - [costa_esmeralda.html](proyectos/costa_esmeralda.html) — Barandas de vidrio templado + estructura de acero inoxidable en balcones/terrazas de una vivienda en Costa Esmeralda. Fotos en `src/imgs/proyecto_costa_esmeralda/` (`costa_esmeralda_banner.jpg` + `costa_esmeralda_1.jpg` a `costa_esmeralda_6.jpg`).
  - [haras_santa_maria.html](proyectos/haras_santa_maria.html) — Baranda de acero inoxidable y vidrio en entrepiso/escalera de una vivienda en Haras Santa María. Fotos en `src/imgs/proyecto_haras_santa_maria/` (solo 4 fotos disponibles: banner + 1 + 2 de galería).
  - [tigre.html](proyectos/tigre.html) — Barandas de vidrio y acero inoxidable en balcones de un edificio en Tigre. Fotos en `src/imgs/proyecto_tigre/`.
  - [tenaris.html](proyectos/tenaris.html) — Baranda de acero inoxidable y vidrio en la escalera principal del edificio Tenaris. Fotos en `src/imgs/proyecto_tenaris/`.
  - [talar_del_lago_2.html](proyectos/talar_del_lago_2.html) — Baranda de acero inoxidable y vidrio en escalera/entrepiso de una vivienda en Talar del Lago 2. Fotos en `src/imgs/proyecto_talar_del_lago_2/`. Nota: quedó `IMG_20230312_220001.jpg` sin usar/renombrar en esa carpeta (había una foto de más).
  - Cada proyecto tiene "Cómo lo resolvimos" (3 tarjetas con datos de la obra) y un link "Sistema usado" a la página del modelo; Tenaris, Cariló y Costa Esmeralda tienen además una ficha (ubicación, año, etc.). Schema `BreadcrumbList`. Sistema de cada obra confirmado por el cliente (2026-10-06): Cariló → barandas de exterior; Costa Esmeralda → vidrio con minipostes; Haras, Talar, Tenaris y Tigre → vidrio con estructura de acero inoxidable.
  - **Las 6 páginas de proyectos reales están completas** con el mismo patrón: banner + imagen "Sobre el proyecto" + materiales (3 categorías) + galería de 3 a 6 fotos + CTA, todas con alt text real, `width`/`height`, compresión y `og:image` propio. El copy de todas sigue el criterio de foco en la baranda, no en la arquitectura de la casa.
  - La imagen de "Sobre el proyecto" tiene `h-[480px] object-cover` (además de `width`/`height` reales para el navegador) para que se vea del mismo tamaño en todas las páginas — antes cada una tenía su tamaño natural y algunas (Tenaris) quedaban gigantes y pedían scroll para verse completas.
  - **Banner (header hero) — probado y revertido.** El problema real: fotos angostas/verticales (Haras Santa María es 897×1920, sin ninguna horizontal disponible) se pixelan al estirarse como fondo ancho con `background-size: cover`. Se probaron dos soluciones: achicar la altura (`h-[28vh]` — no sirve, `cover` igual agranda la imagen lo mismo horizontalmente sin importar la altura del contenedor) y un diseño de 3 capas con fondo `blur-2xl` + foto sin estirar centrada encima (sí soluciona el pixelado, probado y confirmado que se ve bien). A pedido del usuario **se volvió al banner original** (`h-[40vh] bg-cover bg-center`, simple, sin las capas de blur) en las 6 páginas de proyecto — va a pedirle al cliente fotos sacadas en horizontal para Haras Santa María y Costa Esmeralda en vez de complicar el CSS. Si en el futuro se quiere retomar el diseño con blur, la receta está en el historial de esta conversación.

- **[src/](src/)** — Assets del proyecto:
  - `input.css` / `output.css` — Estilos generados con Tailwind CSS
  - `imgs/` — Imágenes del sitio (logo, favicon, fotos de proyectos, hero, taller, etc.)

- **[partials/](partials/)** — Header y footer compartidos entre páginas:
  - [header.inc](partials/header.inc) — Nav mobile + nav desktop (una sola vez, en vez de repetido en cada página)
  - [footer.inc](partials/footer.inc) — Footer + botón flotante de WhatsApp
  - Extensión `.inc` (no `.html`) a propósito: son fragmentos, no páginas completas. Editores como el "Live Preview" de VS Code le inyectan un script de auto-recarga a cualquier `.html` que sirven, y como estos archivos no tienen `<html>`/`<body>` propios, esa inyección los corta a la mitad. Con `.inc` no se meten.
  - **IIS (Ferozo)** no sirve `.inc` por defecto (extensión desconocida → `404.3`). Por eso `web.config` mapea `.inc` como `text/html`. Si se agregan parciales con otra extensión rara, mapearla también.
  - "Proyectos" en el nav (desktop y mobile) ya es un desplegable igual que "Modelos", con los 6 proyectos reales (Cariló, Costa Esmeralda, Haras Santa María, Tigre, Edificio Tenaris, Talar del Lago 2). El link de "Proyectos" en el footer (columna "Navegación") se dejó como estaba, apuntando a `#section-proyectos` de la home — no se convirtió en desplegable ahí porque no se pidió y el footer no tiene ese patrón para "Modelos" tampoco.

- **[include.js](include.js)** — Carga `partials/header.inc` y `partials/footer.inc` por `fetch()` en los `<div id="header-placeholder">` / `<div id="footer-placeholder">` de cada página, e inicializa el comportamiento del nav (menú mobile, efecto de scroll) y el año del footer. Se referencia como `<script src="/include.js"></script>` en cada página.

## Stack tecnológico

- **Tailwind CSS** (con `tailwindcss-animated`) para estilos, compilado desde [src/input.css](src/input.css) a [src/output.css](src/output.css)
- **DaisyUI** como librería de componentes sobre Tailwind
- **Swiper** para carruseles (probablemente testimonios/galerías)
- **Lucide** para iconos
- Sitio estático en HTML puro (sin framework de JS tipo React/Vue) — no requiere build de JS, solo de CSS

## Scripts disponibles

```bash
npm run dev        # Sirve el sitio en http://localhost:3000 con URLs limpias (/modelos/vid_tem_bot)
npm run tailwind   # Compila y observa cambios en el CSS (input.css -> output.css)
```

- **Usar `npm run dev`, no Live Server**: los links del sitio no llevan `.html` (en producción los resuelve el `web.config` de IIS) y Live Server da "Cannot GET" en todas. `serve` los resuelve igual que producción.
- Al cambiar CSS hay que subir el `?v=N` de `output.css` en todas las páginas (cache-busting: el hosting cachea el CSS 7 días).

## Flujo de trabajo y deploy

- **Push a `main` = deploy automático** al sitio del cliente. Los cambios en curso viven en la rama **`cambios-seo-cliente`**: cada push a esa rama actualiza el **sitio de prueba** (no producción), que es el link que se le pasa al cliente. Se mergea a `main` recién cuando el cliente aprueba.
- El deploy excluye `.claude/**` y `.mcp.json` (herramientas de desarrollo). Si se suma tooling nuevo al repo, excluirlo también en `deploy.yml`.
- `.claude/skills/` tiene skills de diseño y animación (Emil Kowalski, MIT; impeccable sin scripts ni hooks, Apache 2.0) y `.mcp.json` el MCP de Playwright para capturas.
- Datos privados del cliente (respuestas de encuestas, auditorías, Search Console) **nunca** al repo: están en el `.gitignore`.

## Notas

- Repo en GitHub: `aleortizzz/website-jc`
- **Hosting**: **DonWeb / panel Ferozo**, servidor **Windows / IIS** (IP `200.58.122.207`). Cuenta `w1750584`. Raíz web: `public_html`. Todos los dominios del plan sirven esa misma carpeta. Es la cuenta que ya tenía los correos de `jcherrajes.com` (mismo cliente; "JC Herrajes" es el nombre viejo, ahora "JC Barandas"). La web vieja de jcherrajes.com que estaba en `public_html` se respaldó y se reemplaza por este sitio.
- **Sitio de prueba**: `website-jc.atemporalweb.com` (y `website-jc.tizdigital.com`, el link viejo, mientras se renueve ese dominio), en **Cloudflare Pages**, proyecto `website-jc`. Lo publica `.github/workflows/preview.yml` en cada push a `cambios-seo-cliente`, con los mismos archivos que van a producción y `X-Robots-Tag: noindex` para que Google no lo indexe. Pages sirve `/quienes-somos` desde `quienes-somos.html` y redirige el `.html` a la URL limpia, igual que el `web.config` de producción. Hasta el 2026-11-04 estaba en Hostinger (Git de hPanel + webhook de GitHub); ese webhook se puede borrar en GitHub → Settings → Webhooks.
- **Deploy**: **GitHub Actions → FTP** (`.github/workflows/deploy.yml`). La integración Git nativa de DonWeb no funciona en este plan Windows. En cada `push` a `main`, el workflow sube el sitio por **FTP plano** a `public_html` con `SamKirkland/FTP-Deploy-Action` (el plan de Ferozo no soporta FTPS — se probó `ftps` y `ftps-legacy`, los dos fallan). **Seguridad**: como el FTP va sin encriptar, la contraseña de `w1750584@jcherrajes.com` debería ser fuerte y random (cambiarla en el panel Ferozo y actualizar el secret `FTP_PASSWORD` en GitHub). Da acceso de escritura a toda la web. Secrets en GitHub (Settings → Secrets and variables → Actions): `FTP_SERVER=w1750584.ferozo.com`, `FTP_USERNAME=w1750584@jcherrajes.com`, `FTP_PASSWORD=<la del panel Ferozo>`. El workflow excluye del upload la tooling y las docs internas (`PROYECTO.md`, `notes.txt`, `package*.json`, configs, `.github/`, etc.), así que esos archivos **no llegan al servidor**.
- **Config de servidor**: `web.config` (IIS), reemplaza al `.htaccess` (Windows no usa `.htaccess`). Hoy tiene solo lo mínimo (default document + caché). El bloque CUTOVER (forzar HTTPS + dominio canónico + bloquear internos) está comentado adentro del `web.config` y se descomenta al migrar; necesita el módulo "URL Rewrite" de IIS (si tira 500, pedirlo a soporte DonWeb).
- **404 de URLs legado (2026-09-04)**: Google todavía tiene indexadas URLs del sitio viejo `jcherrajes.com` (ej. `/barandasvarias.html`, `/barandasvidrotemplado.html`) que ya no existen. Como el redirect de dominio canónico preserva el path, esas URLs terminaban en `jcbarandas.com.ar/lo-que-sea` con un 404 feo de IIS. Fix: regla `web.config` al final de las rules — cualquier request que no sea a un archivo o carpeta real, 301 a `/`. Se resuelve solo con el tiempo a medida que Google recrawlea y actualiza el índice.
- **Bug de caché encontrado (2026-09-03)**: el `clientCache` de `<staticContent>` (7 días) se aplica a TODO archivo estático que sirve IIS, `.html` incluido — el cliente veía versiones viejas del sitio porque el navegador cacheaba las páginas por una semana. Fix: regla `outboundRules` en `web.config` que sobreescribe el header `Cache-Control` a `no-cache, no-store, must-revalidate` solo para `.html`/`.inc` (usa `RESPONSE_Cache_Control` como server variable — nombre de header con `-` pasa a `_` en IIS). Las imágenes/CSS/JS siguen con el caché largo, que ahí sí conviene. Recordar volver a poner caché larga en `.html` una vez que el sitio deje de cambiar seguido (ver Pendientes).
- El formulario de contacto envía los mails vía **EmailJS** (service/template configurados en el `<script>` de [index.html](index.html)); no hay backend propio.
- El header/footer compartido (`partials/`) se carga con `fetch()`, que **no funciona abriendo el HTML directo desde el explorador de archivos** (`file://...`). Para probar en local hace falta un servidor HTTP simple (ej. extensión "Live Server" de VS Code, o `npx serve`). En Hostinger va a andar normal porque ahí sí se sirve por HTTP.
- Los links del nav/footer a secciones de la home (Inicio, Proyectos, etc.) ahora apuntan siempre a `/index.html#section-...`, incluso estando ya en la home — antes hacían scroll suave sin recargar. Es la contra de tener un solo header compartido; si se nota molesto se puede revisar más adelante.
- El nav de escritorio (con los 5 modelos + Proyectos + Nosotros + Contacto + mail) necesita bastante ancho para no amontonarse. Por eso el menú hamburguesa se usa hasta los 1280px de ancho de pantalla, y recién de ahí para arriba se ve el menú horizontal completo.
- `vid_tem_minipostes.html` ya tiene sus fotos reales (`src/imgs/vid_tem_minpostes/`, nota: la carpeta quedó con ese typo — falta la "i" de "minipostes" — no lo corregí para no romper los links, se puede renombrar más adelante si se quiere prolijo).
- `vid_tem_estructura.html` ya tiene sus fotos reales (`src/imgs/vid_tem_estructura/`, esta carpeta sin typo).
- `barandas_exterior.html` ya tiene sus fotos reales (`src/imgs/baranda_exterior/` — ojo, la carpeta está en singular "baranda", la página en plural "barandas", otro nombre que no coincide exacto pero funciona).
- `otros.html` ya tiene sus fotos reales (`src/imgs/otros/`). Con esto, **las 5 páginas de modelos ya tienen todas fotos reales** — no queda ninguna con el placeholder de `vid_tem_bot`.
- **Nota técnica sobre comprimir imágenes nuevas**: la librería que uso (`sharp`) a veces deja el archivo "tomado" un rato después de leerlo, y si se intenta sobreescribir el mismo archivo en el mismo proceso de Node, falla. La solución que funciona: comprimir y guardar en un archivo aparte (`nombre.jpg.compressed`), dejar que el proceso de Node termine, y recién ahí mover ese archivo sobre el original con un comando aparte. Si en el futuro la compresión de una imagen nueva falla, es por esto — no es que el archivo esté realmente bloqueado.
- Se corrigió un bug real: todas las páginas declaraban `og:image` apuntando a `logo-jc-negro.png`, pero el archivo real se llamaba `logojc-negro.png` (sin guión) y pesaba 2.4MB a 11811x11811px — el link preview (WhatsApp, Facebook) estaba roto en todo el sitio. Se creó `src/imgs/logo-jc-negro.png` corregido y optimizado (18KB); el archivo viejo `logojc-negro.png` quedó sin usar.
- Cada página tiene ahora su propio `og:title` / `og:description` / `og:image` (antes todas compartían el mismo texto genérico y la misma imagen). Las páginas de modelos usan la foto del propio modelo; las que todavía tienen fotos placeholder usan la de `vid_tem_bot`.
- Se agregaron datos estructurados `schema.org` (`HomeAndConstructionBusiness`) en `index.html` con nombre, dirección, teléfono, redes y coordenadas — ayuda a que Google muestre info del negocio directo en resultados de búsqueda.
- Se comprimieron las imágenes que usa el sitio (redimensionadas a un máximo razonable + recodificadas): bajaron de ~6.3MB a ~2.5MB en total.
- Sin usar todavía: `img-hero.png` (2MB), `jc-barandas-1920x1080-sin-bordes.png` (1.5MB), `img-caracteristicas.jpg`, `taller.jpeg`, `templado-botones-sin-pasamanos/img-principal2.jpeg`, y el `logojc-negro.png` viejo (typo, ya reemplazado). Se habían usado algunas en `proyecto_template.html`, pero esa página se descartó y se borró junto con esas copias. Se pueden borrar cuando quieras, no se tocaron.
- **Carpetas creadas y esperando fotos** para los 6 proyectos reales que va a pasar el cliente: `src/imgs/proyecto_carilo/`, `proyecto_costa_esmeralda/`, `proyecto_haras_santa_maria/`, `proyecto_tigre/`, `proyecto_tenaris/`, `proyecto_talar_del_lago_2/`. Las 6 páginas ya están armadas. Para un proyecto nuevo, usar una de las 6 páginas reales existentes como base (misma estructura, secciones y clases), aplicando el checklist de imágenes de arriba.
- **Nota técnica sobre Tailwind**: cada vez que se agrega una clase NUEVA a un `.html` (sobre todo valores entre corchetes tipo `mt-[110px]`), hay que correr `npx tailwindcss -i ./src/input.css -o ./src/output.css` de nuevo — si no, esa clase no existe en el CSS compilado y no hace nada, aunque el HTML esté bien. Si algo se ve "roto" en una página nueva pero el HTML parece correcto, lo primero a chequear es si faltó ese rebuild.
- `vid_tem_bot_portada_4.jpg` tiene una marca de agua de "Contenido generado por IA" visible (imagen generada por IA, no una foto real) — se dejó como está a pedido tuyo, reemplazar cuando haya una foto real.
- **Criterio de copy para páginas de proyecto**: el texto de "Sobre el proyecto" (y en general, cualquier descripción) tiene que hablar de la baranda/trabajo que hizo JC Barandas, no describir la arquitectura o los materiales de construcción de la casa (piedra, hormigón, madera, etc.) — el cliente vende barandas, no casas. Se corrigió así en `carilo.html` después de un comentario del usuario; aplicar el mismo criterio en las próximas páginas de proyecto.

## Checklist para cada imagen nueva que se agregue

Regla del proyecto: **toda imagen nueva que se suba al sitio pasa por esto antes de darla por terminada** (no solo las que se agregaron en la sesión de SEO — de acá en adelante, siempre):

1. **Alt text descriptivo** — mirar la foto y describir lo que muestra de verdad (no un genérico tipo "Proyecto" o "imagen"). En español, mencionando el producto (baranda/vidrio templado/acero inoxidable/modelo específico) de forma natural.
2. **`width` y `height` en el `<img>`** — con las dimensiones reales del archivo, para que el navegador reserve el espacio y no salte el layout mientras carga.
3. **Comprimir antes de subir al repo** — redimensionar al máximo razonable para cómo se muestra en la página (~1400-1600px de lado largo para fotos grandes/portada, no hace falta más) y recodificar JPEG calidad ~80. Si el archivo pesa varios MB, seguro se puede bajar a una fracción sin que se note.
4. **Si es la foto principal/portada de una página** — actualizar también `og:image` (y `og:image:width`/`og:image:height`) de esa página para que apunte a esa foto, así se ve bien al compartir el link.
5. **Revisar que no sea contenido de IA o de stock** — si es una foto real de un trabajo, que se vea como tal.
6. **Para el banner (header) de una página de proyecto** — usar la foto más horizontal/ancha que haya disponible. Una foto vertical estirada como fondo ancho se pixela (banner simple `bg-cover`, sin corrección — ver Notas). Si todas las fotos del proyecto son verticales, avisar al usuario para que le pida al cliente una sacada en horizontal.

## Criterios de copy (acordados con el usuario)

- Nada genérico ("calidad premium", "llevemos tu proyecto al siguiente nivel"): cada texto dice algo concreto del producto o la obra.
- No decir "no publicamos precios": usar "cada trabajo es a medida, así que el presupuesto depende de…".
- No decir que viajan a otras zonas "si el proyecto lo justifica" (hace sentir menos importante al cliente). Alcance: "todo el GBA y CABA, y enviamos a todo el país".
- Decir "fábrica", nunca "taller" (pedido del cliente: un taller es donde se arreglan cosas, ellos fabrican). Las fotos `src/imgs/quienes_somos/taller_*` conservan el nombre de archivo.
- No dar un plazo fijo de trabajo (antes decía "alrededor de 10 días"; pedido del cliente): el plazo depende de la cantidad de metros y de la distancia, y se confirma en el presupuesto.
- "Beccar" sin tilde (pedido del cliente). No publicar datos que el cliente no autorizó (ej. cantidad de obras por mes).

## Pendientes antes de entregar al cliente

### Cambios SEO (oct-2026) — esperando al cliente

- [x] **Publicado el 2026-10-21** (`cambios-seo-cliente` → `main`, deploy a Ferozo OK). Medir en Search Console a las ~4 semanas (~2026-11-18).
- [x] Search Console: sitemap reenviado (2026-10-21) y línea base bajada (local, no se commitea: `jcbarandas.com.ar-audit/gsc-baseline-2026-10-21/BASELINE.md`). Antes (28 d, 09-22→10-19): 22 clics, 395 impresiones, CTR 5,6 %, pos. 6,0; casi todo de marca, 0 clics no marca. Acceso a la API: login propio con `gcloud auth application-default login` + proyecto de cuota `asiste-509601` (no usar la cuenta de servicio de rpmedium de `GOOGLE_APPLICATION_CREDENTIALS`).
- [x] `/quienes-somos` indexada el mismo 2026-10-21. Se pidió indexación a mano de la home (Google la había rastreado antes del deploy). Medir de nuevo ~2026-11-21 (período 10-22→11-18). **Guía completa para hacerlo (paso a paso, accesos, script de comparación): `jcbarandas.com.ar-audit/HANDOFF-medicion-noviembre.md`** (local, no se commitea). Antes de medir, **preguntarle al usuario la fecha de inicio de los ads**.
- [x] **Ads**: al final el cliente no hizo anuncios (confirmado 2026-12-10).
- [x] **Medición hecha el 2026-12-10** (local: `jcbarandas.com.ar-audit/gsc-after-2026-12-10/COMPARACION.md`). 28 d (10-22→11-18 contra la base): clics 22 → 42, impresiones 395 → 823. Ventana larga de 47 d: impresiones no marca 68 → 283, consultas no marca en top 10 22 → 55, primeros clics no marca. Las 13 URLs indexadas. Tendencia buena, con números chicos. Oportunidad: "barandas de vidrio" en la posición 27.
- [ ] **Próxima medición: enero/febrero 2027**, mismo procedimiento (`HANDOFF-medicion-noviembre.md` + `compare_gsc.py`), contra las dos ventanas ya bajadas.
- [x] Al deployar se vio que el IIS de Ferozo **no servía `.webp`** (404 en todas las fotos): se agregó su `mimeMap` en `web.config`. Si se usa otra extensión nueva (`.avif`, `.woff2`, etc.), declararla ahí también — Hostinger (prueba) no tiene este problema, así que no se nota hasta producción.
- [~] Fotos (pedidas al cliente): frente de la fábrica ya puesto en Quiénes somos (2026-10-21, arriba del mapa). Faltan fotos del interior (soldadura, máquinas, producción) y el banner horizontal de Haras. Costa Esmeralda ya está.
- [x] Respuestas del cliente (2026-10-06), aplicadas: visita sin costo hasta 40 km; presupuesto por WhatsApp sin visita obligatoria (FAQ nueva + "¿Cómo se cotiza?" en modelos); años Haras 2024 / Tigre 2025 / Talar 2023 (ficha en cada proyecto); personal con seguros reglamentarios y maquinaria; apoyo telefónico para instalaciones en el interior. No tienen promociones bancarias (no se publica).
- [ ] Metros lineales de Haras, Tigre y Talar: el cliente tiene que buscar el historial. La garantía quedó genérica a propósito.
- [x] Optimizar imágenes a WebP (ítem aprobado del plan) — hecho el 2026-10-06: versiones `.webp` (lado largo 1600px; `-sm` de 900px para tarjetas) al lado de cada JPG; los JPG quedan solo para `og:image`. Para fotos nuevas, generar también su `.webp`.
- [x] `<lastmod>` del `sitemap.xml` actualizados al 2026-10-21.

### Dominio final: `jcbarandas.com.ar` (decidido)

Dominio **principal**: `https://jcbarandas.com.ar` (sin `www`). El otro dominio del cliente, `jcbarandas.com`, hace **redirect 301** a `jcbarandas.com.ar`. Ambos registrados en DonWeb, hoy sin apuntar a ningún lado.

**Setup en el panel (progreso):**
1. [x] `jcbarandas.com.ar` asociado al hosting Ferozo → "CONFIGURADO CORRECTAMENTE". Sirve `public_html`.
2. [x] Web vieja de `jcherrajes.com` (en `public_html`) respaldada a `.zip`.
3. [x] `public_html` limpiado en el primer deploy (el workflow tenía `dangerous-clean-slate`, ya removido).
4. [x] 3 secrets FTP en GitHub (`FTP_SERVER=w1750584.ferozo.com`, `FTP_USERNAME=w1750584@jcherrajes.com`, `FTP_PASSWORD`) + deploy funcionando (FTP plano; el plan no soporta FTPS).
5. [ ] Agregar `jcbarandas.com` al hosting (hoy solo está `.com.ar`).
6. [x] **SSL resuelto vía migración de servidor.** El Windows viejo no podía emitir certificados → DonWeb migró la cuenta a un Windows más nuevo (sin costo). SSL Let's Encrypt instalado para `jcbarandas.com.ar`. FTP host sin cambios. El sitio renderiza OK post-migración (deploy y `.inc` mimeMap del `web.config` sobrevivieron).
7. [x] `https://jcbarandas.com.ar` abre con candado, sitio completo OK (verificado con canary de deploy).

### Cutover — HECHO (2026-09-02)

- [x] **`noindex` + comentario `<!-- TEMPORAL -->` quitados** de las 12 páginas. Sitio indexable.
- [x] **`website-jc.tizdigital.com` → `jcbarandas.com.ar`** en `og:url`, `og:image` y `schema.org` (12 archivos).
- [x] **`<link rel="canonical">` a URLs absolutas** `https://jcbarandas.com.ar/...` en las 12 páginas.
- [x] **`web.config` Parte B**: módulo "URL Rewrite" confirmado presente en el server nuevo. Reglas activas: bloquear internos (`.ftp-deploy-sync-state.json`, `web.config` → 404), forzar HTTPS (con guarda `X-Forwarded-Proto` anti-loop), dominio canónico (cualquier host ≠ `jcbarandas.com.ar` → 301 a `https://jcbarandas.com.ar/{path}`). Todo verificado funcionando.
- [x] Formulario probado de punta a punta (mail llega con el template dark).
- [x] `robots.txt` y `sitemap.xml` en la raíz, deployados.
- [x] `dangerous-clean-slate` removido del workflow → deploys incrementales.

### Pendiente (lado cliente / externo)

- [~] **`jcbarandas.com`** (el `.com`): ya está agregado al hosting con SSL Let's Encrypt (panel "Certificados SSL"), pero el DNS apunta bien (misma IP que `.com.ar`, confirmado con `nslookup`) y aun así en HTTPS muestra la página genérica del hosting ("HostMar") en vez del sitio — el SSL figura como "Instalando", probablemente todavía terminando de propagarse/activar el binding del lado del servidor. Falta reconfirmar que ya sirva bien; si sigue igual pasado un tiempo, abrir ticket a soporte DonWeb.
- [x] **Anti-spam del formulario**: EmailJS "allowed origins" (restricción por dominio) es **feature de pago** — en el plan free no se puede. En su lugar se agregó un **honeypot** (campo oculto `empresa` en `index.html`; si viene completo, el email y el WhatsApp no se envían y se finge éxito). Frena el spam automático. Si aparece abuso real de la Public Key: generar una nueva en EmailJS y cambiarla en `index.html`, o evaluar plan pago / mover el form (Formspree, Web3Forms).
- [x] **Google Search Console**: `jcbarandas.com.ar` verificado como propiedad de dominio (TXT en DNS de DonWeb) y `sitemap.xml` enviado — 12 páginas descubiertas.
- [ ] **Volver a activar caché larga para `.html`/`.inc`** una vez que el sitio esté terminado y no se sigan pidiendo cambios seguido (ver nota en Notas sobre `web.config`) — hoy está en "no cache" a propósito mientras el cliente revisa cambios.

### Opcional — para más tarde (no bloqueante)

- [ ] **URLs limpias en páginas internas**. Los links internos ya apuntan a `/` y `/#section-...`, pero las páginas internas muestran `.html`. El módulo URL Rewrite está disponible, así que se puede. Agregar al `web.config`:
  - Regla que sirva `/modelos/xxx` → `/modelos/xxx.html` y `/proyectos/xxx` → `/proyectos/xxx.html` (URLs sin extensión), y actualizar los `href` de los desplegables del nav/footer para que no lleven `.html`.
  - Regla 301 de `/index.html` → `/` (para bookmarks viejos y para no tener `/` y `/index.html` como dos URLs indexables).
  - Si se hace, actualizar los `<loc>` del `sitemap.xml`.
- [ ] **Certificados SSL para `jcherrajes.*`**: así `https://jcherrajes.com` (y `.online` / `.store`) redirigen sin aviso de certificado. Chequear en el panel si la migración ya los generó; si no, es menor (poca gente escribe esas URLs con `https://` a mano).

### Otros

- [ ] Decidir si reemplazar `vid_tem_bot_portada_4.jpg` (marca de agua de IA) por una foto real. — *por ahora se deja como está.*
- [x] ~~**`unpkg.com/lucide@latest`** en 13 páginas (íconos)~~ — resuelto el 2026-10-06: los íconos pasaron a SVG inline y ya no se carga la librería.
- [ ] **Avatares de testimonios hotlinkeados de Google** (`lh3.googleusercontent.com`, 5 imágenes en la home): descargar, optimizar y servir localmente. Esas URLs de Google pueden expirar. — *dejado así por ahora.*
- [x] QA: los botones "Ver más imágenes" de la home (sección modelos) apuntaban a `href="#"` (muertos) → ahora van a `vid_tem_bot.html` y `vid_tem_estructura.html`.
- [x] QA: el botón "Ver proyectos" del hero no hacía nada → ahora scrollea a `#section-proyectos` (el carrusel).
- [x] QA: `modelos/galeria.html` borrada — era una prueba a medio hacer (clases de debug, Tailwind Play CDN, sin linkear desde ningún lado), como `sanisidro.html`.
- [x] QA: headers de las 6 páginas de proyecto — título/subtítulo con `text-center max-w-3xl` y `h1` responsive (`text-3xl md:text-4xl`).
- [x] ~~Rehacer `index.html` sección `section-proyectos`~~ — hecho: carrusel nuevo (Swiper, tipo "peek") con los 6 proyectos reales, cada card con su foto de banner y link a su página.
- [x] Los 6 proyectos reales están armados: Cariló, Costa Esmeralda, Haras Santa María, Tigre, Edificio Tenaris, Talar del Lago 2.
- [x] "Proyectos" en el nav (desktop y mobile) es un desplegable con los 6 proyectos, igual que "Modelos".
- [x] "Proyectos" en el footer también es desplegable/lista de los 6 proyectos (columna propia en desktop, acordeón en mobile), igual que "Modelos".
- [x] Borradas las imágenes sin uso (`img-hero.png`, `jc-barandas-1920x1080-sin-bordes.png`, `img-caracteristicas.jpg`, `taller.jpeg`, `logo.png`, `logojc-negro.png` viejo, `templado-botones-sin-pasamanos/img-principal2.jpeg`, `proyecto_talar_del_lago_2/IMG_20230312_220001.jpg`, 2 fotos crudas de Tenaris). `src/imgs` bajó de ~21 MB a ~14 MB.
- [x] Agregado `.gitignore` y `node_modules` sacado del control de versiones (sigue en disco, se reinstala con `npm install`).
