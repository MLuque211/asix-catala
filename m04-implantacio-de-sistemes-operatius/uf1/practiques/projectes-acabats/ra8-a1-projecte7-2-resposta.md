# Projecte 7.1 – Clonació
#### Objectiu

L'objectiu principal d'aquesta pràctica és treballar amb les eines de clonació de particions i discos a diferents distribucions i versions de SO.

#### Requisits
- VirtualBox
- 2 MV Windows 10 (per decisió del profe aquest no es fa)
- 2 MV Ubuntu 24

Cada membre del grup ha de fer un dels apartats, de manera que quedin fets els dos al finalitzar la pràctica.

#### Apartat 1: Clonació de particions en Windows

Heu de fer una clonació d'un disc o partició a un mateix disc del vostre equip. En aquest [enllaç](https://www.ubackup.com/es/help/disk-clone.html) podreu trobar una guia de com fer-ho fent servir AOMEI Backupper. Per ordres del professor, tots dos companys farem la versió de Linux.

#### Apartat 2: Clonació de particions en Linux

Heu de fer una clonació d'un disc o partició a un mateix disc del vostre equip. En aquest [enllaç](https://clonezilla.org/) podreu trobar una guia de com fer-ho fent servir AOMEI Backupper.

**Presentació**
- Informació i explicació dels recursos necessaris per a cada activitat.
- Documentació gràfica de les activitats amb proves.
- Conclusió
- Webgrafia

# Apartat 1: ~~Windows~~ Linux (Company)
Com que l'apartat de Windows no s'ha fet per ordre del professor, només deixaré l'apartat 2.

# Apartat 2: Linux (un servidor)
Els elements que s'han fet servir, indicats per l'exercici, per aquesta pràctica són:
- Programari: VirtualBox (versió 7.2.22_RPMFUSION) i Clonezilla Live (versió alternative stable).
- Maquinari virtual: 1 MV Ubuntu 26.04.1 (amb disc origen sda de 25 GB) + 1 disc virtual destí (sdb de 30 GB) + 1 nova MV de comprovació.


#### Preparacions inicials
Per començar a treballar farem una clonació de la màquina virtual que ja tenim d'Ubuntu. Es clonarà un disc sencer a un segon disc virtual per poder comprovar l'arrencada en una nova màquina virtual. Mentre esperem la clonació, ens descarregarem l'ISO de Clonezilla de la [pàgina oficial](https://clonezilla.org). Pel que es pot llegir en la mateixa pàgina web, és una versió live: l'_"stable"_ i l'_"alternative stable"_. La diferència entre ells dos són els kernels i els drivers que el fan funcionar; depèn de si tens o no un equip modern o actual. S'ha d'escollir l'opció d'_"alternative stable"_, ja que ens deixarà triar les especificacions per descarregar directament l'ISO, la versió més actual. Un cop a la pàgina web, s'escull l'opció de "Download", després a _"alternative stable"_, i es tria l'ISO (perquè d'arquitectura amd64 només hi ha aquesta opció) per descarregar-la. Aquí teniu l'[enllaç](https://clonezilla.org/downloads/download.php?branch=alternative) per anar directament.

![ra8-a1-186-projecte7-2](./img/ra8-a1-186-projecte7-2.png)

Un cop tenim enllestides les dues coses guardem l'ISO amb les altres per tenir-les ordenades. Recordem que en el nostre cas és a "/VirtualMachinesM1/iso/". Abans d'obrir la màquina virtual accedirem l'emmagatzematge de la configuració de la mateixa màquina per a afegir un nou "optical drive" amb l'ISO de Clonezilla. 

![ra8-a1-187-projecte7-2](./img/ra8-a1-187-projecte7-2.png)

Abans d'arrencar la màquina virtual, ens hem d'assegurar que en l'apartat _Sistema_ de la configuració tinguem com a primera opció el disc òptic.

#### Execució de Clonezilla
Executem la nostra màquina virtual i ens apareixerà l'assistent de Clonezilla. Ens demana triar una de les opcions inicials i escollirem la primera _"Clonezilla live (VGA 800x600)"_.

![ra8-a1-188-projecte7-2](./img/ra8-a1-188-projecte7-2.png)

Triarem l'idioma amb el qual treballarem. En el nostre cas serà l'espanyol:<br> _"es ES.UTF-8 Spanish | Español"_.

![ra8-a1-189-projecte7-2](./img/ra8-a1-189-projecte7-2.png)

