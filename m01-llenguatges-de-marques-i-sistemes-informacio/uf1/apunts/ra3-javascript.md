# Guia de JavaScript

Aquest document unifica i sintetitza tots els fonaments de la programació amb JavaScript i el tractament de dades amb JSON: des de l'enllaçat amb HTML i la consola del navegador fins a variables, tipus de dades, operadors, estructures de control, vectors, cadenes, funcions, introducció a la POO, manipulació del DOM i esdeveniments.

## Índex de continguts

 1. [Introducció a JavaScript, enllaçat i consola](#1-introducci%C3%B3-a-javascript-enlla%C3%A7at-i-consola)
 2. [Variables i constants](#2-variables-i-constants)
 3. [Tipus de dades primitius i `typeof`](#3-tipus-de-dades-primitius-i-typeof)
 4. [Operadors aritmètics, relacionals i lògics](#4-operadors-aritm%C3%A8tics-relacionals-i-l%C3%B2gics)
 5. [Estructures condicionals](#5-estructures-condicionals)
 6. [Estructures iteratives (bucles)](#6-estructures-iteratives-bucles)
 7. [Vectors (*arrays*)](#7-vectors-arrays)
 8. [Cadenes de text (*strings*)](#8-cadenes-de-text-strings)
 9. [Funcions i *arrow functions*](#9-funcions-i-arrow-functions)
10. [Introducció a la programació orientada a objectes (POO)](#10-introducci%C3%B3-a-la-programaci%C3%B3-orientada-a-objectes-poo)
11. [Manipulació del DOM (Document Object Model)](#11-manipulaci%C3%B3-del-dom-document-object-model)
12. [Esdeveniments (*events*)](#12-esdeveniments-events)

## 1. Introducció a JavaScript, enllaçat i consola

### L'origen de JavaScript

L'any **1995**, l'empresa *Netscape Communications* necessitava un llenguatge de programació que permetés fer les pàgines web interactives i dinàmiques. Les pàgines web eren estàtiques, només mostraven text i imatges sense cap capacitat de respondre a les interaccions de l'usuari.

L'enginyer **Brendan Eich**, que treballava a Netscape, va crear en només 10 dies un llenguatge de programació senzill que es podia executar dins del navegador. Inicialment es va anomenar *Mocha*, després *LiveScript*, i finalment va adoptar el nom de **JavaScript** per aprofitar la popularitat del llenguatge Java, tot i que no tenen res a veure.

JavaScript va revolucionar la web perquè va permetre:

* Validar la informació de formularis abans d'enviar-los al servidor.
* Modificar el contingut de la pàgina web sense haver de recarregar-la.
* Respondre a accions de l'usuari, com els clics del ratolí, teclat, etc.
* Crear animacions i efectes visuals abans que ho fes CSS de manera independent.
* Això va permetre crear: menús desplegables, *sliders*, jocs simples, formularis dinàmics, etc.

Avui dia, JavaScript és un dels llenguatges de programació més utilitzats del món i és essencial per al desenvolupament web modern.

### Què és JavaScript?

JavaScript és un llenguatge de programació que s'executa principalment als navegadors web. Permet que les pàgines web interaccionin amb els usuaris i disposin d'un comportament dinàmic, complementant els llenguatges d'estructura i d'estils HTML i CSS.

| Llenguatge | Tipus | Funció principal |
| :--- | :--- | :--- |
| **HTML** | Llenguatge de marques | Defineix l'**estructura i el contingut**. |
| **CSS** | Llenguatge d'estils | Defineix l'**aspecte i el disseny visual**. |
| **JavaScript** | Llenguatge de programació | Defineix el **comportament i la lògica** de la pàgina. |

### Característiques principals de JavaScript

* **Llenguatge interpretat:** el navegador executa el codi JavaScript línia per línia, sense necessitat de compilar-lo prèviament.
* **Orientat a esdeveniments:** pot donar resposta a accions de l'usuari com clics i moviments del ratolí, prémer tecles del teclat, etc.
* **Manipulació del DOM:** pot accedir i modificar l'estructura HTML i els estils CSS de forma dinàmica (a temps real).
* **Asíncron:** pot executar tasques sense bloquejar la càrrega de la pàgina (sol·licitar dades a un servidor i actualitzar una part de la pàgina).
* **Multiplataforma:** funciona en qualsevol navegador modern (Chrome, Firefox, Safari, etc.).

### Com enllaçar JavaScript amb HTML (`type="module"`)

Per incloure codi JavaScript a una pàgina web, fem servir l'etiqueta `<script>`. La forma més moderna, ordenada i recomanada és crear un fitxer extern amb extensió `.js` i enllaçar-lo des de l'HTML al `<head>` indicant `type="module"`. Els mòduls de JavaScript permeten organitzar el codi en fitxers independents i importar/exportar funcionalitats entre ells.

```html
<!DOCTYPE html>
<html lang="ca">
  <head>
    <meta charset="UTF-8" />
    <title>Pàgina amb mòduls JS</title>
    <!-- JavaScript com a mòdul -->
    <script type="module" src="./main.js"></script>
  </head>
  <body>
    <h1>Hola món!</h1>
  </body>
</html>
```

**Avantatges d'utilitzar `type="module"`:**

* Garanteix que el codi JS s'executi després de carregar l'HTML i manté els fitxers agrupats al `<head>` juntament amb els fitxers de CSS.
* Els mòduls es descarreguen en paral·lel i s'executen després que el DOM estigui carregat, sense bloquejar la lectura del codi HTML.
* Permeten utilitzar `import` i `export` per modularitzar el codi (dividir el codi en mòduls reutilitzables).
* Cada mòdul disposa del seu propi àmbit, evitant la "contaminació" de l'àmbit global.
* Facilita l'organització, manteniment i escalabilitat dels projectes i el seu rendiment.

### La consola del navegador

La consola del navegador és una eina fonamental per depurar (trobar errors i mostrar missatges temporals) i fer proves de codi JavaScript.

* **Windows/Linux:** tecla `F12` o combinació `Ctrl + Shift + J` (Chrome/Edge) o `Ctrl + Shift + K` (Firefox).
* **Des del menú:** botó dret → *Inspeccionar* → pestanya *Consola*.

| Mètode | Funció principal | Exemple |
| :--- | :--- | :--- |
| `console.log()` | Mostra un missatge simple per depurar i comprovar valors. | `console.log('Hola, món!');` |
| `console.warn()` | Mostra un avís (*warning*). | `console.warn('Això és un avís');` |
| `console.error()` | Mostra un error. | `console.error('Això és un error');` |
| `console.table()` | Mostra una taula de dades. | `console.table([1, 2, 3, 4, 5]);` |
| `console.clear()` | Neteja la consola. | `console.clear();` |

```javascript
// Mostrar un missatge simple
console.log('Hola, món! Això es mostra gràcies a JavaScript.');

// Mostrar un avís (warning)
console.warn('Això és un avís');

// Mostrar un error
console.error('Això és un error');

// Mostrar una taula de dades
console.table([1, 2, 3, 4, 5]);

// Netejar la consola
console.clear();
```

### Exemple pràctic complet: HTML + JavaScript

**1. Crear el document HTML (`index.html`)**

```html
<!DOCTYPE html>
<html lang="ca">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>El meu primer programa amb JavaScript</title>
    <script type="module" src="./main.js"></script>
  </head>
  <body>
    <h1>Primer programa amb JavaScript!</h1>
    <p>Obre la consola del navegador per veure el missatge del desenvolupador.</p>
  </body>
</html>
```

**2. Crear el fitxer JavaScript (`main.js`)**

```javascript
// El meu primer programa en JavaScript
console.log('Hola a tothom!');
console.log('JavaScript està funcionant correctament.');
```

**3. Obrir el fitxer i veure els resultats**

1. Obre amb el *Live Server* el fitxer `index.html`.
2. Obre la consola (`F12` o `Ctrl + Shift + J`).
3. Veuràs els missatges que hem escrit amb `console.log()`.

## 2. Variables i constants

**Què són?** Espais de memòria (com caixes) on guardem informació que necessitem utilitzar al nostre programa (un número, un text, un valor cert/fals, etc.).

* **Exemple de joc:** guardar la vida del jugador, la puntuació actual, el nom del personatge o el nivell en què estem.
* **Exercici mental:** si un jugador comença amb 100 punts de vida i rep 25 punts de mal, com guardem la vida inicial? Com actualitzem la vida després del mal?

```text
+-----------------------------------+
|  [nom: vidaJugador]               |
|  Valor: 100   (tipus: number)     |
+-----------------------------------+
```

Cada variable disposa de:

* Un **nom** (`vidaJugador`, `puntuacio`, `nomPersonatge`...)
* Un **valor** (`100`, `0`, `"Link"`...)
* Un **tipus de dada** (número, text, booleà...)

**Per què necessitem variables?**

* Emmagatzemar informació per utilitzar-la més endavant.
* Modificar valors durant l'execució del programa.
* Fer càlculs amb la informació guardada.
* Reutilitzar la informació en diferents parts del codi.

### Crear variables amb `let`

```javascript
let vidaJugador = 100;
let puntuacio = 0;
let nomPersonatge = 'Link';
let estaViu = true;
let nivell = 1;
```

### Regles per nomenar variables

* **Poden contenir:** lletres, números, guions baixos (`_`) i el símbol del dòlar (`$`).
* **Han de començar per:** una lletra, guió baix (`_`) o dòlar (`$`).
* **NO poden:** començar per un número, contenir espais ni ser paraules reservades de JavaScript (`let`, `if`, `for`, etc.).

```javascript
// CORRECTE
let vidaJugador = 100;
let puntuacio_total = 0;
let nivel1Completat = false;
let _vidaTemporal = 50;
let $preu = 29.99;

// INCORRECTE
let 1nivel = 1;           // No pot començar per número
let vida jugador = 100;   // No pot tenir espais
let let = 5;              // 'let' és paraula reservada
```

### Convencions de nomenclatura (`camelCase`)

En JavaScript s'utilitza la convenció **camelCase**: la primera paraula en minúscula i les següents amb la primera lletra en majúscula.

```javascript
let vidaJugador = 100;          // camelCase (recomanat en JS)
let puntuacioMaxima = 9999;     // camelCase
let nomCompletPersonatge = 'Zelda';

let VidaJugador = 100;          // PascalCase (per a classes)
let vida_jugador = 100;         // snake_case (altres llenguatges com Python)
```

### Modificar el valor d'una variable

Un cop creada una variable amb `let`, podem canviar el seu valor tantes vegades com calgui **sense tornar a posar `let`**:

```javascript
let vida = 100;
console.log(`Vida inicial: ${vida}`); // 100

vida = 75; // El jugador rep dany
console.log(`Després del dany: ${vida}`); // 75

vida = 95; // El jugador es cura
console.log(`Després de curar-se: ${vida}`); // 95
```

> **Important:** quan modifiquem una variable, NO utilitzem `let`, només el nom:
>
> ```javascript
> let puntuacio = 0;
> puntuacio = 10;     // CORRECTE
> let puntuacio = 20; // ERROR: ja existeix
> ```

### Constants amb `const`

Una constant és com una variable però el seu valor **NO es pot modificar** després de ser assignat. Per convenció, les constants que representen valors fixos s'escriuen en **MAJÚSCULES amb guions baixos**:

```javascript
const VIDES_MAXIMES = 3;
const NOM_JOC = 'Super Adventure';
const VELOCITAT_MAXIMA = 10;

const MAX_PUNTS_NIVELL = 100; // Sempre seran 100 punts
const DANY_ESPASA = 25;       // L'espasa sempre fa 25 de dany
const MAX_JUGADORS = 4;       // Màxim 4 jugadors
const PI = 3.14159;           // El valor de PI no canvia

console.log(`Constant VIDES_MAXIMES: ${VIDES_MAXIMES}`);
VIDES_MAXIMES = 4; // ERROR: no es pot reassignar una constant
```

## 3. Tipus de dades primitius i `typeof`

**Què són?** La naturalesa de la informació que emmagatzemem. JavaScript és dinàmic: determina automàticament el tipus de dada en funció del valor assignat.

* **Tipus de dades primitius:** `String`, `Number`, `Boolean`, `Null`, `Undefined`.
* **Tipus de dades compostes:** *arrays*, funcions, dates, etc.
* **Exemple de joc:** la vida és un número (`100`), el nom és text (`"Link"`), el jugador està viu? (`true`/`false`).
* **Exercici mental:** quin tipus de dada utilitzaries per guardar: la quantitat total d'enemics, el missatge de `"Game Over"`, si el personatge està atacant o està parat?

### Els 5 tipus de dades bàsics (primitius)

| Tipus | Descripció | Exemple |
| :--- | :--- | :--- |
| **`Number`** | Números enters o decimals (positius, negatius o zero). | `let vida = 100;`, `let temperatura = -15;`, `let velocitat = 3.5;` |
| **`String`** | Cadenes de text entre `'...'`, `"..."` o backticks `` `...` ``. | `let nom = 'Link';`, `let msg = "Has guanyat!";` |
| **`Boolean`** | Valors lògics de cert/fals (`true` o `false`). | `let estaViu = true;`, `let jocAcabat = false;` |
| **`Undefined`** | Variable declarada però **encara sense valor assignat**. | `let puntuacio; // undefined` |
| **`Null`** | Absència **intencionada** de valor ("res"). | `let objecteEquipat = null;` |

```javascript
// 1. Number
let vida = 100;         // Enter positiu
let temperatura = -15;  // Enter negatiu
let velocitat = 3.5;    // Decimal
let puntuacio = 1500;   // Enter gran
let dany = 0;           // Zero

// 2. String (concatenació amb template literals i backticks)
let nom = 'Link';
let missatge = `Benvingut, ${nom}!`;
console.log(missatge); // "Benvingut, Link!"

// 3. Boolean
let estaViu = true;
let estaAtacant = false;
let jocAcabat = false;
let portaOberta = true;
let nivellCompletat = false;

// 4. Undefined
let punts;
console.log(punts); // undefined
punts = 0;
console.log(punts); // 0

// 5. Null
let objecteEquipat = null; // El jugador no té res equipat
let enemicObjectiu = null; // No hi ha cap enemic seleccionat
```

### Comprovar el tipus d'una dada: `typeof`

```javascript
console.log(typeof 100);       // "number"
console.log(typeof 'Hola');    // "string"
console.log(typeof true);      // "boolean"
console.log(typeof undefined); // "undefined"
console.log(typeof null);      // "object" (error històric de JS)
```

## 4. Operadors aritmètics, relacionals i lògics

**Què són?** Símbols que ens permeten realitzar operacions amb les dades:

* **Operadors aritmètics:** càlculs matemàtics amb valors numèrics, constants i variables.
* **Operadors relacionals:** comparen valors i determinen si el resultat és cert (`true`) o fals (`false`).
* **Operadors lògics:** combinen condicions i determinen el resultat final (`true` o `false`).
* **Exemple de joc:** calcular el mal d'un atac potent (`força * 2`), comprovar si tens prou monedes (`monedes >= preu`), combinar condicions (`vida > 0 && municio > 0`).
* **Exercici mental:** un enemic disposa de 50 punts de vida. El jugador fa un atac de 30 de mal i després un de 25. L'enemic està derrotat?

### Ordre de prioritat d'operadors (de major a menor)

| Prioritat | Operadors | Descripció |
| :---: | :--- | :--- |
| 1 | `()` | Parèntesis |
| 2 | `**` | Potència |
| 3 | `*` `/` `%` | Multiplicació, divisió, mòdul |
| 4 | `+` `-` | Suma, resta |
| 5 | `>` `<` `>=` `<=` | Comparacions |
| 6 | `==` `===` `!=` `!==` | Igualtat i desigualtat |
| 7 | `&&` | AND lògic |
| 8 | `\|\|` | OR lògic |

```javascript
// Sense parèntesis
let resultat = 10 + 5 * 2;
console.log(resultat); // 20 (primer 5*2, després +10)

// Amb parèntesis
let resultat2 = (10 + 5) * 2;
console.log(resultat2); // 30 (primer 10+5, després *2)

// Exemple de joc
let atacBase = 10;
let bonus = 5;
let multiplicador = 2;

let danyTotal = (atacBase + bonus) * multiplicador;
console.log('Dany total:', danyTotal); // 30
```

> **Consell:** tot i l'ordre de prioritats, utilitza sempre els parèntesis per deixar clara la teva intenció a l'hora de programar, encara que no siguin necessaris.

## 5. Estructures condicionals

**Què són?** Instruccions que permeten al programa prendre decisions i executar un bloc de codi segons si es compleixen o no les condicions establertes.

* **Exemple de joc:** si la vida `<= 0` → *Game Over*. Si l'experiència `>= 100` → pujar de nivell. Si disposa d'una clau, està davant la porta i prem una tecla concreta → obrir la porta.
* **Exercici mental:** què hauria de passar si un jugador arriba a 0 de vida? I si disposa del màxim de vides i troba un "cor"? I si arriba al final del nivell sense els punts o objectes necessaris? I si ataca un enemic fora del seu abast?

### 1. L'estructura SI (`if`)

```javascript
// Sintaxi
if (condicio) {
  // Codi que s'executa SI la condició és true
}

// Exemples bàsics
let vida = 0;
if (vida <= 0) {
  console.log('GAME OVER :(');
}

let punts = 150;
if (punts >= 100) {
  console.log('Has pujat de nivell!');
}

let teClau = false;
if (teClau) {
  console.log("La porta s'obre");
}
```

**Exemple pràctic: sistema de vida**

```javascript
const VIDA_BAIXA = 30;
let vidaActual = 20;

console.log(`Vida actual: ${vidaActual}`);

if (vidaActual <= 0) {
  console.log('Game Over');
}
if (vidaActual > 0 && vidaActual <= VIDA_BAIXA) {
  console.log('Vida baixa! Utilitza una poció!');
}
if (vidaActual > VIDA_BAIXA) {
  console.log('Vida en bon estat');
}
```

### 2. L'estructura SI/SINÓ (`if...else`)

```javascript
// Sintaxi
if (condicio) {
  // Codi si és true
} else {
  // Codi si és false
}

// Exemple: Comprar espasa
let monedes = 30;
let preuEspasa = 50;
if (monedes >= preuEspasa) {
  console.log("Has comprat l'espasa!");
  monedes = monedes - preuEspasa;
} else {
  console.log('No disposes de prou monedes :(');
}

// Exemple: Dia / Nit
let esDeDia = true;
let nivellEnemic = 1;
if (esDeDia) {
  console.log('És de dia, els enemics són dèbils');
  nivellEnemic = 5;
} else {
  console.log('És de nit, els enemics són més forts');
  nivellEnemic = 10;
}

// Exemple: Validar atac
let municio = 5;
if (municio > 0) {
  console.log('Atac executat!');
  municio--;
  console.log(`Munició restant: ${municio}`);
} else {
  console.log('Sense munició! Recarrega!');
}
```

### 3. L'estructura composta (`if...else if...else`)

```javascript
// Exemple: Classificació de puntuació
let puntuacio = 690;

if (puntuacio >= 1000) {
  console.log('Rang: LLEGENDA');
} else if (puntuacio >= 750) {
  console.log('Rang: OR');
} else if (puntuacio >= 500) {
  console.log('Rang: PLATA');
} else if (puntuacio >= 250) {
  console.log('Rang: BRONZE');
} else {
  console.log('Rang: PRINCIPIANT');
}
```

**Exemple: sistema de salut**

```javascript
let vida = 45;
const VIDA_MAXIMA = 100;

console.log(`Vida: ${vida} / ${VIDA_MAXIMA}`);
if (vida <= 0) {
  console.log('Partida finalitzada :(');
} else if (vida < 20) {
  console.log("Crític! Cura't amb una Súper Poció!");
} else if (vida < 50) {
  console.log('Vida baixa, vés amb compte.');
} else if (vida < 80) {
  console.log('Vida correcta');
} else {
  console.log('Vida excel·lent :)');
}
```

**Exemple: sistema de clima en el joc**

```javascript
let temperatura = -5;
let velocitat = 100;
let vida = 100;

console.log(`Temperatura: ${temperatura}°C`);
if (temperatura < -10) {
  console.log('Congelat! -50% velocitat i -25% vida');
  velocitat = velocitat - velocitat / 2;
  vida = vida - vida / 4;
} else if (temperatura < 0) {
  console.log('Molt fred! -25% velocitat');
  velocitat = velocitat - velocitat / 4;
} else if (temperatura < 15) {
  console.log('Fred, però suportable -10% velocitat');
  velocitat = velocitat - velocitat / 10;
} else if (temperatura < 30) {
  console.log('Temperatura ideal');
} else {
  console.log('Massa calor! -10% vida/min');
  vida = vida - vida / 10;
}
```

### 4. Condicionals niuades (*nested conditions*)

```javascript
// Exemple: Porta i clau
let teClau = true;
let portaTancada = true;

if (portaTancada) {
  console.log('La porta està tancada');
  if (teClau) {
    console.log("Utilitzes la clau i s'obre la porta!");
  } else {
    console.log('Necessites una clau');
  }
} else {
  console.log('La porta ja està oberta');
}

// Exemple: Accés a masmorra
let nivell = 8;
let tePasse = false;
let haCompletatQuestPrevia = true;

if (nivell >= 5) {
  console.log("Disposes d'un nivell mínim per accedir.");
  if (tePasse) {
    console.log("Disposes d'un passe. Accés concedit!");
  } else if (haCompletatQuestPrevia) {
    console.log('No tens passe però has completat la quest prèvia. Accés concedit!');
  } else {
    console.log('Necessites completar la quest prèvia o tenir un passe');
  }
} else {
  console.log('Nivell insuficient per accedir a la masmorra.');
}
```

### 5. L'estructura de casos (`switch`)

Quan hem d'avaluar diverses condicions basades en el mateix valor, `switch` és més llegible que múltiples `if / else if`.

```javascript
// Exemple: Menú del joc
let opcio = 2;

switch (opcio) {
  case 1:
    console.log('Iniciant una nova partida...');
    break;
  case 2:
    console.log("Obrint el menú d'opcions...");
    break;
  case 3:
    console.log('Mostrant les puntuacions...');
    break;
  case 4:
    console.log('Sortint del joc...');
    break;
  default:
    console.log('Opció no vàlida');
}
```

> **Important:** no oblidis el `break`! Si no el poses, continuarà executant els següents casos.

### 6. Operador ternari (`? :`)

Forma compacta d'escriure un `if...else` simple en una sola línia per assignar valors a variables.

```javascript
// Sintaxi: let resultat = condicio ? valorSiTrue : valorSiFalse;

let vida = 50;
let estat = vida > 0 ? 'Viu' : 'Mort';
console.log(estat); // "Viu"

let esDia = true;
let missatge = esDia ? 'Bon dia!' : 'Bona nit!';

let punts = 80;
let rang = punts >= 100 ? 'PRO' : 'Novell';

let nomInput;
let nom = nomInput !== undefined ? nomInput : 'Jugador';
```

## 6. Estructures iteratives (bucles)

**Què són?** Instruccions que permeten repetir l'execució d'un bloc de codi fins que es compleixi una condició o es realitzi un nombre determinat d'iteracions.

* **Exemples de joc:** generar 100 enemics, moure un projectil fins que surti de la pantalla, recórrer tots els objectes de l'inventari, comprovar col·lisions, actualitzar tots els NPC, aplicar dany d'àrea.
* **Exercici mental:** com faries que un enemic es mogués 5 posicions cap a l'esquerra sense repetir 5 vegades la mateixa línia?

### 1. El bucle `while` (MENTRE)

S'utilitza quan **NO sabem** el número exacte de repeticions, però tenim una condició per aturar el bucle.

```javascript
// Exemple bàsic
let comptador = 0;
while (comptador < 5) {
  console.log(`Comptador: ${comptador}`);
  comptador++;
}

// Exemple: Recollir monedes fins arribar a 100
let monedes = 0;
const MONEDES_OBJECTIU = 100;
const MONEDES_PER_ENEMIC = 15;
let enemicsDerrotats = 0;

while (monedes < MONEDES_OBJECTIU) {
  enemicsDerrotats++;
  monedes += MONEDES_PER_ENEMIC;
  console.log(`Enemic derrotat! Monedes actuals: ${monedes}`);
}

// Exemple: Moure projectil fins sortir de pantalla
let posicioX = 0;
const VELOCITAT = 10;
const LIMIT_PANTALLA = 100;

while (posicioX < LIMIT_PANTALLA) {
  posicioX += VELOCITAT;
  console.log(`PosicióX Projectil: ${posicioX}`);
}

// Exemple: Jugador vs Enemic
let vidaEnemic = 100;
let atacJugador = 20;
let enemicDerrotat = false;
let torn = 1;

while (enemicDerrotat === false && torn < 5) {
  vidaEnemic -= atacJugador;
  if (vidaEnemic <= 0) {
    enemicDerrotat = true;
  }
  torn++;
}
console.log(`Enemic derrotat? ${enemicDerrotat}`); // false (en 4 torns només baixa 80)
```

### 2. El bucle `for` (PER A)

S'utilitza quan **sabem exactament** quantes vegades volem repetir una acció.

```javascript
// Sintaxi: for (inicialització; condició; increment)
for (let i = 0; i < 5; i++) {
  console.log('Iteració:', i);
}

// Exemple 1: Generar enemics
const NUM_ENEMICS = 15;
for (let i = 0; i < NUM_ENEMICS; i++) {
  console.log(`Enemic #${i + 1} generat`);
}

// Exemple 2: Calcular dany total
const DANY_PER_ATAC = 15;
const NUM_ATACS = 4;
let danyTotal = 0;
for (let i = 0; i < NUM_ATACS; i++) {
  danyTotal += DANY_PER_ATAC;
  console.log(`Atac ${i + 1} - Dany acumulat: ${danyTotal}`);
}
```

### 3. Bucles niuats (*nested loops*)

```javascript
// Exemple: Graella de joc (mapa)
const FILES = 3;
const COLUMNES = 4;

for (let fila = 0; fila < FILES; fila++) {
  let caselles = '';
  for (let col = 0; col < COLUMNES; col++) {
    caselles += '[X] ';
  }
  console.log(caselles);
}
// [X] [X] [X] [X]
// [X] [X] [X] [X]
// [X] [X] [X] [X]

// Exemple: Combats entre jugadors i enemics
const jugadors = ['Pep', 'Pepet', 'Pepito'];
const enemics = ['Enemic1', 'Enemic2', 'Enemic3', 'Enemic4'];

for (let i = 0; i < jugadors.length; i++) {
  for (let j = 0; j < enemics.length; j++) {
    console.log(`Combat: ${jugadors[i]} vs ${enemics[j]}`);
  }
}
```

### 4. Instruccions `break` i `continue`

* **`break`:** surt del bucle immediatament.
* **`continue`:** salta la iteració actual i passa a la següent.

```javascript
// break: Buscar objecte a l'inventari
const inventari = ['poció', 'espasa', 'clau', 'escut', 'arc'];
let objecteCercat = 'clau';
let posicio = -1;

for (let i = 0; i < inventari.length; i++) {
  if (inventari[i] === objecteCercat) {
    posicio = i;
    console.log('Objecte trobat!');
    break;
  }
}

// continue: Atacar només als enemics vius
const vidaEnemics = [0, 50, 0, 30, 0];
for (let i = 0; i < vidaEnemics.length; i++) {
  if (vidaEnemics[i] === 0) {
    console.log(`L'enemic ${i} ja està mort, el saltem.`);
    continue;
  }
  console.log(`Atacant enemic ${i} (Vida: ${vidaEnemics[i]})`);
}
```

## 7. Vectors (*arrays*)

Un vector és una llista ordenada de valors dins d'una mateixa variable. Cada posició té un índex que **comença a comptar des de `0`**.

```javascript
let inventari = [];                              // Vector buit
let fruites = ['poma', 'plàtan', 'taronja'];     // Vector de text
let puntuacions = [1500, 1200, 980, 750, 500];   // Vector de números
let dades = ['Mario', 35, true, 100.5];          // Vector mixt

console.log(fruites[0]);                         // "poma"
console.log(fruites.length);                     // 3
console.log(fruites[fruites.length - 1]);        // "taronja" (últim element)
```

### Mètodes bàsics de vectors

| Mètode | Acció | Exemple |
| :--- | :--- | :--- |
| `.push(el)` | Afegeix al **final**. | `inventari.push('espasa');` |
| `.unshift(el)` | Afegeix al **principi**. | `inventari.unshift('escut');` |
| `.pop()` | Elimina del **final**. | `objectes.pop();` |
| `.shift()` | Elimina del **principi**. | `objectes.shift();` |
| `.indexOf(el)` | Retorna la posició (`-1` si no hi és). | `personatges.indexOf('Zelda'); // 2` |
| `.includes(el)` | Retorna `true`/`false` si existeix. | `personatges.includes('Link'); // true` |

### Recórrer vectors: `for` vs `forEach`

```javascript
const enemics = ['Goblin', 'Orc', 'Troll', 'Dragon'];

// Bucle for clàssic
for (let i = 0; i < enemics.length; i++) {
  console.log(`Enemic ${i + 1}: ${enemics[i]}`);
}

// Mètode modern forEach
enemics.forEach((enemic, index) => {
  console.log(`Enemic #${index + 1}: ${enemic}`);
});
```

### Exemple pràctic amb vectors d'objectes (*object literal*)

```javascript
const enemics = [
  { nom: 'Goblin', vida: 50 },
  { nom: 'Orc', vida: 100 },
  { nom: 'Troll', vida: 150 },
];
let atacJugador = 40;

enemics.forEach(enemic => {
  enemic.vida -= atacJugador;
  console.log(`${enemic.nom} - Vida restant: ${enemic.vida}`);
});
```

## 8. Cadenes de text (*strings*)

Una cadena és una seqüència de caràcters accessible per índex (comença a `0`) i amb propietat `.length`.

| Mètode | Funció | Exemple |
| :--- | :--- | :--- |
| `.toUpperCase()` / `.toLowerCase()` | Converteix a majúscules / minúscules. | `'mario'.toUpperCase()` → `'MARIO'` |
| `.includes(text)` | Comprova si conté una subcadena. | `frase.includes('JavaScript')` → `true` |
| `.indexOf(text)` | Posició d'inici (`-1` si no la troba). | `frase.indexOf('món')` → `26` |
| `.startsWith()` / `.endsWith()` | Comprova l'inici o el final. | `frase.endsWith('JavaScript!')` → `true` |
| `.substring(inici, fi)` | Extreu una part de la cadena. | `'JavaScript'.substring(0, 4)` → `'Java'` |
| `.replace(a, b)` | Substitueix text (no modifica l'original). | `'Hola món'.replace('món', 'jugador!')` |
| `.split(separador)` | Converteix la cadena en vector. | `'a,b,c'.split(',')` → `['a', 'b', 'c']` |
| `.join(separador)` | Uneix un vector en una cadena. | `['Game', 'Over'].join(' ')` → `'Game Over'` |
| `.trim()` | Elimina espais al principi i al final. | `'  Mario  '.trim()` → `'Mario'` |

### *Template literals* (backticks `` ` ``) i cadenes multilínia

```javascript
let nom = 'Link';
let vida = 80;
let vidaMaxima = 100;

let missatge = `El jugador ${nom} té ${vida}/${vidaMaxima} de vida`;
let percentatge = `Vida: ${((vida / vidaMaxima) * 100).toFixed(0)}%`;

let dialeg = `
Benvingut, viatger!
Necessito que em portis la clau daurada.
`;
```

## 9. Funcions i *arrow functions*

Les funcions són blocs de codi reutilitzables que realitzen una tasca concreta, poden rebre paràmetres d'entrada i retornar un resultat amb `return`.

**Avantatges:** reutilització, organització, manteniment i modularitat.

### 1. Declaració clàssica, paràmetres i `return`

```javascript
// Funció bàsica
function saludar() {
  console.log('Hola, Jugador!');
}
saludar();

// Amb paràmetres per defecte
function crearPersonatge(nom = 'Jugador', vida = 100, nivell = 1) {
  console.log(`Nom: ${nom} | Vida: ${vida} | Nivell: ${nivell}`);
}
crearPersonatge('Link', 120, 5);
crearPersonatge('Mario');

// Amb return (el codi després de return NO s'executa)
function estaViu(vida) {
  return vida > 0;
}
```

### 2. *Arrow functions* (funcions fletxa)

```javascript
// Clàssica
function atacar(jugador, enemic) {
  return `${jugador} ataca a ${enemic}!`;
}

// Arrow function
const atacarArrow = (jugador, enemic) => {
  return `${jugador} ataca a ${enemic}!`;
};

// Arrow function compacta (return implícit)
const atacarCompacte = (jugador, enemic) => `${jugador} ataca a ${enemic}!`;

// Un sol paràmetre (sense parèntesis)
const duplicarXP = exp => exp * 2;

// Sense paràmetres
const iniciarPartida = () => console.log('Comença la partida!');
```

### 3. Àmbit de les variables (*scope*)

* Les variables **globals** són accessibles des de tot el codi.
* Les variables **locals** declarades dins d'una funció només existeixen dins d'aquella funció.

```javascript
let puntuacioGlobal = 0; // Variable global

function afegirPunts(punts) {
  let bonus = 10; // Variable local
  puntuacioGlobal += punts + bonus;
}

afegirPunts(50);
console.log(puntuacioGlobal); // 60
console.log(bonus);           // ERROR: bonus no existeix fora de la funció
```

## 10. Introducció a la programació orientada a objectes (POO)

La **POO** és un paradigma de programació que organitza el codi en objectes que representen entitats del món real. Cada objecte té **propietats** (característiques) i **mètodes** (funcions/comportaments).

### Els 4 fonaments de la POO

* **Abstracció:** representar una entitat del món real de forma simplificada definint **classes** (plantilla) i creant **objectes** (instàncies).
* **Encapsulat:** amagar els detalls interns d'un objecte, exposant només una interfície per interactuar-hi i protegir la integritat de les dades.
* **Herència:** definir noves classes (*subclasses*) a partir de classes existents (*superclasse*), heretant propietats i mètodes.
* **Polimorfisme:** capacitat d'un objecte de respondre de manera diferent a un mateix mètode segons el context o la classe que l'implementi.

### Analogia i conceptes clau

* **Classe:** plànol d'una casa (o plantilla `Personatge`).
* **Objecte:** casa construïda segons el plànol (o `jugador1` = Link).
* **`constructor`:** mètode especial que s'executa automàticament al crear un objecte per inicialitzar les propietats.
* **`this`:** fa referència a les propietats i mètodes de la pròpia instància de l'objecte.

### Exemple complet: classe `Personatge`

```javascript
class Personatge {
  constructor(nom, vida, atac, posicio) {
    this.nom = nom;
    this.vida = vida;
    this.atac = atac;
    this.posicio = posicio;
    this.punts = 0;
  }

  atacar() {
    console.log(`Atac: ${this.atac} de dany!`);
  }

  moure() {
    this.posicio += 10;
    console.log(`Posició: ${this.posicio}`);
  }
}

// Instanciació (crear objectes)
const jugador1 = new Personatge('Link', 100, 35, 10);
const jugador2 = new Personatge('Zelda', 80, 20, 50);

jugador1.atacar(); // Atac: 35 de dany!
jugador2.atacar(); // Atac: 20 de dany!

jugador1.moure();  // Posició: 20
jugador2.moure();  // Posició: 60
```

## 11. Manipulació del DOM (Document Object Model)

El **DOM** (*Document Object Model*) és la representació en forma d'arbre de nodes que fa el navegador d'una pàgina HTML. Cada etiqueta HTML es converteix en un node d'aquest arbre, i és el propi navegador el que proporciona eines per poder interactuar amb els elements HTML a través de JavaScript.

Amb JS podem modificar el contingut de text, l'estructura HTML i els estils CSS dels diferents elements de manera dinàmica (**sense haver de recarregar la pàgina**), així com donar resposta als esdeveniments generats per l'usuari (clics, moviments del ratolí, entrades de teclat, etc.).

### Manipulació dinàmica del DOM

Al carregar la pàgina web es genera l'objecte `document`, que emmagatzema tot el contingut HTML. Amb JavaScript podem accedir als seus mètodes i propietats per:

* Seleccionar elements.
* Modificar elements existents:
  * El contingut (text o altres elements HTML).
  * Els estils CSS.
  * Els atributs i les classes.
* Afegir elements nous.
* Eliminar elements existents.

### Estructura HTML i arbre DOM

Quan el navegador interpreta aquest HTML:

```html
<div id="jugador-stats">
  <h2>Xavi</h2>
  <p class="nivell">Nivell: 17</p>
  <p class="vida">Vida: 100</p>
</div>
```

Crea la següent estructura DOM (arbre):

```text
div#jugador-stats
├── h2 (text: "Nom del Jugador")
├── p.nivell (text: "Nivell: 17")
└── p.vida (text: "Vida: 100")
```

### 1. Seleccionar elements del DOM

Abans de modificar un element, primer l'hem de seleccionar (identificar-lo dins l'arbre).

| Mètode | Funció principal | Retorn |
| :--- | :--- | :--- |
| `document.querySelector(selector)` | Selecciona **un únic element** HTML que coincideix amb el selector CSS (si n'hi ha diversos, escull el primer). | Element DOM (o `null`). |
| `document.querySelectorAll(selector)` | Selecciona **TOTS els elements** HTML que coincideixen amb el selector CSS i els agrupa en una llista/vector (`NodeList`). | Llista d'elements. |

#### 1.1 `document.querySelector()`

```html
<h1 id="titol">The Legend of Zelda</h1>
<p class="missatge">Observa bé el teu voltant abans de moure't, hi ha enemics per tot arreu.</p>
<p class="missatge">Puja de nivell abans d'accedir a certes zones del joc.</p>
<a href="./nivell2.html" class="nivell">Accedeix al nivell 2</a>
```

```javascript
// Selecciona el primer element amb el id "titol"
const titol = document.querySelector('#titol');

// Selecciona el primer element amb classe "missatge"
const primerMissatge = document.querySelector('.missatge');

// També es poden seleccionar etiquetes, etc.
const primerAnchor = document.querySelector('a');

// Mostrem per consola els diferents elements seleccionats
console.log(titol);
console.log(primerMissatge);
console.log(primerAnchor);
```

#### 1.2 `document.querySelectorAll()`

```html
<ul id="jugador1">
  <li class="atac">Hyper Beam</li>
  <li class="atac">Giga Impact</li>
  <li class="atac">Draco Meteor</li>
  <li class="atac">Dragon Ascent</li>
</ul>
```

```javascript
// Selecciona tots els elements de la classe ".atac" del id "#jugador1"
const atacsJugador1 = document.querySelectorAll('#jugador1 .atac');
console.log(atacsJugador1);
```

### 2. Modificar contingut d'elements del DOM

#### 2.1 `textContent` — Modificar només el text

```html
<h2>Jugador 1</h2>
<div id="jugador1">
  <h3 id="nom">Kratos</h3>
  <p id="vida">Vida: 100</p>
</div>
```

```javascript
// Inicialment la Vida = 100 però es modifica el valor i es mostra vida = 75.
const vida = document.querySelector('#jugador1 #vida');
console.log(vida.textContent);
vida.textContent = 'Vida: 75';

// Exercici: Modifica el nom de Kratos per el d'un altre personatge
```

#### 2.2 `innerHTML` — Modificar tot l'HTML (text i etiquetes)

```html
<div id="inventari">
  <p>Inventari buit</p>
</div>
```

```javascript
// Inicialment el DIV inventari és buit i després s'afegeix l'HTML.
const inventari = document.querySelector('#inventari');
console.log(inventari.innerHTML);
inventari.innerHTML = `
  <ul>
    <li>Poció de vida</li>
    <li>Clau daurada</li>
    <li>Espasa de foc</li>
  </ul>
`;
console.log(inventari.innerHTML);

// Exercici: modifica la llista anterior per afegir un element nou a l'inventari
```

> **Ves amb compte (seguretat XSS):** `innerHTML` pot ser perillós si inserim al DOM directament informació rebuda de l'input d'un usuari (ens exposem a rebre atacs de XSS). Per a inserir text simple utilitza sempre `textContent`.

#### *Template literals* amb `textContent` — Actualitzar *stats* del jugador

```html
<div id="stats-jugador">
  <h2 id="nom">Nom del jugador</h2>
  <p id="vida">Vida: 100</p>
  <p id="puntuacio">Puntuació: 0</p>
  <p id="nivell">Nivell: 1</p>
</div>
```

```javascript
// Actualitzar nom
const nomJugador = document.querySelector('#nom');
nomJugador.textContent = 'Cloud Strife';

// Actualitzar vida
const vidaJugador = document.querySelector('#vida');
let vidaActual = 75;
vidaJugador.textContent = `Vida: ${vidaActual}`;

// Actualitzar puntuació
const puntuacioJugador = document.querySelector('#puntuacio');
let punts = 1250;
puntuacioJugador.textContent = `Puntuació: ${punts}`;

// Actualitzar nivell
const nivellJugador = document.querySelector('#nivell');
let nivell = 5;
nivellJugador.textContent = `Nivell: ${nivell}`;

// Exercici: Modifica els valors de les variables i verifica que canvia l'HTML
```

### 3. Modificar estils CSS d'elements del DOM

Per realitzar canvis simples o puntuals d'estils directament des de JavaScript que no disposen d'una referència al fitxer CSS, podem fer servir `element.style.setProperty()` i `element.style.removeProperty()`:

```html
<div class="jugador">
  <p>PLAYER COLLIDER</p>
  <img src="./mario-normal.webp" alt="mario player" />
</div>
<div class="jugador power">
  <p>PLAYER POWERUP</p>
  <img src="./mario-power.webp" alt="mario powerup" />
</div>
<div class="jugador dany">
  <p>PLAYER FERIT</p>
  <img src="./mario-dany.webp" alt="mario ferit" />
</div>
<div class="jugador atac">
  <p>PLAYER ATAC</p>
  <img src="./mario-atac.webp" alt="mario atac" />
</div>
```

```javascript
// Selecciona el primer mario i canviar la vora
const jugador = document.querySelector('.jugador');
jugador.style.setProperty('border', 'solid 2px red');

// Selecciona el segon mario, canviar color de fons, la mida i color de lletra, arrodonir les vores i redimensionar l'element
const jugadorPower = document.querySelector('.jugador.power');
jugadorPower.style.setProperty('background-color', 'goldenrod');
jugadorPower.style.setProperty('color', 'white');
jugadorPower.style.setProperty('font-size', '1.5rem');
jugadorPower.style.setProperty('transform', 'scale(1.4)');
jugadorPower.style.setProperty('border-radius', '1rem');

// Exercici: Selecciona el tercer mario, canviar color de fons, vores, opacitat, mida i color de lletra i redimensionar l'element
// Exercici: Selecciona el quart mario, canviar color de fons, vores, color de lletra i mida de lletra
```

### 4. Modificar classes CSS d'elements del DOM

Tot i que podem afegir o eliminar estils CSS amb `style.setProperty` o `style.removeProperty`, **l'opció recomanada** és utilitzar classes CSS predefinides i afegir-les o treure-les mitjançant `classList.add()` i `classList.remove()`.

```html
<div id="jugador">
  <h2 id="punts-vida">Punts de Vida - 0 HP</h2>
  <div class="barra">
    <div class="vida"></div>
  </div>
</div>
```

```css
.barra {
  margin-top: 1rem;
  width: 100%;
  height: 2rem;
  background-color: #666;
  border-radius: 0.5rem;
}
.vida {
  height: 100%;
  width: 0%;
  border-radius: 0.5rem;
}
.normal { background-color: limegreen; }
.alerta { background-color: orange; }
.critic { background-color: crimson; }
```

```javascript
// Seleccionar l'element de Punts de Vida i la Barra de Vida
const puntsVida = document.querySelector('#punts-vida');
const barraVida = document.querySelector('.vida');

// Assigna un valor de 0-100 als punts de vida
let hp = 0;

// Eliminar les possibles classes assignades prèviament
barraVida.classList.remove('normal', 'alerta', 'critic');

// Descomenta la línia de codi segons el % de vida:
// barraVida.classList.add('normal'); // Modifica hp per un valor entre 50-100
// barraVida.classList.add('alerta'); // Modifica hp per un valor entre 21-49
// barraVida.classList.add('critic'); // Modifica hp per un valor entre 0-20

// Modificar el contingut de text dels Punts de Vida i el CSS (%) de la barra de vida
puntsVida.textContent = `Punts de Vida - ${hp} HP`;
barraVida.style.setProperty('width', `${hp}%`);
```

### 5. Modificar atributs d'elements del DOM

Els atributs dels elements HTML (`src`, `href`, `alt`, `title`, `disabled`, etc.) es poden modificar amb `setAttribute()` i eliminar amb `removeAttribute()`.

```html
<div class="jugador">
  <h3>MARIO NORMAL</h3>
  <img src="./img/mario-normal.webp" alt="mario player" />
  <button id="atacar" disabled>Atacar</button>
</div>
```

```javascript
// Seleccionar l'element H3 i modificar el contingut de text
const jugadorNom = document.querySelector('.jugador h3');
jugadorNom.textContent = 'MARIO POWERUP';

// Seleccionar l'element IMG i modificar l'atribut SRC
const jugadorImg = document.querySelector('.jugador img');
jugadorImg.setAttribute('src', './img/mario-power.webp');

// Seleccionar l'element BUTTON i eliminar l'atribut DISABLED
const jugadorAtac = document.querySelector('.jugador button');
jugadorAtac.removeAttribute('disabled');
```

### 6. Crear nous elements, afegir-los al DOM i eliminar-los

Podem crear elements HTML des de JavaScript i afegir-los a la pàgina amb `document.createElement()` i `elementPare.append()`, i eliminar-los amb `element.remove()`.

```html
<div id="pantalla">
  <div class="enemic"></div>
</div>
```

```javascript
// Seleccionem la pantalla (element pare) on afegirem el nou element que crearem
const pantalla = document.querySelector('#pantalla');

// Crear un Segon enemic amb JS
const enemic2 = document.createElement('div');
enemic2.classList.add('enemic');
pantalla.append(enemic2);

// Crear un Tercer enemic amb JS
const enemic3 = document.createElement('div');
enemic3.classList.add('enemic');
pantalla.append(enemic3);

// Eliminar el Segon enemic amb JS
enemic2.remove();
```

---

## 12. Esdeveniments (*events*)

Els **esdeveniments** són accions que es produeixen a la pàgina web i que poden ser detectades i gestionades per JavaScript. Quan es produeix un esdeveniment, el navegador executa una funció per donar una resposta (que pot manipular el DOM si és necessari).

Els esdeveniments poden ser generats per:

* **L'usuari:** clics o moviments del ratolí, tecles premudes, enviament d'un formulari, etc.
* **El navegador:** càrrega completa de l'HTML, finalització d'una animació CSS, redimensionament de la finestra, etc.

**Per què són fonamentals al frontend?**

* Permeten respondre a les accions de l'usuari en temps real.
* Donen una resposta pràcticament immediata.
* Creen una UX (experiència d'usuari) més dinàmica i interactiva.

### Com funcionen els esdeveniments? (`addEventListener`)

El mètode modern i recomanat és `addEventListener()`, que permet afegir múltiples funcions d'escolta sobre el mateix element, manté el codi JS separat de l'HTML i ofereix més opcions de control.

```javascript
element.addEventListener(tipusEsdeveniment, funcio);
```

* **`tipusEsdeveniment`:** el nom de l'esdeveniment (`'click'`, `'mouseover'`, `'keydown'`, etc.).
* **`funcio`:** la funció amb el codi que s'executarà quan es produeixi l'esdeveniment.

### Taula d'esdeveniments més utilitzats

| Esdeveniment | Descripció |
| :--- | :--- |
| `click` | Quan l'usuari fa clic amb el ratolí. |
| `dblclick` | Quan l'usuari fa doble clic. |
| `mousedown` | Quan l'usuari prem el botó del ratolí. |
| `mouseup` | Quan l'usuari deixa de prémer el botó del ratolí. |
| `mouseover` | Quan el ratolí passa per sobre d'un element. |
| `mouseout` | Quan el ratolí surt de l'element. |
| `keydown` | Quan l'usuari prem una tecla. |
| `keyup` | Quan l'usuari deixa anar una tecla. |
| `submit` | Quan s'envia un formulari. |
| `load` | Quan la pàgina o un recurs han carregat completament. |
| `resize` | Quan es canvia la mida de la finestra. |

### Treballar amb esdeveniments

Per treballar amb esdeveniments necessitem:

1. Seleccionar l'element del DOM.
2. Escoltar un tipus d'esdeveniment (`click`, `keydown`, etc.).
3. Associar una funció (bloc de codi a executar).

```javascript
// Arrow function (format modern - per a codi curt i no reutilitzable)
const boto = document.querySelector('#boto-atacar');
boto.addEventListener('click', () => {
  console.log('Has atacat!');
});

// Funció clàssica definida a part (per a codi llarg o reutilitzable)
function gestorClic() {
  console.log('Botó clicat!');
  // Resta del codi de la funció
}
boto.addEventListener('click', gestorClic);
```

### Exemples d'esdeveniments de ratolí

```html
<div id="cofre">📦 Cofre</div>
<div id="enemic">👾 Goblin</div>
<p id="info"></p>
```

```javascript
// dblclick - Doble clic
const cofre = document.querySelector('#cofre');
cofre.addEventListener('dblclick', () => {
  cofre.textContent = '✨ Cofre obert! Has trobat una clau!';
});

// mouseover / mouseout - Ratolí entra i surt de l'element
const enemic = document.querySelector('#enemic');
const info = document.querySelector('#info');

enemic.addEventListener('mouseover', () => {
  info.textContent = 'Goblin - Vida: 50 HP';
});

enemic.addEventListener('mouseout', () => {
  info.textContent = '';
});
```

### Exemples d'esdeveniments de teclat

```javascript
// keydown - Tecla premuda
document.addEventListener('keydown', event => {
  console.log('Tecla premuda:', event.key);
});

// keyup - Tecla alliberada
document.addEventListener('keyup', event => {
  console.log('Tecla alliberada:', event.key);
});
```

### L'objecte `event`

Quan es produeix un esdeveniment, JavaScript crea un objecte `event` amb informació detallada sobre el que ha passat:

```javascript
// Propietats útils per a esdeveniments de ratolí
element.addEventListener('click', event => {
  console.log('Type:', event.type);     // "click"
  console.log('Target:', event.target); // Element clicat
  console.log('X:', event.clientX);     // Posició X del ratolí
  console.log('Y:', event.clientY);     // Posició Y del ratolí
});

// Propietats útils per a esdeveniments de teclat
document.addEventListener('keydown', event => {
  console.log('Key:', event.key);       // "a", "Enter", "ArrowUp"...
  console.log('Code:', event.code);     // "KeyA", "Enter", "ArrowUp"...
  console.log('Shift:', event.shiftKey);// true/false
  console.log('Ctrl:', event.ctrlKey);  // true/false
  console.log('Alt:', event.altKey);    // true/false
});
```

#### Exemple pràctic: `event.target` (múltiples botons)

```html
<div id="contenidor">
  <button class="boto">Botó 1</button>
  <button class="boto">Botó 2</button>
  <button class="boto">Botó 3</button>
</div>
```

```javascript
const botons = document.querySelectorAll('.boto');

botons.forEach(boto => {
  boto.addEventListener('click', event => {
    console.log('Has clicat:', event.target.textContent);
  });
});
```