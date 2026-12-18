# Projecte 10.2 - LINUX SERVER ADMINISTRATION TOOLKIT

Auditoria, seguretat i administració automatitzada d'un servidor Linux.

## 1. Situació professional

Una empresa disposa d'un servidor Ubuntu que utilitzen diferents treballadors i serveis interns. L'administrador necessita una eina que li permeti comprovar periòdicament l'estat del servidor, detectar possibles problemes de seguretat i generar informes per documentar-ne l'estat.

Us han encarregat desenvolupar una eina anomenada **Linux Server Administration Toolkit**, que permetrà automatitzar aquestes comprovacions.

No haureu de programar-ho tot manualment. Podeu utilitzar IA per generar els scripts, però haureu de provar-los, detectar errors, adaptar-los i comprendre'n el funcionament.

## 2. Objectius

* Administrar i consultar usuaris i grups.
* Analitzar permisos i detectar configuracions insegures.
* Consultar els registres del sistema.
* Comprovar l'estat dels serveis Linux.
* Utilitzar variables, condicionals, bucles i funcions Bash.
* Automatitzar comprovacions i generar informes.
* Integrar diferents scripts en una única eina.

## 3. Entorn de treball

Necessitareu:

* Una màquina virtual Ubuntu.
* Un usuari amb accés al terminal.
* Un editor de text.
* Una eina d'intel·ligència artificial.

Creeu el directori:

```bash
mkdir linux-server-toolkit
cd linux-server-toolkit
```

Organitzareu tots els scripts i informes dins d'aquest directori.

## 4. Desenvolupament de l'activitat

### TASCA 1. Auditoria d'usuaris i grups

#### Situació

L'empresa vol conèixer quins usuaris tenen accés al servidor i quins permisos generals tenen associats.

#### Objectiu

Crear un script que generi un inventari d'usuaris i grups.

**Fitxer:** `01_auditoria_usuaris.sh`

#### Requeriments

L'script haurà de:

* Mostrar el nom de l'equip i la data de l'auditoria.
* Mostrar l'usuari que està executant l'script.
* Mostrar els usuaris humans registrats al sistema (no els comptes de serveis).
* Mostrar els grups de l'usuari actual.
* Mostrar els usuaris que tenen permisos d'administració mitjançant el grup `sudo`.
* Guardar tota la informació en `informe_usuaris.txt`.

Comandes que podeu investigar:

* `whoami`
* `hostname`
* `date`
* `id`
* `getent passwd`
* `getent group`

#### Proves

* Executeu l'script.
* Comproveu que apareix el vostre usuari.
* Identifiqueu quins usuaris tenen permisos d'administració.
* Comproveu el contingut de l'informe.

#### Ajuda de la IA

> Crea un script Bash per a Ubuntu que faci una auditoria d'usuaris i grups. Ha de mostrar el nom de l'equip, la data, l'usuari actual, els usuaris humans registrats i els membres del grup sudo. Ha de guardar els resultats en un fitxer. Explica les comandes utilitzades.

### TASCA 2. Auditoria de permisos i detecció de riscos

#### Situació

Un administrador ha detectat que alguns fitxers del servidor podrien tenir permisos inadequats.

#### Objectiu

Crear un script que analitzi els permisos d'un directori i detecti possibles riscos.

#### Preparació

Creeu aquesta estructura:

```text
documents/
├── public/
│   ├── document1.txt
│   └── document2.txt
├── privats/
│   ├── usuaris.txt
│   └── dades.txt
└── scripts/
    └── manteniment.sh
```

Afegiu contingut als fitxers. Modifiqueu els permisos d'alguns fitxers per crear situacions diferents:

```bash
chmod 644 documents/public/document1.txt
chmod 600 documents/privats/usuaris.txt
chmod 777 documents/public/document2.txt
chmod 755 documents/scripts/manteniment.sh
```

**Fitxer:** `02_auditoria_permisos.sh`

#### Requeriments

L'script haurà de:

* Demanar un directori per analitzar.
* Comprovar que el directori existeix.
* Analitzar tots els fitxers i subdirectoris.
* Mostrar els permisos de cada element.
* Detectar fitxers amb permisos d'escriptura per a tothom.
* Detectar fitxers executables.
* Comptabilitzar quants elements s'han analitzat.
* Generar un informe anomenat `informe_permisos.txt`.

Comandes que podeu investigar:

* `find`
* `ls -l`
* `stat`
* `wc`

#### Proves

* Analitzeu el directori `documents`.
* Comproveu que detecta el fitxer amb permisos `777`.
* Modifiqueu els permisos d'aquest fitxer.
* Torneu a executar l'script i comproveu que ja no apareix com a risc.

#### Ajuda de la IA

> Genera un script Bash que analitzi recursivament els permisos d'un directori. Ha de detectar els fitxers que permeten escriure a qualsevol usuari, identificar els executables i comptabilitzar els elements analitzats. Ha de generar un informe. Inclou comprovacions d'errors i explica el funcionament.

