# RA8 - Implantació de Programari Específic

## 1. Instal·lacions Desateses i Personalitzades

### Instal·lacions clàssiques vs. desateses
En les instal·lacions clàssiques, la instal·lació de programari és lenta: tenir un tècnic aturat mirant una barra de progrés no és productiu per a les empreses ni competitiu quan cal desplegar molts equips.

Les **instal·lacions desateses** (*unattended installations*) són instal·lacions fetes sense cap interacció humana, excepte en l'arrencada inicial. Permeten guanyar temps i ser més eficients.

### Instal·lacions personalitzades
Alguns sistemes operatius inclouen per defecte funcions que no es necessitaran mai. Per optimitzar el desplegament, el millor és crear discos o imatges amb **instal·lacions personalitzades**, eliminant i afegint totes les característiques segons si són necessàries o no.

## 2. Assistència Remota i Gestió d'Incidències (Ticketing)

L'**assistència remota** es dona quan un tècnic té drets per administrar un ordinador i hi pot accedir per xarxa per fer operacions d'implantació de programari o resolució de problemes.

Eines habituals:
* **VNC** (*Virtual Network Computing*)
* **TeamViewer**
* **PuTTY**
* **Escriptori remot** integrat al mateix sistema operatiu.

### Rols en els sistemes d'atenció remota
* **Persones assistents:** Atenen la trucada telefònica, procuren diagnosticar la incidència i guien l'usuari en resolucions bàsiques.
* **Persones assistents tècniques remotes:** Reben incidències d'un nivell de complexitat superior i les intenten solucionar de manera guiada o remota.
* **Persones assistents tècniques de camp:** Es desplacen físicament al lloc de la incidència i reparen els equips.
* **Persones supervisores:** Vigilen que tot funcioni, atenen reclamacions, prenen dades i fan estadístiques sobre costos o rendiment del sistema.

