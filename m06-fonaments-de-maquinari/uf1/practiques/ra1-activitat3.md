# Activitat 3 - Posada en marxa, configuració i diagnòstic d'un equip informàtic

## Introducció
En aquesta activitat posareu en funcionament l'ordinador que heu muntat, configurareu la BIOS, instal·lareu un sistema operatiu i comprovareu les característiques, el rendiment i l'estat dels components. Els criteris d’avaluació (CA) treballats són:

* **1.1:** Identifica i caracteritza els dispositius que constitueixen els blocs funcionals d’un equip microinformàtic.
* **1.2:** Descriu la funció dels elements físics i lògics que intervenen en el procés de posada en marxa d’un equip.
* **1.3:** Analitza l’arquitectura general d’un equip i els mecanismes de connexió entre dispositius.
* **1.4:** Estableix els paràmetres de configuració (de maquinari i programari) d’un equip microinformàtic amb les utilitats específiques.
* **1.5:** Avalua les prestacions d’un equip.
* **1.6:** Executa utilitats de revisió i diagnòstic.
* **1.7:** Identifica avaries i les seves causes.

### Fase de posada en marxa d’un equip
Quan encenem un ordinador, la font d'alimentació subministra energia als components i el processador comença a executar les instruccions del *firmware* (BIOS/UEFI), emmagatzemat a la placa base.

La BIOS/UEFI inicialitza el maquinari i executa el **POST** (*Power-On Self-Test*), que comprova el funcionament dels components essencials, com la CPU, la memòria RAM i la targeta gràfica. Si detecta algun problema, pot mostrar un missatge d'error o emetre senyals acústics.

Si les comprovacions són correctes, la BIOS/UEFI busca un dispositiu d'arrencada (disc dur, SSD, USB...) segons l'ordre configurat i executa el gestor d'arrencada (*bootloader*). Aquest s'encarrega de carregar el nucli (*kernel*) del sistema operatiu a la memòria RAM i transferir-li el control perquè acabi d'inicialitzar el sistema.

> **Lliurament i instruccions generals:** Documenteu el que es demana a cada apartat, incloent-hi les explicacions, fotografies i captures necessàries, i entregueu un únic document **PDF** per grup. Es valorarà la qualitat de l’aportació gràfica (fotografies i captures). En finalitzar l'activitat, deixeu l'ordinador completament muntat, amb tots els components i cables correctament connectats i fixats, sense cap peça solta a l'interior i amb la carcassa tancada.

---

## 1. Primera arrencada
* Engegueu l'ordinador i comproveu si supera el **POST**.
* Si no el supera, reviseu les connexions dels components (alimentació, memòria RAM, disc dur, etc.) i intenteu identificar i solucionar el problema. Si us falta algun cable o component, demaneu-lo al professor. Recordeu apagar i desconnectar l'equip abans de manipular-ne l'interior.
* Identifiqueu els principals components físics i lògics que hi intervenen i expliqueu-ne breument la funció.

## 2. Configuració de la BIOS
Accediu a la BIOS i realitzeu les accions següents:

* Indiqueu quina tecla o combinació de tecles permet accedir-hi (`Supr`, `F2`, `F10`...).
* Feu fotografies dels diferents menús de la BIOS abans de modificar cap paràmetre.
* Identifiqueu la CPU, la memòria RAM i els dispositius d'emmagatzematge detectats.
* Localitzeu i expliqueu la funció d'alguns paràmetres importants, com la virtualització (`Intel VT-x`/`AMD-V`), l'ordre d'arrencada, la configuració SATA o altres opcions disponibles.
* Consulteu les temperatures i les velocitats dels ventiladors, si estan disponibles.
* Configureu l'ordre d'arrencada per iniciar l'equip des d'un USB.
* Documenteu els paràmetres consultats i modificats.

> **Nota / Important:** En cap cas poseu contrasenya a la BIOS.

## 3. Instal·lació del sistema operatiu
* A partir de les característiques de l'equip observades durant el POST i a la BIOS, cerqueu una distribució Linux adequada, tenint en compte que el disc dur disponible pot ser de capacitat reduïda.
* Justifiqueu breument la distribució escollida i els seus requisits mínims.
* Prepareu un pendrive USB d'instal·lació.
  * *Precaució:* Abans de connectar-lo, comproveu que els ports USB estan correctament connectats a la placa base, respectant la disposició dels pins i la polaritat, per evitar danys al pendrive.
* Arrenqueu l'equip des del pendrive.
* Configureu les particions i instal·leu el sistema operatiu.
* Comproveu que arrenca correctament sense el pendrive.
* *(Si no disposeu de disc dur, podeu utilitzar una distribució Linux Live, sense necessitat d'instal·lar-la.)*

## 4. Característiques i rendiment
Utilitzeu **Hardinfo2** o **Hardinfo** per:

* Identificar el processador, la memòria RAM, la placa base i els dispositius d'emmagatzematge.
* Executar una prova de rendiment (*benchmark*) de la CPU.
* Documentar els resultats i valorar les prestacions de l'equip.

## 5. Diagnòstic de l'equip
Utilitzeu les eines següents per comprovar l'estat del maquinari:

* **Memtest86+:** diagnòstic de la memòria RAM.
* **Smartmontools:** estat de salut del disc.
* **lm-sensors:** temperatures dels components.

Documenteu els resultats i indiqueu si s'ha detectat alguna anomalia, i si és corregible.

## 6. Simulació d'avaries
Amb l'ordinador apagat i desconnectat del corrent, provoqueu diferents avaries controlades. Després de cada modificació, torneu a connectar-lo, engegueu-lo i observeu-ne el comportament. Assegureu-vos que l'altaveu intern (**PC Speaker**) està connectat i funciona correctament, ja que els senyals acústics del POST us poden ajudar a diagnosticar problemes durant l'arrencada.

Podeu fer proves com ara:
* Retirar la memòria RAM.
* Desconnectar el disc dur.
* Desconnectar el teclat.
* Desconnectar el cable d'alimentació de la CPU (`ATX12V`/`EPS`).
* Altres proves autoritzades pel professor.

Per a cada avaria, indiqueu el comportament de l'equip: si s'encén, si mostra alguna imatge, si emet senyals acústics a través de l’altaveu intern, si apareixen missatges d'error, etc. Expliqueu breument la causa d'aquest comportament.

> **Important:** Desconnecteu sempre l'equip del corrent abans de manipular-ne els components. No retireu mai la CPU ni el dissipador per fer aquestes proves. Restaureu la configuració original després de cada prova.

## 7. Conclusions
Valoreu breument l'estat general de l'ordinador, les seves prestacions, les possibles avaries detectades i les millores que hi faríeu.
