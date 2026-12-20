# PádelComunidad 2.0 · Plantilla de partida

Proyecto integrador de **Diseño de Interfaces Web (0615) · 2.º DAW**.
Todo el alumnado parte de esta plantilla, use o no Figma.

## Puesta en marcha (2 minutos)

Requisitos: **Node.js 12.22 o superior** y **VS Code**. Compruébalo con `node -v` y `npm -v`.

Las dependencias (Sass y Stylelint) ya vienen dentro de la carpeta `node_modules`: **no hace falta ejecutar `npm install`** ni tener conexión a internet.

```bash
npm run dev        # compila scss/ → css/estilos.css y vigila cambios
```

Abre `guia.html` con **Live Preview** (clic derecho → *Show Preview*) o con tu navegador.
Al abrir la carpeta, VS Code te propondrá las extensiones recomendadas: acéptalas.

| Script | Qué hace |
| --- | --- |
| `npm run dev` | Compila en modo vigilancia mientras trabajas |
| `npm run build` | Compila una vez |
| `npm run lint` | Revisa el SCSS con las reglas del proyecto |
| `npm run check` | `build` + `lint`. **Debe terminar sin errores antes de cada commit** |

## Estructura

```text
scss/
├── main.scss          Hoja maestra: solo @use, en orden
├── _capas.scss        Orden de la cascada con @layer
├── abstracts/         No genera CSS: tokens, funciones, mixins, verificador de contraste
│   └── _tokens.scss   ← ÚNICA fuente de verdad del diseño. Empiezas aquí.
├── tokens/            Convierte los tokens Sass en Custom Properties (:root) y gestiona el tema
├── base/              Reset y estilos de etiquetas HTML (sin clases)
├── layout/            Estructura de página (contenedor, rejillas)
├── components/        Bloques BEM: botón (resuelto), turno (por hacer), guía
└── utilities/         Clases de utilidad; única capa donde se permite !important
css/estilos.css        Hoja compilada: la única que enlazan los HTML. No la edites a mano.
guia.html              Guía de estilo viva
docs/                  Ficha de caso, decisiones de diseño, registro de licencias
```

## Reglas que comprueba la plantilla

- **Contraste**: Sass detiene la compilación si un par de `$pares-contraste` no llega al mínimo, en tema claro u oscuro.
- **Stylelint**: hexadecimales solo en `_tokens.scss`, especificidad máxima (0,2,0), nada de IDs ni `!important`, BEM, anidado ≤ 3, prohibido `@import`.

## Ruta A · Vengo de Figma

1. En Figma, abre el panel de **Variables** (*Local variables*).
2. Copia cada color a `$primitivos` y cada alias a `$tema` en `scss/abstracts/_tokens.scss`.
3. Copia tamaños de texto, espaciados y radios **en px**: la plantilla los convierte a rem.
4. No copies código de plugins de Figma: genera posiciones absolutas y medidas fijas.

## Commits

Un commit al final de cada sesión: `S01: tokens de color del caso 07`.

## Comprobación  360 X 740

No se detectó desplazamiento horizontal en las páginas revisadas.

## Fase 3 · Mediciones del main

Se midió el porcentaje del viewport ocupado por el rectángulo del elemento `<main>`. Las capturas están guardadas en `docs/medidas/`.

| Página | 390 × 844 | 768 × 1024 | 1440 × 900 |
| --- | ---: | ---: | ---: |
| Listado (`index.html`) | 84,7 % | 71,1 % | 76,3 % |
| Formulario (`crear-rutina.html`) | 84,7 % | 82,6 % | 78,1 % |

**Nota:** La barra de navegación inferior es fija y queda fuera del `<main>`. En móvil, `padding-block-end: var(--altura-menu)` reserva espacio para que la barra no tape el contenido. El porcentaje mide el rectángulo del `<main>` y no resta el área ocupada por la barra.

### Fase 4 · Nueva medición tras añadir el selector de tema

