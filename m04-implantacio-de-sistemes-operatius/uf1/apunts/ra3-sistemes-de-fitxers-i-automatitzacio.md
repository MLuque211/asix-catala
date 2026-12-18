# RA3 - Sistemes de fitxers, particions, LVM i automatització

## 1. Sistemes de fitxers

### Què és un sistema de fitxers?

És el mecanisme del sistema operatiu que organitza i permet accedir a les dades emmagatzemades en un dispositiu físic.

* **Abstracció:** Permet als usuaris i a les aplicacions treballar amb conceptes lògics (fitxers i directoris) en lloc de gestionar directament els sectors físics del disc.
* **Gestió:** Controla els noms, les ubicacions, les metadades (dates, mida, propietari), els permisos i l'espai lliure/ocupat.
* **Persistència:** Garanteix que les dades es mantinguin intactes després de tancar una sessió o apagar l'equip.

#### Flux de les dades

`Aplicació (Fitxers i directoris)` $\rightarrow$ `Sistema de fitxers (Noms, permisos, metadades)` $\rightarrow$ `Dispositiu d'emmagatzematge (Blocs i sectors)`

### Propietats principals dels fitxers

* **Persistència:** Les dades es desen en un suport no volàtil i continuen disponibles després de desconnectar-se.
* **Compartició:** Els fitxers tenen noms i permisos que controlen qui hi pot accedir i què hi pot fer.
* **Organització:** Els directoris (carpetes) estructuren la informació de manera jeràrquica en forma d'arbre.

### Operacions habituals sobre fitxers

* Crear i eliminar fitxers o directoris.
* Obrir i tancar un fitxer des d'un procés o aplicació.
* Llegir dades, totalment o parcialment.
* Escriure o modificar el contingut d'un fitxer.

### Sistemes de fitxers habituals

| Sistema de fitxers | Sistema Operatiu / Ús | Característiques principals |
| :--- | :--- | :--- |
| **FAT32** | Multiplataforma | Molt compatible amb dispositius antics i memòries USB. Té una limitació de **4 GB màxim per fitxer**. |
| **exFAT** | Multiplataforma | Pensat per a memòries extraïbles (USB, SD) que necessiten emmagatzemar fitxers grans (més de 4 GB). |
| **NTFS** | Windows | Sistema de fitxers estàndard de Windows. Suporta permisos avançats, xifratge i fitxers molt grans. |
| **ext4** | Linux | El sistema de fitxers més utilitzat en distribucions Linux modernes. Fiable i amb suport per a *journaling*. |
| **XFS** | Linux | Orientat a un alt rendiment i a la gestió de grans volums de dades (servidors). |
| **Btrfs** | Linux | Incorpora funcionalitats avançades com instantànies (*snapshots*) i subvolums. |
| **APFS** | Apple (macOS/iOS) | Sistema de fitxers actual dels dispositius d'Apple, optimitzat per a memòria flaix/SSD. |
| **Swap** | Linux | Espai dedicat a memòria d'intercanvi (no és un sistema de fitxers d'ús general per a usuaris). |

### Rutes absolutes i relatives

Els fitxers es localitzen mitjançant rutes dins d'una estructura jeràrquica de directoris (per exemple, a Linux: `/`, `/home/anna`, `/home/joan`, `/etc/ssh`, `/var/log`).

* **Ruta absoluta:** Identifica un fitxer partint sempre del directori arrel. No depèn d'on ens trobem situats.
  * *Linux (arrel `/`):* `/home/alumne/documents/treball.txt`
  * *Windows (unitat):* `C:\Users\Alumne\Documents\treball.txt`
* **Ruta relativa:** S'interpreta a partir del directori de treball actual. No comença per `/` (Linux) ni per lletra d'unitat (Windows).
  * `.` representa el directori actual.
  * `..` representa el directori pare (un nivell amunt).
  * *Exemple:* Si ens trobem a `/home/anna`, la ruta `../joan/document.txt` apunta a `/home/joan/document.txt`.

### Permisos de fitxers i directoris

#### Permisos a Linux

A Linux, els permisos es divideixen en tres categories d'usuaris: **propietari (`u`)**, **grup (`g`)** i **altres (`o`)**. Cada categoria pot tenir tres tipus de permisos:

| Permís | Lletra | Valor numèric | Significat |
| :--- | :---: | :---: | :--- |
| **Lectura** | `r` | `4` | Veure el contingut d'un fitxer o llistar un directori. |
| **Escriptura** | `w` | `2` | Modificar un fitxer o crear/esborrar elements dins d'un directori. |
| **Execució** | `x` | `1` | Executar un programa/script o entrar dins d'un directori (`cd`). |

##### Com interpretar la sortida de `ls -l`

```text
-rwxr-x--- 1 anna professors 1420 25 nov 09:30 script.sh
```

Desglossament de `-rwxr-x---`:

* `-` (1r caràcter): Tipus d'element (`-` fitxer normal, `d` directori, `l` enllaç).
* `rwx` (2n-4t): Permisos del **propietari** (`anna`) $\rightarrow$ `4+2+1 = 7`.
* `r-x` (5è-7è): Permisos del **grup** (`professors`) $\rightarrow$ `4+0+1 = 5`.
* `---` (8è-10è): Permisos per a **altres** $\rightarrow$ `0+0+0 = 0`.

##### Modificar permisos i propietaris

```bash
# Mode octal (numèric): propietari rwx (7), grup r-x (5), altres --- (0)
chmod 750 script.sh

# Mode simbòlic: afegeix permís d'execució al propietari
chmod u+x script.sh

# Canviar propietari i grup d'un fitxer
chown anna:professors script.sh
```

#### Permisos a Windows (NTFS)

* Es gestionen des de les **Propietats** de l'element, a la pestanya **Seguretat**.
* Permeten assignar permisos molt detallats a usuaris i grups concrets.
* Els permisos efectius depenen de les entrades d'autorització (permetre/denegar) i de l'**herència** de la carpeta pare.

