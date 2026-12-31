# Activitat 2.1 - Clonació amb FOG

## 0. Introducció

En aquesta activitat es treballen els CA:

* **3.1:** Identifica els suports de memòria auxiliar adequats per l’emmagatzematge i la restauració d’imatges de programari.
* **3.2:** Reconeix la diferència entre una instal·lació estàndard i una preinstal·lació o imatge de programari.
* **3.3:** Identifica i prova les diferents seqüències d’arrencada configurables en un equip.
* **3.4:** Utilitza eines per la partició del disc.
* **3.5:** Empra diferents utilitats i suports per realitzar imatges.
* **3.6:** Restaura imatges des de diferents ubicacions.

### 0.1. Objectiu

En aquesta activitat implementarem un sistema de clonació i desplegament d'imatges en xarxa mitjançant **FOG Project**, que permetrà capturar imatges de sistemes operatius Windows i GNU/Linux i desplegar-les en altres equips utilitzant l'arrencada per xarxa (PXE).

### 0.2. Infografia

![ra2-act4-067](./Fetes/img/ra2-act4-067.png)

## 1. Preparació de l'entorn

**Identificador del grup:** concateneu les dues primeres lletres del primer cognom de cada integrant (ex.: Garcia i Perez → gape). Els noms dels equips, els usuaris dels sistemes operatius i els fitxers de la pràctica han d'incloure aquest identificador.

Prepareu tres màquines virtuals:

* **Servidor FOG:** [AlmaLinux](https://repo.almalinux.org/almalinux/10/isos/x86_64/) (última versió estable disponible), amb espai de disc suficient per emmagatzemar les imatges dels sistemes operatius de Client 1 i Client 2.
* **Client 1:** [Windows 11](https://www.microsoft.com/es-es/software-download/windows11). Utilitzeu el particionador de l'instal·lador o l'Administrador de discos de Windows per crear una partició addicional "D:" destinada exclusivament a documents. Decidiu vosaltres la mida.
* **Client 2:** [Debian](https://www.debian.org/CD/) amb entorn gràfic (última versió estable disponible). Utilitzeu el particionador de l'instal·lador o GParted per crear una partició independent muntada a "/home". Decidiu vosaltres la mida.

Totes les màquines han de complir els requisits següents:

* **Xarxa interna de VirtualBox:** xarxa_FOG.
* **Rang IP:** 192.168.21.0/24, amb una IP diferent per a cada equip.
* **Nom dels equips:** ha d'incloure l'identificador del grup (ex.: FOG-GAPE-WIN).
* Podeu afegir un segon adaptador **NAT** per accedir a Internet.
* Per comunicar les màquines virtuals feu servir un **túnel UDP**.

![ra2-act4-068](./Fetes/img/ra2-act4-068.png)

Personalitzeu les instal·lacions dels dos clients canviant el fons d'escriptori i creant un fitxer *identificador_grup.txt* amb els noms dels integrants i la data, on *identificador_grup* és el vostre identificador.

* **Captura 0:** configuració de xarxa i estructura de particions dels dos clients.
* **Captura 1:** personalitzacions dels equips clients.

## 2. Instal·lació del servidor FOG

Instal·leu i configureu **FOG Project** al servidor per:

1. **Registrar** els equips clients 1 i 2.
2. **Capturar i emmagatzemar** una imatge personalitzada dels sistemes operatius del clients 1 i 2.
3. **Desplegar** les imatges en dues màquines virtuals noves (clients 3 i 4), amb discos virtuals buits i capacitat suficient per restaurar les imatges dels clients 1 i 2, respectivament.
4. **Verificar** que els equips clonats funcionen i conserven les personalitzacions.

Consulteu la documentació oficial de FOG i responeu breument les preguntes següents:

1. Com funciona FOG?
2. Com s'instal·la i es configura FOG?
3. Quina funció té el protocol TFTP?
4. Què és PXE i quina funció té?
5. Com es capturen i despleguen les imatges amb FOG?
6. Quines diferències hi ha entre una instal·lació convencional d'un sistema operatiu i el desplegament d'una imatge amb FOG? Indiqueu-ne els avantatges i inconvenients.
7. Quins suports de memòria auxiliar són adequats per emmagatzemar i restaurar imatges de sistemes operatius? Quin utilitzaríeu per al servidor FOG i per què?

* **Captura 2:** interfície web de FOG funcionant.
* **Captura 3:** configuració de l'arrencada i menú PXE.
* **Captura 4:** equips registrats i imatges creades a FOG.
* **Captura 5:** procés de captura de les imatges a clients 1 i 2.
* **Captura 6:** procés de desplegament de les imatges a clients 3 i 4.
* **Captura 7:** equips clonats (clients 3 i 4) funcionant amb les personalitzacions originals i l'estructura de particions conservada.

## 3. Elaboració d'un diagrama de l’arquitectura

Prepareu un diagrama amb **Lucidchart** o **draw.io** que representi l'arquitectura desplegada i que inclogui:

* Equips i serveis desplegats.
* Protocols utilitzats.
* Nom i funció de cada element.
* Connexions i comunicacions entre els elements.

## 4. Vídeo explicatiu

Elaboreu un vídeo de **màxim 5 minuts** fent ús de llenguatge tècnic i precís on expliqueu amb la vostra veu. Tots els membres del grup han de participar oralment en l’explicació del vídeo. Aquest ha d’incloure:

* L'arquitectura desplegada utilitzant el diagrama.
* El funcionament de FOG i el procés de captura i desplegament d'imatges.
* Els problemes trobats i com els heu resolt.
* Una valoració final amb les vostres conclusions sobre l'eina i la pràctica.

## 5. Què cal entregar?

Entregueu un **únic PDF** amb:

* Un manual tècnic per a administradors que permeti reproduir la instal·lació, configuració, captura i desplegament d'imatges amb FOG, incloent-hi les captures sol·licitades.
* Una secció de solució de problemes amb les incidències trobades i les seves solucions.
* L'enllaç compartit al diagrama i al vídeo explicatiu.

## 6. Rúbrica

| Criteri | Compleix tots els requisits | Compleix la majoria dels requisits | No compleix els requisits mínims |
| :--- | :---: | :---: | :---: |
| **1. Preparació de les màquines d'origen:** Instal·lació dels sistemes operatius, particionament dels discos amb les eines indicades i personalització dels equips. | 1 punt | 0,25 punts | 0 punts |
| **2. Implementació de FOG project:** Instal·lació i configuració de FOG, registre dels clients, captura i desplegament de les imatges i verificació del funcionament i de les particions dels equips clonats. | 3 punts | 1,5 punts | 0 punts |
| **3. Diagrama arquitectural:** Representació de tots els punts demanats: Serveis, protocols, explicació i relació dels diferents elements. | 1 punt | 0,25 punts | 0 punts |
| **4. Vídeo explicatiu:** Explicació tècnica de l'arquitectura, el funcionament de FOG, els problemes trobats i les conclusions. Participació de tots els membres i respecte del temps establert. | 3 punts | 1,5 punts | \-2 punts |
| **5. Manual per administradors de sistema:** Manual tècnic complet i ben organitzat que permet reproduir la instal·lació, configuració, captura i desplegament d'imatges amb FOG, incloent-hi les respostes a les preguntes plantejades i la resolució de problemes. | 2 punts | 0,75 punts | 0 punts |
| **6. Presentació:** Document ben organitzat, clar, ús adequat de gràfics/taules, i sense faltes d'ortografia. Aspecte professional. | 0 punts | \- | \-2 punts |