### TASCA 3. Monitorització de serveis i processos

#### Situació

L'empresa necessita comprovar que els serveis principals del servidor funcionen correctament.

#### Objectiu

Crear un script que comprovi l'estat dels serveis i identifiqui processos amb un consum elevat de recursos.

**Fitxer:** `03_monitoritzacio.sh`

#### Requeriments

L'script haurà de:

* Mostrar l'estat dels serveis següents:
  * `cron`
  * `ssh`
  * `NetworkManager`
* Indicar si cada servei està actiu, aturat o no instal·lat.
* Mostrar els cinc processos que més CPU consumeixen.
* Mostrar el percentatge de memòria RAM utilitzada.
* Mostrar l'espai disponible a la partició principal.
* Mostrar un resum final amb els resultats de la comprovació.

Comandes que podeu investigar:

* `systemctl`
* `ps`
* `free`
* `df`
* `awk`

#### Condició addicional

El programa haurà de mostrar avisos quan:

* La memòria RAM utilitzada superi el **80%**.
* L'ocupació del disc principal superi el **80%**.
* Un dels serveis comprovats no estigui actiu.

Els valors dels percentatges hauran de ser **variables** que es puguin modificar fàcilment.

#### Proves

* Executeu l'script.
* Comproveu els estats dels serveis.
* Verifiqueu els percentatges de RAM i disc.
* Comproveu que els avisos apareixen quan correspon. Podeu utilitzar valors de prova més baixos per forçar-los.

#### Ajuda de la IA

> Crea un script Bash per a Ubuntu que comprovi l'estat de tres serveis mitjançant systemctl, mostri els cinc processos amb més consum de CPU i consulti l'ús de RAM i disc. Ha de mostrar avisos si la RAM o el disc superen el 80% o si algun servei no està actiu. Utilitza variables per als llindars i explica el codi.

### TASCA 4. Anàlisi dels registres del sistema

#### Situació

L'administrador vol detectar possibles problemes d'autenticació i errors del sistema.

#### Objectiu

Crear un script que analitzi els registres i generi un resum.

**Fitxer:** `04_analisi_logs.sh`

#### Requeriments

L'script haurà de:

* Consultar els registres del sistema de les últimes 24 hores.
* Mostrar els últims 20 missatges d'error o advertència.
* Buscar missatges relacionats amb intents d'autenticació fallits.
* Comptabilitzar els resultats trobats.
* Mostrar un resum amb el nombre d'errors, advertències i intents d'autenticació fallits.
* Guardar els resultats en `informe_logs.txt`.

Comandes que podeu investigar:

* `journalctl`
* `grep`
* `tail`
* `wc`

#### Proves

* Executeu l'script.
* Comproveu que mostra els registres.
* Verifiqueu que es generen els recomptes.
* Comproveu què passa quan no es troben incidències.

> **Nota:** podeu necessitar permisos `sudo` per consultar determinats registres. Si el sistema no conserva registres d'autenticació, documenteu aquesta limitació.

#### Ajuda de la IA

> Genera un script Bash per analitzar els registres d'Ubuntu de les últimes 24 hores. Ha de mostrar els últims 20 errors o advertències, buscar intents d'autenticació fallits, comptabilitzar els resultats i generar un informe. Controla els casos en què no hi hagi resultats.

### TASCA 5. Integració: panell d'administració

#### Repte d'integració

#### Situació

L'administrador no vol executar quatre scripts diferents. Necessita una única eina que permeti accedir a totes les funcionalitats.

#### Objectiu

Crear un menú principal que integri les quatre eines desenvolupades.

**Fitxer:** `05_toolkit.sh`

#### Requeriments

El menú haurà de tenir aquesta estructura:

```text
========================================
       LINUX SERVER ADMIN TOOLKIT
========================================
1. Auditoria d'usuaris
2. Auditoria de permisos
3. Monitorització de serveis
4. Anàlisi de registres
5. Executar auditoria completa
6. Consultar informes generats
7. Sortir
Selecciona una opció:
```

#### Funcionament

* Les opcions 1 a 4 executaran els scripts corresponents.
* L'opció 5 executarà totes les auditories consecutivament.
* L'opció 6 mostrarà els informes disponibles.
* L'opció 7 finalitzarà el programa.
* El menú haurà de tornar a aparèixer després de cada operació.

#### Requeriment addicional

Abans d'executar una auditoria completa, el programa haurà de mostrar un **missatge de confirmació**.

#### Ajuda de la IA

> Crea un script Bash que integri quatre scripts d'administració en un menú interactiu. Ha de permetre executar cada script individualment, executar-los tots consecutivament, consultar els informes generats i sortir. Utilitza un bucle i condicionals. Abans de l'auditoria completa, demana confirmació a l'usuari.