### Comodins o metacaràcters (Línia d'ordres)

Són símbols especials que permeten referenciar múltiples fitxers alhora segons un patró:

| Comodí | Funció | Exemple |
| :---: | :--- | :--- |
| `?` | Representa **un únic caràcter** qualsevol. | `fitxer?.txt` (coincideix amb `fitxer1.txt`, `fitxerA.txt`) |
| `*` | Representa **zero o més caràcters**. | `*.log` (coincideix amb qualsevol fitxer acabat en `.log`) |
| `[abc]` | Representa **un caràcter dins del conjunt** indicat. | `fitxer[123].txt` (coincideix amb `fitxer1.txt`, `fitxer2.txt` o `fitxer3.txt`) |

## 2. Discos i particions

Un disc físic conté una **taula de particions** que el divideix en diferents seccions (**particions**), i cadascuna pot allotjar un sistema de fitxers diferent (per exemple, una partició en `ext4`, una altra en `NTFS` i espai lliure).

### Esquemes de particionament: MBR vs GPT

#### MBR (Master Boot Record)

* Esquema **antic**, associat històricament a sistemes amb arrencada **BIOS**.
* Desa la informació d'arrencada i la taula de particions al primer sector del disc.
* **Límit de particions:** Permet com a màxim **4 particions primàries** (o 3 primàries + 1 estesa).
* **Límit de capacitat:** Amb sectors de 512 bytes, només pot adreçar fins a aproximadament **2 TiB**.
* **Tipus de particions en MBR:**
  * **Primària:** Entrada directa a la taula MBR. Pot contenir un sistema de fitxers.
  * **Estesa:** Partició contenidora que permet superar el límit de 4 entrades.
  * **Lògica:** Partició creada dins d'una partició estesa.

#### GPT (GUID Partition Table)

* Esquema **modern**, habitual en equips actuals amb arrencada **UEFI**.
* **Més capacitat i particions:** Admet discs de capacitat molt gran (> 2 TiB) i un nombre molt elevat de particions.
* **Robustesa:** Manté una còpia de seguretat de la capçalera i de la taula de particions al final del disc.
* **Sense partició estesa:** Totes les particions són entrades GPT independents; ja no existeix la distinció entre primàries, esteses i lògiques.

### Nomenclatura de dispositius a Linux

A Linux, tots els dispositius es representen com a fitxers dins de `/dev/`. El nom depèn de la tecnologia del disc:

* **Discs SATA/SCSI:** Es nomenen `/dev/sda`, `/dev/sdb`, `/dev/sdc`, etc. Les particions porten el número al final (`/dev/sda1`, `/dev/sdb3`, `/dev/sdc2`).
* **Discs NVMe:** Es nomenen `/dev/nvme0n1`, `/dev/nvme1n1`, etc. Les particions afegeixen una **`p`** abans del número (`/dev/nvme0n1p1`, `/dev/nvme0n1p2`).

#### Diferència clau: NVM, NVMe i M.2

Sovint es confonen aquests tres conceptes, però defineixen coses diferents:

* **NVM (Non-Volatile Memory):** És el **tipus de memòria** que conserva les dades sense corrent elèctric (ex: SSD SATA, SSD NVMe, pendrives USB, targetes SD, xips EEPROM).
* **NVMe (Non-Volatile Memory Express):** És el **protocol de comunicació** dissenyat específicament per a SSD, habitualment sobre bus **PCI Express**.
* **M.2:** És el **format físic** (la forma i el connector). Un disc M.2 pot utilitzar tant el protocol **SATA** com **NVMe sobre PCIe**. *M.2 no és sinònim de NVMe.*

> **Exemple:** Un SSD *Samsung 990 PRO* utilitza memòria flaix **NVM**, protocol **NVMe** i format físic **M.2**. En canvi, un *SSD M.2 SATA* té format M.2, però no utilitza NVMe.

### Muntatge i punts de muntatge a Linux

**Muntar** consisteix a integrar un sistema de fitxers dins de l'arbre únic de directoris de Linux a través d'un **punt de muntatge** (un directori existent, com `/mnt/dades`).

#### Muntatge i desmuntatge manual

```bash
# 1. Crear el directori (punt de muntatge)
sudo mkdir -p /mnt/dades

# 2. Muntar la partició /dev/sdb1
sudo mount /dev/sdb1 /mnt/dades

# 3. Comprovar que està muntat
findmnt /mnt/dades

# 4. Desmuntar abans de retirar un disc extern
sudo umount /mnt/dades
```

#### Muntatge automàtic: `/etc/fstab`

El fitxer `/etc/fstab` defineix quins sistemes de fitxers s'han de muntar automàticament en arrencar el sistema. És molt recomanable utilitzar l'**UUID** de la partició en lloc de `/dev/sdX`, ja que els noms dels dispositius poden variar. Un error en aquest fitxer pot impedir l'arrencada normal.

Exemple d'entrada a `/etc/fstab`:

```text
UUID=xxxx-xxxx  /mnt/dades  ext4  defaults,nofail  0  2
```

Ordres per gestionar i validar `fstab`:

```bash
sudo blkid                 # Consultar UUID i tipus de sistema de fitxers
lsblk -f                   # Veure dispositius, particions, UUID i formats
sudo findmnt --verify      # Validar la sintaxi de /etc/fstab
sudo mount -a              # Muntar tot el que hi ha a /etc/fstab per provar-ho
```

### Ordres principals d'administració de discos i fitxers

