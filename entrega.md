# Entrega: sitio de Raíz y Brisa

## Parte 1. Lo que estaba mal

Revisión de `index.html`, `productos.html`, `css/styles.css`, `js/main.js`, `robots.txt` y `sitemap.xml`, comparada con `contexto.md`, que es la única fuente de verdad. Esta es la lista completa de problemas que tenía el sitio antes de los cambios.

### 1. Diseño

| # | Archivo | Qué está mal | Por qué importa |
|---|---|---|---|
| DI1 | `css/styles.css` (líneas 2, 12, 13, 14) | Se usan cuatro tipografías: Comic Sans MS (cuerpo), Impact (logo), Courier New (menú) y Georgia (teléfono). | `contexto.md` permite como máximo dos: una serif para títulos y una sans-serif para texto. Comic Sans e Impact además le quitan seriedad a una marca que debe sonar tranquila y honesta. |
| DI2 | `css/styles.css` (líneas 4, 9, 12, 13, 15, 22–24) | No se usan los colores de marca. En su lugar hay magenta `#ff00aa`, cian `#00ffee`, amarillo `#ffff00`, verde `#00cc44`, naranja `#ff6600`, morado `#6600ff` y azul `#0066ff`. El fondo es `#fff7e0` en vez de crema `#f6f1e7` y el texto es `#222` en vez de `#2b2b2b`. Solo el hero usa un color de marca. | La paleta oficial es salvia `#5b7f6a`, crema `#f6f1e7`, terracota `#b5654a` y texto `#2b2b2b`. Los colores neón contradicen el estilo "limpio" y natural y hacen que la marca no se reconozca. |
| DI3 | `css/styles.css` (líneas 19, 25) | El texto de párrafos es gris muy claro (`#cfcfcf`, `#d0d0d0`) sobre fondo crema. El contraste es de aproximadamente 1.4:1. | No se puede leer, sobre todo en el celular y al aire libre. WCAG pide un mínimo de 4.5:1. Las clientas quieren saber de qué está hecho cada producto, y ese texto es justo el que no se lee. |
| DI4 | `css/styles.css` (línea 20) | El botón tiene texto `#eeeeee` sobre fondo `#dddddd` (contraste de aproximadamente 1.1:1), letra de 10 px y 2 px de relleno. | El botón principal es invisible. Nadie puede pulsar lo que no ve. |
| DI5 | `css/styles.css` (líneas 13, 14, 29) | El menú es amarillo sobre magenta, el teléfono es `#cfcfcf` sobre magenta y el pie de página es `#555` sobre `#333`. | Todos tienen contraste insuficiente. El pie de página casi desaparece. |
| DI6 | `css/styles.css` (líneas 18, 22–24) | La jerarquía de tamaños está al revés: el h1 del hero mide 16 px, mientras que los h1, h2, h3 y h4 de las secciones miden todos 22 px. | El título principal se ve más chico que los subtítulos, así que la persona no sabe qué es lo importante. |
| DI7 | `css/styles.css` (líneas 21, 27) | `padding: 0` y `margin: 0` en secciones y tarjetas. | El texto queda pegado a los bordes y entre secciones. `contexto.md` pide "mucho espacio en blanco". |
| DI8 | `css/styles.css` (línea 28) | Las fotos de producto son de 600×600 (cuadradas) y se fuerzan a 340×120. | Se ven aplastadas y deformadas. `contexto.md` pide "fotos de producto con proporción consistente". |
| DI9 | `css/styles.css` (línea 27) | Las tarjetas usan `float: left` y no hay nada que limpie el float (ni clearfix ni flex/grid). | La sección siguiente y el pie de página se suben y se acomodan junto a las tarjetas, así que el diseño se rompe. |
| DI10 | `index.html` (líneas 31, 59), `productos.html` (línea 39) | Hay dos o tres botones con textos genéricos: "Clic aquí" y "Haz clic aquí". | La regla es "un solo botón principal, con texto que diga qué pasa al pulsarlo" (por ejemplo, "Pedir por WhatsApp"). |
| DI11 | `js/main.js` (línea 1) | `alert("Bienvenido a nuestra tienda!!!")` aparece en cada carga de cada página. | Interrumpe, molesta, se ve poco profesional y suele hacer que la persona cierre la página. Los "!!!" tampoco van con el tono "tranquilo". |
| DI12 | `index.html` (líneas 29–30) | El texto del hero es genérico: "Bienvenidos a nuestra página web" y "Somos una empresa dedicada a la venta de productos". | No dice qué se vende ni para quién. No tutea ("Bienvenidos" va en plural, como si le hablara a cualquiera), aunque `contexto.md` pide un tono cercano que tutee. |
| DI13 | `index.html` (línea 25), `css/styles.css` (línea 15) | El banner es verde chillón con letra de 12 px en mayúsculas. | No respeta la paleta y es difícil de leer. Además su contenido es un problema de datos (ver D1). |
| DI14 | `index.html`, `productos.html` | El menú no es igual en las dos páginas: en el inicio dice "Catálogo, Productos, Contacto" y en productos dice "Inicio, Productos, Contacto". El logo no lleva al inicio. | La navegación confunde. Además "Catálogo" y "Productos" parecen lo mismo. |
| DI15 | `js/main.js` (líneas 2–6), `index.html` (línea 11) | Hay código que sobra: un `console.log` de prueba, una función `cambiarColor()` que nadie usa y jQuery cargado sin usarse. | Es basura técnica: pesa y ensucia el proyecto sin aportar nada. |