| Página | 390 × 844 |
| --- | ---: |
| Listado (`index.html`) | 77,6 % |
| Formulario (`crear-rutina.html`) | 77,6 % |

La medición corresponde a la parte del rectángulo de `<main>` que
coincide con la ventana, al inicio de la página. No descuenta posibles
zonas cubiertas por elementos fijos.

## Fase 4 · Conflicto de cascada n.º 2

### Especificidad de los selectores

Para ocultar el aviso cuando no se elige ningún servicio, comparo
estos dos selectores equivalentes:

1. Sin `:where()`:

   `.crear-rutina__formulario:has([name="servicio"][value="ninguno"]:checked) .aviso`

   - `.crear-rutina__formulario`: (0,1,0)
   - `[name="servicio"]`: (0,1,0)
   - `[value="ninguno"]`: (0,1,0)
   - `:checked`: (0,1,0)
   - `.aviso`: (0,1,0)
   - **Total: (0,5,0)**

2. Con `:where()`:

   `.crear-rutina__formulario:has(:where([name="servicio"][value="ninguno"]:checked)) .aviso`

   - `.crear-rutina__formulario`: (0,1,0)
   - El contenido de `:where()`: (0,0,0)
   - `.aviso`: (0,1,0)
   - **Total: (0,2,0)**

Stylelint rechazaría el primer selector porque supera el máximo
permitido de (0,2,0). Con `:where()`, la condición no añade
especificidad y el selector cumple el límite.

### Experimento con las capas

Moví temporalmente la regla que oculta el aviso a la capa `layout`.
Con la opción «Ninguno» seleccionada, se enfrentaban estas reglas:

| Selector | Especificidad | Capa | Declaración |
| --- | --- | --- | --- |
| `.crear-rutina__formulario:has(:where([name="servicio"][value="ninguno"]:checked)) .aviso` | (0,2,0) | `layout` | `display: none` |
| `.aviso` | (0,1,0) | `components` | `display: grid` |

El aviso permaneció visible porque `components` tiene prioridad sobre
`layout` en el orden de capas. La capa se tiene en cuenta antes que la
especificidad.

Después devolví la regla a `components`. Así, al estar ambas reglas
en la misma capa, gana la más específica y el aviso se oculta cuando
se selecciona «Ninguno».

### Experimento con el orden

Moví temporalmente el bucle `@each` antes de la regla que oculta todos
los importes. Al elegir un servicio, el aviso aparecía sin importe.

Las reglas estaban en la misma capa y tenían la misma especificidad
(0,2,0), por lo que ganó la última: `display: none`. Al devolver el
bucle después de esa regla, volvió a mostrarse el importe seleccionado.

## Fase 4 · Conflicto de cascada n.º 3: impresión y tema oscuro

Al seleccionar el tema oscuro y abrir la vista de impresión,
se enfrentan estas reglas:

| Selector | Especificidad | Capa | Declaración |
| --- | --- | --- | --- |
| `:where(:root:has([name="tema"][value="oscuro"]:checked))` | (0,0,0) | `tokens` | `color-scheme: dark` |
| `:root` | (0,1,0) | `impresion` | `color-scheme: light` |

Gana la regla de la capa `impresion` porque esta capa está declarada
después de `tokens`. La prioridad de las capas se decide antes de
comparar la especificidad.

Además, la hoja de impresión redefine los tokens de color para usar
negro sobre blanco. Así, el documento se imprime igual aunque esté
seleccionado el tema oscuro.

## Fase 4 · Propiedades en línea para el progreso

En las tarjetas de Mis rutinas se utiliza `style="--progreso: 75%"`
para pasar un dato que cambia entre rutinas. El aspecto de la barra
se define en el componente Sass, no en el HTML.

La guía también utiliza propiedades en línea para sus muestras de
color. En ambos casos se pasa un valor mediante una propiedad
personalizada.

Escribir directamente `style="width: 75%; background: ..."` mezclaría
el contenido con la presentación y haría más difícil mantener los
estilos de forma uniforme.