Triarem la distribució de teclat que ens ve per defecte (el nostre): _"Keep"_.

![ra8-a1-190-projecte7-2](./img/ra8-a1-190-projecte7-2.png)

Iniciarem el Clonezilla per a tirar endavant la clonació: _"Start-Clonezilla"_.

![ra8-a1-191-projecte7-2](./img/ra8-a1-191-projecte7-2.png)

Triarem l'opció que és de dispositiu a dispositiu; la que ens indica la pràctica: _"device-device"_.

![ra8-a1-192-projecte7-2](./img/ra8-a1-192-projecte7-2.png)

Tot i que és la primera vegada que fem una cosa així, triarem l'opció d'expert tal com ens indica l'exercici: _"Expert"_.

![ra8-a1-193-projecte7-2](./img/ra8-a1-193-projecte7-2.png)

Triarem l'opció de clonar d'un disc local a un altre de la mateixa màquina virtual. Com si volguéssim fer una còpia de seguretat. Ara bé, ens apareix el primer inconvenient, ja que ens hem oblidat completament d'assignar un segon disc a la nostra màquina virtual: _"disk-to-local-disk"_.

![ra8-a1-194-projecte7-2](./img/ra8-a1-194-projecte7-2.png)

Així que per poder-ho fer, hem de tancar, tal com ens indica el procés que estàvem seguint: _"power off"_.

![ra8-a1-195-projecte7-2](./img/ra8-a1-195-projecte7-2.png)

Un cop apagada la màquina virtual ens dirigim a l'emmagatzematge de la seva configuració. En aquest punt hem de fer dues coses. La primera, tornar a escollir l'ISO de Clonezilla, ja que aquesta s'ha desmuntat al ser una live temporal. La segona és assignar un nou disc dur tal com es pot veure en la imatge. Li assignem un nom, la quantitat d'espai i sobretot que sigui VDI. Un cop finalitzat, hauríem de tenir aquestes opcions en l'emmagatzematge:

- ISO de Clonezilla
- VDI de la nostra màquina virtual
- VDI del nou espai creat (el nostre es diu destí final)
- (Opcional) les GuestAdditions: nosaltres el tenim perquè així el vam seleccionar en projectes anteriors.

![ra8-a1-196-projecte7-2](./img/ra8-a1-196-projecte7-2.png)

Abans de continuar, s'ha de tenir en consideració un altre aspecte que no s'ha vist fins que hem arribat al final del procés. Aquest error també es col·loca aquí perquè si alguna persona decideix seguir aquesta guia per fer una clonació, no l'hagi de començar tres vegades seguides. L'error en qüestió ha estat: en assignar l'espai al nou disc dur, aquest és insuficient tal com es veu en la següent imatge. Resulta que no ens havíem adonat que l'espai triat era menor al del disc que volíem copiar. Per tant, si alguna o l'última partició supera el disc de destí en espai, la clonació s'avorta per seguretat. També és cert que, en ser només una prova podríem haver canviat les opcions quan es trien de quin disc dur s'agafa i a quin va, però entenem que en un ambient real això no seria viable. Per tant, s'amplia el disc dur de destí a 30GB. A part que hem de tornar a triar l'ISO de Clonezilla.

![ra8-a1-197-projecte7-2](./img/ra8-a1-197-projecte7-2.png)

Ara sí, un cop fet aquests canvis, un cop ens hem assegurat que tot està com toca, tornem a engegar la màquina virtual i a seguir amb el procés on ens havíem quedat anteriorment. Quan arribem a la mateixa pantalla triem clonar d'un disc dur a un altre. Per a acceptar una de les opcions, s'ha de fer servir la tecla d'espai i apareixerà un asterisc al qual hem triat com a primera opció: _"sda"_.

![ra8-a1-198-projecte7-2](./img/ra8-a1-198-projecte7-2.png)

Triem la segona opció, ara sí amb espai suficient: _"sdb"_.

![ra8-a1-199-projecte7-2](./img/ra8-a1-199-projecte7-2.png)

En aquest apartat hi ha múltiples opcions d'expert segons es vulgui fer d'una manera o d'un altre. Les deixarem tal qual (ja que segons l'exercici no s'ha de tocar res), però aquesta pantalla serveix per comprovar que hi ha bastants opcions a l'hora de triar fer-ho d'una manera o d'un altre: "Ok".

