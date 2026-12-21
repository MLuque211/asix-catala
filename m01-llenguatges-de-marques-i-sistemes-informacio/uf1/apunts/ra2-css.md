# Guia Mestra i Cheat Sheet de CSS3
Aquest document unifica i sintetitza tots els fonaments de CSS3: des dels selectors i el model de caixa fins a les animacions, Flexbox i el disseny *responsive* amb *Media Queries*.

## Índex de continguts

1. [Sintaxi, Enllaçat i Selectors Bàsics](#1-sintaxi-enllaçat-i-selectors-bàsics)
2. [Selectors Avançats i Combinadors](#2-selectors-avançats-i-combinadors)
3. [Esquema Visual: El Model de Caixa (Box Model)](#3-esquema-visual-el-model-de-caixa-box-model)
4. [Tipografia, Colors, Dimensions i Vores](#4-tipografia-colors-dimensions-i-vores)
5. [Fons (Backgrounds), Llistes i Taules](#5-fons-backgrounds-llistes-i-taules)
6. [Estils Moderns, Transicions i Animacions](#6-estils-moderns-transicions-i-animacions)
7. [Pseudoclasses i Pseudoelements](#7-pseudoclasses-i-pseudoelements)
8. [Disposició i Posicionament (Display, Position, Z-index)](#8-disposició-i-posicionament-display-position-z-index)
9. [Disseny Flexible amb Flexbox](#9-disseny-flexible-amb-flexbox)
10. [Web Responsive: Media Queries i Grid de 12 Columnes](#10-web-responsive-media-queries-i-grid-de-12-columnes)
11. [Patrons i Receptes Habituals (Cheat Sheet)](#11-patrons-i-receptes-habituals-cheat-sheet)

---

## 1. Sintaxi, Enllaçat i Selectors Bàsics

El **CSS** (*Cascading Style Sheets*) aplica l'aspecte visual i el disseny als elements d'un document HTML.

### Estructura d'una regla i enllaçat amb HTML
Es guarda en un fitxer `.css` i s'enllaça dins el `<head>` amb `<link rel="stylesheet" href="./css/index.css">`.

```css
/* Sintaxi bàsica */
selector {
  propietat: valor;
}
```

### Taula de Selectors Bàsics

| Tipus | Sintaxi | Exemple | Funció principal |
| :--- | :--- | :--- | :--- |
| **Universal** | `*` | `* { margin: 0; padding: 0; }` | Selecciona **tots** els elements del document (ideal per fer *reset*). |
| **Etiqueta** | `etiqueta` | `h1 { color: navy; }` | Selecciona totes les aparicions d'una etiqueta HTML concreta. |
| **Múltiple** | `el1, el2` | `h2, p, li { margin: 5px; }` | Aplica les mateixes regles a diversos selectors separats per comes. |
| **Identificador** | `#nom` | `#menu { background: #999; }` | Selecciona **un únic element** amb `id="menu"` (no repetir per pàgina). |
| **Classe** | `.nom` | `.contenidor { color: white; }` | Selecciona **tots els elements** amb `class="contenidor"` (reutilitzable). |

---

## 2. Selectors Avançats i Combinadors

Permeten seleccionar elements segons la seva jerarquia o atributs sense omplir l'HTML de classes innecessàries.

| Tipus | Sintaxi | Exemple | Què selecciona? |
| :--- | :--- | :--- | :--- |
| **Descendent** | `A B` | `main section` | Tots els `B` dins d'`A`, a **qualsevol nivell** de profunditat. |
| **Fill directe** | `A > B` | `#fillDirecte > p` | Només els `B` que són fills de **primer nivell** d'`A`. |
| **Germà immediat** | `A + B` | `h2 + p` | Només el **primer** `B` situat immediatament després d'`A`. |
| **Germà general** | `A ~ B` | `h2 ~ span` | **Tots** els `B` situats després d'`A` dins el mateix contenidor pare. |
| **Atribut** | `el[attr]` | `a[href]` | Elements que tenen declarat l'atribut indicat. |

### Operadors en Selectors d'Atribut
* **`[attr="valor"]`**: Valor exacte (ex: `a[class="jugadorEspecial"]`).
* **`[attr^="valor"]`**: El valor **comença** per la cadena indicada (ex: `[class^="col-"]`).
* **`[attr~="valor"]`**: Conté la **paraula exacta** separada per espais (ex: `div[class~="alerta"]`).

---

## 3. Esquema Visual: El Model de Caixa (Box Model)

En CSS, cada element HTML és una caixa formada per quatre capes concèntriques:

```
+-------------------------------------------------------------------+
| MARGIN (Marge extern: separa l'element dels seus veïns)           |
|   +-----------------------------------------------------------+   |
|   | BORDER (Vora: línia que envolta el padding i el contingut)|   |
|   |   +---------------------------------------------------+   |   |
|   |   | PADDING (Marge intern: espai entre vora i text)   |   |   |
|   |   |   +-------------------------------------------+   |   |   |
|   |   |   | CONTENT (Contingut: text, imatge, fills)  |   |   |   |
|   |   |   +-------------------------------------------+   |   |   |
|   |   +---------------------------------------------------+   |   |
|   +-----------------------------------------------------------+   |
+-------------------------------------------------------------------+
```

> **Regla d'or (`box-sizing: border-box`):** Per defecte (`content-box`), el `padding` i el `border` se sumen al `width` i fan créixer la caixa. Amb `box-sizing: border-box;`, tant la vora com el marge intern s'inclouen dins de l'amplada definida.

---

## 4. Tipografia, Colors, Dimensions i Vores

### Propietats de Text i Tipografia

| Propietat | Funció | Valors habituals |
| :--- | :--- | :--- |
| `color` | Color del text. | `darkred`, `#2ecc71`, `rgb()`, `rgba(0,0,0,0.5)`, `hsl()` |
| `font-size` | Mida de la lletra. | `16px` (fixa), `1.5em` (relativa al pare), `2rem` (relativa a `<html>`, **recomanat**), `3.5vw` |
| `font-family` | Tipografia amb alternatives. | `system-ui, sans-serif`, `Georgia, serif`, `monospace` |
| `font-weight` | Gruix del traç. | `normal` (`400`), `bold` (`700`), `100`–`900` |
| `font-style` | Inclinació visual. | `normal`, `italic`, `oblique` |
| `text-align` | Alineació horitzontal. | `left`, `center`, `right`, `justify` |
| `text-decoration` | Línies decoratives. | `none`, `underline`, `line-through`, `underline wavy blue` |
| `text-transform` | Majúscules/minúscules. | `uppercase`, `lowercase`, `capitalize`, `none` |
| `text-shadow` | Ombra del text. | `2px 2px 4px rgba(0, 0, 0, 0.3)` *(X Y difuminat color)* |
| `line-height` | Interliniat vertical. | `1.2`, `1.6` *(recomanat per lectura)* |
| `letter-spacing` | Espai entre lletres. | `normal`, `-1px`, `2px` |

### Dimensions, Marges i Vores

| Propietat | Funció | Valors i dreceres habituals |
| :--- | :--- | :--- |
| `width` / `height` | Amplada i alçada exactes. | `400px`, `50%`, `100vw`, `50vh`, `auto` |
| `min-width` / `max-width` | Límits d'amplada *responsive*. | `min-width: 300px; max-width: 1200px;` |
| `margin` | Marge extern (fora de la vora). | `1rem` (4 costats), `0 auto` (centra blocs), `8px 16px 32px 48px` (*top right bottom left*) |
| `padding` | Marge intern (dins de la vora). | `1rem`, `30px 0` (*vertical horitzontal*) |
| `border` | Vora abreujada (`gruix estil color`). | `solid 2px steelblue`, `dashed 2px #333`, `dotted 3px red` |
| `border-radius` | Arrodoneix cantonades. | `6px`, `1rem`, `50%` *(cercle perfecte)* |

---

## 5. Fons (Backgrounds), Llistes i Taules

### Propietats de Fons (`background`)

| Propietat | Funció | Valors clau |
| :--- | :--- | :--- |
| `background-color` | Color de fons sòlid. | `#d1ecf1`, `rgba()`, `transparent` |
| `background-image` | Imatge o degradat. | `url('./img/fons.jpg')`, `linear-gradient(90deg, #2a7b9b, #57c785)` |
| `background-size` | Escalat de la imatge. | `cover` *(cobreix tot el bloc)*, `contain` *(encaixa sencera)* |
| `background-position` | Punt d'ancoratge. | `center center`, `top left`, `bottom right` |
| `background-repeat` | Repetició del patró. | `no-repeat`, `repeat`, `repeat-x`, `repeat-y` |
| `background-attachment` | Comportament amb *scroll*. | `scroll` *(es mou)*, `fixed` *(fix a pantalla / efecte parallax)* |

```css
/* Exemple: Fons amb degradat fosc per llegir text blanc a sobre */
.hero-banner {
  background-image: linear-gradient(180deg, rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)),
    url('./../img/banner.jpg');
  background-size: cover;
  background-position: center;
  color: white;
}
```

### Llistes i Taules
* **Llistes:** `list-style: none;` (elimina vinyetes en menús), `list-style-type: circle | square | decimal-leading-zero;`, `list-style-position: inside | outside;`, `list-style-image: url('...');`.
* **Taules:**
  * `border-collapse: collapse;` (fusiona vores adjacents en una sola línia neta) vs `separate` + `border-spacing: 0.5rem;`.
  * `table-layout: fixed;` (reparteix l'amplada de les columnes equitativament).
  * `empty-cells: hide;` (amaga cel·les buides en mode `separate`).

---

## 6. Estils Moderns, Transicions i Animacions

| Propietat | Funció | Exemple pràctic |
| :--- | :--- | :--- |
| `box-shadow` | Ombra de caixa (`X Y blur spread color`). | `0 8px 24px rgba(0, 0, 0, 0.2)`, `inset 0 0 10px #ccc` |
| `opacity` | Transparència de tot l'element (`0` a `1`). | `opacity: 0.8;` |
| `filter` | Filtre visual sobre l'element/imatge. | `grayscale(80%)`, `blur(2px)`, `brightness(1.2)` |
| `backdrop-filter` | Filtre aplicat al fons darrere l'element (*glassmorphism*). | `backdrop-filter: blur(4px) brightness(1.1);` |
| `aspect-ratio` | Força proporció d'amplada/alçada. | `aspect-ratio: 16 / 9;` o `1 / 1;` |
| `object-fit` | Ajusta imatges/vídeos sense deformar-los. | `object-fit: cover;` |
| `clip-path` | Retalla l'element amb formes geomètriques. | `circle(35%)`, `polygon(0 0, 100% 0, 50% 100%)` |
| `transform` | Mou, gira, escala o inclina l'element. | `translateY(-5px) scale(1.05) rotate(5deg)` |
| `transition` | Suavitza el canvi entre estats (ex: `:hover`). | `transition: all 0.4s ease;` |
| `animation` | Executa seqüències definides amb `@keyframes`. | `animation: pulse 2s infinite;` |

```css
/* Transició suau + Animació en bucle */
.boto {
  transition: all 0.3s ease;
}
.boto:hover {
  transform: translateY(-4px) scale(1.03);
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50%      { transform: scale(1.05); }
}
```

---

## 7. Pseudoclasses i Pseudoelements

### Pseudoclasses (`:` — Estats i Posició)
* **Interacció:** `:hover` (cursor a sobre), `:active` (en fer clic), `:visited` (enllaç ja visitat).
* **Formularis:** `:focus` (camp actiu), `:required` (obligatori), `:checked` (marcat), `:disabled` (desactivat).
* **Posició al DOM:**
  * `:first-child` / `:last-child`: Primer o últim fill dins el pare.
  * `:nth-child(2n)` / `:nth-child(2n+1)`: Fills parells (*even*) o senars (*odd*) comptant tots els germans.
  * `:nth-of-type(n)`: Compta només els germans del mateix tipus d'etiqueta.
  * `:not(selector)`: Exclou els elements que coincideixin amb el selector (ex: `p:not(:last-child)`).

### Pseudoelements (`::` — Parts i Contingut Virtual)
* **`::before` / `::after`**: Injecten contingut decoratiu abans o després de l'element. **Sempre necessiten `content: "...";`**.
* **`::selection`**: Estilitza el text subratllat amb el ratolí (`background-color` i `color`).
* **`::placeholder`**: Estilitza el text guia dins d'un `<input>` o `<textarea>`.

---

## 8. Disposició i Posicionament (Display, Position, Z-index)

### Tipus de `display`
* **`block`**: Ocupa el `100%` d'amplada, fa salt de línia i admet `width`/`height` (`<div>`, `<p>`, `<section>`).
* **`inline`**: Ocupa només el seu contingut, es posa de costat i **ignora** `width`/`height` (`<span>`, `<a>`, `<strong>`).
* **`inline-block`**: Es posa de costat (com *inline*), però **accepta** `width`, `height` i marges verticals (`<img>`, `<button>`).
* **`none`**: Oculta l'element i allibera el seu espai.

### Tipus de `position` i `z-index`

| Valor | Surt del flux? | Punt de referència per a `top`, `right`, `bottom`, `left` | Ús habitual |
| :--- | :--- | :--- | :--- |
| **`static`** | No | Cap (ignora coordenades). | Valor per defecte. |
| **`relative`** | **No** (conserva espai) | Respecte a la seva **posició original**. | Referència pare per a fills `absolute`. |
| **`absolute`** | **Sí** | Respecte al **primer pare** amb `position` no `static`. | Etiquetes flotants ("OFERTA!"), icones. |
| **`fixed`** | **Sí** | Respecte a la **finestra del navegador** (*viewport*). | Menús fixos superiors, xats flotants. |
| **`sticky`** | No (fins al límit) | Es comporta com `relative` i es fixa com `fixed` en arribar a `top: 0`. | Barres de navegació enganxoses. |

> **`z-index`**: Determina quina capa queda al davant quan dos elements posicionats se superposen (un valor més alt es mostra per sobre).

---

## 9. Disseny Flexible amb Flexbox

**Flexbox** (`display: flex`) organitza els elements fills al llarg de dos eixos perpendiculars:

```
  Eix Principal (justify-content)  ---> [ row ]
  +-------------------------------------------------------+
  |  +--------+   +--------+   +--------+                 |  | Eix Secundari
  |  | Item 1 |   | Item 2 |   | Item 3 |                 |  | (align-items)
  |  +--------+   +--------+   +--------+                 |  v
  +-------------------------------------------------------+
```

### Propietats del Contenidor Pare
* **`flex-direction`**: `row` (horitzontal, per defecte), `column` (vertical), `row-reverse`, `column-reverse`.
* **`justify-content`** *(Eix principal)*: `flex-start`, `flex-end`, `center`, `space-between` (extrems enganxats), `space-around`, `space-evenly` (espais idèntics).
* **`align-items`** *(Eix secundari)*: `stretch` (estira l'alçada), `flex-start`, `flex-end`, `center`, `baseline`.
* **`flex-wrap`**: `nowrap` (tot en una fila) | `wrap` (salta a la línia següent si no hi cap).
* **`align-content`**: Distribueix espai entre **múltiples files** quan hi ha `flex-wrap: wrap`.
* **`gap`**: Espaiat net entre files i columnes (ex: `gap: 1rem;`).

### Propietats dels Elements Fills (*Flex Items*)
* **`flex-grow`**: Capacitat de créixer si sobra espai (`0` per defecte, `1` creix).
* **`flex-shrink`**: Capacitat d'encongir-se si falta espai (`1` per defecte, `0` no s'encongeix mai).
* **`flex-basis`**: Mida inicial abans de repartir l'espai (`auto`, `150px`, `30%`).
* **`flex` (Drecera)**:
  * `flex: 1;` → Tots els fills ocupen exactament la mateixa proporció.
  * `flex: 1 0 150px;` → Mínim `150px` sense encongir-se i creix per omplir la fila.
* **`align-self`**: Sobreescriu `align-items` només per a un fill concret.
* **`order`**: Canvia l'ordre visual (`-1`, `0`, `1`...) sense tocar l'HTML.

---

## 10. Web Responsive: Media Queries i Grid de 12 Columnes

L'enfocament **Mobile First** consisteix a escriure primer els estils per a mòbil i afegir punts de ruptura (`@media (min-width: ...)`) a mesura que la pantalla creix.

### Breakpoints Estàndard

| Classe | Dispositiu | Media Query |
| :--- | :--- | :--- |
| `.col-*` | Mòbil vertical (Extra Small) | Per defecte (`< 576px`) |
| `.col-sm-*` | Mòbil horitzontal / Tauleta petita | `@media (min-width: 576px)` |
| `.col-md-*` | Tauleta (Medium) | `@media (min-width: 768px)` |
| `.col-lg-*` | Portàtil / Escriptori (Large) | `@media (min-width: 992px)` |
| `.col-xl-*` | Monitor gran (Extra Large) | `@media (min-width: 1200px)` |

### Funcionament del Grid de 12 Columnes
Un contenidor `.row` (`display: flex; flex-wrap: wrap;`) es divideix en **12 parts** (`100%`):
* `col-12` = `100%` (1 bloc per fila)
* `col-6` = `50%` (2 blocs per fila)
* `col-4` = `33.33%` (3 blocs per fila)
* `col-3` = `25%` (4 blocs per fila)

> **Consell d'espaiat:** Per separar columnes en un Grid percentual, utilitza `padding` intern (ex: `.pad-2 { padding: 0.5rem; }`) amb `box-sizing: border-box;` en lloc de `margin` lateral, perquè la suma dels percentatges no superi el `100%`.

---

## 11. Patrons i Receptes Habituals (Cheat Sheet)

Fragments llestos per copiar i fer servir a qualsevol projecte:

### Patró 1: Reset Global Recomanat
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

### Patró 2: Centrat Perfecte (Horitzontal i Vertical)
```css
.centrat-total {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

### Patró 3: Barra de Navegació (Navbar)
```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  padding: 1rem 2rem;
}

.navbar ul {
  display: flex;
  list-style: none;
  gap: 1.5rem;
}
```

### Patró 4: Galeria Responsive Automàtica (sense Media Queries)
```css
.galeria {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.galeria-item {
  flex: 1 0 220px; /* Ocupa mínim 220px; si no hi cap, salta de línia i s'adapta */
}
```

### Patró 5: Targeta amb Etiqueta Flotant (`relative` + `absolute` + `::before`)
```css
.targeta {
  position: relative;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.targeta.novetat::before {
  content: "NOU";
  position: absolute;
  top: -10px;
  right: 12px;
  background-color: crimson;
  color: white;
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: bold;
}
```











### Pràctica i laboratori
* [Laboratori CSS](./ruta/del/fitxer.ext) — Fitxer pràctic per experimentar amb estils i maquetació.
* [Flexbox Froggy](https://flexboxfroggy.com/) — Joc interactiu per practicar el posicionament amb CSS Flexbox.