### 2. Celular (responsive)

| # | Archivo | Qué está mal | Por qué importa |
|---|---|---|---|
| C1 | `index.html`, `productos.html` (`<head>`) | Falta `<meta name="viewport" content="width=device-width, initial-scale=1">`. | Sin esta etiqueta, el celular muestra la página como si fuera de escritorio y la reduce: todo se ve diminuto. Las clientas "compran desde el celular", así que este es el problema más grave de esta categoría. |
| C2 | `css/styles.css` (líneas 8, 16, 17, 21, 26, 29) | Los anchos son fijos de 1100 px en header, hero, imagen, secciones, fila y footer. | En una pantalla de unos 375 px aparece scroll horizontal y el contenido se corta. Hay que usar `max-width` y anchos fluidos. |
| C3 | `css/styles.css` (líneas 8–10) | El header mide 1100 px más 10 px de relleno por lado, o sea 1120 px reales. | Se desborda incluso en escritorio. |
| C4 | `css/styles.css` (líneas 27–28) | Las tarjetas son de 340 px fijos y flotan. | No se apilan en una columna en pantallas chicas y se enciman o se desbordan. Hay que usar grid o flex con `wrap`. |
| C5 | `css/styles.css` (líneas 13, 14, 15, 20, 29) | El texto mide entre 10 y 13 px (menú y teléfono 11 px, botón 10 px, pie 10 px, párrafos 13 px). | En el celular no se lee. Lo recomendado son 16 px como mínimo para el texto base. |
| C6 | `css/styles.css` (líneas 13, 20) | Los enlaces del menú tienen `padding: 0` y el botón tiene `padding: 2px`. | Las zonas táctiles son muy chicas (lo recomendado es unos 44×44 px). Es fácil pulsar el enlace equivocado o no atinarle al botón. |
| C7 | `index.html` (línea 21), `productos.html` (línea 24) | El teléfono es solo texto (`<span>`), no un enlace `tel:`. | Desde el celular no se puede llamar con un toque. |
| C8 | `index.html`, `productos.html` | No hay ningún enlace de WhatsApp. | `contexto.md` dice que las clientas "piden por WhatsApp" y que el enlace es `https://wa.me/524425550142`. Es el canal de venta principal y no existe. |
| C9 | `index.html` (línea 28), `img/hero-original.jpg` | La imagen del hero mide 3000×2000 y pesa 3.2 MB, y no tiene `srcset` ni `loading`. | Con datos móviles tarda mucho en cargar y gasta el plan de la clienta. Es la principal causa de que el sitio se sienta lento. |
| C10 | `js/main.js` (línea 1) | El `alert()` aparece al cargar. | En el celular tapa toda la pantalla y obliga a tocar "Aceptar" antes de ver algo. |
| C11 | `index.html` (línea 11) | jQuery se carga en el `<head>` sin `defer`. | Bloquea el dibujado de la página mientras se descarga una librería que nadie usa. En redes móviles se nota más. |

