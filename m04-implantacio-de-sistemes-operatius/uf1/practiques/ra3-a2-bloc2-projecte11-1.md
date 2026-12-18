# Projecte 11.1 – Administració de discos amb LVM

**Mòdul:** 0369 – Implementació de sistemes operatius\
**Cicle:** ASIX\
**Activitat:** Creació i ampliació de volums lògics amb LVM\

## 1. Objectius

En aquesta pràctica aprendràs a gestionar l'emmagatzematge d'un sistema Linux mitjançant **LVM (*Logical Volume Manager*)**.

En acabar, hauràs de saber:

* Identificar els discos connectats a Linux.
* Crear particions destinades a LVM.
* Crear volums físics (**PV**).
* Agrupar volums físics en un grup de volums (**VG**).
* Crear volums lògics (**LV**).
* Crear un sistema de fitxers `ext4`.
* Muntar un volum lògic.
* Ampliar la capacitat d'un volum lògic afegint un segon disc.

## 2. Situació plantejada

Imagina que administres un servidor Linux que necessita espai per guardar els projectes dels usuaris.

Inicialment, disposes d'un disc de **5 GB** per emmagatzemar les dades. Crearem un volum lògic de **3 GB**.

Al cap d'un temps, el servidor necessita més espai. En lloc de substituir el disc original, afegirem un segon disc de **5 GB** i ampliarem el volum lògic existent.

Aquest és un dels principals avantatges de LVM.

## 3. Preparació de la màquina virtual

Abans de començar, cal afegir dos discos virtuals a la màquina Ubuntu.

### Configuració necessària

| Dispositiu | Capacitat | Funció |
| :--- | :---: | :--- |
| **Disc principal** | 30 GB | Sistema Ubuntu |
| **Disc addicional 1** | 5 GB | Primer disc per a LVM |
| **Disc addicional 2** | 5 GB | Ampliació de LVM |

Els dos discos addicionals han de ser discos nous, buits i independents del disc on està instal·lat Ubuntu.

> **Important:** Afegeix els discos amb la màquina virtual apagada. No modifiquis el disc principal del sistema operatiu.

## 4. Desenvolupament de la pràctica

### FASE 1. Identificar els discos

Obre un terminal d'Ubuntu i executa:

```bash
lsblk
```

Aquesta ordre mostra els discos i les particions detectades. Hauries de trobar una estructura semblant a aquesta:

```text
NAME   SIZE TYPE MOUNTPOINTS
sda     30G disk
├─sda1   1G part /boot
└─sda2  29G part /
sdb      5G disk
sdc      5G disk
```

En aquest exemple:

* `/dev/sda` és el disc principal d'Ubuntu.
* `/dev/sdb` és el primer disc addicional.
* `/dev/sdc` és el segon disc addicional.

> **ATENCIÓ:** Els noms poden ser diferents a la teva màquina. No copiïs les ordres sense comprovar abans quins són els dos discos addicionals.

Executa també:

```bash
lsblk -f
```

> **Captura 1:** Mostra els tres discos detectats.

### FASE 2. Crear les particions

Crearem una partició a cadascun dels dos discos addicionals.

Instal·la `parted` si no està disponible:

```bash
sudo apt update
sudo apt install parted -y
```

Ara crea una taula GPT i una partició a cada disc.

**Primer disc:**

```bash
sudo parted /dev/sdb --script mklabel gpt
sudo parted /dev/sdb --script mkpart primary 1MiB 100%
sudo parted /dev/sdb --script set 1 lvm on
```

**Segon disc:**

```bash
sudo parted /dev/sdc --script mklabel gpt
sudo parted /dev/sdc --script mkpart primary 1MiB 100%
sudo parted /dev/sdc --script set 1 lvm on
```

Aquestes ordres creen una partició que ocupa pràcticament tot cada disc i n'indiquen l'ús previst per a LVM.

Comprova el resultat:

```bash
lsblk
```

Ara haurien d'aparèixer:

* `/dev/sdb1`
* `/dev/sdc1`

> **Captura 2:** Mostra les dues particions creades.

### FASE 3. Crear els volums físics (PV)

El primer pas de LVM és inicialitzar les particions perquè puguin ser utilitzades com a volums físics.

Executa:

```bash
sudo apt install lvm2 -y
```

Inicialitza la primera partició:

```bash
sudo pvcreate /dev/sdb1
```

Comprova el resultat:

```bash
sudo pvs
```

Hauries de veure `/dev/sdb1` com a volum físic.

**Què acabem de fer?**\
Hem preparat la partició `/dev/sdb1` perquè LVM en pugui gestionar l'espai.

> **Captura 3:** Mostra la sortida de `sudo pvs`.

### FASE 4. Crear el grup de volums (VG)

Ara agruparem el volum físic dins d'un grup de volums que anomenarem `vg_dades`.

Executa:

```bash
sudo vgcreate vg_dades /dev/sdb1
```

Comprova el resultat:

