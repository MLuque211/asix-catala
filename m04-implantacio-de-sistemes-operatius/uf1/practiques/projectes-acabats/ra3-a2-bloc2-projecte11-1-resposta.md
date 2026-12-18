# Projecte 11.1 - Administració de discos amb LVM

**Objectiu**

En aquesta pràctica aprendràs a gestionar l'emmagatzematge d'un sistema Linux mitjançant LVM (Logical Volume Manager).
En acabar, hauràs de saber:
- Identificar els discos connectats a Linux.
- Crear particions destinades a LVM.
- Crear volums físics (PV).
- Agrupar volums físics en un grup de volums (VG).
- Crear volums lògics (LV).
- Crear un sistema de fitxers ext4.
- Muntar un volum lògic.
- Ampliar la capacitat d'un volum lògic afegint un segon disc.

**Situació plantejada**

Imagina que administres un servidor Linux que necessita espai per guardar els projectes dels usuaris. Inicialment, disposes d'un disc de 5 GB per emmagatzemar les dades. Crearem un volum lògic de 3 GB. Al cap d'un temps, el servidor necessita més espai. En lloc de substituir el disc original, afegirem un segon disc de 5 GB i ampliarem el volum lògic existent. Aquest és un dels principals avantatges de LVM.

**Preparació de la màquina virtual**

Abans de començar, cal afegir dos discos virtuals a la màquina Ubuntu. La configuració necessària és la següent:


| **Dispositiu** |	**Capacitat** |	**Funció** |
| :---: | :---: | :---: | 
| Disc principal |	30 GB	| Sistema Ubuntu |
| Disc addicional | 1 |	5 GB |	Primer disc per a LVM |
| Disc addicional | 2 |	5 GB |	Ampliació de LVM |

Els dos discos addicionals han de ser discos nous, buits i independents del disc on està instal·lat Ubuntu. **Important:** afegeix els discos amb la màquina virtual apagada. No modifiquis el disc principal del sistema operatiu.

## Fase 1. Identificar els discos

### Preparació
Obre un terminal d'Ubuntu i executa la comanda "_lsblk_". Aquesta ordre mostra els discos i les particions detectades. Hauries de trobar una estructura semblant a aquesta:

```text
NAME   SIZE TYPE MOUNTPOINTS
sda     30G disk
├─sda1   1G part /boot
└─sda2  29G part /
sdb      5G disk
sdc      5G disk
```

En aquest exemple:
- /dev/sda és el disc principal d'Ubuntu.
- /dev/sdb és el primer disc addicional.
- /dev/sdc és el segon disc addicional.

> ATENCIÓ: els noms poden ser diferents a la teva màquina. No copiïs les ordres sense comprovar abans quins són els dos discos addicionals.

Executa també la comanda "_lsblk -f_".

**Captura 1:** mostra els tres discos detectats.


### Procediment
S'ha clonat la màquina virtual d'ubuntu que ja teniem preparada com a base. Un cop fet, sense engegar-la encara, ens dirigim a la configuració de la mateixa, a l'apartat d'_almacenamiento_ per crear-ne dos més. Es fa clic en la imatge d'afegir "add hard disk" i es selecciona la creació d'un de nou de 5GB. Es repeteix el procediment una segona vegada i s'afegeixen. Se li han assignat els noms de "_disk1_" i "_disk2_".

S'obre la màquina virtual i en la terminal agreguem la comanda "_lsblk_" i "_lsblk -f_", per tal de comprovar que s'ha procedit l'espai addicional correctament.

![ra3-a2-bloc2-342-projecte11-1](./img/ra3-a2-bloc2-342-projecte11-1.png)

## Fase 2. Crear les particions

### Preparació
Crearem una partició a cadascun dels dos discos addicionals. Instal·la parted si no està disponible:
- sudo apt update
- sudo apt install parted -y

Ara crea una taula GPT i una partició a cada disc.