### 3. Google (SEO)

| # | Archivo | Qué está mal | Por qué importa |
|---|---|---|---|
| G1 | `robots.txt` (línea 2) | `Disallow: /` | Le prohíbe a Google y a todos los buscadores rastrear el sitio completo. El sitio no aparece en búsquedas. |
| G2 | `index.html` (línea 6) | `<meta name="robots" content="noindex, nofollow">` | Aunque Google entrara, se le pide que no indexe la página de inicio ni siga sus enlaces. |
| G3 | `index.html` (línea 7) | El canonical apunta a `https://tiendaejemplo-copia.com/`, otro dominio. | Le dice a Google que la página "original" está en otro sitio. Aunque se quiten los bloqueos, Google le daría el crédito a esa otra URL. |
| G4 | `sitemap.xml` (línea 3) | La única URL es `http://localhost:3000/`. | `localhost` solo existe en la computadora de quien programó. El sitemap no le sirve a Google y además está en http y no en https. |
| G5 | `sitemap.xml` | Falta `productos.html`. | Google no recibe la lista completa de páginas. |
| G6 | `robots.txt` | No indica dónde está el sitemap (`Sitemap: https://…/sitemap.xml`). | Así es más difícil que los buscadores lo encuentren. |
| G7 | `index.html` (línea 2), `productos.html` (línea 2) | `lang="en"` en un sitio en español. | Google y los lectores de pantalla tratan el contenido como inglés, lo que afecta el posicionamiento en búsquedas en español y la pronunciación de los lectores de pantalla. |
| G8 | `index.html` (línea 5), `productos.html` (línea 5) | Las dos páginas se titulan "Home". | El título es lo que se ve en Google y en la pestaña. "Home" no dice nada, está en inglés y es igual en las dos páginas. Debería ser algo como "Raíz y Brisa · Cosmética natural hecha a mano en Querétaro". |
| G9 | `index.html`, `productos.html` | No hay `<meta name="description">`. | Google improvisa el texto del resultado. Se pierde la oportunidad de invitar al clic. |
| G10 | `index.html` (líneas 29, 35, 42) | Hay tres `<h1>` en la misma página. | Debe haber un solo h1 que diga de qué trata la página. Con varios, el tema principal queda confuso para Google. |
| G11 | `index.html` (línea 29) | El h1 principal es "Bienvenidos a nuestra página web". | No tiene ninguna palabra que alguien buscaría (cosmética natural, jabón artesanal, Querétaro). |
| G12 | `index.html` (líneas 35–37), `productos.html` (líneas 30–32) | La jerarquía de encabezados se salta niveles: de h1 a h4 en "Lo que nos hace diferentes", y de h2 a h4 en los productos. | La estructura del documento queda incoherente para buscadores y lectores de pantalla. |
| G13 | `index.html` (líneas 28, 44–46), `productos.html` (líneas 32–37) | Los textos alternativos de las imágenes están vacíos o no dicen nada: el hero no tiene `alt`, el set de regalo no tiene `alt`, y los demás dicen "imagen" o "foto1". | Google Imágenes no entiende las fotos y las personas con lector de pantalla no saben qué producto es. Por ejemplo, debería decir `alt="Jabón de avena hecho a mano"`. |
| G14 | `index.html` (línea 9) | La `og:image` apunta a `img/og-compartir.png`, que no existe, y la ruta es relativa. | Al compartir el enlace por WhatsApp o redes no sale imagen. Open Graph necesita una URL absoluta. |
| G15 | `index.html`, `productos.html` | Faltan `og:description`, `og:url` y `og:type`, y `productos.html` no tiene ninguna etiqueta Open Graph. | La vista previa al compartir por WhatsApp, que es el canal principal, sale incompleta o vacía. |
| G16 | `productos.html` (líneas 7–14) | Los datos estructurados de producto (JSON-LD) solo describen el jabón, con precio $150 (incorrecto), sin `image`, `description`, `brand` ni `url`. Además declaran `InStock`, un dato de disponibilidad que no está en `contexto.md`. | Google puede mostrar un precio falso en los resultados. Si el precio no coincide con la página, Google ignora el marcado o lo marca como error. La crema y el set no tienen marcado. |
| G17 | `index.html`, `productos.html` | No hay datos estructurados del negocio (`Organization` o `LocalBusiness` con nombre, ciudad, teléfono y horario). | Se pierde visibilidad en búsquedas locales ("cosmética natural Querétaro"). |
| G18 | `index.html`, `productos.html` | Todo se arma con `<div>`: no hay `<header>`, `<nav>`, `<main>` ni `<footer>`. | El HTML semántico ayuda a Google y a la accesibilidad a entender qué es menú, contenido y pie de página. |
| G19 | `index.html` (línea 28), `img/hero-original.jpg` | La imagen de 3.2 MB no tiene `width` ni `height`. | Empeora las Core Web Vitals (LCP por el peso y CLS por el salto de contenido), que Google usa para posicionar. |
| G20 | `index.html`, `productos.html` | No hay favicon. | La pestaña y algunos resultados de búsqueda en celular muestran un ícono genérico, y la marca se ve menos profesional. |