```bash
sudo vgs
```

Hauries de trobar el grup:

```text
VG        VSize
vg_dades  ...
```

**Què acabem de fer?**\
Hem creat un grup de volums anomenat `vg_dades`, que conté l'espai del primer disc. Aquest grup serà el contenidor des del qual crearem els volums lògics.

> **Captura 4:** Mostra la sortida de `sudo vgs`.

### FASE 5. Crear el volum lògic (LV)

Ara crearem un volum lògic de **3 GB** dins del grup `vg_dades`.

Executa:

```bash
sudo lvcreate -L 3G -n lv_projectes vg_dades
```

Comprova el resultat:

```bash
sudo lvs
```

Hauries de trobar:

```text
LV           VG
lv_projectes vg_dades
```

**Què acabem de fer?**\
Hem reservat 3 GB del grup de volums per crear un volum lògic anomenat `lv_projectes`. Aquest volum es podrà utilitzar com si fos un dispositiu de disc.

> **Captura 5:** Mostra la sortida de `sudo lvs`.

### FASE 6. Crear el sistema de fitxers i muntar el volum

El volum lògic encara no té cap sistema de fitxers. Crearem un sistema `ext4`.

Executa:

```bash
sudo mkfs.ext4 /dev/vg_dades/lv_projectes
```

Ara crearem un directori que utilitzarem com a punt de muntatge:

```bash
sudo mkdir -p /srv/projectes
```

Muntem el volum:

```bash
sudo mount /dev/vg_dades/lv_projectes /srv/projectes
```

Comprova que està muntat:

```bash
df -hT /srv/projectes
```

Hauries de veure un sistema de fitxers `ext4` d'aproximadament **3 GB** muntat a `/srv/projectes`.

Per comprovar que funciona, crea un fitxer:

```bash
sudo touch /srv/projectes/prova.txt
```

I comprova que existeix:

```bash
ls -l /srv/projectes
```

> **Captura 6:** Mostra el volum muntat i el fitxer `prova.txt`.

### FASE 7. Ampliar l'emmagatzematge amb un segon disc

Ara ens situem en el problema inicial: el servidor necessita més espai. Afegirem el segon disc de 5 GB al grup de volums existent.

#### Pas 1. Inicialitzar el segon disc com a volum físic

```bash
sudo pvcreate /dev/sdc1
```

Comprova:

```bash
sudo pvs
```

Ara haurien d'aparèixer dos volums físics: `/dev/sdb1` i `/dev/sdc1`.

#### Pas 2. Afegir el segon volum físic al grup de volums

```bash
sudo vgextend vg_dades /dev/sdc1
```

Comprova:

```bash
sudo vgs
```

El grup `vg_dades` ara disposa de l'espai dels dos discos.

#### Pas 3. Ampliar el volum lògic

Afegirem 2 GB al volum existent:

```bash
sudo lvextend -L +2G /dev/vg_dades/lv_projectes
```

#### Pas 4. Ampliar el sistema de fitxers

El volum lògic ja té més capacitat, però també hem d'ampliar el sistema de fitxers `ext4`.

Executa:

```bash
sudo resize2fs /dev/vg_dades/lv_projectes
```

#### Pas 5. Comprovar el resultat

```bash
df -hT /srv/projectes
```

El volum hauria de tenir ara aproximadament **5 GB**.

> **Captura 7:** Mostra la nova capacitat del volum després de l'ampliació.

## 5. Preguntes de comprensió

Respon les preguntes següents amb les teves paraules:

1. Què significa LVM?
2. Quina diferència hi ha entre un PV, un VG i un LV?
3. Quin dispositiu hem utilitzat per crear el primer volum físic?
4. Quin nom hem donat al grup de volums?
5. Quina capacitat inicial tenia el volum lògic?
6. Què hem fet per ampliar la capacitat del grup de volums?
7. Per què hem executat `resize2fs` després de `lvextend`?
8. Quina capacitat final té el volum lògic?
9. Quin avantatge té LVM respecte a utilitzar particions tradicionals?


## 6. Resum del que hem construït

Al final de la pràctica tindrem aquesta estructura:

```text
             /dev/sdb1          /dev/sdc1
                |                  |
                v                  v
               PV                 PV
                |                  |
                +--------+---------+
                         |
                         v
                    VG vg_dades
                         |
                         v
                 LV lv_projectes
                      5 GB
                         |
                         v
                       ext4
                         |
                         v
                  /srv/projectes
```

**Resultat final:** Hem creat un volum lògic de 3 GB i l'hem ampliat fins a 5 GB incorporant un segon disc virtual, sense haver de substituir el volum existent.

> **Recomanació de seguretat:** Aquesta pràctica s'ha de fer exclusivament amb els dos discos virtuals addicionals. Les ordres `mklabel`, `mkfs` i les operacions de LVM poden destruir dades si s'apliquen sobre dispositius equivocats. Abans d'executar-les, comprova sempre els noms dels discos amb `lsblk`.