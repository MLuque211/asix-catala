# Activitat 10: Etiquetes HTML5 i propietats CSS utilitzades

## HTML5 (estructura, contingut i formularis)

### Document i metadades
- `<!DOCTYPE html>`, `<html lang="ca">`, `<head>`, `<meta charset="UTF-8">`, `<meta name="viewport">`, `<title>`, `<meta name="description">`, `<meta name="author">`, `<link rel="icon">`, `<link rel="stylesheet">`

### Estructura semàntica
- `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`
- `<div>` (agrupació de maquetació, submenús, contenidors de taula i camps de formulari)

### Text, llistes i enllaços
- `<h1>`, `<h2>`, `<h3>`, `<p>`, `<br>`
- `<ul>`, `<li>`
- `<a>` (enllaços interns, àncores `#top` / seccions, `mailto:`, `download`, i externs amb `target="_blank"` i `rel="noopener noreferrer"`)
- `<strong>`, `<em>`, `<code>`

### Multimèdia i taules
- `<figure>`, `<img>`, `<figcaption>`
- `<audio>`, `<source>`
- `<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tr>`, `<th scope="col|row">`, `<td>`

### Formulari i validació nativa
- `<form action="./formulari_contacte.php" method="POST">`, `<fieldset>`, `<legend>`
- `<label>`, `<input type="text">`, `<input type="email">`, `<select>`, `<option>`, `<textarea>`, `<input type="checkbox">`, `<button type="submit">`
- Atributs: `required`, `minlength`, `maxlength`, `placeholder`, `disabled`, `selected`, `rows`, `cols`

## CSS3 (`estils.css`)

### Variables, reset i base
- `*, *::before, *::after`, `box-sizing`, `margin`, `padding`
- `:root` / `html` amb `scroll-behavior`, `font-size` i variables `--color-*`, `--fons-aside`, `--radi`, `--amplada-maxima`
- `body`, `overflow-x`, `font-family`, `line-height`, `max-width`, `height`, `display`

### Maquetació i components
- Flexbox: `display: flex`, `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `gap`, `flex-shrink`
- Estats i animacions: `:hover`, `:focus-visible`, `transition`, `accent-color`, `cursor`, `resize`
- Taules i scroll: `overflow-x: auto`, `border-collapse`, `min-width`, `caption`
- Adaptabilitat: `@media (min-width: 768px)` i `@media (min-width: 1024px)`