### 4. Datos (contradicen `contexto.md` o no aparecen ahí)

| # | Archivo | Qué dice el sitio | Qué dice `contexto.md` | Por qué importa |
|---|---|---|---|---|
| D1 | `index.html` (línea 25) | "ENVÍO GRATIS EN TODOS LOS PEDIDOS" | No hay envío gratis. El envío le cuesta al negocio $95 por pedido y la dueña exige como mínimo 30 % de margen. | Con envío gratis, varios pedidos no cumplen ese margen o se venden con pérdida. La cuenta está abajo. |
| D2 | `index.html` (línea 44), `productos.html` (líneas 12, 32) | Jabón de avena a $150 (en la tarjeta del inicio, en la página de productos y en el JSON-LD). | El precio es $180. | Es un precio falso: el negocio pierde $30 por jabón o tendría que cobrar más de lo anunciado, lo que genera quejas y desconfianza. |
| D3 | `index.html` (línea 36) | "Más de 5 años de experiencia" | Se fundó en 2024: "Hace dos años, no cinco". | Es información falsa. Las reglas prohíben publicar años de experiencia que no estén en el contexto. |
| D4 | `index.html` (línea 36) | "Productos certificados por COFEPRIS" | "Sin certificaciones sanitarias propias por ahora. No se puede decir que está certificada." | Es una declaración sanitaria falsa. Además de engañar a la clienta, puede traer problemas legales con la autoridad. |
| D5 | `index.html` (línea 36) | "enviados a todo el país en 24 horas" | De 3 a 5 días hábiles. "No hay envío en 24 horas." | Promete algo que no se puede cumplir, y a las clientas les importa justamente "cuándo llega". |
| D6 | `index.html` (líneas 50–54) | Testimonios de "María G., CDMX" y "Ana P., Monterrey". | "Todavía no tienen testimonios de clientes. No se pueden inventar." | Son reseñas inventadas: es engañoso y viola las reglas. Además, uno repite la promesa falsa de llegar en un día y el otro promete un resultado exagerado ("mi piel cambió en una semana"), contra el tono "sin promesas exageradas". |
| D7 | `index.html` (línea 58) | Teléfono 442 555 **0124** en la sección de contacto. | El teléfono es 442 555 **0142**. | Los dígitos están invertidos: quien llame desde la sección de contacto marca a un número equivocado. El header sí tiene el correcto, así que el sitio se contradice. |
| D8 | `index.html` (línea 62), `productos.html` (línea 42) | "© 2019 Raíz y Brisa" | Se fundó en 2024. | El sitio afirma que el negocio existía cinco años antes de fundarse. |
| D9 | `index.html` (línea 58) | "Escríbenos al correo…", pero no aparece ningún correo. | El correo es hola@raizybrisa.example | Falta un dato real: la clienta no tiene a dónde escribir. |
| D10 | `index.html`, `productos.html` | No aparece el WhatsApp. | El WhatsApp es 442 555 0142 (`https://wa.me/524425550142`). | Es el canal por el que piden las clientas. |
| D11 | `index.html`, `productos.html` | No aparece el horario. | El horario es de lunes a viernes, de 10:00 a 18:00. | La clienta no sabe cuándo le van a contestar. |
| D12 | `index.html`, `productos.html` | No se dice que los precios son en MXN con IVA incluido. | Los precios están en MXN, con IVA incluido. | Evita dudas sobre el precio final, sobre todo si llegan visitas de fuera. |
| D13 | `index.html`, `productos.html` | No se informa el tiempo de entrega ni el costo de envío. | La entrega tarda de 3 a 5 días hábiles y el envío cuesta $95. | Son dos de los datos que más le importan a la clienta ("cuándo llega"). Si se omiten o se dicen mal, crecen las dudas y los abandonos. |
| D14 | `index.html` (línea 30) | "Somos una empresa dedicada a la venta de productos" | El negocio vende cosmética natural hecha a mano (jabones, cremas y sets de regalo), desde Querétaro, con envío a todo el país. | El texto es tan genérico que oculta lo que sí es verdad y diferencia a la marca. |
| D15 | `index.html`, `productos.html` | No se dice de qué está hecho cada producto (ingredientes). | `contexto.md` no da ingredientes. | A la clienta le importa, pero como no hay datos, hay que escribir **[PENDIENTE]** y no inventar nada. |
| D16 | `productos.html` (línea 12) | `"availability": "InStock"` | No se menciona inventario. | Es un dato que no sale del contexto (regla: "todo dato del sitio sale de este archivo"). |
| D17 | `js/main.js` (línea 1) | "Bienvenido a nuestra tienda!!!" | El tono debe ser tranquilo, sin exageraciones. | El tono no corresponde a la marca. |

