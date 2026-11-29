# Etiquetes i atributs utilitzats a l'Activitat 9 ("Enquesta Definitiva: Superherois")

> *Aquest document recull únicament els tipus d'entrada i atributs nous introduïts en aquesta activitat. Les etiquetes i camps ja treballats en activitats anteriors (`<header>`, `<main>`, `<footer>`, `<h1>`, `<h3>`, `<p>`, `<br>`, `<form>`, `<fieldset>`, `<legend>`, `<label>`, `<select>`, `<button>`, `type="text"`, `type="email"`, `type="date"`, `type="tel"`, `type="radio"`, `type="checkbox"`, `required`, `minlength`, `maxlength`, `pattern`, `placeholder`) mantenen la mateixa funció.*

### Nous tipus d'`<input>`
* `password`: Oculta els caràcters escrits per protegir contrasenyes o claus secretes.
* `number`: Permet introduir valors numèrics, sovint amb controls d'increment/decrement i límits (`min`, `max`).
* `range`: Mostra un control lliscant per triar un valor dins d'un interval numèric (`min` a `max`).
* `time`: Permet seleccionar una hora concreta (hores i minuts).
* `color`: Obre un selector de color per triar un valor cromàtic (normalment en format hexadecimal).
* `url`: Valida que el text introduït tingui format d'adreça web (URL).

### Nous atributs en camps i opcions
* `min` / `max`: Fixen el valor mínim i màxim permès en camps numèrics, de rang o de data.
* `value`: Defineix el valor inicial per defecte d'un camp o el valor que s'enviarà al servidor en seleccionar una opció.
* `disabled`: Desactiva una opció o un control perquè no es pugui seleccionar ni enviar (utilitzat a l'opció per defecte del `<select>`).
* `selected`: Indica quina `<option>` d'un `<select>` apareix marcada per defecte en carregar la pàgina.