![ra8-a1-200-projecte7-2](./img/ra8-a1-200-projecte7-2.png)

Triarem l'opció central, que comprovi i repari de forma interactiva: _"-fsck"_.

![ra8-a1-201-projecte7-2](./img/ra8-a1-201-projecte7-2.png)

Triarem el valor que ens ve per defecte, que és fer servir els mateixos espais del disc dur origen al disc dur destinatari: _"-k0"_.

![ra8-a1-202-projecte7-2](./img/ra8-a1-202-projecte7-2.png)

Triarem l'opció que ens ve per defecte, tal com ens recomana el mateix programa sobre l'USB de Clonezilla live (tot i que entenem que no seria necessari al ser una pràctica): _"-plu"_.

![ra8-a1-203-projecte7-2](./img/ra8-a1-203-projecte7-2.png)

Triem quina opció volem que faci el programa quan aquest finalitzi la clonació. En el nostre cas reiniciar i així ens obrirà Ubuntu automàticament. I acceptem continuar per iniciar la clonació finalment: _"-p reboot"_.

![ra8-a1-204-projecte7-2](./img/ra8-a1-204-projecte7-2.png)

Ens ha demanat en tres ocasions diferents acceptar _"yes"_ manualment per a continuar en els diferents aspectes.

![ra8-a1-205-projecte7-2](./img/ra8-a1-205-projecte7-2.png)

Quan acaba la preparació es pot veure (ja que triga un temps) la preparació i clonació de les dades en bloc, tal com es veu en les següents imatges.

![ra8-a1-206-projecte7-2](./img/ra8-a1-206-projecte7-2.png)

![ra8-a1-207-projecte7-2](./img/ra8-a1-207-projecte7-2.png)

#### Comprovacions
Una vegada feta la còpia del disc dur el següent pas és crear una màquina virtual adjuntant el disc dur que acabem de crear. La nova màquina virtual s'ha anomenat _"RA8.Act2 Comprovació"_. Anem a l'opció de _"Specify virtual hard disk"_ per poder seleccionar l'opció de fer servir un disc dur existent. Recordem que el nostre s'ha anomenat _"Desti-final_". Llavors deixem que arrenqui la màquina virtual. Tal com es veu en les imatges, arrenca amb total normalitat (li posem la contrasenya que ja sabem per entrar) demostrant que la còpia s'ha fet amb èxit. 

![ra8-a1-208-projecte7-2](./img/ra8-a1-208-projecte7-2.png)

![ra8-a1-209-projecte7-2](./img/ra8-a1-209-projecte7-2.png)

![ra8-a1-210-projecte7-2](./img/ra8-a1-210-projecte7-2.png)

# Conclusions
En aquesta pràctica l'objectiu inicial era realitzar la clonació en dos sistemes operatius diferents. Tanmateix, com que l'opció gratuïta de Windows (AOMEI Backupper) tenia bloquejada aquesta funcionalitat, finalment s'ha dut a terme únicament l'apartat de Linux fent servir Clonezilla.

Aquesta modificació permet comparar dos mètodes de treball diferents: mentre que eines com AOMEI Backupper permeten una clonació en calent (sense aturar el sistema operatiu principal), Clonezilla realitza una clonació en fred mitjançant un entorn *live*. Aquest segon mètode garanteix que cap procés estigui escrivint al sistema de fitxers durant la còpia en blocs, assegurant així una integritat total de les dades i evitant errors de corrupció.

Pel que fa al desenvolupament de l'activitat, s'ha assolit l'objectiu principal: clonar un disc amb Ubuntu 26.04 i comprovar que el nou disc virtual arrenca correctament en una màquina independent. Durant el procés s'ha pogut constatar la importància de planificar bé l'emmagatzematge abans de començar, ja que el disc de destí ha de tenir una capacitat igual o superior a la del disc d'origen perquè la còpia no s'avorti.

En definitiva, Clonezilla ha demostrat ser una eina molt fiable i potent per a l'administració de sistemes, especialment útil en entorns professionals per fer còpies de seguretat completes o desplegar ràpidament la mateixa configuració en múltiples equips.

# Webgrafia:
- https://clonezilla.org/clonezilla-live-doc.php
- https://clonezilla.org/clonezilla-live.php
- https://clonezilla.org/clonezilla-usage/clonezilla-live-usage.php
- https://www.everpuredata.com/au/knowledge/what-is-oracle-cloning.html