Primer disc:
- sudo parted /dev/sdb --script mklabel gpt
- sudo parted /dev/sdb --script mkpart primary 1MiB 100%
- sudo parted /dev/sdb --script set 1 lvm on

Segon disc:
- sudo parted /dev/sdc --script mklabel gpt
- sudo parted /dev/sdc --script mkpart primary 1MiB 100%
- sudo parted /dev/sdc --script set 1 lvm on

Aquestes ordres creen una partició que ocupa pràcticament tot el disc i n'indiquen l'ús previst per a LVM. Per últim, comprova el resultat amb "_lsblk_". Ara haurien d'aparèixer:
- /dev/sdb1
- /dev/sdc1

**Captura 2**: mostra les dues particions creades.

### Procediment
Es segueixen els passos descrits per crear les particions a cada un dels discos.

![ra3-a2-bloc2-343-projecte11-1](./img/ra3-a2-bloc2-343-projecte11-1.png)


## Fase 3. Crear els volums físics (PV)

### Preparació
El primer pas de LVM és inicialitzar les particions perquè puguin ser utilitzades com a volums físics. Executa:
- sudo apt install lvm2 -y

Inicialitza la primera partició:
- sudo pvcreate /dev/sdb1

Comprova el resultat:
- sudo pvs

Hauries de veure /dev/sdb1 com a volum físic.

Què acabem de fer? Hem preparat la partició /dev/sdb1 perquè LVM en pugui gestionar l'espai.

**Captura 3**: mostra la sortida de sudo pvs.

### Procediment
Es segueixen els passos descrits.

![ra3-a2-bloc2-344-projecte11-1](./img/ra3-a2-bloc2-344-projecte11-1.png)


## Fase 4. Crear el grup de volums (VG)

### Preparació
Ara agruparem el volum físic dins d'un grup de volums que anomenarem "vg_dades". Executa:
- sudo vgcreate vg_dades /dev/sdb1

Comprova el resultat:
- sudo vgs

Hauries de trobar el grup:
VG        VSize
vg_dades  ...

Què acabem de fer? Hem creat un grup de volums anomenat "vg_dades", que conté l'espai del primer disc. Aquest grup serà el contenidor des del qual crearem els volums lògics.

**Captura 4**: mostra la sortida de sudo vgs.

### Procediment
Es segueixen els passos descrits.

<![ra3-a2-bloc2-345-projecte11-1](./img/ra3-a2-bloc2-345-projecte11-1.png)


## Fase 5. Crear el volum lògic (LV)

### Preparació
Ara crearem un volum lògic de 3 GB dins del grup "vg_dades". Executa:
- sudo lvcreate -L 3G -n lv_projectes vg_dades

Comprova el resultat:
- sudo lvs

Hauries de trobar:
LV           VG
lv_projectes vg_dades

Què acabem de fer? Hem reservat 3 GB del grup de volums per crear un volum lògic anomenat "lv_projectes". Aquest volum es podrà utilitzar com si fos un dispositiu de disc.

**Captura 5**: mostra la sortida de sudo lvs.

### Procediment
Es segueixen els passos descrits.

![ra3-a2-bloc2-346-projecte11-1](./img/ra3-a2-bloc2-346-projecte11-1.png)


## Fase 6. Crear el sistema de fitxers i muntar el volum

### Preparació
El volum lògic encara no té cap sistema de fitxers. Crearem un sistema ext4. Executa:
- sudo mkfs.ext4 /dev/vg_dades/lv_projectes

Ara crearem un directori que utilitzarem com a punt de muntatge:
- sudo mkdir -p /srv/projectes

Muntem el volum:
- sudo mount /dev/vg_dades/lv_projectes /srv/projectes

Comprova que està muntat:
- df -hT /srv/projectes

Hauries de veure un sistema de fitxers ext4 d'aproximadament 3 GB muntat a /srv/projectes. Per comprovar que funciona, crea un fitxer i comprova que existeix:
- sudo touch /srv/projectes/prova.txt
- ls -l /srv/projectes

