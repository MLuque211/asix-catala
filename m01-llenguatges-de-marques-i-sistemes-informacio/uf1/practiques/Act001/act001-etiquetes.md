### Estructura general i metadades
* `<!DOCTYPE html>`: Indica al navegador que el document està escrit en HTML5.
* `<html>`: Etiqueta arrel que embolcalla tot el document (`lang="ca"` n'indica l'idioma).
* `<head>`: Conté les metadades del document (configuració, títol, icona) que no es mostren directament dins el cos de la pàgina.
* `<meta>`: Defineix metadades com la codificació de caràcters (`UTF-8`), l'adaptació a pantalles mòbils (`viewport`) o la descripció de la pàgina (`description`).
* `<title>`: Defineix el títol de la pàgina que apareix a la pestanya del navegador.
* `<link>`: Enllaça recursos externs amb el document, com ara la icona de la pestanya (`rel="icon"`).
* `<body>`: Conté tot el contingut visible de la pàgina web.

### Estructura semàntica
* `<header>`: Representa la capçalera d'una pàgina o d'una secció/article (títol, introducció o navegació).
* `<nav>`: Agrupa els enllaços de navegació principals o interns del lloc web.
* `<main>`: Indica el contingut principal i únic de la pàgina (excloent capçaleres repetitives, menús globals o peus de pàgina).
* `<section>`: Agrupa contingut temàticament relacionat dins del document, normalment amb un títol.
* `<article>`: Representa una peça de contingut independent i autosuficient (com una entrada de blog o notícia).
* `<aside>`: Conté informació complementària o secundària relacionada amb el contingut principal (com una barra lateral amb dades de l'autor).
* `<footer>`: Defineix el peu d'una pàgina, secció o article (autoria, drets d'autor, fonts o informació final).

### Text, llistes i enllaços
* `<h1>`, `<h2>`, `<h3>`, `<h4>`: Encapçalaments jeràrquics per estructurar els títols i subapartats (de més importància a menys).
* `<p>`: Defineix un paràgraf de text.
* `<ul>`: Crea una llista desordenada (amb vinyetes).
* `<li>`: Representa cada element dins d'una llista (`<ul>` o `<ol>`).
* `<a>`: Crea un enllaç (`href`) cap a una altra secció, pàgina, recurs extern o adreça de correu (`mailto:`).
* `<strong>`: Ressalta text amb importància forta (per defecte es mostra en negreta).
* `<em>`: Dona èmfasi a una paraula o frase (per defecte es mostra en cursiva).
* `<target="_blank">`: Obre en una nova pestanya.