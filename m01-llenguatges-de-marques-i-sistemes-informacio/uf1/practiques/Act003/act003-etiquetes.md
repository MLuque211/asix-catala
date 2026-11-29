# Etiquetes utilitzades a l'Activitat 2.1 ("El teu horari de classes")

> *Aquest document recull únicament les etiquetes i atributs nous introduïts en aquesta activitat. Les etiquetes ja treballades en activitats anteriors (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<h1>`–`<h3>`, `<p>`, `<ul>`, `<li>`, `<a>`, `<strong>`, `<em>`, `<br>`, `<address>`) mantenen la mateixa funció.*

### Nous atributs d'enllaç (`<a>`)
* `download`: Indica al navegador que l'enllaç ha de descarregar el fitxer de destí en lloc d'obrir-lo (per exemple, `download="doc.pdf"`), permetent suggerir-ne el nom de fitxer.
* `mailto:`: Protocol dins de l'`href` que obre el client de correu predeterminat per redactar un missatge a l'adreça indicada.
* `tel:`: Protocol dins de l'`href` que permet iniciar una trucada telefònica en dispositius compatibles amb el número indicat.

### Etiquetes per a taules
* `<table>`: Defineix una taula de dades estructurada en files i columnes.
* `<caption>`: Proporciona un títol o descripció visible associat a la taula.
* `<thead>`: Agrupa el bloc de capçalera de la taula (normalment els noms de columnes o dies de la setmana).
* `<tbody>`: Agrupa el contingut principal de dades de la taula.
* `<tfoot>`: Agrupa el bloc de resum o nota final al peu de la taula.
* `<tr>`: Defineix una fila (`table row`) dins d'una taula.
* `<th>`: Defineix una cel·la de capçalera (`table header`), habitualment per a títols de fila o columna (es mostra ressaltat per defecte).
* `<td>`: Defineix una cel·la de dades (`table data`) normal dins d'una fila.
* `rowspan`: Atribut de `<th>` o `<td>` que fa que una cel·la s'estengui verticalment per diverses files.
* `colspan`: Atribut de `<th>` o `<td>` que fa que una cel·la s'estengui horitzontalment per diverses columnes (utilitzat, per exemple, al pati o a la nota del `<tfoot>`).