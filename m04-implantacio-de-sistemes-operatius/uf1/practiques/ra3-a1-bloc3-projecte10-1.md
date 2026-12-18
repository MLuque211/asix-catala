# Projecte 10.1 - Linux Admin Toolkit

## 1. Introducció

Un administrador de sistemes Linux realitza habitualment tasques com consultar informació del servidor, comprovar l'espai disponible, monitoritzar processos i gestionar fitxers. Moltes d'aquestes tasques es poden automatitzar mitjançant petits scripts.

En aquesta activitat creareu una petita caixa d'eines anomenada **Linux Admin Toolkit**, formada per diversos scripts que permetran automatitzar tasques habituals d'administració.

No cal tenir coneixements previs de programació. Utilitzareu la intel·ligència artificial (IA) per generar i comprendre els scripts, però haureu de ser capaços d'explicar-ne el funcionament i comprovar que funcionen correctament.

## 2. Objectius

* Conèixer la utilitat dels scripts Shell en Linux.
* Crear i executar fitxers `.sh`.
* Utilitzar comandes Linux per obtenir informació del sistema.
* Introduir variables i condicionals.
* Crear menús senzills.
* Automatitzar tasques habituals.
* Utilitzar la IA per generar i entendre scripts.

## 3. Entorn de treball

Necessitareu:

* Una màquina virtual Ubuntu.
* Un usuari amb accés al terminal.
* Un editor de text.
* Accés a una eina d'intel·ligència artificial.

## 4. Organització del projecte

Creeu un directori anomenat `linux-admin-toolkit`:

```bash
mkdir linux-admin-toolkit
cd linux-admin-toolkit
```

Dins d'aquest directori guardareu els scripts i els informes generats.

## 5. Desenvolupament de l'activitat

### TASCA 1. Inventari del sistema

#### Situació professional

Un administrador necessita conèixer ràpidament les característiques d'un servidor Linux.

#### Objectiu

Crear un script que mostri informació bàsica del sistema.

#### Requeriments

L'script `01_inventari.sh` haurà de mostrar:

* Nom de l'equip.
* Distribució i versió de Linux.
* Versió del kernel.
* Data i hora actual.
* Temps que porta encès el sistema.

La informació haurà d'estar organitzada i identificada amb títols.

#### Ajuda de la IA

Podeu utilitzar el prompt següent:

> Genera un script Bash per a Ubuntu que mostri el nom de l'equip, la distribució i versió de Linux, la versió del kernel, la data actual i el temps que porta encès el sistema. Fes-lo senzill i explica'm què fa cada comanda.

#### Proves

* Executeu l'script.
* Comproveu que les dades coincideixen amb les del vostre sistema.

### TASCA 2. Auditoria de discos

#### Situació professional

Un servidor pot tenir problemes si es queda sense espai disponible al disc.

#### Objectiu

Crear un script que consulti l'espai ocupat dels discos i generi un informe.

#### Requeriments

L'script `02_discos.sh` haurà de:

* Mostrar les particions i l'espai disponible.
* Mostrar el percentatge d'ocupació.
* Guardar la informació en un fitxer anomenat `informe_discos.txt`.
* Mostrar un avís si alguna partició supera el **80%** d'ocupació.

**Comandes que podeu investigar:**

* `df -h`
* `grep`
* `sort`

#### Ajuda de la IA

> Genera un script Bash per consultar l'espai ocupat dels discos d'Ubuntu. Ha de mostrar les particions, el percentatge d'ocupació i guardar el resultat en un fitxer `informe_discos.txt`. També ha de mostrar un avís si alguna partició supera el 80% d'ocupació. Explica'm el funcionament del codi.

#### Proves

* Executeu l'script.
* Comproveu que es genera l'informe.
* Obriu el fitxer i comproveu-ne el contingut.

### TASCA 3. Menú de monitorització

#### Situació professional

Un administrador necessita consultar ràpidament diferents aspectes del servidor sense haver de recordar totes les comandes.

#### Objectiu

Crear un menú interactiu per executar diferents eines de monitorització.

#### Requeriments

L'script `03_monitoritzacio.sh` haurà de mostrar el menú següent:

```text
==================================
      MONITORITZACIO LINUX
==================================
1. Consultar processos actius
2. Consultar memoria RAM
3. Consultar carrega del sistema
4. Consultar espai dels discos
5. Sortir
Selecciona una opcio:
```

Cada opció haurà d'executar una comanda:

| Opció | Comanda |
| :---: | :--- |
| **1** | `ps aux` |
| **2** | `free -h` |
| **3** | `uptime` |
| **4** | `df -h` |
| **5** | Sortir |

El menú haurà de tornar a aparèixer després de cada consulta fins que se seleccioni l'opció de sortir.

#### Ajuda de la IA

> Crea un script Bash amb un menú interactiu per consultar processos, memòria RAM, càrrega del sistema i espai dels discos. Utilitza les comandes `ps aux`, `free -h`, `uptime` i `df -h`. El menú s'ha de repetir fins que l'usuari seleccioni sortir. Explica'm com funciona.

#### Proves

* Executeu el menú.
* Proveu les quatre opcions de consulta.
* Comproveu que l'opció `5` finalitza el programa.

### TASCA 4. Còpies de seguretat

#### Situació professional

Un administrador necessita fer còpies de seguretat dels directoris importants del servidor.

#### Objectiu

Crear un script que generi una còpia de seguretat comprimida.

#### Preparació

Creeu un directori anomenat `dades` i afegiu-hi dos o tres fitxers de text.

#### Requeriments

L'script `04_backup.sh` haurà de:

* Demanar el nom del directori que es vol copiar.
* Comprovar que el directori existeix.
* Si no existeix, mostrar un missatge d'error.
* Si existeix, crear una còpia comprimida `.tar.gz`.
* Incorporar la data actual al nom de la còpia.
* Guardar la còpia dins d'un directori anomenat `backups`.

**Exemple:**

```text
backups/
    backup_2026-12-09.tar.gz
```

#### Ajuda de la IA

> Genera un script Bash que demani el nom d'un directori, comprovi que existeix i, si existeix, creï una còpia comprimida `tar.gz` amb la data actual al nom. La còpia s'ha de guardar dins d'un directori `backups`. Si el directori no existeix, ha de mostrar un error. Explica'm les instruccions principals.

#### Proves

Feu dues proves:

1. Introduïu el directori `dades` i comproveu que es crea la còpia.
2. Introduïu un directori inexistent i comproveu que es mostra l'error.