| Ordre | Funció |
| :--- | :--- |
| `lsblk -f` | Mostra l'estructura de discs, particions, formats i punts de muntatge. |
| `df -hT` | Consulta l'espai total, ocupat i disponible dels sistemes de fitxers muntats (en format llegible `-h` i mostrant el tipus `-T`). |
| `du -sh /var/log` | Calcula l'espai ocupat per un directori concret. |
| `sudo fdisk -l` | Llista les taules de particions dels discs del sistema (`fdisk` i `parted` serveixen per gestionar particions). |
| `sudo blkid` | Mostra l'UUID i el tipus de sistema de fitxers de cada dispositiu. |
| `mkfs` / `fsck` | `mkfs` crea un nou sistema de fitxers (formata) i `fsck` en comprova la integritat. |

## 3. LVM (Logical Volume Manager)

### Què és LVM?

**LVM** és un sistema de gestió flexible de l'emmagatzematge a Linux.

* Permet separar la gestió lògica de l'organització física dels discos.
* Permet agrupar diversos dispositius o particions per formar un sol espai conjunt i crear volums lògics sobre aquest espai.
* Els volums lògics es comporten com a dispositius on es poden crear sistemes de fitxers (`ext4`, `XFS`, etc.) i es poden ampliar de manera senzilla.

### Els tres elements bàsics de LVM

```text
  [ PV: /dev/sdb1 ]       [ PV: /dev/sdc1 ]
           \                     /
            v                   v
      [ VG · Grup de volums: vg_dades ]
             /                 \
            v                   v
    [ LV: lv_home ]      [ LV: lv_dades ]
```

| Element | Sigles | Descripció |
| :--- | :---: | :--- |
| **Volum físic** | **PV** (*Physical Volume*) | Disc o partició inicialitzat per ser utilitzat per LVM. |
| **Grup de volums** | **VG** (*Volume Group*) | Agrupa un o més PV i ofereix un conjunt unificat d'espai lliure. |
| **Volum lògic** | **LV** (*Logical Volume*) | Espai assignat dins d'un VG que s'utilitza com un dispositiu de blocs (equivalent a una partició). |

### Gestió de LVM pas a pas

> *Nota:* Les ordres següents són un exemple de laboratori. Utilitza sempre discos virtuals i verifica el nom del dispositiu abans d'executar-les.

#### 1. Instal·lar LVM i crear PV, VG i LV

```bash
# Instal·lar les eines d'LVM
sudo apt install lvm2

# Crear un volum físic (PV) i comprovar-lo
sudo pvcreate /dev/sdb1
sudo pvs

# Crear un grup de volums (VG) anomenat vg_dades i comprovar-lo
sudo vgcreate vg_dades /dev/sdb1
sudo vgs

# Crear un volum lògic (LV) de 5 GB anomenat lv_projectes dins de vg_dades
sudo lvcreate -L 5G -n lv_projectes vg_dades
sudo lvs
```

#### 2. Formatar i muntar un volum lògic

```bash
# Formatar el LV amb ext4
sudo mkfs.ext4 /dev/vg_dades/lv_projectes

# Crear el punt de muntatge i muntar-lo
sudo mkdir -p /srv/projectes
sudo mount /dev/vg_dades/lv_projectes /srv/projectes

# Comprovar el muntatge i l'estructura
df -hT /srv/projectes
lsblk
```

#### 3. Ampliar un grup de volums (VG) o un volum lògic (LV)

```bash
# Afegir un nou volum físic (/dev/sdc1) al grup vg_dades
sudo vgextend vg_dades /dev/sdc1

# Ampliar el volum lògic en +2 GB
sudo lvextend -L +2G /dev/vg_dades/lv_projectes

# Ampliar el sistema de fitxers ext4 perquè aprofiti el nou espai
sudo resize2fs /dev/vg_dades/lv_projectes
```

#### 4. Eliminar volums (ordre de les operacions)

Per eliminar una estructura LVM de manera segura, cal seguir sempre l'ordre invers al de creació:

```bash
# 1. Desmuntar el sistema de fitxers
sudo umount /srv/projectes

# 2. Eliminar el volum lògic (LV)
sudo lvremove /dev/vg_dades/lv_projectes

# 3. Eliminar el grup de volums (VG)
sudo vgremove vg_dades

# 4. Eliminar el volum físic (PV)
sudo pvremove /dev/sdb1
```

> **ATENCIÓ:** Eliminar volums pot destruir totes les dades. Verifica sempre què conté cada dispositiu.



## Informació addicional
Consulta el document [Comandes – Windows](./Documentació/ra3-a1-bloc1-comandes-windows.pdf) per veure el detall de les ordres.

Consulta el document [Comandes – Linux](./Documentació/ra3-a1-bloc1-comandes-linux.pdf) per veure el detall de les ordres.

## Projecte 8
Realitza el [Projecte nº 8](../practiques/ra3-a1-bloc1-projecte8.md).


## 4. Automatització de tasques

### Automatització a Windows

El **Programador de tasques** (*Task Scheduler*) permet executar programes o scripts automàticament:

* **Activador:** Defineix *quan* s'executa la tasca (hora, inici de sessió, esdeveniment, etc.).
* **Acció:** Defineix *què* ha de fer (executar un programa, script, etc.).
* Permet configurar condicions, permisos d'execució i comportament en cas d'error.

### Automatització a Linux

Per a tasques repetitives de manteniment (rotació de logs, còpies de seguretat, neteja de temporals), Linux disposa de **`cron`** (recurrents) i **`at`** (puntuals).

#### Cron i crontab (Tasques recurrents)

* **`cron`:** És el servei (dimoni) que s'executa en segon pla i llança les tasques programades.
* **`crontab`:** És l'eina per consultar i editar la taula de planificació d'un usuari. Les tasques s'executen amb els permisos de l'usuari propietari.

##### Ordres de gestió de crontab

```bash
crontab -l   # Mostrar les tasques programades de l'usuari
crontab -e   # Editar la taula de tasques de l'usuari
crontab -r   # Eliminar tota la taula de l'usuari (revisar bé abans!)
```

