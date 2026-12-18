# Projecte 11.2 – Administració de Discos

## Objectius

L'objectiu principal d'aquesta activitat és posar en pràctica tots els conceptes relatius a l'administració de discos de diferents sistemes operatius.

## Requeriments

* VirtualBox
* 1 MV Ubuntu
* 1 MV Windows 10

## Enunciat

### Part 1: Administració de discos Linux

 1. Mostra la llista de dispositius del sistema. Quina comanda has fet servir? Quins discs/particions hi ha? Per a què serveix cada una? *(La tasca s'ha de fer des d'un terminal).*
 2. Instal·la l'aplicació `gparted` de forma gràfica.
 3. Obre l'aplicació `gparted` i comprova les particions i informació que aquesta proporciona. Coincideix amb la informació que has tret de la tasca 1?
 4. Crea un nou disc a la màquina virtual (al VirtualBox). Aquest nou disc s'ha d'anomenar **Addicional Ubuntu** i ha de tenir una mida d'**1 GB**. Per fer aquesta tasca s'ha d'aturar el sistema Linux.
 5. Torna a iniciar el sistema Linux i mostra la llista dels dispositius. Quina informació hi ha ara? *(La tasca s'ha de fer des d'un terminal).*
 6. Divideix el nou disc en dues particions. *(La tasca s'ha de fer des d'un terminal).*
 7. Formata les dues particions del nou disc. Una d'elles ha de tenir format **FAT32** i l'altra **NTFS**. *(La tasca s'ha de fer des d'un terminal).*
 8. Munta les dues particions. Abans de muntar-les, crea dos directoris `disk1` i `disk2`, que serviran per muntar-les. *(La tasca s'ha de fer des d'un terminal).*
 9. Reinicia el sistema Linux, les particions anteriors estan muntades? Torna-les a muntar per a què estiguin accessibles des de l'inici del sistema. *(La tasca s'ha de fer des d'un terminal; veure fitxer `/etc/fstab`).*
10. Canvia l'etiqueta o *label* de les dues noves particions (`particio1` i `particio2`). Reinicia el sistema i comprova que s'han canviat les etiquetes. *(La tasca s'ha de fer des d'un terminal).*

### Part 2: Particions

1. En una màquina virtual, amb un primer disc que arrenqui en Linux, crea un segon disc buit de **15 GB** i fes el següent:

   * **a)** Amb la utilitat `gparted` crea-hi les següents particions:
     * Una $1^{\text{a}}$ partició primària d'1 GB, amb `fat32`.
     * Una $2^{\text{a}}$ partició primària de 2 GB, amb `ext3`.
     * Una $3^{\text{a}}$ partició primària de 3 GB, amb `ntfs`.
     * Una $4^{\text{a}}$ partició primària de 4 GB, amb `ext4`.
     * Una $5^{\text{a}}$ partició primària de 5 GB, amb `ntfs`.
   * **b)** Què li ha passat a la $5^{\text{a}}$ partició?
   * **c)** Esborra les particions que calgui per a poder-ne crear una d'estesa.
   * **d)** Crea, dins la partició estesa, com a particions lògiques les que hagis hagut d'esborrar com a primàries.

2. Afegeix a la màquina un tercer disc buit de **20 GB** i fes el següent:

   * **a)** Amb la utilitat `gparted` crea-hi les següents particions:
     * Una $1^{\text{a}}$ partició primària de 3 GB, amb `ntfs`.
     * Una $2^{\text{a}}$ partició primària de 4 GB, amb `ntfs`.
     * Una $3^{\text{a}}$ partició primària de 5 GB, amb `ext4`.
     * Una partició estesa de la resta de disc i, dins la partició estesa, una $4^{\text{a}}$ partició lògica amb `ntfs` que ocupi tota la partició estesa.
     * *Nota:* Aquesta partició estesa es pot fer?

