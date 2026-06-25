# Prompt para Cursor — Landing "Cúspides" (Hero · Nosotros · Preparación)

Copiá todo lo que está debajo de la línea y pegalo en Cursor.

---

## Contexto del proyecto

Quiero que generes el código de las **3 primeras secciones** de una landing page llamada **Cúspides** (escuela de montañismo, base en Patagonia). Entregame **3 archivos separados**: `index.html`, `styles.css` y `script.js`. Código **vanilla** (sin frameworks), limpio, comentado y **responsive**.

El diseño de referencia está hecho sobre un artboard de **1440px de ancho**, y cada sección mide **1145px de alto** en ese ancho. Tratá ese tamaño como el "diseño base" y escalá de forma fluida hacia abajo (mobile/tablet) y razonablemente hacia arriba.

### Assets (carpeta `assets/`, ya provista)
- `frentehero.png` → capa frontal de la imagen del hero (montaña en primer plano)
- `fondohero.png` → capa de fondo de la imagen del hero (cielo/montañas atrás)
- `marca.png` → logotipo "Cúspides" (va en el header, margen izquierdo)
- `flechacta.png` → flecha que aparece en hover sobre el botón CTA
- Referenciá las imágenes como `assets/nombre.png`.

### Paleta
- Fondo: `#F9F7F5`
- Tipografía / líneas oscuras: `#27221C`
- Acento (tipografía y elementos): `#E74F26`
- Gris de transición (texto "nosotros" en estado inicial): `#A19484`

### Tipografías (cargar desde Google Fonts)
- **Bricolage Grotesque** (pesos: Regular 400, Medium 500)
- **Fustat** (pesos: Medium 500, SemiBold 600)
- Incluí el `<link>` o `@import` correspondiente.

### Sobre las medidas en "pt"
Todas las medidas de tipografía que doy abajo están en **pt tomadas del diseño a 1440px de ancho**. Convertilas a la web tratando el número como **px a 1440px de referencia** y usá `clamp()` / unidades fluidas (vw o rem con escalado) para que reduzcan proporcionalmente en pantallas chicas. No las dejes fijas en px.

---

## SECCIÓN 1 — HERO

**Header (barra superior, fija sobre el hero):**
- A la izquierda, el logo `marca.png` ("Cúspides").
- A la derecha, el menú: **Inicio · Nosotros · Preparación · Cursos · Equipo · Preguntas · Escuela · Contacto**.
- Tipografía del menú: **Fustat SemiBold**, color `#27221C`.

**Contenido del hero:**
- Título grande, centrado, en **dos líneas**:
  - Línea 1: `SOÑAR NO ALCANZA,` → **Bricolage Grotesque Regular**
  - Línea 2: `PREPARARSE SÍ` → **Bricolage Grotesque Medium**
  - Tamaño: **111pt**, color `#27221C`.
- Bajada debajo del título: `Te entrenamos, te formamos y te equipamos para que llegar a la cima sea posible.` → **Fustat Medium**, **27pt**, color `#27221C`.
- Imagen del hero (montaña) con **efecto parallax** usando las dos capas:
  - `fondohero.png` como capa de atrás (se mueve más lento).
  - `frentehero.png` como capa de adelante (se mueve más rápido / queda más fija).
  - El parallax responde al **scroll** de la página. Implementalo en `script.js` con `requestAnimationFrame` para throttlear el listener de scroll. Diferenciá la velocidad de cada capa con `translateY` proporcional al scroll.
- **Botón CTA "Conocé más"** (pill blanca sobre la imagen):
  - Animación en **hover**: el texto se desplaza **levemente hacia la izquierda** y, a su lado (a la derecha del texto), **aparece la flecha** `flechacta.png` con una transición suave (fade + slide). Sin hover, la flecha no se ve.

**Transición hacia la sección siguiente:**
- En la parte inferior del hero tiene que haber un **difuminado / degradado** del **mismo color del fondo (`#F9F7F5`)** que funde la imagen del hero con la sección "Nosotros" (gradiente vertical de transparente a `#F9F7F5`), tal como se ve en la imagen de referencia.

---

## SECCIÓN 2 — NOSOTROS

- Fondo `#F9F7F5` con una **textura de grilla** (líneas finas tipo cuadrícula) que **se difumina por partes** hacia los bordes (máscara con gradiente radial/lineal), exactamente como en la imagen de referencia.
- Texto central, grande:
  > Con base en la Patagonia, nacimos de una convicción simple: la montaña no se improvisa. No guiamos turistas, formamos montañistas que entienden que la cumbre se gana antes de salir.
  - Tipografía: **Fustat Medium**, **44pt**.