##### Sintaxi de crontab

Cada línia de crontab té **5 camps de temps** seguits de l'ordre a executar:

```text
* * * * * ordre_a_executar
│ │ │ │ │
│ │ │ │ └── Dia de la setmana (0–7, on 0 i 7 són diumenge)
│ │ │ └──── Mes (1–12)
│ │ └────── Dia del mes (1–31)
│ └──────── Hora (0–23)
└────────── Minut (0–59)
```

Símbols especials:

* `*` = qualsevol valor (cada minut, cada hora, etc.).
* `*/5` = cada 5 unitats.
* `1,15` = valors concrets (per exemple, el dia 1 i el dia 15).
* `1-5` = rang de valors (per exemple, de dilluns a divendres).

##### Exemples pràctics de cron

```bash
# Executar un script cada dia a les 02:30
30 2 * * * /home/anna/backup.sh

# Executar de dilluns a divendres a les 08:00
0 8 * * 1-5 /home/anna/informe.sh

# Executar cada 15 minuts
*/15 * * * * /home/anna/check.sh

# Eliminar fitxers .tmp de més de 7 dies cada dia a les 17:45
45 17 * * * /usr/bin/find /home/anna/tmp -type f -name '*.tmp' -mtime +7 -delete
```

##### Crontab d'usuari vs sistema i control d'accés