3. **Checking de Filesystems**

   * **a)** Quina comanda podem utilitzar en Windows quan un *filesystem* es corromp? I en Linux?
   * **b)** Què passa si els *filesystems* afectats són de *boot*?
   * **c)** Comprova-ho: espatlla *filesystems* d'una màquina virtual i repara'ls.

4. **Defragmentació**

   * **a)** Experimenta la defragmentació en un entorn Windows. De quines eines disposes?
   * **b)** Cal defragmentar en un entorn Linux? Explica per què i, en cas positiu, cerca una eina que ho permeti fer.

### Part 3: Sistemes RAID

La pràctica consisteix a realitzar, amb la màquina virtual, la configuració RAID d'un disc de dades. Cal tenir la màquina virtual configurada amb els discos necessaris:

* Com és lògic, per poder fer un **RAID-1** (volum distribuït), cal un disc extra al de DADES. Tindrem en total **3 discos** per a fer el canvi d'un defectuós.
* En canvi, per poder fer un **RAID-5**, cal un mínim de tres discos. Tindrem **4 discos** per a fer el canvi d'un defectuós.

*\*Per a simplificar, crearem els discos de **500 MB**.*

#### Apartat A – Sistema RAID en Windows

Per a fer un RAID 1 en Windows 10 (en SO de MS no orientats a servidors com Win7, Win10, etc., només és possible crear els tres primers tipus de volums dinàmics: simples, distribuïts i seccionats):

1. Accedir a: `Panel de Control` $\rightarrow$ `Sistema y Seguridad` $\rightarrow$ `Herramientas administrativas`.
2. Seleccionar: `Administración de equipos`.
3. Seleccionar en la part esquerra: `Administración de discos`.
4. Per a convertir els discos que tenim lliures en discos "seccionats", polsem amb el botó dret sobre un dels discos sense assignar i, en el menú desplegable, seleccionem **Nuevo volumen seccionado**. Ens apareixerà l'assistent; polsem **Següent**.
5. Seleccionem els discos que volem usar per a generar el volum seccionat. Els discos seleccionats guarden de forma repartida els fitxers i directoris que col·loquem en el nou volum seccionat.

> **IMPORTANT:** Es pot passar d'un disc bàsic a dinàmic sense perdre informació, però no a l'inrevés. A més, quan un disc es converteix en dinàmic, només podrà arrencar el SO que està actiu en el moment de la conversió.

*(Al document original s'inclou la **Figura 3**: Exemple de RAID 1 per software amb Windows 10 dins d'Administración de discos).*

#### Apartat B – Sistema RAID en Linux

Per a fer un RAID 5 en Linux amb Ubuntu, es pot fer amb la línia de comandes, però també en entorn gràfic si és la versió Desktop.

Primer de tot instal·lem uns paquets necessaris per instal·lar **WEBMIN**, que serà la nostra aplicació per gestionar el RAID:

```bash
sudo apt update
sudo apt install mdadm
sudo apt install python apt-show-versions libapt-pkg-perl libauthen-pam-perl libio-pty-perl libnet-ssleay-perl
sudo apt install curl
cd /tmp && curl -L -O http://www.webmin.com/download/deb/webmin-current.deb
sudo dpkg -i webmin-current.deb
```

Ja podem iniciar **WEBMIN** des del navegador amb `https://localhost:10000`, posant `root` com a usuari i la seva contrasenya.

Farem un **RAID-5** amb tres discos de **500 MB**:

1. Donem format `ext4` al RAID.
2. Muntem el RAID sobre una carpeta.
3. A la unitat muntada `"Raid5"`, crearem una carpeta i crearem dins un arxiu.
4. Apagarem l'equip per afegir un nou disc de 500 MB.
5. Una vegada afegit el nou disc al VirtualBox, arrenquem la màquina i anem a WEBMIN.
6. Substituirem un disc del RAID pel nou disc afegit anteriorment.
7. Comprovem si s'han restaurat els arxius.