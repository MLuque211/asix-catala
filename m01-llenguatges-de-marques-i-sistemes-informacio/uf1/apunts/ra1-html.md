# Guia d'HTML5

Aquest document unifica i sintetitza tots els fonaments d'HTML5: des de l'estructura semàntica fins a la creació de taules, integració multimèdia i formularis complets.

## Índex de continguts

1. [Fonaments i estructura HTML5](#1-fonaments-i-estructura-html5)
2. [Esquema visual: estructura semàntica](#2-esquema-visual-estructura-sem%C3%A0ntica)
3. [Contingut de text i jerarquia](#3-contingut-de-text-i-jerarquia)
4. [Llistes, enllaços i desplegables](#4-llistes-enlla%C3%A7os-i-desplegables)
5. [Taules de dades](#5-taules-de-dades)
6. [Comportament visual: block vs. inline](#6-comportament-visual-block-vs-inline)
7. [Elements multimèdia](#7-elements-multim%C3%A8dia)
8. [Formularis web](#8-formularis-web)
9. [Patrons i receptes habituals (cheat sheet)](#9-patrons-i-receptes-habituals-cheat-sheet)

## 1. Fonaments i estructura HTML5

L'**HTML** (*HyperText Markup Language*) és un llenguatge de marques basat en etiquetes (`<etiqueta>Contingut</etiqueta>`) que defineix l'**estructura i el significat semàntic** d'una pàgina web (el disseny visual correspon al CSS).

### Etiquetes estructurals i metadades (`<head>`)

| Etiqueta | Funció principal |
| :--- | :--- |
| `<!DOCTYPE html>` | Indica al navegador que el document segueix l'estàndard **HTML5**. |
| `<html lang="ca">` | Element arrel de la pàgina. L'atribut `lang` defineix l'idioma (català). |
| `<head>` | Conté les **metadades** (configuració per al navegador i cercadors, no visible). |
| `<meta charset="UTF-8">` | Permet mostrar correctament accents, la *ç*, la *ñ* i caràcters especials. |
| `<meta name="viewport" ...>` | Activa el disseny *responsive* per adaptar-se a pantalles mòbils. |
| `<meta name="description" ...>` | Descripció resumida de la web per millorar el posicionament (SEO). |
| `<title>` | Títol que apareix a la pestanya del navegador. |
| `<link rel="icon" href="...">` | Vincula la icona de la pestanya (*favicon*). |
| `<body>` | Conté tot el **contingut visible** de la pàgina web. |

### Plantilla base HTML5 (punt de partida)

```html
<!DOCTYPE html>
<html lang="ca">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Títol de la pàgina</title>
    <meta name="description" content="Descripció breu del lloc web">
    <link rel="icon" href="./img/favicon.ico">
  </head>
  <body>
    <!-- Contingut visible de la web -->
  </body>
</html>
```

## 2. Esquema visual: estructura semàntica

En lloc d'abusar de contenidors genèrics (`<div>`), HTML5 utilitza etiquetes que descriuen la funció de cada bloc per millorar l'accessibilitat i el SEO:

```text
+-------------------------------------------------------------------+
| <header>  (Capçalera: logotip, títol principal <h1>)              |
|   +-----------------------------------------------------------+   |
|   | <nav> (Menú de navegació: <ul><li><a>...</a></li></ul>)   |   |
|   +-----------------------------------------------------------+   |
+-------------------------------------------------------------------+
| <main>    (Contingut principal i únic de la pàgina)               |
|   +---------------------------------------+   +---------------+   |
|   | <section> (Bloc temàtic)              |   | <aside>       |   |
|   |   +-------------------------------+   |   | (Barra        |   |
|   |   | <article> (Contingut          |   |   | lateral,      |   |
|   |   | independent: notícia, post)   |   |   | enllaços,     |   |
|   |   +-------------------------------+   |   | filtres)      |   |
|   +---------------------------------------+   +---------------+   |
+-------------------------------------------------------------------+
| <footer>  (Peu de pàgina: copyright, contacte, avís legal)        |
+-------------------------------------------------------------------+
```

### Activitat 001

En aquesta activitat podreu posar en pràctica l'estructura semàntica bàsica i la jerarquia de text creant un blog personal. Consulta l'enunciat al [README](../practiques/README.md#activitat-1-el-blog-personal) de les pràctiques.

## 3. Contingut de text i jerarquia

| Etiqueta | Funció principal | Notes d'ús |
| :--- | :--- | :--- |
| `<h1>` – `<h6>` | Títols jeràrquics (`h1` màxima rellevància). | Utilitza només **un `<h1>`** per pàgina. |
| `<p>` | Paràgraf de text. | Element de bloc amb marge vertical per defecte. |
| `<strong>` | Text amb **alta importància** semàntica. | Es mostra en **negreta** (no usar `<b>`). |
| `<em>` | Text amb *èmfasi* o canvi d'entonació. | Es mostra en *cursiva* (no usar `<i>`). |
| `<code>` | Fragment de codi o comanda en línia. | Tipografia monoespaiada (`ssh user@ip`). |
| `<pre>` | Bloc de text preformatat. | Respecta exactament espais i salts de línia. |
| `<blockquote>` | Cita textual d'una font externa. | S'aplica sagnat per defecte. |
| `<br>` / `<hr>` | Salt de línia forçat / línia separadora. | Evitar abusar-ne; gestionar espais amb CSS. |

### Exemple pràctic de text

```html
<article>
  <h2>Guia de connexió remota</h2>
  <p>És <strong>imprescindible</strong> tenir el servidor actiu abans de connectar-se.</p>
  <p>Executa la comanda <code>ssh pepet@172.20.10.199</code> al teu terminal:</p>
  <pre>
const estat = {
  connectat: true,
  port: 22
};
  </pre>
  <blockquote>"La simplicitat és la màxima sofisticació."</blockquote>
</article>
```

### Activitat 002

En aquesta activitat podreu estructurar la portada d'una revista digital combinant seccions, notícies, barra lateral i dades de contacte. Consulta l'enunciat al [README](../practiques/README.md#activitat-2-la-revista-online) de les pràctiques.

## 4. Llistes, enllaços i desplegables

### Tipus de llistes

* **`<ul>` (*unordered list*):** llista amb vinyetes quan l'ordre no importa (base dels menús).
* **`<ol>` (*ordered list*):** llista numerada quan la seqüència és rellevant.
* **`<li>` (*list item*):** cada element individual dins d'un `<ul>` o `<ol>`.

### Desplegables natius (`<details>` i `<summary>`)

Permeten crear acordions interactius sense necessitat de JavaScript:

```html
<details>
  <summary><strong>Fes clic per veure el temari</strong></summary>
  <ul>
    <li>Bloc 01: estructura HTML5</li>
    <li>Bloc 02: formularis i taules</li>
  </ul>
</details>
```

### Enllaços (`<a>`)

* **`href`**: destinació de l'enllaç:
  * URL externa: `href="https://www.exemple.cat"`
  * Ruta interna: `href="./contacte.html"`
  * Àncora a la mateixa pàgina: `href="#seccio-jocs"` (apunta a un element amb `id="seccio-jocs"`).
* **`target="_blank"`**: obre l'enllaç en una pestanya nova.
* **`download`**: força la descàrrega del fitxer en lloc d'obrir-lo *(requereix servidor web)*.

```html
<a href="https://www.lamevaweb.cat" target="_blank">Obrir web externa</a>
<a href="#videojocs">Anar a l'apartat de videojocs</a>
<a href="./apunts.pdf" download>Descarregar PDF</a>
```

### Activitat 003

En aquesta activitat podreu treballar enllaços de diferents tipus i construir un horari complet amb taules i combinació de files. Consulta l'enunciat al [README](../practiques/README.md#activitat-3-el-teu-horari-de-classes) de les pràctiques.

## 5. Taules de dades

S'utilitzen exclusivament per a dades tabulars (mai per maquetar la web).

| Etiqueta | Funció |
| :--- | :--- |
| `<table>` | Contenidor principal de la taula. |
| `<caption>` | Títol descriptiu de la taula (just sota `<table>`). |
| `<thead>` / `<tbody>` / `<tfoot>` | Agrupen la capçalera, el cos de dades i el peu (totals). |
| `<tr>` | Defineix una **fila** (*table row*). |
| `<th>` | Cel·la de **capçalera** (*table heading*, negreta i centrada). |
| `<td>` | Cel·la estàndard de **dades** (*table data*). |

```html
<table>
  <caption>Tecnologies web</caption>
  <thead>
    <tr>
      <th>Tecnologia</th>
      <th>Funció</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>HTML</td>
      <td>Estructura</td>
    </tr>
    <tr>
      <td>CSS</td>
      <td>Estils visuals</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="2">Total: 2 tecnologies base</td>
    </tr>
  </tfoot>
</table>
```

### Activitat 004

En aquesta activitat podreu combinar desplegables, taules i seccions per maquetar la portada d'un torneig d'eSports. Consulta l'enunciat al [README](../practiques/README.md#activitat-4-torneig-desports) de les pràctiques.

### Activitat 005

En aquesta activitat podreu aplicar taules, llistes, desplegables i seccions comercials per muntar la portada d'una botiga online. Consulta l'enunciat al [README](../practiques/README.md#activitat-5-icv-componentscat) de les pràctiques.

## 6. Comportament visual: block vs. inline

| Propietat | Elements en bloc (`block`) | Elements en línia (`inline`) |
| :--- | :--- | :--- |
| **Amplada** | Ocupen el **100%** de l'amplada disponible. | Ocupen només l'amplada del seu contingut. |
| **Salt de línia** | Sempre comencen en una línia nova. | Es col·loquen un al costat de l'altre. |
| **Jerarquia** | Poden contenir elements *block* i *inline*. | **Només** poden contenir text o altres *inline*. |
| **Mides CSS** | Accepten `width`, `height` i marges verticals. | Ignoren `width`, `height` i marges verticals. |
| **Exemples** | `<div>`, `<p>`, `<h1>`-`<h6>`, `<ul>`, `<ol>`, `<li>`, `<table>`, `<section>`, `<header>`, `<footer>` | `<span>`, `<a>`, `<strong>`, `<em>`, `<code>`, `<img>` |

> **Regla d'or:** mai posis un element `block` (com un `<div>` o `<p>`) dins d'un element `inline` (com un `<span>` o `<a>`).

## 7. Elements multimèdia

| Etiqueta | Atributs principals | Funció |
| :--- | :--- | :--- |
| `<img>` | `src`, `alt`, `width`, `height` | Insereix una imatge. L'atribut `alt` és obligatori per accessibilitat. |
| `<figure>` | — | Agrupa una imatge/gràfic amb la seva llegenda (`<figcaption>`). |
| `<audio>` | `controls`, `autoplay`, `loop`, `muted`, `preload` | Reproductor d'àudio natiu (usa `<source>` per a múltiples formats). |
| `<video>` | `controls`, `poster`, `autoplay`, `loop`, `muted` | Reproductor de vídeo natiu (`poster` defineix la miniatura inicial). |
| `<iframe>` | `src`, `title`, `width`, `height`, `allowfullscreen` | Incrusta contingut extern (YouTube, Google Maps...). |

### Exemples multimèdia

```html
<!-- Imatge amb peu de foto semàntic -->
<figure>
  <img src="./img/zelda.png" alt="Portada Zelda Breath of the Wild" width="400">
  <figcaption>Portada oficial del joc</figcaption>
</figure>

<!-- Vídeo amb imatge de portada i formats alternatius -->
<video controls poster="./img/portada-video.png" width="600">
  <source src="./video/trailer.mp4" type="video/mp4">
  <source src="./video/trailer.ogv" type="video/ogg">
  El teu navegador no suporta vídeo HTML5.
</video>

<!-- Vídeo extern incrustat -->
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/VQRLujxTm3c"
  title="Tràiler oficial"
  allowfullscreen>
</iframe>
```

### Activitat 006

En aquesta activitat podreu integrar imatges i vídeos amb les seves etiquetes semàntiques per mostrar una col·lecció de videojocs. Consulta l'enunciat al [README](../practiques/README.md#activitat-6-la-collecci%C3%B3-de-videojocs) de les pràctiques.

### Activitat 007

En aquesta activitat podreu incrustar contingut extern, àudio i galeries d'imatges dedicades a creadors de contingut. Consulta l'enunciat al [README](../practiques/README.md#activitat-7-youtube-testimo) de les pràctiques.

## 8. Formularis web

### Estructura del `<form>`

* **`action`**: URL o fitxer del servidor que processarà les dades (ex.: `./login.php`).
* **`method`**:
  * `GET`: envia les dades visibles a la URL (ideal per a cercadors).
  * `POST`: envia les dades ocultes al cos de la petició (obligatori per a contrasenyes i enviament de dades).
* **`<label for="id">`**: vincula el text descriptiu amb el camp que tingui el mateix `id`. Fent clic al text s'activa el camp.
* **`<fieldset>` i `<legend>`**: agrupen visualment camps relacionats amb un títol.

### Cheat sheet de tipus d'`<input>`

| Valor `type` | Ús principal | Atributs específics clau |
| :--- | :--- | :--- |
| `text` | Text curt d'una línia. | `placeholder`, `minlength`, `maxlength`, `size` |
| `password` | Contrasenya oculta. | `minlength`, `maxlength`, `placeholder` |
| `email` | Correu electrònic (valida format `@`). | `placeholder`, `multiple` |
| `tel` | Telèfon. | `pattern` (ex.: `[0-9]{9}`), `placeholder` |
| `url` | Adreça web (`https://...`). | `placeholder` |
| `number` | Valor numèric. | `min`, `max`, `step` |
| `range` | Barra lliscant (*slider*). | `min`, `max`, `step` |
| `date` | Selector de data (`yyyy-mm-dd`). | `min`, `max` |
| `datetime-local` | Selector de data i hora. | `min`, `max` |
| `color` | Selector de color hexadecimal. | `value` (ex.: `#000066`) |
| `checkbox` | Selecció **múltiple** (casella quadrada). | `checked`, `value` |
| `radio` | Selecció **única** (mateix `name` per grup). | `checked`, `value` |
| `file` | Pujada de fitxers. | `accept` (ex.: `image/*`), `multiple` |
| `hidden` | Dada oculta enviada al servidor. | `name`, `value` |

### Altres controls de formulari

* **`<textarea rows="4" cols="50">`**: caixa de text multilínia.
* **`<select>` + `<option>`**: llista desplegable d'opcions tancades.
* **`<input list="id">` + `<datalist id="id">`**: camp de text amb suggeriments d'autocompletat.
* **`<button type="submit">` / `<button type="reset">`**: botons per enviar o esborrar el formulari.

### Atributs de validació i control comuns

`name` (nom de la variable al servidor), `id` (enllaç amb `<label>`), `required` (camp obligatori), `readonly` (només lectura), `value` (valor per defecte).

### Activitat 008

En aquesta activitat podreu dissenyar un formulari d'inscripció organitzat per seccions amb camps obligatoris i validacions. Consulta l'enunciat al [README](../practiques/README.md#activitat-8-inscripci%C3%B3-a-un-curs-online) de les pràctiques.

### Activitat 009

En aquesta activitat podreu posar a prova tots els tipus d'<input> i regles de validació en una enquesta temàtica de superherois. Consulta l'enunciat al [README](../practiques/README.md#activitat-9-enquesta-definitiva-superherois) de les pràctiques.

## 9. Patrons i receptes habituals (cheat sheet)

Fragments llestos per copiar i adaptar als teus projectes:

### Patró 1: menú de navegació semàntic

```html
<header>
  <h1>Nom del projecte</h1>
  <nav>
    <ul>
      <li><a href="./index.html">Inici</a></li>
      <li><a href="./serveis.html">Serveis</a></li>
      <li><a href="./contacte.html">Contacte</a></li>
    </ul>
  </nav>
</header>
```

### Patró 2: camp de formulari accessible (estàndard)

```html
<div>
  <label for="correu-usuari">Correu electrònic:</label>
  <input type="email" id="correu-usuari" name="correu" placeholder="nom@domini.cat" required>
</div>
```

### Patró 3: grup de botons d'opció única (`radio`)

```html
<fieldset>
  <legend>Tria el torn:</legend>
  <input type="radio" id="mati" name="torn" value="mati" checked>
  <label for="mati">Matí</label>

  <input type="radio" id="tarda" name="torn" value="tarda">
  <label for="tarda">Tarda</label>
</fieldset>
```