### Gestió d'incidències: *Ticketing*
És habitual disposar d'un programari de gestió de control d'incidències per conèixer en tot moment les gestions de suport realitzades. Funcions principals:
* Seguir i controlar les diferents incidències.
* Generar estadístiques (persones ateses per hora, en espera, etc.).
* Gestionar una base de dades de coneixement amb documentació de preguntes/respostes, incidències resoltes i passos de solució.
* Seguir mecanismes de contacte periòdic amb els usuaris (p. ex., seguiment d'una intervenció).

## 3. Diagnosi d'Incidències

Quan es produeix una incidència, cal recollir-ne els símptomes i fer-ne un diagnòstic per trobar l'arrel del problema o descartar causes.

### Classificació segons l'origen
* **Programari:** Falla l'aplicació o el sistema, o cal corregir configuracions d'aplicació, sistema o xarxa.
* **Operació:** La persona usuària fa una operació incorrecta.
* **Maquinari:** Falla alguna peça física o hi ha un problema amb els controladors (*drivers*).

### Incidències freqüents i causes possibles

| Incidència | Causes possibles |
| :---: | :---: |
| **No es pot desar un arxiu en un disc** | Error de l'aplicació, manca d'espai lliure, problemes de permisos, error del sistema de fitxers o error de disc (maquinari). |
| **Temps de resposta lent** | Programari maliciós, massa aplicacions obertes, poca memòria RAM, poc espai en disc o xarxa col·lapsada/molt lenta. |
| **No es pot utilitzar un dispositiu** | Fallada física del maquinari, controlador mal instal·lat o operació incorrecta de l'usuari. |
| **No hi ha connexió a Internet** | L'equip no té IP (o no és adequada), fallada de la targeta de xarxa, DNS mal configurats, porta d'enllaç (*gateway*) mal configurada, *router* sense línia o necessitat de configurar un servidor intermediari (*proxy*). |

### Eines de diagnòstic

#### Utilitats de sistema (integrades al SO)
* **Windows:** `msconfig.exe`.
* **Linux:** `mount` (muntar i veure sistemes de fitxers), `df` (espai ocupat dels sistemes de fitxers), `du` (espai ocupat per fitxers i directoris), `fdisk` (editar taules de particions), `grub-install` (reinstal·lar el carregador d'arrencada), `fsck` (recuperar sistemes de fitxers) i `testdisk` (recuperar dades de sistemes de fitxers danyats).

#### Utilitats addicionals (de tercers)
* CD o USB autònom d'Ubuntu (disc de recuperació).
* Disc de recuperació de Windows.
* *Trinity Rescue Disk*, *SystemRescueCD* i *Hiren's Boot CD*.

#### Fitxers de successos (*Logs*)
Molts programes crítics i serveis del sistema registren les seves accions per detectar mals funcionaments:
* **Windows:** Visor de successos.
* **Linux:** Fitxers de *log* a `/var/log`.

## 4. Clonació de Discos

La **clonació** és el procés de copiar els continguts del disc dur d'un ordinador a un altre disc o a un arxiu imatge. Sovint es crea primer la imatge com a pas intermedi i després es carrega al disc de destí.

### Procediment de clonació
1. Instal·lar el sistema operatiu i configurar un equip.
2. Instal·lar les aplicacions d'usuari i configurar-les.
3. Crear la imatge del disc de l'equip configurat.
4. Emmagatzemar la imatge en un mitjà extraïble o en xarxa.
5. Restaurar la imatge en un equip nou o al mateix equip si ha fallat.
6. Comprovar que el sistema restaurat funciona correctament.

### Avantatges i usos principals
* **Avantatges:** Augmenta la productivitat (menys temps d'equips aturats), estalvia temps en reparacions i agilitza la implantació de múltiples equips.
* **Usos habituals:** Restauració i còpia de seguretat des d'una imatge neta, equipament de nous ordinadors (OEM i grans empreses), actualització a un disc dur de més capacitat i còpia completa del sistema.

### Opcions de clonació
* **Tipus:** Disc dur sencer o particions.
* **Destí:** Al mateix disc dur, a un altre disc del mateix equip o a un altre disc d'un altre equip.
* **Mitjà:** Mateix equip, mitjançant xarxa o servidor.

## 5. Còpies de Seguretat (*Backups*)

Una **còpia de seguretat** copia informació (habitualment a un mitjà diferent de l'origen) per poder restaurar-la en cas de pèrdua de dades o consulta posterior. Es poden fer en mitjans extraïbles (discos externs, DVD, cintes magnètiques) o de forma remota a través de la xarxa.

### Tipus de còpies de seguretat

| Tipus | Què copia | Avantatges | Inconvenients |
| :---: | :---: | :---: | :---: |
| **Total (Completa)** | Totes les dades del sistema. | Recuperació fàcil (tot és a la còpia). | Finestra de còpia gran i requereix molt espai d'emmagatzematge. |
| **Incremental** | Només les dades modificades respecte a l'última còpia (de qualsevol tipus). | Finestra de còpia menor i menys espai que la total. | Restauració lenta i complexa; depèn de la total i de totes les incrementals anteriors. Si una falla, no es pot restaurar. |
| **Diferencial** | Només les dades creades o modificades respecte a l'última còpia total. | Finestra i espai menors que la total; més fiable que la incremental (només depèn de la total). | Restauració més lenta que la total; dades duplicades entre diferencials; si passa molt temps entre totals, pot ocupar gairebé com una còpia completa. |

> **Nota:** Com a norma general, se sol plantejar una **còpia completa setmanal** i una **diferencial o incremental diària** (o fins i tot a mitja jornada laboral segons la criticitat de les dades).

## 6. Empaquetament i Compressió de Dades

* **Empaquetar (`.tar`):** Agrupar diversos arxius i/o directoris en un sol arxiu.
* **Comprimir (`.gz`, `.bz2`, etc.):** Aplicar un algoritme perquè l'arxiu ocupi menys espai en disc.

### Ordres principals en Linux

| Format | Empaquetar / Comprimir | Desempaquetar / Descomprimir | Veure contingut |
| :---: | :---: | :---: | :---: |
| **`.tar`** | `tar -cvf arxiu.tar /ruta/` | `tar -xvf arxiu.tar` | `tar -tf arxiu.tar` |
| **`.tar.gz` / `.tgz`** | `tar -czvf arxiu.tar.gz /ruta/` | `tar -xzvf arxiu.tar.gz` | `tar -tzf arxiu.tar.gz` |
| **`.gz`** *(només arxius)* | `gzip -q arxiu` | `gzip -d arxiu.gz` | — |
| **`.bz2`** *(només arxius)* | `bzip2 arxiu` | `bzip2 -d arxiu.bz2` / `bunzip2 arxiu.bz2` | — |
| **`.zip`** | `zip arxiu.zip /ruta/` | `unzip arxiu.zip` | `unzip -v arxiu.zip` |
| **`.rar`** | `rar -a arxiu.rar /ruta/` | `rar -x arxiu.rar` | `rar -l arxiu.rar` / `rar -v arxiu.rar` |
| **`.arj`** | `arj -a arxiu.arj /ruta/` | `arj -x arxiu.arj` / `unarj arxiu.arj` | `arj -l arxiu.arj` / `arj -v arxiu.arj` |
| **`.zoo`** | `zoo -a arxiu.zoo /ruta/` | `zoo -x arxiu.zoo` | `zoo -L arxiu.zoo` / `zoo -v arxiu.zoo` |
| **`.lha`** | `lha -a arxiu.lha /ruta/` | `lha -x arxiu.lha` | `lha -l arxiu.lha` / `lha -v arxiu.lha` |

## 7. Servidors d'Actualitzacions (*Mirrors*)

Quan s'administren molts equips, les actualitzacions automàtiques directes des d'Internet poden col·lapsar la xarxa. La solució és instal·lar un **servidor d'actualitzacions local** (*mirror*): només aquest servidor descarrega les actualitzacions d'Internet i la resta d'equips les obtenen en xarxa local.

### Avantatges
* Optimitza l'ample de banda d'Internet.
* Permet als administradors aprovar o declinar actualitzacions i obtenir informes detallats.
* Permet configurar l'aprovació automàtica de certs tipus (crítiques, seguretat, paquets de servei, *drivers*).
* Facilita la detecció de necessitats de cada equip sense instal·lar encara l'actualització.
* Millora el temps de gestió i la seguretat.

### Implementació segons el sistema operatiu
* **Windows (WSUS — *Windows Server Update Services*):** Rol disponible a Windows Server que centralitza la distribució d'actualitzacions i pegats de seguretat de Microsoft Update per a equips client i servidors Windows en xarxa local.
* **Linux (*Mirror* local):** Els programes s'organitzen en paquets dins de repositoris HTTP/FTP adaptats a la distribució i arquitectura (32 o 64 bits). Un *mirror* local replica aquests repositoris perquè els clients actualitzin des de la xarxa interna.


## Projecte nº7-1
Realitza el [Projecte nº 7.1](../practiques/ra8-a1-projecte7-1.md).

## Projecte nº7-2
Realitza el [Projecte nº 7.2](../practiques/ra8-a1-projecte7-2.md).


### Tipus de còpies de seguretat i exemples d'ús

1. **Còpia de seguretat total (completa)**
   * **Quan encaixa millor:** En un entorn amb poc volum de dades, abans d'una migració o actualització crítica del sistema, o com a base setmanal d'un pla de *backup*.
   * **Exemple:** Fer una imatge completa de l'equip cada diumenge a la nit abans de l'inici de la setmana laboral.

2. **Còpia incremental**
   * **Quan encaixa millor:** Quan es vol minimitzar al màxim l'espai d'emmagatzematge i la finestra de còpia en equips que canvien cada dia, assumint una restauració més llarga.
   * **Exemple:** Còpies diàries de dilluns a dissabte en un servidor de fitxers on cada dia només es guarden els canvis respecte a la còpia del dia anterior.

3. **Còpia diferencial**
   * **Quan encaixa millor:** Quan es busca un equilibri entre espai i rapidesa de restauració (només cal la còpia total i l'última diferencial).
   * **Exemple:** Còpies diàries a les 20:00 que recullen tots els canvis acumulats des de la còpia total del diumenge; si el dimarts hi ha un problema, es restaura la del diumenge i la del dimarts.

### Què és osTicket i per a què serveix

**osTicket** és un sistema de codi obert de gestió d'incidències i suport tècnic basat en *tickets*. Serveix per centralitzar, assignar, prioritzar i fer el seguiment de les consultes o avaries que reporten els usuaris o clients a través de formulari web o correu electrònic, mantenint l'historial de resolució i una base de coneixement.

* Guia d'instal·lació: [How to install osTicket](https://www.osradar.com/how-to-install-osticket-ubuntu-18-04/) on Ubuntu 18.04 (osradar)


## Projecte nº7-3
Realitza el [Projecte nº 7.3](../practiques/ra8-a1-projecte7-3.md).