* **Crontab d'usuari:** S'edita amb `crontab -e` (5 camps de temps + ordre).
* **Crontab de sistema:** Fitxers `/etc/crontab` i `/etc/cron.d/` (inclouen un camp addicional per especificar l'usuari). També existeixen els directoris `/etc/cron.hourly`, `/etc/cron.daily` i `/etc/cron.weekly`.
* **Control d'accés:** Els fitxers `/etc/cron.allow` (usuaris autoritzats) i `/etc/cron.deny` (usuaris denegats) regulen qui pot fer servir `crontab`. Per a més detalls locals es pot consultar `man crontab`.

#### La comanda `at` (Execució puntual)

Programa una ordre perquè s'executi **una sola vegada** en un moment futur. Requereix que el servei `atd` estigui instal·lat i actiu.

##### Exemples d'ús d'`at`

```bash
# Mètode interactiu (es finalitza amb Ctrl+D)
at 23:15
at> /usr/bin/touch /tmp/prova.log
at> <Ctrl+D>

# Enviant l'ordre directament per canonada (pipe)
echo '/usr/bin/touch /tmp/prova.log' | at 23:15

# Programar una tasca per a demà a les 09:30
echo '/usr/bin/touch /tmp/prova-demà.log' | at 09:30 tomorrow
```

##### Gestió de la cua d'`at`

```bash
atq      # Consultar la cua de tasques pendents
atrm 4   # Eliminar la tasca pendent amb identificador número 4
```


## Informació addicional
Es recullen diversos recursos externs útils per aprofundir en l'automatització de tasques, tant a **Linux** com a **Windows**:

* **[crontab.guru](https://crontab.guru/):** editor i validador en línia que permet escriure, traduir i comprovar expressions `cron` en llenguatge entenedor, així com visualitzar les properes dates i hores exactes d'execució abans d'afegir-les al `crontab`.
* **[CyberCiti – How to start/restart cron](https://www.cyberciti.biz/faq/howto-linux-unix-start-restart-cron/):** guia de referència ràpida amb les ordres per iniciar, aturar, reiniciar o comprovar l'estat del servei `cron`/`crond` en diferents distribucions Linux i Unix.
* **[Configuración Script Automatización de Crontab Linux (YouTube)](https://www.youtube.com/watch?v=239_ZhSbm1o):** videotutorial pràctic on es mostra com crear un script `.sh`, assignar-li permisos d'execució i programar-lo amb `crontab -e`. *(Nota: en entorns reals es recomana evitar permisos excessius com `chmod 777` i tenir en compte que, normalment, no cal reiniciar el servei després d'editar la taula `crontab`.)*
* **[Genbeta – Cómo programar tareas en Windows 10](https://www.genbeta.com/paso-a-paso/como-programar-tareas-en-windows-10):** tutorial pas a pas per configurar el **Programador de tasques** de Windows 10 (desencadenants, accions, condicions i execució automàtica de scripts o programes).


## Projecte 9
Realitza el [Projecte nº 9.1](../practiques/ra3-a1-bloc2-projecte9-1.md).

Realitza el [Projecte nº 9.2](../practiques/ra3-a1-bloc2-projecte9-2.md).


## 5. Programació Shell Scripting (Bash)

### Què és la Shell i un Shell Script?

La **Shell** és un programa que rep ordres des del teclat i les passa al sistema operatiu perquè les executi. Es pot fer servir de dues maneres:

* Com a **intèrpret d'ordres** interactiu per a l'usuari.
* Com a **llenguatge de programació** per escriure *shell scripts* (les teves pròpies ordres personalitzades) i automatitzar tasques d'administració.

Característiques principals:

* Un script és un fitxer de text que conté ordres de la shell.
* És un **llenguatge interpretat** (no necessita ser compilat; s'executa en temps d'execució).
* Incorpora estructures de dades (variables) i estructures de control (seqüència, decisió, bucles i funcions).
* Es pot crear i editar amb qualsevol editor de text (`nano`, `vi`, etc.).

### Creació i execució d'scripts bàsics

La primera línia d'un script (**shebang**) indica quin intèrpret l'ha d'executar (`bash` té més funcionalitats i millor sintaxi que `sh`):

* `#!/bin/bash`
* `#!/bin/sh`

Per executar un script:

```bash
chmod +x script.sh   # 1. Donar permisos d'execució
./script.sh          # 2. Invocar l'script
```

Exemples bàsics:

```bash
#!/bin/bash
echo "Bon dia"
```

```bash
#!/bin/bash
ls -la
```

### Redireccionaments

```bash
# Redireccionament de la sortida estàndard a un fitxer
ls -l > redirect.txt

# Redireccionament d'errors (stderr) a un fitxer
ls wkh* 2> errors.txt

# Redireccionament d'errors a /dev/null (descartar-los)
ls wkh* 2> /dev/null
```

### Variables i entrada de dades

#### Definició i ús de variables

Les variables permeten desar informació per prendre decisions o fer operacions. No s'han de posar espais al voltant del signe `=`.

```bash
#!/bin/bash
numero=5
echo "El valor de la variable és $numero"
```

#### Entrada de dades de l'usuari (`read`)

La comanda `read` llegeix el text introduït per l'usuari i l'assigna a una o més variables (l'última variable rep la resta de la línia).

```bash
read varname [més_vars]
read -p "Prompt: " varname [més_vars]
```

Exemple:

```bash
#!/bin/sh
read -p "Enter your name: " first last
echo "First name: $first"
echo "Last name: $last"
```

#### Variables especials i paràmetres de línia d'ordres

| Paràmetre | Significat |
| :---: | :--- |
| `$0` | Nom de l'script actual. |
| `$1` - `$9` | Paràmetres posicionals de l'1 al 9. |
| `$#` | Nombre total de paràmetres posicionals passats. |
| `$*` | Tots els paràmetres posicionals (com una sola cadena `"$*"`). |
| `$@` | Tots els paràmetres posicionals (com un conjunt de cadenes `"$@"`). |
| `$?` | Codi de retorn (*exit status*) de l'última ordre executada. |
| `$$` | Identificador de procés (PID) del procés actual. |

Exemple d'ús de `set` per assignar paràmetres posicionals:

```bash
set tim bill ann fred
echo $*      # tim bill ann fred
echo $#      # 4
echo $1      # tim
echo $3 $4   # ann fred
```

### Operacions aritmètiques i lògiques

La programació en shell està pensada més per processar text que per a càlcul numèric avançat, però permet càlculs amb enters mitjançant `expr`, `$(( ))`, `$[ ]` o `let`.

#### La comanda `expr`

* **Operadors aritmètics:** `+` (suma), `-` (resta), `*` (multiplicació, cal escapar-la `\*`), `/` (divisió entera), `%` (mòdul/residu).
* **Operadors relacionals** (retornen `1` si és cert i `0` si és fals): `=`, `!=`, `>`, `>=`, `<`, `<=`.

```bash
i=1
i=$(expr $i + 1)    # Equivalent a: i=`expr $i + 1`
echo "$i"           # 2
```

Exemple de càlcul aritmètic amb diferents sintaxis:

```bash
#!/bin/bash
echo -n "Entra un valor: "
read var1
echo -n "Entra un altre valor: "
read var2

resultat=$(expr $var1 + $var2)
echo "El resultat de la suma és $resultat"

# Altres formes equivalents:
resultat=$(($var1 + $var2))
resultat=$[$var1 + $var2]
```

Exemple de comparació amb `expr`:

```bash
#!/bin/bash
echo -n "Entra un valor: "
read var1
echo -n "Entra un altre valor: "
read var2
resultat=$(expr $var1 = $var2)
echo "Resultat de la comparació (0=fals, 1=cert): $resultat"
```

### Estructures de decisió (Condicionals)

#### `if`, `elif`, `else` i `test` / `[ ]` / `[[ ]]`

La comanda `test expressió` (o `[ expressió ]`) avalua una condició i retorna cert o fals. Amb dobles claudàtors `[[ ]]` es poden fer expressions lògiques compostes.

Sintaxi general:

```bash
if [ condicio ]; then
    # instruccions si és certa
elif [ altra_condicio ]; then
    # instruccions si la segona és certa
else
    # instruccions si cap és certa
fi
```

#### Operadors relacionals (per a `[ ]` / `test`)

| Significat | Numèric | Cadena (*String*) |
| :--- | :---: | :---: |
| Major que | `-gt` | `str1 > str2` |
| Major o igual que | `-ge` | \- |
| Menor que | `-lt` | `str1 < str2` |
| Menor o igual que | `-le` | \- |
| Igual | `-eq` | `=` o `==` |
| Diferent | `-ne` | `!=` |
| Longitud de cadena > 0 | \- | `-n str` |
| Longitud de cadena = 0 | \- | `-z str` |

#### Operadors lògics compostos

* `!` : Negació (*NOT*)
* `&&` : I lògic (*AND*, dins de `[[ ]]`)
* `||` : O lògic (*OR*, dins de `[[ ]]`)

#### Comprovació de fitxers (*File Testing*)

| Operador | Significat |
| :---: | :--- |
| `-d file` | Cert si `file` és un directori. |
| `-f file` | Cert si `file` és un fitxer ordinari. |
| `-r file` | Cert si `file` té permís de lectura. |
| `-w file` | Cert si `file` té permís d'escriptura. |
| `-x file` | Cert si `file` té permís d'execució. |
| `-s file` | Cert si la mida de `file` és diferent de zero. |

Exemples de condicionals:

```bash
#!/bin/bash
FILE=/etc/passwd
if [ -f $FILE ]; then
    echo "El fitxer $FILE existeix"
else
    echo "El fitxer $FILE no s'ha trobat"
fi
```

```bash
#!/bin/bash
Bonus=500
read -p "Enter Status: " Status
read -p "Enter Shift: " Shift

if [[ "$Status" = "H" && "$Shift" = 3 ]]; then
    echo "Shift $Shift gets \$$Bonus bonus"
else
    echo "Only hourly workers in shift 3 get a bonus"
fi
```

#### L'estructura `case`

S'utilitza per prendre decisions basades en múltiples opcions. Els patrons admeten comodins (`*`, `?`, `[...]`, `[:class:]`) i múltiples patrons separats per `|`.

Sintaxi i exemple:

```bash
#!/bin/bash
read -p "Introdueix un valor (1-4): " var1
case $var1 in
    1) echo "uno" ;;
    2) echo "dos" ;;
    3) echo "tres" ;;
    4) echo "cuatro" ;;
    *) echo "opció incorrecta" ;;
esac
```

Exemple amb patrons i rangs:

```bash
#!/bin/bash
read -p "Enter your age: " age
case $age in
    [1-9]|1[0-2])
        echo "Your rate is \$3.00" ;;
    1[3-9]|[2-5][0-9])
        echo "Your rate is \$10.00" ;;
    [6-9][0-9])
        echo "Your rate is \$7.00" ;;
esac
```

### Estructures de repetició (Bucles)

#### Bucle `while`

Executa les ordres **mentre** la condició sigui certa.

```bash
#!/bin/bash
COUNTER=0
while [ $COUNTER -lt 10 ]
do
    echo "The counter is $COUNTER"
    let COUNTER=$COUNTER+1
done
```

#### Bucle `until`

Executa les ordres **mentre** la condició sigui falsa (fins que es compleixi).

```bash
#!/bin/bash
COUNTER=20
until [ $COUNTER -lt 10 ]
do
    echo $COUNTER
    let COUNTER-=1
done
```

#### Bucle `for`

Recorre una llista de valors o funciona amb un comptador estil C:

```bash
# Per recórrer elements d'una llista
for i in 7 9 2 3 4 5
do
    echo $i
done

# Estil C amb comptador
for (( i = 0; i <= 5; i++ ))
do
    echo "$i"
done
```

#### Bucle `select` (Menús interactius)

Genera un menú numerat a partir d'una llista de paraules. La variable `PS3` defineix el text del *prompt* i `$REPLY` guarda el número introduït per l'usuari. Finalitza amb `Ctrl+D` o `Ctrl+C`.

```bash
#!/bin/bash
PS3="Selecciona un fitxer o ^D per sortir: "
select FILENAME in *
do
    echo "Has triat $FILENAME ($REPLY)"
    chmod go-rwx "$FILENAME"
    echo "Ara és privat."
done
```

#### `break` i `continue`

* **`break`**: Interromp el bucle immediatament i passa a l'ordre següent després de `done`.
* **`continue`**: Salta la resta d'instruccions de la iteració actual i passa directament a la següent iteració.

```bash
for index in 1 2 3 4 5 6 7 8 9 10
do
    if [ $index -le 3 ]; then
        echo "continue"
        continue
    fi
    echo $index
    if [ $index -ge 8 ]; then
        echo "break"
        break
    fi
done
```

### Funcions en Bash

Una funció agrupa un bloc d'ordres per reutilitzar-lo fàcilment. S'executa dins la mateixa shell que la crida i **s'ha de definir abans** de ser invocada.

#### Sintaxi bàsica

```bash
nom_funcio () {
    instruccions
}
```

*(També es pot fer servir la paraula clau `function nom_funcio() { ... }` segons el sistema).*

#### Paràmetres i valor de retorn

* Els arguments passats a una funció són accessibles dins seu com a `$1`, `$2`, `$3`... (`$#` indica el nombre de paràmetres i `$0` continua sent el nom de l'script).
* Amb `return` es pot retornar un valor numèric que es recupera fora amb `$?`.

```bash
#!/bin/bash
function suma() {
    c=$(expr $1 + $2)
    return $c
}

a=5
b=10
suma $a $b
resultat=$?
echo "Suma: $resultat"
```

#### Variables locals vs globals

Per defecte, les variables definides dins d'una funció són **globals**. La paraula clau **`local`** fa que una variable només existeixi dins l'àmbit de la funció.

```bash
#!/bin/bash
global="variable global inicial"

foo () {
    local inside="variable local"
    echo "$global"
    echo "$inside"
    global="variable global modificada"
}

echo "$global"   # variable global inicial
foo
echo "$global"   # variable global modificada
echo "$inside"   # (buit, perquè és local a foo)
```

## Projecte 10
Amb ajuda de la IA:
- Realitza el [Projecte nº 10.1](../practiques/ra3-a1-bloc3-projecte10-1.md).
- Realitza el [Projecte nº 10.2](../practiques/ra3-a1-bloc3-projecte10-2.md).

Sense ajuda de la IA (si es vol profunditzar a nivell manual):
- Realitza el [Projecte nº 10.3](../practiques/ra3-a1-bloc3-projecte10-1.md).
- Realitza el [Projecte nº 10.4](../practiques/ra3-a1-bloc3-projecte10-2.md).

## 6. Colors dels fitxers i directoris a Linux

### Per què apareixen fitxers de diferents colors?

Quan executem `ls` en un terminal Linux, els noms dels fitxers i directoris poden aparèixer de diferents colors. Aquests colors són una **ajuda visual** per identificar ràpidament el tipus d'element o algunes de les seves característiques.

> **Important:** Els colors no són una norma universal de Linux. Depenen de la configuració del terminal, de la distribució i de la variable d'entorn `LS_COLORS`. Per tant, el mateix fitxer pot tenir un color diferent en dos ordinadors.

### Colors habituals

| Color | Codi ANSI (`LS_COLORS`) | Color aprox. (Hex) | Tipus d'element habitual | Exemple |
| :--- | :---: | :---: | :--- | :--- |
| **Blau** | `01;34` | `#3B82F6` / `#0000FF` | Directori | `Documents/` |
| **Verd** | `01;32` | `#22C55E` / `#00FF00` | Fitxer executable | `script.sh` |
| **Cian / blau clar** | `01;36` | `#06B6D4` / `#00FFFF` | Enllaç simbòlic | `drecera` |
| **Groc** | `40;33` / `01;33` | `#EAB308` / `#FFFF00` | Fitxer especial, dispositiu o FIFO | `/dev/null` |
| **Magenta / lila** | `01;35` | `#A855F7` / `#FF00FF` | Socket o alguns fitxers especials (o imatges segons config.) | `socket` / `imatge.jpg` |
| **Vermell** | `01;31` | `#EF4444` / `#FF0000` | Arxius comprimits o paquets (si la regla està definida) | `backup.tar.gz` |
| **Rosa** | `01;35` / `00;35` | `#EC4899` / `#FF66CC` | Alguns tipus de fitxers multimèdia (si està configurat) | `foto.png` |
| **Gris / normal** | `00` | *(Color per defecte)* | Fitxer sense cap regla especial de color | `notes.txt` |

> **Atenció:** El vermell, el rosa o el magenta no identifiquen sempre el mateix tipus de fitxer. Sovint les regles per extensió (`.jpg`, `.zip`, `.mp3`, etc.) les afegeix la configuració local. A més, el valor hexadecimal exacte depèn del tema o paleta de colors del teu emulador de terminal (GNOME Terminal, Windows Terminal, Konsole, etc.). Als codis ANSI, el prefix `01;` indica text en negreta/brillant i `00;` text normal.

### El color de fons també pot tenir significat

En algunes configuracions, no només canvia el color de les lletres: també pot aparèixer un **fons de color**. Pot servir per destacar permisos o tipus d'elements especials. Aquest comportament també depèn de `LS_COLORS`.

### Com comprovar què significa cada color (ordres útils)

No cal memoritzar tots els colors: podem consultar la configuració del nostre sistema.

| Ordre | Funció |
| :--- | :--- |
| `ls --color=auto` | Mostra colors quan el terminal els admet. |
| `ls -l --color=auto` | Mostra els fitxers en format detallat i amb colors. |
| `echo $LS_COLORS` | Mostra les regles de colors configurades per a `ls`. |
| `dircolors -p` | Mostra una configuració de referència de les regles `dircolors`. |
| `ls --color=never` | Mostra els noms sense aplicar colors. |

### No confonguis el color amb els permisos

El color és només una **pista visual**, no una prova definitiva. Per saber exactament què és un element, podem combinar ordres com `ls -l`, `file nom_del_fitxer` i `stat nom_del_fitxer`.

A més, la informació dels permisos (`-rwxr-xr-x`) i el tipus d'element (`d` per directori, `l` per enllaç simbòlic) que apareix a la sortida de `ls -l` és independent del color del nom.

## 7. Diferència clau: Volum vs Partició

Complementant el concepte de discos i particions de l'apartat 2, és important distingir entre una **partició** i un **volum**:

* **Partició:** És una divisió lògica d'un disc físic (per exemple, dividir un SSD de 500 GB en una partició de 100 GB per al sistema, una de 350 GB per a dades i una de 50 GB per a altres usos).
* **Volum:** És una **unitat d'emmagatzematge que el sistema operatiu pot utilitzar**. Un volum pot correspondre a:
  * Una partició.
  * Un dispositiu RAID.
  * Un volum lògic (LVM).

> **Idea clau:** No tots els volums són necessàriament particions físiques. En configuracions amb RAID o LVM, el dispositiu que es formata i es munta pot ser un volum que no coincideix directament amb una única partició d'un sol disc.

## 8. Recursos addicionals: GParted, muntatge d'unitats i USB a VirtualBox

A continuació es recullen tres recursos pràctics recomanats per complementar la gestió de particions, el muntatge d'unitats i l'ús de dispositius USB en entorns virtualitzats:

* **[Tutorial GParted (YouTube)](https://www.youtube.com/watch?v=-kYe3BYPurA):** Videotutorial pràctic sobre l'ús de **GParted**, l'editor gràfic de particions més habitual a Linux per crear, redimensionar, moure, formatar o eliminar particions de manera visual.
* **[Montar y desmontar unidades (YouTube)](https://www.youtube.com/watch?v=K18HzHLlvJM):** Videotutorial pràctic sobre com muntar i desmuntar unitats d'emmagatzematge a Linux.
* **[Habilitar USB a VirtualBox (Ubunlog)](https://ubunlog.com/usb-habilitarlo-en-virtualbox/):** Guia pas a pas per poder utilitzar dispositius USB físics dins d'una màquina virtual a VirtualBox. En termes generals, els passos habituals inclouen:
  1. Instal·lar l'**Extension Pack** de VirtualBox (necessari per a suport USB 2.0/3.0).
  2. Afegir el teu usuari del sistema amfitrió al grup `vboxusers` (`sudo usermod -aG vboxusers $USER`) i reiniciar sessió.
  3. Activar el controlador USB adequat (USB 2.0 EHCI o USB 3.0 xHCI) a la configuració de la màquina virtual i afegir el filtre del dispositiu USB corresponent.

## 9. RAID (Redundant Array of Independent Disks)

### Què és i com funciona?

**RAID** (*conjunt redundant de discos independents*) és una tecnologia que permet combinar diversos discos durs perquè treballin conjuntament com si fossin una única unitat d'emmagatzematge, amb diferents objectius:

* **Més velocitat:** escriure i llegir dades més ràpidament.
* **Més seguretat:** evitar perdre dades si falla un disc.
* **Més capacitat:** combinar l'espai de diversos discos.

### Tipus principals de RAID

#### 1. RAID 0 – Més velocitat (*Striping*)

Reparteix les dades entre dos o més discos (tècnica anomenada *striping*).

* **Exemple (2 discos de 1 TB):** Capacitat total útil de **2 TB**. Quan es guarda un fitxer, una part s'escriu al disc 1 i una altra al disc 2.
* **Avantatge:** Més velocitat de lectura i escriptura.
* **Inconvenient:** Sense protecció de dades; si falla un sol disc, es perd tot el contingut del RAID.

#### 2. RAID 1 – Mirall (*Mirroring*)

Duplica les dades en dos discos (dues còpies idèntiques).

* **Exemple (2 discos de 1 TB):** Capacitat útil d'**1 TB**. Quan es guarda un fitxer, es desa als dos discos.
* **Avantatge:** Si falla un disc, es pot continuar treballant amb l'altre.
* **Inconvenient:** Es perd la meitat de la capacitat total.

#### 3. RAID 5 – Distribució amb paritat

Reparteix les dades entre els discos i també guarda informació de **paritat**, que permet reconstruir les dades si falla un dels discos.

* **Exemple (3 discos de 1 TB):** Capacitat útil de **2 TB** (l'equivalent a un disc queda destinat a la paritat, distribuïda entre tots els discos).
* **Avantatge:** Bona combinació de capacitat i protecció.
* **Inconvenient:** Només suporta la fallada d'un disc.

#### 4. RAID 10 – Velocitat i seguretat

Combina **RAID 1** i **RAID 0**: primer crea parelles de discos en mirall i després reparteix les dades entre aquestes parelles.

* **Exemple (4 discos de 1 TB):** Disc 1 i 2 formen una parella mirall; Disc 3 i 4 en formen una altra. Capacitat útil de **2 TB**.
* **Avantatge:** Molt bon rendiment i tolerància a fallades.
* **Inconvenient:** S'utilitza només la meitat de la capacitat total.

#### 5. RAID 50 – Velocitat i paritat

Combina **RAID 5** i **RAID 0**: primer crea diversos grups RAID 5 i després reparteix les dades entre aquests grups.

* **Exemple (6 discos de 1 TB):** Dos grups de 3 discos en RAID 5, units mitjançant RAID 0. Capacitat útil de **4 TB**.
* **Tolerància a fallades:** Si falla un disc del primer grup i un del segon, es pot continuar treballant. Però si fallen **dos discos del mateix grup RAID 5**, es perden les dades del conjunt.
* **Avantatge:** Combina velocitat i protecció, amb més capacitat que RAID 10.
* **Inconvenient:** Necessita almenys 6 discos i la configuració és més complexa.

#### 6. RAID 100 – RAID de RAID 10

Configuració avançada i poc habitual que agrupa diversos conjunts RAID 10 i els combina amb *striping* (RAID 0) addicional.

* **Exemple conceptual (8 discos de 1 TB):** 4 parelles RAID 1 agrupades en conjunts RAID 10, i aquests repartits mitjançant RAID 0. Capacitat útil aproximada de **4 TB**.
* **Avantatge:** Pot oferir molt bon rendiment i tolerància a diverses fallades de discos.
* **Inconvenient:** Necessita molts discos, és complex i no tots els controladors RAID ho suporten.

### Taula comparativa de RAIDs

Suposant que tots els discos són de la mateixa mida ($N$ = nombre total de discos):

| RAID | Discos mínims | Capacitat útil | Discos que pot perdre |
| :--- | :---: | :---: | :--- |
| **RAID 0** | 2 | $100\%$ | Cap |
| **RAID 1** | 2 | $50\%$ | 1 |
| **RAID 5** | 3 | $N - 1$ | 1 |
| **RAID 10** | 4 | $50\%$ | Depèn de les parelles |
| **RAID 50** | 6 | $N - 2$ (amb 6 discos) | 1 per grup RAID 5 |
| **RAID 100** | 8\* | $50\%$\* | Depèn de la configuració |

*\*RAID 100 és una configuració no estandarditzada universalment; els requisits depenen de la implementació.*

### Quin RAID triaries?

| Necessitat | RAID recomanat |
| :--- | :---: |
| Màxima velocitat | **RAID 0** |
| Duplicar les dades | **RAID 1** |
| Equilibri entre espai i protecció | **RAID 5** |
| Velocitat i seguretat | **RAID 10** |
| Servidors amb molts discos | **RAID 50** |
| Sistemes avançats i molt exigents | **RAID 100** |

### Important: RAID NO és una còpia de seguretat

RAID protegeix davant determinades avaries físiques dels discos, però **no protegeix** davant:

* Esborrats accidentals.
* Virus o *ransomware*.
* Incendis o robatoris.
* Corrupció de dades.

Per això sempre cal disposar de **còpies de seguretat externes**.

### Recursos addicionals sobre RAID

* **[Administración de Bases de Datos - Tema 2. RAIDs (YouTube – Andrés Muñoz)](https://www.youtube.com/watch?v=5lvbWT0l3U4):** Videotutorial explicatiu sobre els diferents nivells de RAID i el seu funcionament.
* **[How to Create RAID Arrays with mdadm on Ubuntu 18.04 (DigitalOcean)](https://www.digitalocean.com/community/tutorials/how-to-create-raid-arrays-with-mdadm-on-ubuntu-18-04):** Guia pràctica pas a pas per crear i gestionar matrius RAID per programari a Linux utilitzant l'eina `mdadm`.

## 10. Notes addicionals sobre LVM

Complementant l'apartat 3 (*LVM*), convé recordar dues idees clau:

* **Analogia del magatzem:** Es pot entendre LVM com un magatzem amb prestatgeries:
  * **PV** (*Physical Volume*): el magatzem físic.
  * **VG** (*Volume Group*): tot l'espai disponible del magatzem.
  * **LV** (*Logical Volume*): les prestatgeries on distribuïm l'espai.
* **Precaució en redimensionar:** Tot i que LVM facilita els canvis de mida respecte a les particions tradicionals, no vol dir que qualsevol redimensionament sigui automàtic o sense riscos. Abans de modificar volums, cal comprovar el sistema de fitxers, fer còpies de seguretat i utilitzar les ordres adequades.

## Projecte 11
Realitza el [Projecte nº 11.1](../practiques/ra3-a2-bloc2-projecte11-1.md).

Realitza el [Projecte nº 11.2](../practiques/).