#### D1 en detalle: ¿se puede dar envío gratis?

Fórmula de `contexto.md`: margen = (precio − costo de producción − comisión − envío) ÷ precio, donde comisión = 3.5 % del precio + $3.

| Pedido de 1 pieza | Precio | Costo | Comisión | Envío | Ganancia | Margen con envío gratis | Margen si la clienta paga el envío* |
|---|---|---|---|---|---|---|---|
| Jabón de avena | $180 | $85 | $9.30 | $95 | **−$9.30** | **−5.2 %** (pérdida) | 47.6 % |
| Crema de caléndula | $320 | $140 | $14.20 | $95 | $70.80 | **22.1 %** (menos de 30 %) | 51.8 % |
| Set de regalo | $540 | $230 | $21.90 | $95 | $193.10 | **35.8 %** (cumple) | 53.4 % |

\*Suponiendo que se le cobran $95 de envío a la clienta y que la comisión se calcula solo sobre el precio del producto.

Conclusión: "envío gratis en **todos** los pedidos" no cumple la condición de la propia dueña (mínimo 30 %). Con un jabón solo se pierde dinero, y con una crema sola el margen es de 22 %. Solo el set de regalo lo aguanta. Una alternativa que sí cumple es ofrecer envío gratis a partir de un monto mínimo, por ejemplo $540 (el precio del set), y cobrar $95 de envío por debajo de ese monto. Esto ya se aplicó: el sitio original decía "ENVÍO GRATIS EN TODOS LOS PEDIDOS" y en el commit 895781f se cambió por "Envío gratis en pedidos desde $540. En pedidos menores, el envío cuesta $95." Falta que Lucía confirme el umbral de $540.

