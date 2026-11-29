# Etiquetes utilitzades a l'Activitat 8 ("Inscripció a un Curs Online")

> *Aquest document recull únicament les etiquetes i atributs nous introduïts en aquesta activitat. Les etiquetes ja treballades en activitats anteriors (`<h1>`, `<figure>`, `<img>`, `<br>`) mantenen la mateixa funció.*

### Estructura del formulari
* `<form>`: Defineix un formulari interactiu per recollir dades de l'usuari i enviar-les a una destinació (`action`) mitjançant un mètode (`method`, com `GET` o `POST`).
* `<fieldset>`: Agrupa camps i elements relacionats dins d'un formulari per organitzar-los visualment i semànticament.
* `<legend>`: Defineix el títol o descripció d'un grup `<fieldset>`.
* `<label>`: Associa una etiqueta descriptiva a un control de formulari (mitjançant l'atribut `for` vinculat a l'`id` de l'input), millorant l'accessibilitat i permetent fer clic al text per enfocar el camp.

### Camps d'entrada i selecció
* `<input>`: Element interactiu per introduir dades segons el seu atribut `type`:
  * `text`: Text d'una sola línia.
  * `email`: Valida que el contingut tingui format de correu electrònic.
  * `tel`: Camp per a números de telèfon (es pot combinar amb `pattern` per exigir un format concret).
  * `date`: Selector de data (calendari).
  * `radio`: Botó d'opció excloent dins d'un mateix `name` (només se'n pot marcar un).
  * `checkbox`: Casella de selecció independent o múltiple.
  * `file`: Permet seleccionar un o més fitxers del dispositiu (amb `accept` es poden filtrar extensions, com `.pdf`).
  * `list` (en `<input>`): Vincula el camp de text a un `<datalist>` per oferir suggeriments predefinits sense impedir escriure'n d'altres.
* `<select>`: Crea un menú desplegable d'opcions (`<option>`). Amb l'atribut `multiple` permet seleccionar diverses opcions alhora.
* `<optgroup>`: Agrupa opcions `<option>` dins d'un `<select>` sota una categoria (`label`).
* `<textarea>`: Àrea de text multilínia per a textos llargs, configurables amb `rows` i `cols`.
* `<datalist>`: Conté una llista d'elements `<option>` amb valors suggerits associats a un `<input list="...">`.
* `<button>`: Crea un botó interactiu dins del formulari (`type="submit"` per enviar les dades o `type="reset"` per restablir-ne els valors).

### Atributs de validació HTML5
* `required`: Obliga a omplir o marcar el camp abans d'enviar el formulari.
* `minlength` / `maxlength`: Defineixen el nombre mínim i màxim de caràcters permesos en textos o `textarea`.
* `pattern`: Estableix una expressió regular que el valor introduït ha de complir.
* `placeholder`: Mostra un text d'ajuda o exemple dins del camp quan està buit.