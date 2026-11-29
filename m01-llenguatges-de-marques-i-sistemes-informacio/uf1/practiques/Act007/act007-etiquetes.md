# Etiquetes i atributs utilitzats a l'Activitat 7 ("Youtube t'estimo - El Búnquer")

> *Aquest document recull únicament els nous atributs i usos introduïts en aquesta activitat. Les etiquetes ja treballades en activitats anteriors (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<h1>`–`<h3>`, `<p>`, `<ul>`, `<li>`, `<a>`, `<strong>`, `<em>`, `<figure>`, `<img>`, `<figcaption>`, `<audio>`, `<source>`, `<iframe>`, `<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`) mantenen la mateixa funció.*

### Nous atributs en elements incrustats (`<iframe>`)
* `title` (en `<iframe>`): Proporciona una descripció accessible del contingut incrustat (com ara el títol del vídeo de YouTube) per a lectors de pantalla.
* `allow`: Defineix les polítiques de permisos i funcionalitats que el marc incrustat pot utilitzar (per exemple, `autoplay`, `fullscreen`, `picture-in-picture` o `encrypted-media`).
* `referrerpolicy`: Controla quina informació d'origen (capçalera *Referer*) s'envia en carregar el recurs extern (per exemple, `strict-origin-when-cross-origin`).
* `loading="lazy"`: Indica al navegador que retardi la càrrega de l'`<iframe>` (com el mapa de Google Maps o el reproductor de Spotify) fins que l'usuari es desplaci a prop seu, millorant el rendiment inicial de la pàgina.

### Tipus d'àudio (`<source>`)
* `type="audio/mp3"`: Especifica el format MIME del fitxer d'àudio perquè el navegador sàpiga abans de descarregar-lo si el pot reproduir.