- **Animación de color controlada por scroll (pinned):**
  - La sección se **fija (pinned/sticky)** en pantalla mientras se scrollea.
  - El texto arranca en color `#A19484` y, a medida que el usuario scrollea, **las palabras van cambiando de color** progresivamente (efecto de "reveal" palabra por palabra) hacia `#27221C`.
  - Las palabras **"la montaña no se improvisa"** terminan en el color acento **`#E74F26`** (no en `#27221C`), tal como se ve en la imagen de referencia.
  - Implementalo envolviendo cada palabra en un `<span>` y actualizando su color según el progreso de scroll dentro de la sección, con `requestAnimationFrame`.

---

## SECCIÓN 3 — PREPARACIÓN

- Mismo fondo `#F9F7F5` con la **misma textura de grilla difuminada** que la sección Nosotros.
- Encabezado de bloque: `[ PREPARACIÓN ]` → **Bricolage Grotesque Regular**, **26pt**, color `#E74F26`.
- Título: `EL PROCESO PREVIO A CADA ASCENSO` (en dos líneas) → **Bricolage Grotesque Medium**, **70pt**, color `#27221C`.
- Bajada: `Llevamos a cabo un sistema progresivo de evaluación, entrenamiento y formación diseñado para que desarrolles todas las capacidades necesarias.` → **Fustat Medium**, **24pt**, color `#27221C`.

### Cards (carrusel horizontal por scroll vertical / "scroll-jacking")

Hay **5 cards**. **Estilo visual: sin borde, sin fondo, sin sombra** — nada que las delimite como caja. Son solo bloques de texto (número + título + descripción) flotando directo sobre el fondo de la sección. Tiene que verse como **texto suelto deslizándose**, no como tarjetas.

Tipografías dentro de cada card (todas **Fustat SemiBold**, color `#27221C`):
- Número: **137pt**
- Título: **50pt**
- Descripción: **25pt**

Contenido:
- **01 · Evaluación inicial** — Se evalúa tu condición física, historial de experiencia en montaña y tu objetivo real para saber de dónde partís.
- **02 · Preparación física** — Meses de entrenamiento personalizado para que tu cuerpo esté listo para lo que la montaña va a exigir. Resistencia, fuerza y trabajo progresivo en altura, con seguimiento constante.
- **03 · Formación técnica** — Aprendés a usar el equipo, a leer el terreno y a tomar decisiones en condiciones reales de montaña. Con instructores, en terreno, no en un aula.
- **04 · Salidas de práctica** — Antes del objetivo final, salís a terreno real en condiciones controladas. Es donde se ajusta lo que falta, antes de que importe de verdad.
- **05 · Evaluación final** — Cerramos el programa con una evaluación de tu nivel real. Acá termina nuestro trabajo — la expedición la decidís y organizás vos, ya preparado de verdad.

**Mecánica del scroll-jacking (vanilla JS, sin librerías):**
1. La sección tiene un **wrapper con altura artificial extra** = alto del viewport + la distancia necesaria para recorrer todas las tarjetas.
2. Dentro del wrapper, el contenido visible usa `position: sticky; top: 0` y **queda fijo** mientras se "consume" esa altura extra scrolleando.
3. En cada evento de scroll se calcula el **% de avance** dentro de la sección (0 a 1) y se aplica como `translateX` al contenedor de las cards: `transform: translateX(-progreso × distancia_total)`. El desplazamiento horizontal es **1:1** con el scroll vertical.
4. La **distancia total** se define como `(ancho_de_bloque + gap) × (cantidad_de_bloques − 1)` — **no** según si el contenido desborda o no la pantalla. Así funciona igual en cualquier ancho de ventana.
5. Cuando la última card queda activa, la sección **se despinea** y el scroll vertical normal continúa.
6. Throttleá el listener de scroll con `requestAnimationFrame`. (Si necesitás más control de easing, podés usar GSAP ScrollTrigger como alternativa, pero priorizá vanilla.)

---

## Requisitos generales
- **Responsive**: que las 3 secciones se adapten a mobile/tablet. En mobile, degradá con elegancia los efectos pesados (parallax y scroll-jacking pueden simplificarse o desactivarse si afectan la usabilidad táctil; el carrusel puede pasar a scroll horizontal manual).
- Código **separado** en `index.html`, `styles.css`, `script.js`, bien comentado.
- Usá variables CSS para la paleta y las familias tipográficas.
- Accesibilidad básica: `alt` en imágenes, contraste correcto, semántica HTML (`header`, `nav`, `section`, `main`).