**Captura 6**: mostra el volum muntat i el fitxer prova.txt.

### Procediment
Es segueixen els passos descrits.

![ra3-a2-bloc2-347-projecte11-1](./img/ra3-a2-bloc2-347-projecte11-1.png)


## Fase 7. Ampliar l'emmagatzematge amb un segon disc

### Preparació
Ara ens situem en el problema inicial: el servidor necessita més espai. Afegirem el segon disc de 5 GB al grup de volums existent.

**Pas 1.** Inicialitzar el segon disc com a volum físic
- sudo pvcreate /dev/sdc1

Comprova:
- sudo pvs

Ara haurien d'aparèixer dos volums físics:
- /dev/sdb1
- /dev/sdc1

**Pas 2.** Afegir el segon volum físic al grup de volums
- sudo vgextend vg_dades /dev/sdc1

Comprova:
- sudo vgs

El grup "vg_dades" ara disposa de l'espai dels dos discos.

**Pas 3.** Ampliar el volum lògic
Afegirem 2 GB al volum existent:
- sudo lvextend -L +2G /dev/vg_dades/lv_projectes

**Pas 4.** Ampliar el sistema de fitxers
El volum lògic ja té més capacitat, però també hem d'ampliar el sistema de fitxers ext4. Executa:
- sudo resize2fs /dev/vg_dades/lv_projectes

**Pas 5.** Comprovar el resultat
- df -hT /srv/projectes

El volum hauria de tenir ara aproximadament 5 GB.

**Captura 7**: mostra la nova capacitat del volum després de l'ampliació.

### Procediment
Es segueixen els passos descrits.

![ra3-a2-bloc2-348-projecte11-1](./img/ra3-a2-bloc2-348-projecte11-1.png)


## Preguntes de comprensió
Respon les preguntes següents amb les teves paraules:
1. Què significa LVM?

Significa _Logical Volume Manager_; un gestor de volums lògics. Permet administrar l'espai d'un disc de manera flexible. Això vol dir que permet crear i redimensionar sense dependre de particions de mida fixa.

2. Quina diferència hi ha entre un PV, un VG i un LV?

El _Physical Volume_ és el lloc exacte (disc o partició) on es prepara com a espai base d'emmagatzematge. El _Volume Group_ agrupa diferents espais en un de sol. El _Logical Volume_ és l'espai creat dins un grup de volums, amb la particularitat que li pots muntar un sistema de fitxers posteriorment. 

3. Quin dispositiu hem utilitzat per crear el primer volum físic?

S'ha fet servir dins el primer disc addicional (disk1 o sdb), on la partició ha quedat amb el nom de sdb1.

4. Quin nom hem donat al grup de volums?

S'ha fet servir el nom de vg_dades.

5. Quina capacitat inicial tenia el volum lògic?

La capacitat inicial de lv_projectes era de 3GB.

6. Què hem fet per ampliar la capacitat del grup de volums?

S'ha creat la partició del segon disc (disk2 o sdb2) i s'ha afegit al grup per tal de poder fer la ampliació.

7. Per què hem executat resize2fs després de lvextend?

La comanda "lvextend" amplia la mida del volum, mentre que la comanda ""resize2fs" fa creixer el sistema de fitxers (ext4) fins a ocupar la nova capacitat.

8. Quina capacitat final té el volum lògic?

El volum "lv_projectes" finalitza amb una capacitat de 5GB.

9. Quin avantatge té LVM respecte a utilitzar particions tradicionals?

L'avantatge principal és la seva flexibilitat. Això significa que no depén de cap mida fixa i aquesta es pot adaptar segons les circumstàncies del moment.

## Conclusió
Sincerament, tot el que s'ha fet en aquesta pràctica ha sigut nou per a mi. Desconeixia completament, no només la creació de volums (i els seus noms), sinó també la seva manipulació. La qual, s'ha de fer amb molta cura per no destruir dades de manera accidental.