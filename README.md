# Sitio web de Qubisoft

Página estática de portafolio que presenta las seis aplicaciones desarrolladas:
**Orion ERP**, **Orion Biometría**, **Contabilízate**, **Orion Facturación**,
**Legal & Cotidiano** y **Orion Shop**.

Hereda el sistema de diseño de Orion ERP y Orion Biometría: púrpura `#7c3aed`,
tema oscuro por defecto, tipografía Inter y JetBrains Mono, iconos Heroicons.

---

## Cómo verlo

Doble clic en `index.html` (español) o en `en/index.html` (inglés). Eso es
todo — no hay compilación ni dependencias que instalar. Funciona igual sin
conexión a internet, así que puedes comprimir la carpeta y enviarla por correo.

La única salvedad es el **contador de visitas del pie**: necesita el servidor
del despliegue, así que abriendo el archivo con doble clic esa línea
sencillamente no aparece. Todo lo demás se ve idéntico. Ver
[Contador de visitas](#contador-de-visitas).

---

## Estructura

```
qubisoft-web/
├── index.html              Página en español (raíz)
├── en/
│   └── index.html          Página en inglés — misma estructura, ids y clases
├── assets/                  Compartida por las dos páginas
│   ├── styles.css          Tokens de color, temas claro/oscuro y componentes
│   ├── main.js             Tema, menú, cifras, galerías, año, analítica y visitas
│   ├── favicon.svg         Icono de pestaña (logo cubo-constelación)
│   ├── logo-qubisoft.svg   Isotipo para tema oscuro: esfera con el cubo-constelación
│   ├── logo-qubisoft-light.svg  Isotipo para tema claro: trazo en degradado
│   ├── *-antiguo.svg       Logo y favicon anteriores (cubo blanco sobre púrpura), por si hay que volver
│   └── fonts/              Inter y JetBrains Mono en .woff2, auto-alojadas
├── server.js               Solo para el despliegue: sirve el sitio y cuenta visitas
├── package.json            Dependencia única: express
└── README.md
```

---

## El recorrido de la página

El orden no es decorativo: está pensado como un embudo, de reconocer el
problema a pedir una cotización.

| # | Sección | Id | Para qué está |
|---|---|---|---|
| 1 | Hero | `#top` | Qué haces, en cinco segundos |
| 2 | **Áreas** | `#areas` | Que reconozca su problema en un ícono |
| 3 | Métricas | — | Volumen de trabajo |
| 4 | Empresas | `#empresas` | Prueba social |
| 5 | **Problemas** | `#problemas` | Que el visitante se reconozca |
| 6 | **Soluciones** | `#soluciones` | Qué puede contratarte |
| 7 | Proyectos | `#productos` | Que existe y funciona |
| 8 | Caso destacado | `#caso` | Un proyecto a fondo |
| 9 | Sectores | `#sectores` | Conoces su contexto |
| 10 | Proceso | `#proceso` | Cómo se trabaja |
| 11 | Cloud e infraestructura | `#infraestructura` | Objeciones técnicas |
| 12 | Preguntas | `#faq` | Objeciones comerciales |
| 13 | **Casos de éxito** | `#casos` | Resultado (⚑ texto de ejemplo) |
| 14 | Contacto | `#contacto` | La acción |

**Problemas y Soluciones comparten el fondo `--alt`** para leerse como un solo
bloque de argumento (problema → respuesta). La regla
`.section--alt + .section--alt { border-top:0 }` evita que el borde inferior de
la primera y el superior de la segunda dibujen una raya doble en medio.

El navbar solo lleva cinco entradas (Soluciones · Proyectos · Casos · Proceso ·
Contacto) más el botón de llamada a la acción; el pie mantiene el índice
completo. **Áreas no se añadió al navbar a propósito**: está justo debajo del
hero, así que nadie necesita un enlace para llegar, y meterla ahí rompería el
límite de cinco entradas. En el pie sí aparece, la primera de la lista.

---

## La página siempre empieza en la cabecera

Hay enlaces repartidos por ahí — correos viejos, firmas, mensajes — que
apuntan a `…/#contacto` o a otra ancla. Con el comportamiento normal del
navegador, quien los abre cae directo en esa sección y **nunca ve el titular**:
el sitio se presenta por la mitad.

El script del `<head>` de las dos páginas lo evita. Hace cuatro cosas:

1. Quita el ancla de la URL con `history.replaceState` **antes** de que el
   navegador salte, conservando la ruta y los parámetros (`?utm_…`).
2. Pone `history.scrollRestoration = 'manual'`, para que al recargar tampoco
   vuelva a la posición anterior.
3. Fuerza el scroll arriba en `DOMContentLoaded` y en `load`, por si algún
   navegador se adelanta mientras cargan las imágenes.
4. **Se aparta si el visitante ya empezó a moverse.** Al primer `wheel`,
   `touchstart`, `keydown` o `mousedown` deja de llevar la página arriba: lo
   contrario sería arrebatarle el scroll a quien ya estaba leyendo.

Va en el `<head>` y no en `main.js` a propósito: tiene que ejecutarse antes del
primer pintado, igual que el script del tema. Si se moviera a `main.js`, el
salto a la sección ya habría ocurrido y se vería un tirón.

**Consecuencia asumida:** al volver con el botón «atrás» la página también
empieza arriba. Para una landing es coherente con la regla; si algún día
molesta, lo que hay que ablandar es el punto 2, no el 1.

Los clics **dentro** de la página no se ven afectados: el menú, el pie y los
botones siguen bajando a su sección con el scroll suave de siempre.

---

## Los tres ejes de la oferta (y por qué no se pisan)

El sitio ordena lo mismo de tres maneras distintas. Es deliberado: cada una
responde a una pregunta diferente, y borrar cualquiera de ellas deja un hueco.

| Sección | Ordena por | Pregunta que responde |
|---|---|---|
| `#areas` | **área del negocio** | «¿esto sirve para lo mío?» |
| `#soluciones` | capacidad técnica | «¿saben hacer lo que necesito?» |
| `#sectores` | industria | «¿entienden mi contexto?» |

`#areas` es la única de las tres que habla el vocabulario con el que llega el
visitante — compras, bodega, caja, asistencia — en vez del vocabulario del
proveedor. Por eso va arriba.

**Cinco de las nueve fichas llevan a Orion ERP, y está bien.** Ventas,
compras, inventario y obras son módulos del mismo sistema; cada una abre su
propio panel, con su propio texto y su propia captura de esa pantalla. Son más
puertas de entrada sin inventar productos, y de paso sostienen la promesa del
hero: todo en un solo lugar. Si algún día eso cambia, lo que hay que tocar es
el `href` de la ficha y el botón de su panel — nada más.

**Al cargar no hay ningún panel abierto**, a petición de Adrián: la sección se presenta como una cuadrícula limpia de nueve íconos y no como una ficha ya desplegada. A cambio se pierde la pista de que las fichas se abren, así que la bajada lo dice («Elige un área…») y el chip del ícono reacciona al cursor. Si algún día conviene volver a abrir una por defecto, basta quitar `hidden` de su `<article>` y poner `aria-expanded="true"` e `is-active` en su ficha, en las dos páginas.

**La apertura está animada a mano, no con una transición CSS.** No se puede transicionar hacia `height:auto`: hay que medir el alto real una vez pintado el panel, y eso obliga a pasar por `Element.animate()`. Tres detalles que no son opcionales:

- **Se animan también el relleno y los bordes.** Con `box-sizing:border-box`, un alto de 0 no esconde el `padding:1.5rem` ni el borde superior de 3px: quedaría una franja de unos 50px al cerrar.
- **`overflow:hidden` solo mientras dura el movimiento** (`.apanel.is-animando`). Dejarlo fijo recortaría el anillo de foco del botón del panel.
- **Al cambiar de área el panel nuevo arranca con el alto del anterior**, así el recuadro parece transformarse en lugar de cerrarse y volver a abrirse. El panel viejo se oculta de golpe en ese caso, no animado.

El contenido entra escalonado por CSS (`@keyframes apanelEntra`, 60ms entre elemento y elemento) y el chip de la ficha activa lanza un anillo hacia fuera (`@keyframes areaAnillo`), que es lo que ata visualmente la ficha con el panel. Todo ello se apaga con `prefers-reduced-motion`, por dos vías a propósito: el JS no anima el alto y el CSS anula los `@keyframes`.

**El panel abierto no se guarda en la URL.** El script del `<head>` limpia el
hash en cada carga para que la página siempre empiece en la cabecera (ver el
apartado anterior); escribir el panel en la URL iría contra eso.

**Orion Biometría no tiene capturas** — su ficha usa la maqueta CSS del
celular, no imágenes reales — así que su panel lleva la clase
`.apanel--noart` y va sin imagen, con el texto ocupando las dos columnas. El
día que haya una captura real, basta añadir el `<figure class="apanel__art">`
y quitar esa clase: no hay que tocar ni CSS ni JS.

**`.apanel[hidden] { display:none }` no es decorativo.** `.apanel` es
`display:grid`, que gana al `display:none` que el navegador aplica a `[hidden]`;
sin esa línea los nueve paneles se dibujan a la vez.

---

## El sitio es bilingüe: dos páginas, no un interruptor de JS

`index.html` (español, en la raíz) y `en/index.html` (inglés) son dos páginas
HTML **completas e independientes**, no una sola página con textos que
cambian por JavaScript. Se decidió así, no por accidente:

- **Enlaces compartibles correctos.** Si envías el enlace en español, la
  vista previa de WhatsApp/LinkedIn sale en español; si envías el de inglés,
  sale en inglés. Un interruptor sobre un único archivo no puede lograr eso:
  siempre sería la misma URL.
- **Sin destello de idioma incorrecto.** El HTML que llega al navegador ya
  está en el idioma correcto — no depende de que cargue JavaScript primero.

**Editar contenido implica tocar los dos archivos.** Si cambias un texto,
una cifra o una captura en `index.html`, revisa si `en/index.html` también
necesita el cambio (la traducción correspondiente, o la misma cifra si es un
dato verificado como 216/6/121).

El selector `ES | EN` de la barra de navegación es un `<a>` normal, sin
JavaScript: en `index.html` apunta a `en/index.html`, y en `en/index.html`
apunta de vuelta a `../index.html`. `assets/` no se duplica — ambas páginas
la comparten mediante `../assets/...` desde `en/`.

**`assets/main.js` no tiene texto en español ni en inglés.** Las leyendas de
las galerías (`#shots`, `#shots-contab`) se leen del atributo `data-cap` de
cada botón `role="tab"` en el HTML, no de una lista dentro del JS — así cada
idioma trae sus propias leyendas sin tocar el script. Si añades una pantalla
nueva a una galería, ponle su `data-cap` en las dos páginas.

---

## Qué editar

| Quiero cambiar… | Está en… |
|---|---|
| Las áreas de `#areas` (nombre, ícono, a qué proyecto llevan) | `index.html` **y** `en/index.html`, lista `.areas` — el `data-area` de la ficha debe coincidir con el id del panel (`a3` ↔ `apanel-a3`) |
| El texto y la captura de un panel de área | `index.html` **y** `en/index.html`, los `<article class="apanel">` — las viñetas se condensan de las `.feats` de la ficha, **no se inventan** |
| Añadir o quitar un área | Una `<li class="card area">` y su `<article class="apanel">` en las dos páginas. El CSS ya contempla el número impar: la última ficha ocupa la fila entera |
| Textos, títulos, bullets de cada producto | `index.html` **y** `en/index.html`, secciones `#producto-1` … `#producto-6` |
| El índice de productos (las tarjetas 01–06) | `index.html`, lista `.pindex` |
| Estado de un producto (En producción / Prototipo) | `index.html`, la píldora dentro de `.product__bar` |
| Las cifras de la banda de métricas | `index.html`, `.metrics__grid` — cambia el `data-count` **y** el texto visible |
| El año (copyright y órdenes de trabajo) | **No se toca:** se actualiza solo. Ver abajo |
| Las capturas del ERP | `assets/capturas/` — ver «Las capturas» más abajo |
| Las empresas del muro | `index.html`, lista `.clients` |
| Velocidad del realce del muro | `assets/main.js`, `initSpotlight()` → `var STEP = 2500` |
| Los logos de la pasarela | `index.html`, listas `.marquee__group` (**hay dos, cámbialas iguales**) |
| Velocidad de la pasarela | `assets/styles.css`, `.marquee__track` → `animation: … 46s …` |
| Correo, WhatsApp y ubicación | `index.html`, sección `#contacto` |
| El cuadro previo a WhatsApp (nombre, negocio, rubro, empleados) | `index.html` **y** `en/index.html`, `<dialog id="wa">` — el número y la plantilla del mensaje van en `data-wa-number` y `data-wa-template`; la lógica, en `initWhatsApp()` de `assets/main.js` |
| Colores de marca | `assets/styles.css`, bloque `:root` |
| Color de acento de cada producto | `assets/styles.css`, clases `.acc-erp`, `.acc-bio`, `.acc-fin`, `.acc-doc`, `.acc-legal` |
| Tema por defecto | El script en el `<head>` de `index.html` |
| Las preguntas de «¿Reconoces alguno de estos problemas?» | `index.html`, sección `#problemas`, lista `.problems` |
| Las cuatro tarjetas de servicio | `index.html`, sección `#soluciones` — reutiliza `.sectors`/`.sector`, no tiene CSS propio |
| Los testimonios (hoy son de ejemplo) | `index.html`, sección `#casos` — **lee el aviso antes de tocarlo** |
| La comilla decorativa de cada testimonio | El signo va en el HTML (`.quote__mark`, `«` en español y `“` en inglés); tamaño y opacidad en `.quote__mark` del CSS |
| Los cuatro pilares de cloud | `index.html`, lista `.pillars` dentro de `#infraestructura` |
| Preguntas frecuentes | `index.html`, sección `#faq` |
| El aviso de privacidad | `index.html`, `<dialog id="privacidad">` |
| Activar analítica de visitas | `assets/main.js`, `var CF_TOKEN` — ver abajo |

Los colores están declarados una sola vez como variables CSS. Cambiar
`--p-600` cambia la marca en toda la página.

**Ojo con la pasarela de logos:** la lista de plataformas está escrita **dos veces**
en el HTML (la segunda copia lleva `aria-hidden="true"`). Es lo que hace que el
bucle no dé un salto al reiniciarse. Si añades o quitas un logo, hazlo en las dos
listas o el giro quedará descuadrado.

---

## Las capturas del ERP

La ficha de Orion ERP muestra trece imágenes: ocho pantallas reales del sistema
(sacadas del video `DEMO ORION-ERP.mov`) y cinco fotografías de una obra en
ejecución. **El video no se publica**: pesaba 91 MB, más de ochenta veces el
sitio entero. Está guardado en `Documents/DEMO ORION-ERP.mov`, fuera de esta
carpeta, como copia maestra.

Cada captura pasó por tres pasos antes de entrar aquí:

1. **Recorte del cromo del navegador**, que mostraba «Not Secure» y la IP interna
   del servidor (`100.101.109.81`).
2. **Mosaico sobre los datos identificables**: el bloque de usuario conectado
   (nombre y `rllerena@citellsa.com`, que salía en todos los fotogramas), los
   nombres de personas que aparecían como solicitante o creador, y el nombre de
   la empresa cliente. Se usó mosaico y no desenfoque porque destruye la
   información de verdad en lugar de solo disimularla.
3. **Tres tamaños por pantalla**: `nombre.jpg` (1440 px, para el visor),
   `nombre-mini.jpg` (760 px, la imagen destacada) y `nombre-t.jpg` (260 px,
   la tira de miniaturas). Las ocho pantallas suman unos 890 KB.

**Si cambias una captura**, revisa que no reaparezcan esos datos: el video
original los tiene en todos los fotogramas.

**Las cinco fotos de obra** (`obra-estructura`, `obra-montaje`, `obra-losa`,
`obra-aerea`, `obra-armado`) son distintas: no son interfaz del sistema, así que
no llevan mosaico —fue decisión explícita de Adrián no difuminar a las personas
que aparecen—. Las que no traían el formato apaisado se recortaron al centro con
el mismo marco 1440:760 de las capturas de software solo para la miniatura
destacada y la tira, así la rejilla no cambia de tamaño al pasar de una pantalla
a una foto. El visor grande muestra la foto completa, sin ese recorte. Los
originales (2-3 MB cada uno) están en `Documents/fotos-obra-originales/`, fuera
de esta carpeta.

`obra-aerea` y `obra-armado` son tomas de dron, añadidas después. Al ser
aéreas no hay rostros reconocibles ni matrículas legibles al tamaño publicado.
**Comprimen mucho peor que el resto** —hierba, grava y varilla son puro
detalle fino—, así que van a 1200 px y calidad 42 en vez de 1440: a la calidad
del resto pesaban más de 500 KB cada una, el doble que cualquier otra foto del
sitio. Si añades más tomas de dron, revisa el peso antes de darlas por buenas.

## Las capturas de Contabilízate

Mismo tratamiento, mismo componente (`.shots` / `.shots__strip` / visor),
para la ficha de Contabilízate: ocho pantallas reales — inicio de sesión,
panel de control, registro de ingresos, tipo de egreso, registro de egresos,
categorías de gasto, suscripciones IA y verificación en dos pasos — sacadas
de `DEMO CONTABILIZATE.mov`, guardado fuera de esta carpeta en
`Documents/DEMO CONTABILIZATE.mov`.

A diferencia del ERP, esta app es de **finanzas personales**, así que el
video usa la cuenta real de Adrián, no una base de pruebas. Dos zonas se
trataron antes de publicar:

1. **El nombre de usuario del login**, en texto claro — tapado con el mismo
   mosaico destructivo del ERP.
2. **La barra de captura de pantalla nativa de macOS**, que quedó visible en
   el último fotograma del video. A diferencia del cromo del navegador del
   ERP (que se recortaba), aquí se rellenó con el color real del fondo de la
   app: como es un fondo oscuro liso, un mosaico se habría visto como un
   parche, mientras que el relleno sólido se integra sin dejar rastro.

El recordatorio de pagos y las categorías de gasto que aparecen en pantalla
("Maestría", "Claude Code", "Mami", montos de ejemplo) **no se tocaron**: no
identifican a nadie más que a Adrián, y así se decidió con él.

**Diseño de la tira**: la ficha de Contabilízate usa el layout compacto del
sitio (`.product--compact`), con una columna de arte bastante más angosta que
la del ERP. Con las 4 columnas estándar cada miniatura habría quedado casi
ilegible, así que `.product--compact .shots__strip` la reduce a 2 columnas.

Las ocho pantallas suman unos 530 KB (tres tamaños cada una, igual que el ERP).

## Las capturas de Orion Facturación

Dos pantallas del formulario «Crear proforma», sacadas de `1.png` y `2.png`.
Los originales están en `Documents/proformas-originales/`, fuera de esta carpeta:
pesaban 3,3 MB entre las dos, más que todo el resto del sitio junto.

**Aquí no hizo falta redactar nada**, y conviene dejar dicho por qué, para que
nadie lo lea como un descuido frente al cuidado que se puso con el ERP y
Contabilízate:

- Los campos de cliente están **vacíos**: lo que se ve son marcadores de posición
  («Nombre del cliente», «RUC del cliente»), no datos de nadie.
- El `RUC: 0999999999001` del encabezado es de relleno.
- El teléfono y el correo son los **de Qubisoft**, ya publicados en la sección de
  contacto de este mismo sitio.

**El recorte no es cosmético.** Las dos capturas eran dos posiciones de scroll de
la *misma* pantalla, con ~40 % de contenido repetido: publicadas tal cual, la tira
habría mostrado dos miniaturas casi idénticas. Se recortaron para que sean
**contiguas** — la primera termina en la fila IVA/Dirección y la segunda arranca
justo en ÍTEMS — de modo que juntas cubren el formulario completo sin repetir
nada. Los bordes de la tarjeta se detectaron por barrido de píxeles, no a ojo:
`x 552→2471` en las dos, con un desfase de 819 px entre ellas.

Ambas se exportaron con la **misma relación de aspecto** (1920×1175 → 1,634), que
es condición para que la fila de la tira quede pareja. Salen algo más altas que
las del ERP y Contabilízate (1,895), pero como cada galería vive en su propia
ficha, no se comparan lado a lado. Las dos pantallas suman unos 180 KB.

**Falta la captura del documento generado.** Las dos actuales muestran el
formulario *vacío* (`$0.00` en subtotal, IVA y total) y ninguna enseña el PDF que
sale al final — que es justo lo que prometen las viñetas de la ficha («importes
alineados, tipografía contable y paginación automática»). Cuando la tengas, se
añade como tercera miniatura sin tocar CSS ni JS: basta un `<li>` más con su
`data-cap` en los dos idiomas.

## Las capturas de Legal & Cotidiano

Diez pantallas reales de la plataforma de asesoría legal, tomadas como capturas
sueltas (no de un video). Los originales PNG, de unos 3000 px de ancho, están en
`Documents/Legal y Cotidiano App/Capturas Legal y Cotidiano/`, fuera de esta
carpeta. Mismo tratamiento que el ERP y Contabilízate: tres tamaños por pantalla
(`legal-*.jpg` 1440 px, `-mini` 760 px, `-t` 260 px), todas recortadas al mismo
marco 1440:760 para que la tira quede pareja. Las diez suman unos 830 KB.

**Aquí no hay mosaico, y no es un descuido.** Los nombres de clientes y abogados
que se ven («Sofía Herrera Montalvo», «Mariana Cevallos Andrade»…) y sus correos
`@yopmail.com` son **datos de demostración** sembrados en la base de pruebas, no
personas reales — así lo confirmó Adrián. Por eso la nota bajo la galería dice
«datos de demostración». Si algún día se reemplazan por capturas con usuarios
reales, hay que tapar nombres y correos como en el ERP.

**Un solo retoque:** en «Nueva consulta» el tooltip del navegador («Reload this
page») había quedado encima del logo. Se reemplazó esa esquina con la misma zona
de la captura de «Mi agenda» (mismo menú lateral de cliente, desplazada 2 px,
alineada por píxel), así que no queda rastro.

**El orden de la tira no es el de las capturas.** Arranca con la página pública,
seguida del inicio de sesión y de la nueva consulta del cliente. Después vienen
el resto: panel de consultas, el caso y sus notificaciones, conversación,
agenda del cliente, suscripción del abogado, gestión de abogados y suscripciones
de la plataforma.

La ficha usa el formato ancho, como el ERP, y no el compacto: con diez pantallas
la tira de dos columnas de `.product--compact` habría quedado de cinco filas.

## `initShots()` ahora soporta varias galerías

En `assets/main.js`, la función dejó de estar atada a un único `#shots` /
`#viewer`. Ahora `initGaleria(containerId)` puede llamarse una vez por
producto — hoy hay cuatro, `shots` (ERP), `shots-contab` (Contabilízate),
`shots-fact` (Orion Facturación) y `shots-legal` (Legal & Cotidiano) — y todas comparten el mismo
`<dialog id="viewer">`. Si añades una galería a otro producto:

1. Duplica el bloque `<figure class="shots" id="shots-...">` del HTML con un
   id nuevo y sus propias imágenes en `assets/capturas/`, con `data-cap="..."`
   en cada botón de la tira (la leyenda completa que se ve arriba y en el
   visor). Hazlo en `index.html` y en `en/index.html`, cada una con su idioma.
2. Añade una llamada más a `initGaleria('shots-...')` dentro de `initShots()`
   — sin lista de pantallas: `initGaleria` la arma sola leyendo la tira del
   HTML (`data-cap` de cada botón y la ruta de cada miniatura).

No hace falta tocar el `<dialog>` ni sus controles: son compartidos. Y no
hace falta tocar el JS por idioma: las rutas de imagen se calculan a partir
del `src` ya resuelto de cada miniatura (funciona igual desde la raíz que
desde `en/`), y las leyendas salen del `data-cap` de cada página.

## Por qué no hay banner de cookies

Porque el sitio **no usa cookies**. Comprobado sobre el código: cero llamadas a
`document.cookie`, y lo único que se guarda en el navegador es
`localStorage['qubisoft_theme']` — tu preferencia de tema claro/oscuro, que no
identifica a nadie y no sale del equipo del visitante.

El contador de visitas del pie **no cambia esto**: incrementa un entero en el
servidor y no guarda nada en el navegador ni registra la IP de nadie. Por eso
la frase del pie («no rastrea a sus visitantes») sigue siendo literal.

Ese aviso de «Aceptar todo / Rechazar todo» que se ve en tantas páginas es una
**obligación legal que se dispara al rastrear**, no un sello de profesionalismo.
Aparece porque esos sitios cargan Google Analytics, píxeles publicitarios o
contenido personalizado. Aquí no hay nada de eso, así que no hay nada que
consentir. Un banner decorativo que no controla nada sería, además,
consentimiento inválido bajo la LOPDP ecuatoriana.

En su lugar hay un **aviso de privacidad honesto**, enlazado desde el pie: dice
qué se guarda, qué mide la analítica y qué no se hace. Para una empresa de
software eso vende mejor que la ventana que todo el mundo cierra con fastidio.

## Activar la analítica de visitas

El sitio trae lista la integración con **Cloudflare Web Analytics**: gratuita,
sin cookies, sin `localStorage` y sin huella digital del visitante — por eso no
obliga a pedir consentimiento. Está **apagada** hasta que pongas el token.

Para encenderla:

1. Entra a [dash.cloudflare.com](https://dash.cloudflare.com) y crea una cuenta
   gratuita si no la tienes.
2. Ve a **Analytics & Logs → Web Analytics** y pulsa **Add a site**.
3. Pon el dominio del sitio (`xavieradriaan.github.io`).
4. Copia el token que aparece en el fragmento que te muestra.
5. Pégalo en `assets/main.js`, en la constante del principio del bloque de
   analítica:

```js
var CF_TOKEN = 'aquí-va-tu-token';
```

6. `git add . && git commit -m "Activar analítica" && git push` — GitHub Pages
   reconstruye solo en 1-2 minutos.

**Mientras el token esté vacío**, el beacon no se inyecta y el sitio conserva su
propiedad de **cero peticiones externas**: verificado interceptando el tráfico
real del navegador, no solo leyendo el código. Abierto sin conexión (el ZIP por
correo) tampoco intenta contactar a nadie.

Lo que verás en el panel: visitas, visitantes únicos, países, páginas más vistas
y de dónde llegan. Nada que permita identificar a una persona concreta.

## El año se actualiza solo

No hay que tocarlo en enero. Cualquier elemento marcado con `data-year` en el
HTML se rellena con el año en curso al abrir la página:

- El aviso de copyright del pie.
- Los números de documento de la maqueta del hero (`#2026-00184`), que de otro
  modo quedarían anclados a un año viejo y harían ver la demo desactualizada.

Si añades otro lugar donde deba aparecer el año, basta con envolverlo así:

```html
© <span data-year>2026</span> Qubisoft
```

El año escrito dentro del `<span>` es solo un respaldo por si el JavaScript no
llega a ejecutarse; en condiciones normales se reemplaza antes de que la página
termine de cargar.

## De dónde salen las cifras de la banda

Si un cliente pregunta, conviene tener con qué responder. Las tres no salen del
mismo sitio, así que aquí queda anotado de dónde viene cada una:

| Cifra | Qué cuenta | De dónde sale |
|---|---|---|
| **112** | Proyectos de software trabajados | Historial de trabajo de Adrián, en **otro repositorio** — no en las seis apps de este sitio |
| **46** | Clientes | Empresas facturadas directamente por Adrián |
| **121** | Signals de Django que automatizan avisos | Contado sobre el código del ERP: 38 compras · 36 proyectos · 22 inventario · 18 ventas · 7 core |

Las dos primeras **no se pueden verificar desde este repositorio**: dependen del
historial y la facturación de Adrián. La tercera sí, y por eso lleva desglose.

Cifras contadas sobre el código de las cuatro primeras apps (antes de Legal & Cotidiano), por si alguna vez quieres
volver a una de ellas: **216** componentes de interfaz (174 ERP · 22 Biometría ·
19 Contabilízate · 1 Facturación), **6** módulos del ERP encadenados en un flujo,
**145** endpoints de API, **54** pantallas de usuario, **40** modelos de datos.

**Ojo con los «46 Clientes».** El muro de empresas dice a propósito *«participamos
como parte del equipo de desarrollo»*, que es otra cosa: son dos conjuntos
distintos (las 9 del muro son proyectos en equipo; los 46 son facturación propia).
Si algún día unificas los dos mensajes, revísalos juntos para que no se
contradigan.

Al editarlas hay que cambiar **dos cosas**, y en **los dos idiomas**
(`index.html` y `en/index.html`): el atributo `data-count` (el destino del conteo
animado) y el texto que se ve. Si solo cambias uno, la cifra salta al valor viejo
al terminar la animación.

## Contador de visitas

En el pie se muestra un contador público de visitas. A diferencia de las cifras
de la banda, esta sube sola.

### ⚑ Con cuánto se empezó — la cifra que no hay que olvidar

> **Línea base: 1171 visitas.** Arrancó el **15 de agosto de 2026**.
>
> Son las visitas que el sitio ya acumulaba (medidas con Cloudflare Web
> Analytics) *antes* de que existiera este contador. El servidor guarda **solo
> las visitas contadas desde esa fecha**; lo que se muestra al público es
> `1171 + contadas`, así que el primer visitante real vio **1172**.

La constante vive en `server.js` (`var BASELINE = 1171`) con el mismo aviso. Si
algún día se pierde el Volume, el número reinicia desde 1171 — nunca desde 0.
Para saber cuántas visitas reales lleva de verdad, resta 1171 a lo que muestre
el pie.

### Cómo funciona

- **Cuenta cada carga de página.** Recargar con F5 suma. Es deliberado, se
  eligió lo simple.
- **El endpoint es `POST`, no `GET`,** a propósito: los rastreadores, los
  prefetchers y las vistas previas de enlaces hacen GET. Si fuera GET, el
  número subiría solo cada vez que Google indexara el sitio o alguien pegara el
  enlace en WhatsApp.
- **No guarda nada del visitante:** ni IP, ni navegador, ni nada en el
  navegador. Es un entero y ya. Por eso sigue siendo cierto lo que dicen el pie
  y el aviso de privacidad.
- **Si el servidor no responde, la línea no aparece.** Nace con `hidden` y solo
  se descubre al recibir la cifra. Por eso el ZIP enviado por correo se ve
  limpio en vez de mostrar un contador roto.

Si algún día el número parece inverosímil, pasar a «visita única por día» se
hace entero dentro de `server.js`, sin tocar el HTML ni el aviso de privacidad.

### El despliegue necesita el Volume

El sitio se sirve con `server.js` (Node + express). En Railway hace falta un
**Volume montado en `/data`**, que es donde se guarda `views.json`.

**Sin el Volume el sitio funciona igual**, pero el conteo se reinicia a 1171 en
cada despliegue. Para comprobarlo, mira los registros al arrancar: si algo va
mal lo dice en la primera línea (`No se puede escribir en /data…`).

En local se usa otra carpeta para no tener que crear `/data` en la raíz del
disco:

```bash
npm install
DATA_DIR=./.data npm start     # http://localhost:3000
```

`node_modules/` y `.data/` están en `.gitignore`.

---

## Antes de enviárselo a un cliente

Tres cosas que conviene revisar:

1. **Datos de contacto.** El correo `info.qubisoft@gmail.com` y el teléfono
   `+593 99 489 4984` se tomaron del membrete de Orion Facturación.
   Confirma que siguen siendo los correctos.

2. **Los logotipos del muro de empresas.** El rótulo dice *«Empresas donde hemos
   implementado sistemas»* y el subtítulo aclara que se participó **como parte
   del equipo de desarrollo** — no como contratista directo. Es la redacción
   que corresponde a la relación real; no la cambies por «Clientes» salvo que
   efectivamente hayas facturado tú a esa empresa.

   Aparte de eso: aunque la experiencia sea cierta, varias de estas
   organizaciones —Banco Bolivariano y Arca Continental sobre todo— exigen
   **autorización escrita** para que un tercero use su logotipo con fines
   comerciales. Conviene pedirla antes de publicar el sitio en un dominio
   público. Para enviarlo por correo a un prospecto concreto el riesgo es
   mucho menor, pero existe.

   CITELL S.A. aparece nombrado tanto en el muro como en el caso destacado.
   Si prefieres volver a anonimizarlo, hay que cambiarlo en los dos sitios:
   el `<h2>` de `#caso` y la celda `.client--citell`.

3. **⚑ Lo que la sección «Soluciones» promete y todavía no tiene caso que
   enseñar.** Las cuatro tarjetas de `#soluciones` anuncian capacidades de
   servicio, no funciones de las cinco apps. Adrián confirmó que puede
   respaldarlas, pero **el portafolio publicado en este sitio es todo web**, así
   que hoy no hay nada que mostrar en pantalla para:

   | Afirmación en el sitio | Qué falta |
   |---|---|
   | Aplicaciones móviles | Orion Shop es una PWA móvil (capturas en `#producto-6`), pero sigue sin haber una app nativa ni un caso. Sin caso destacado. |
   | Kubernetes, CI/CD, monitoreo | Docker sí está verificado; de lo demás no hay rastro en el repositorio. |

   «Pasarelas de pago» salió de esta tabla: Legal & Cotidiano cobra con la
   pasarela **Nuvei** (pagos por consulta, suscripciones y webhooks), y la
   ficha 05 lo muestra.

   No es que sean falsas: es que **si un prospecto las pide en la primera
   reunión, hay que poder enseñarlas**. En cuanto haya un proyecto que las
   demuestre, añádelo a `#productos` y borra esta tabla. Si alguna resulta que
   no se sostiene, quita esa tarjeta antes de publicar el sitio en un dominio
   público.

   Aparte de eso, el texto sigue evitando insinuar cosas que las apps todavía
   no hacen: facturación electrónica, OCR, inteligencia artificial, detección de
   vida (*liveness*) en el reconocimiento facial o integración con nómina. Si
   añades funciones al copy, verifica antes que existan de verdad.

4. **⚑ Los testimonios de «Casos de éxito» son texto de ejemplo.** Los tres de
   `#casos` los redactamos como muestra de la forma que debe tener la sección
   (situación anterior → resultado medible): **no son declaraciones reales de
   ningún cliente**. Por eso la atribución es genérica y no nombra a ninguna
   empresa — poner palabras inventadas en boca de CITELL S.A. o de cualquiera
   del muro de logotipos sería fabricar un respaldo comercial falso de un
   negocio real.

   Hay un comentario de aviso en el HTML de los dos idiomas y una nota visible
   al pie de la sección. **Reemplázalos antes de publicar en un dominio
   público**, y pide autorización por escrito para usar nombre, cargo y empresa.

   **No hay retratos en estas tarjetas, y es a propósito.** Las únicas fotos de
   personas del repositorio son las tres de obra, que muestran trabajadores
   reales e identificables; y el sitio no hace ninguna petición externa, así que
   un retrato de banco de imágenes rompería eso y añadiría un problema de
   licencia. Lo que hay es una comilla tipográfica de gran tamaño como marca de
   agua (`.quote__mark`).

   Hubo antes una silueta de persona y se descartó: esa figura de cabeza y
   hombros es el glifo universal de «foto no disponible», así que en vez de dar
   calidez hacía pensar que la tarjeta no había conseguido cargar la imagen. Si
   algún día se añaden fotos reales de clientes, hará falta su autorización
   por escrito y habrá que incorporarlas al repositorio, no enlazarlas.

5. **La pasarela de plataformas dice «compatible», no «tenemos experiencia».**
   El titular es *«Desplegamos donde tú ya estés»* y el argumento es la
   portabilidad: el stack va en contenedores, así que corre en cualquiera de las
   doce. Debajo, una línea aclara en cuáles hay sistemas tuyos corriendo hoy:
   **AWS** (Orion ERP), **DigitalOcean** (Orion Biometría) y **Railway**
   (Contabilízate) — las tres verificadas en el código. Si algún día despliegas
   en Azure, GCP u Oracle, súmalas a esa línea. Mientras tanto, no la toques:
   afirmar experiencia que no tienes se cae en la primera reunión técnica.

6. **Orion Facturación dice «En producción»**, aunque
   `facturas/backend/config/settings.py` sigue con `DEBUG = True`,
   `SECRET_KEY` de desarrollo, SQLite y la API sin autenticación. Adrián
   confirmó dejarlo así por ahora; existe la clase `.pill--proto` en
   `styles.css` para volver a «Prototipo funcional» (ambos idiomas) el día
   que se decida endurecer el backend antes de esa etiqueta.

7. **Editar contenido en dos páginas.** Cualquier cambio de texto, cifra o
   captura debe revisarse tanto en `index.html` como en `en/index.html` — no
   hay una fuente única que las genere a las dos.

---

## Publicarlo en internet

Hoy está en **Railway** (`qubisoftec-production.up.railway.app`), que ejecuta
`server.js` con `npm start` y necesita el Volume en `/data` — ver
[Contador de visitas](#contador-de-visitas).

Si algún día quieres moverlo, ten presente que **el contador de visitas
necesita un servidor Node con almacenamiento persistente**. Las alternativas
de solo-estáticos (Netlify Drop, GitHub Pages, FTP) siguen sirviendo el sitio
perfectamente, pero la línea de visitas del pie no aparecerá: el resto se ve
idéntico.

Si compras un dominio (por ejemplo `qubisoft.com`), Railway permite conectarlo
con certificado HTTPS incluido.

---

## Notas técnicas

- **Peso total ≈ 5,6 MB**, casi todo en `assets/capturas/` (5,1 MB): 3,2 MB de
  pantallas del ERP, 1,3 MB de las cinco fotos de obra, 545 KB de Contabilízate
  y 176 KB de Facturación. El resto son 203 KB de fuentes y 350 KB de HTML, CSS,
  JS, iconos y los nueve logotipos del muro.

  Medido con el desglose real, no a ojo. Nótese que **el navegador no descarga
  esos 5,6 MB de golpe**: las capturas llevan `loading="lazy"` y solo bajan las
  miniaturas hasta que alguien abre el visor. Aun así, las pantallas del ERP son
  con diferencia lo más pesado del sitio y son el primer sitio donde mirar si
  algún día hay que adelgazarlo.
- **Los logotipos del muro son máscaras, no imágenes.** Cada uno se guardó como
  un PNG que solo lleva canal alfa, incrustado en `styles.css` como `data:` URI.
  El CSS lo usa con `mask-image` y lo rellena con `currentColor`, así que la
  silueta toma el color del sitio y cambia sola entre tema claro y oscuro. Si
  añades una empresa, hay que generar su máscara igual: recortar el fondo,
  dejar solo el alfa y escalarla a un área de tinta parecida a las demás para
  que ninguna pese ópticamente más que el resto.
- **Cero peticiones externas.** Las fuentes están dentro de la carpeta y todos
  los iconos —incluidos los logos de AWS, Azure, Docker y compañía— van
  incrustados como SVG dentro del propio `index.html`. Nada se carga desde un
  CDN, así que la página no depende de terceros ni filtra visitas a otros
  servicios. Los logos provienen de la colección Simple Icons (CC0); las marcas
  siguen siendo de sus titulares y por eso el aviso al pie de la pasarela.
- **Ningún formulario envía datos a un servidor.** El sitio es estático y no
  procesa envíos: el correo usa `mailto:` y el número usa `wa.me`. Antes de
  abrir WhatsApp aparece un cuadro breve que pide nombre, negocio, rubro,
  número de empleados y un detalle opcional, pero **no es un formulario de servidor**: solo redacta el
  mensaje en el propio navegador del visitante y salta a `wa.me` con el texto ya
  escrito. Los campos de nombre y negocio pasan a mayúsculas al escribir
  (`data-uppercase`), y se normalizan otra vez al enviar por si el navegador
  autocompletó sin avisar. Nada se almacena en ninguna parte, y el botón del
  número funciona
  igual sin JavaScript (va directo a WhatsApp). Si algún día quieres un
  formulario que llegue a tu correo, Netlify Forms o Formspree lo resuelven sin
  cambiar de stack.
- **Accesibilidad.** Contraste AA en ambos temas, navegación por teclado, enlace
  para saltar al contenido y respeto por `prefers-reduced-motion`.
- **Qué es captura real y qué es maqueta.** Conviene no confundirlas:
  - **Capturas reales** (imágenes `.jpg`): las galerías de Orion ERP,
    Contabilízate y Orion Facturación, dentro de `<figure class="shots">`. Son
    los sistemas de verdad y por eso llevan el nombre del producto en el rótulo.
    Las dos primeras van redactadas con mosaico; la de Facturación no lo
    necesitó (ver su sección más arriba).
  - **Maquetas** (HTML y CSS, datos inventados, `aria-hidden="true"`): ya solo
    quedan dos, la del hero y el teléfono de Orion Biometría. La del hero es
    **deliberadamente genérica** —dice «Tu software · Panel principal», no el
    nombre de ningún producto— para que el visitante se imagine su propia
    operación. Si le pones el nombre de un producto real, vuelve la
    contradicción de enseñar un panel inventado arriba y el verdadero abajo.
- **Las columnas de las fichas compactas.** `.product--compact` da al texto la
  columna ancha y al arte la angosta (`1.35fr .65fr`). Pero `--flip` invierte el
  *orden* de las columnas, no las proporciones, así que una ficha con las dos
  clases se quedaba con el arte en la columna ancha y el texto apretujado. Por
  eso existe `.product--compact.product--flip { grid-template-columns:.65fr 1.35fr }`.
  Hoy solo la usa Orion Facturación; si marcas otra ficha con ambas clases, ya
  está resuelto.

---

## Orion Shop (`#producto-6`)

Punto de venta para tiendas de barrio. Las cinco capturas (`shop-*.jpg`, tres
tamaños cada una como el resto) son de un celular, por eso su galería es
vertical (`.shots--phone`, ver `assets/styles.css`). Se recortaron la hora y la
reproducción de música del celular y la barra del navegador, que mostraba la
dirección del túnel de pruebas. Lo que dice la ficha sale del README del
proyecto (`~/Documents/Orion-Shop`); la facturación electrónica del SRI y el
control de stock son «Fase 2» allí y por eso **no** se mencionan en el sitio.