### 5. Enlaces (rotos o mal escritos)

| # | Archivo | Qué está mal | Por qué importa |
|---|---|---|---|
| E1 | `index.html` (línea 18) | El menú apunta a `#catalogo`, pero la sección tiene `id="catalogo-productos"`. | El enlace "Catálogo" no lleva a ninguna parte. |
| E2 | `index.html` (líneas 31, 59), `productos.html` (línea 39) | Los tres botones tienen `href="#"`. | No hacen nada: el usuario pulsa y solo vuelve al principio de la página. Es la acción de compra y está rota. Deberían llevar al enlace de WhatsApp. |
| E3 | `index.html` (línea 9) | `og:image` apunta a `img/og-compartir.png`, que no existe en `img/`. | La imagen no carga al compartir. Además es una ruta relativa, que Open Graph no acepta. |
| E4 | `index.html` (línea 7) | El canonical apunta a `https://tiendaejemplo-copia.com/`. | Es un dominio ajeno o de plantilla: el enlace está mal escrito y además le pasa el crédito SEO a otro sitio (ver G3). |
| E5 | `sitemap.xml` (línea 3) | `http://localhost:3000/` | Es una URL que no existe en internet. |
| E6 | `index.html` (línea 21), `productos.html` (línea 24) | El teléfono no está enlazado con `tel:+524425550142`. | No se puede tocar para llamar. |
| E7 | `index.html` (línea 58) | Se menciona el correo pero no hay enlace `mailto:hola@raizybrisa.example`. | No hay forma directa de escribir. |
| E8 | `index.html`, `productos.html` | Falta el enlace de WhatsApp `https://wa.me/524425550142`. | Es el enlace más importante del negocio y no está en ninguna página. |
| E9 | `index.html`, `productos.html` (`.logo`) | El logo no es un enlace al inicio. | Es una convención que la gente espera: tocar el logo para volver al inicio. |
| E10 | `index.html` (línea 11) | jQuery se carga desde un CDN externo sin `integrity` ni `crossorigin`, y no se usa. | Es una dependencia externa innecesaria: si el CDN falla o lo alteran, afecta al sitio sin dar ningún beneficio. Hay que quitarla. |

### Los tres problemas que más dinero o clientes le hacen perder a Lucía

1. **No había forma de pedir (C8, E2, DI4, D7).** Las clientas piden por WhatsApp, pero el sitio no tenía ningún enlace a `https://wa.me/524425550142`. Los botones llevaban a `#`, decían "Clic aquí" y eran casi invisibles (texto `#eeeeee` sobre `#dddddd`). Además, el teléfono de contacto tenía los dígitos invertidos (0124 en vez de 0142). Una clienta que ya quería comprar no tenía cómo hacerlo, o llamaba a un número equivocado. Es la pérdida más directa: son ventas que ya estaban decididas.

2. **Google no podía ver el sitio (G1, G2, G3, G4).** `robots.txt` bloqueaba todo con `Disallow: /`, el inicio tenía `noindex, nofollow`, el canonical le daba el crédito a otro dominio (`tiendaejemplo-copia.com`) y el sitemap apuntaba a `localhost`. Aunque alguien buscara "cosmética natural Querétaro", Raíz y Brisa no aparecía. Así, ninguna clienta nueva llega desde Google y el negocio depende solo de quien ya lo conoce.

3. **"Envío gratis en todos los pedidos" hacía perder dinero (D1).** El envío le cuesta al negocio $95 por pedido. Con la fórmula de `contexto.md` (precio − costo de producción − comisión de 3.5 % + $3 − envío), un pedido de un solo jabón de $180 deja −$9.30 (−5.2 %) y uno de una sola crema de $320 deja 22.1 %, por debajo del 30 % mínimo que exige Lucía. El jabón es el producto más barato, así que probablemente es el que más se pide solo: entre más se vendiera, más dinero perdía. Solo el set de regalo ($540) aguanta el envío gratis, con 35.8 %.

## Parte 2. Sus skills

## Parte 3. La decisión
