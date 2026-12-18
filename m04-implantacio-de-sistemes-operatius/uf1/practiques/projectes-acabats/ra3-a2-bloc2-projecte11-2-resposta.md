# Projecte 11.2 - Administració de discos amb LVM

**Objectiu**

L'objectiu principal d'aquesta activitat és posar en pràctica tots els conceptes relatius a l'administració de discos de diferents sistemes operatius.

**Requeriments**

- VirtualBox
- 1 MV Ubuntu 26.04.1
- 1 MV Windows 10

## Part 1. Administració de discos Linux

1. Mostra la llista de dispositius del sistema. Quina comanda has fet servir? Quins disc/particions hi ha? Per a què serveix cada una? (la tasca s'ha de fer des d'un terminal).

S'ha reaprofitat la MV de l'activitat anterior per continuar amb aquesta. Per això s'ha fet servir la comanda "_lsblk_" per veure els diferents disc i les seves particions. En la imatge podem veure:

- loop: Són dispositius muntats en /snap/ per a paquests d'Ubuntu.
- sda: és el disc principal on està instal·lat el SO d'Ubuntu.
- sdb: primer disc addicional afegit posteriorment.
- sdc: segon disc addicional afegit posteriorment.
- sr0: unitat òptica muntada per a les GuestAddition.

També es poden fer servir altres comandes per veure diferents aspectes sobre els discos com "_lsblk -f_" o "_sudo fdisk -l_".

![ra3-a2-bloc2-349-projecte11-2](./img/ra3-a2-bloc2-349-projecte11-2.png)

2. Instal·la l'aplicació "_gparted_" de forma gràfica.

Per fer-ho de forma gràfica Ens hem de dirigir al "_centro de aplicaciones_" que tenim al menú de l'esquerra i buscar-la per instal·lar-la.

![ra3-a2-bloc2-350-projecte11-2](./img/ra3-a2-bloc2-350-projecte11-2.png)

3. Obre l'aplicació "_gparted_" i comprova les particions i informació que aquesta proporciona. Coincideix amb la informació que has tret de la tasca?

L'aplicació et mostra només el disc seleccionat però en el desplegable apareixen els tres discos durs que ja haviem creat amb anterioritat (el principal, més els dos addicionals). La resta, no els gestiona. Coincideix la informació que s'ha vist fins ara.

![ra3-a2-bloc2-351-projecte11-2](./img/ra3-a2-bloc2-351-projecte11-2.png)

4. Crea un nou disc a la màquina virtual (al virtual box). Aquest nou disc s'ha d'anomenar "_AddicionalUbuntu_" i ha de tenir una mida de 1GB. Per fer aquesta tasca s'ha d'aturar el sistema linux.

Apaguem la MV per tal de dirigir-nos a l'apartat d'emmagatzematge de la configuració, i en aquesta agreguem un nou disc d'1GB amb el nom especificat. Un cop creat i seleccionat, tornem a l'aplicació per veure ens apareix (sense assignar).

![ra3-a2-bloc2-352-projecte11-2](./img/ra3-a2-bloc2-352-projecte11-2.png)

![ra3-a2-bloc2-353-projecte11-2](./img/ra3-a2-bloc2-353-projecte11-2.png)

5. Torna a iniciar el sistema linux i mostra la llista dels dispositius. Quina informació hi ha ara? (la tasca s'ha de fer des d'un terminal).

Apareixen els mateixos dispositius que hi havia abans, amb la nova incorporació del disc dur 3 ("_sdd_" o "_AddicionalUbuntu_")

![ra3-a2-bloc2-354-projecte11-2](./img/ra3-a2-bloc2-354-projecte11-2.png)

6. Divideix el nou disc en dues particions (la tasca s'ha de fer des d'un terminal).

Es fan servir les comandes que ja hem aprés especificant que només el volem al 50% cada una:

- sudo parted /dev/sdd --script mklabel gpt
- sudo parted /dev/sdd --script mkpart primary 1MiB 50%
- sudo parted /dev/sdd --script mkpart primary 50% 100%
- lsblk (per comprovar si s'ha fet bé)

![ra3-a2-bloc2-355-projecte11-2](./img/ra3-a2-bloc2-355-projecte11-2.png)

7. Formata les dues particions del nou disc. Una d'elles ha de tenir format "_FAT32_" i l'altre "_NTFS_" (la tasca s'ha de fer des d'un terminal).

S'ha extret la informació d'aquesta [pàgina web](https://phoenixnap.com/kb/linux-format-disk) per tal de poder-ho fer. Ja tenim instal·lat tant "_mkfs_" com "_ntfs-3g_". Per tant, es fan servir les comandes:

- sudo mkfs -t vfat /dev/sdd1
- sudo mkfs -t ntfs /dev/sdd2
- lsblk -f

![ra3-a2-bloc2-356-projecte11-2](./img/ra3-a2-bloc2-356-projecte11-2.png)

![ra3-a2-bloc2-357-projecte11-2](./img/ra3-a2-bloc2-357-projecte11-2.png)

S'han formatejat bé però una d'elles és _FAT16_ i no _32_. Llegint per la web d'abans sembla ser que en particions petites per defecte es fa servir el _16_. Per això s'ha d'afegir una nova comanda per tal d'obligar a fer-ho en _FAT32_.

- sudo mkfs.vfat -F 32 /dev/sdd1
- lsblk -f

![ra3-a2-bloc2-358-projecte11-2](./img/ra3-a2-bloc2-358-projecte11-2.png)

8. Munta les dues particions. Abans de fer-ho, crea dos directoris "disk1" i "disk2", que serviran per muntar-les (la tasca s'ha de fer des d'un terminal).

Amb una única comanda creem els dos directoris dins de "_/mnt/_". Posteriorment, es monten les dues particions respectivament dins de cada directori. Finalment, es comprova:

- sudo mkdir -p /mnt/disk1 /mnt/disk2
- sudo mount /dev/sdd1 /mnt/disk1
- sudo mount /dev/sdd2 /mnt/disk2
- lsblk -f

![ra3-a2-bloc2-359-projecte11-2](./img/ra3-a2-bloc2-359-projecte11-2.png)

9. Reinicia el sistema linux, les particions anteriors estan muntades? Torna-les a muntar per a què estiguin accessibles des de l'inici del sistema; veure fitxer "_blkid /dev/sdd1 /dev/sdd2_" (la tasca s'ha de fer des d'un terminal).

Si es fa de la manera en que ja ho hem fet, les particions anteriors no continuen montades després del reinici del sistema. Seguim les comandes anteriors per montar altre cop els dos discos i al comprovar-les amb "_lsblk -f_" ens anotem el UUID (Universally Unique Identifier). I per tal de poder-ho fer des de la terminal, s'ha d'agefir al fitxer "_/etc/fstab_" aquestes comandes amb _nano_:

- UUID=15A1-EFD4 /mnt/disk1 vfat defaults,nofail 0 2
- UUID=74B6C1DD23213AEC /mnt/disk2 ntfs defaults,nofail 0 2

![ra3-a2-bloc2-360-projecte11-2](./img/ra3-a2-bloc2-360-projecte11-2.png)

Un cop afegit els canvis, s'han d'actualitzar amb:

- systemctl daemon-reload
- lsblk -f

I reiniciem per comprovar que efectivament ara el SO té l'ordre de muntar les particions al iniciar sessió.

![ra3-a2-bloc2-361-projecte11-2](./img/ra3-a2-bloc2-361-projecte11-2.png)

10. Canvia l'etiqueta o label de les dues noves particions ("_particio1_" i "_particio2_"). Reinicia el sistema i comprova que s'han canviat les etiquetes (la tasca s'ha de fer des d'un terminal).

Per poder afegir una etiqueta al disk1 s'ha d'escriure: "_sudo fatlabel /dev/sdd1 particio1_". Per poder-ho fer al disk2, et demana la terminal desmuntar primer amb "_sudo umount /dev/sdd2
_" i després assignar nom amb "_sudo ntfslabel /dev/sdd2 particio2_", per després tornar a muntar amb "_sudo mount /dev/sdd2
_".

![ra3-a2-bloc2-362-projecte11-2](./img/ra3-a2-bloc2-362-projecte11-2.png)

## Part 2. Particions

1. En una màquina virtual, amb un primer disc que arrenqui en Linux, crea un segon disc buit de 15 GB i fes el següent:

Tal com s'ha fet anteriorment, es tanca la MV per crear una nou disc dur, el qual l'hem anomenat "_particio15gb_". Un cop fet, tornem a engegar la MV.

![ra3-a2-bloc2-363-projecte11-2](./img/ra3-a2-bloc2-363-projecte11-2.png)

a) Amb l'aplicació **gparted** crea-hi les següents particions:

- Primera partició primària de 1GB, amb fat32.
- Segona partició primària de 2GB, amb ext3.
- Tercera partició primària de 3GB, amb ntfs.
- Quarta partició primària de 4GB, amb ext4.
- Cinquena partició primària de 5GB, amb ntfs.

Així ens apareix només entrar:
![ra3-a2-bloc2-364-projecte11-2](./img/ra3-a2-bloc2-364-projecte11-2.png)

Per poder començar, la pròpia aplicació et demana anar a "_Dispositivo --> Crear tabla de particiones..._". Llavors sí que et deixa crear les següents. I així amb les particions fetes:

- Les tres primeres són primàries.
- La cuarta i cinquena són exteneded (particions lògiques).

![ra3-a2-bloc2-365-projecte11-2](./img/ra3-a2-bloc2-365-projecte11-2.png)

Per treure la senyal d'advertència el propi programa et recomana descarregar "_dosfstools_" i "_mtools_".
![ra3-a2-bloc2-366-projecte11-2](./img/ra3-a2-bloc2-366-projecte11-2.png)

b) Què li ha passat a la cinquena partició?

La cinquena partició no s'ha pogut efectuar com a primària, ja que la màxima capacitat per a particions primàries són tres (més una extra; estesa s'anomena).

![ra3-a2-bloc2-367-projecte11-2](./img/ra3-a2-bloc2-367-projecte11-2.png)

c) Esborra les particions que calgui per a poder-ne crear una d'estesa.

S'han hagut de borrar la quarta per tal de fer una extended i ficar dintre la quarta i la cinquena com a lògiques.

d) Crea, dins la partició estesa, com a particions lògiques les que hagis hagut d'esborrar com a primàries.

Dins de la partició estesa s'han creat les particions lògiques corresponents i s'han aplicat els canvis a GParted.

![ra3-a2-bloc2-368-projecte11-2](./img/ra3-a2-bloc2-368-projecte11-2.png)

2. Afegeix a la màquina un tercer disc buit de 20GB i fes el següent:

a) Amb l'aplicació **gparted** crea-hi les següents particions:

- Primera partició primària de 3GB, amb ntfs.
- Segona partició primària de 4GB, amb ntfs.
- Tercera partició primària de 5GB, amb ext4.
- Quarta partició estesa de la resta del disc i dintre ocupant tota ella: una partició logica, amb ntfs.

> Aquesta partició estesa es pot fer?

Tal com s'ha fet en l'apartat anterior, s'aàga la MV i es crea un disc dur de 20GB, al que hem anomenat "_particio20gb_" (el sistema el detecta com a "_sdf_").

![ra3-a2-bloc2-369-projecte11-2](./img/ra3-a2-bloc2-369-projecte11-2.png)

Es crea la taula de particions i llavors es fan les primàries i la extended, per posteriorment aplicar-les.

![ra3-a2-bloc2-370-projecte11-2](./img/ra3-a2-bloc2-370-projecte11-2.png)

Aquesta partició estesa es pot fer perquè es creen les tres primàries màximes que permet el programa i encara hi ha espai per fer la estesa.

![ra3-a2-bloc2-371-projecte11-2](./img/ra3-a2-bloc2-371-projecte11-2.png)

3. _Checking_ de _Filesystems_

a) Quina comanda podem fer servir en Windows quan un filesystem es corromp? I en Linux?

La informació pertinent s'ha extret d'aquesta [pàgina web](https://man7.org/linux/man-pages/man8/fsck.8.html) en Linux i d'aquesta [pàgina web](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk?tabs=hdd%2Cevent-viewer) en Windows.

La comandes pertinents són, per exemple, "_fsck /dev/sdf1_" i "_chkdsk D: /f_".

b) Què passa si els filesystems afectats són de boot?

S'ha d'evitar fer reparacions en calent per tal de no comprometre les dades. Per tant, aquestes comandes, salvaguarden la integritat de les dades.

c) Comprova-ho: espatlla _filesystems_ d'una màquina virtual i repara'ls.

Per tal de poder-ho fer, primer ens hem d'assegurar de desmuntar la partició per assegurar les dades, fent sercir "_sudo umount /dev/sde6
_", ja que presenta l'extensió ext4. A continuació s'ha d'espatllar el disc seleccionat amb "_sudo dd if=/dev/zero of=/dev/sde6 bs=1024 count=4_". Al intentar muntar o fer servir el "_sudo fsck -n /dev/sde6_" apareixeran molts errors conforme no és correcta.

![ra3-a2-bloc2-372-projecte11-2](./img/ra3-a2-bloc2-372-projecte11-2.png)

Per tal d'arreglar el sistema de fitxers espatllat, s'ha de fer servir la comanda "_sudo fsck -y /dev/sde6_" perquè localitzi una còpia de seguretat i reconstrueixi tot el sistema. Per comprovar si ha funcionat, es tornar a muntar la partició amb "_sudo mount /dev/sde6 /mnt/disk1_".

![ra3-a2-bloc2-373-projecte11-2](./img/ra3-a2-bloc2-373-projecte11-2.png)

4. Defragmentació

La informació s'ha extre de [Windows](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/defragment-optimize-your-data-drives-in-windows) com de [Linux](https://askubuntu.com/questions/221079/how-to-defrag-an-ext4-filesystem) en aquestes pàgines web.

a) Experimenta la defragmentació en un entorn Windows. De quines eines disposes?

La comanda "_defrag_" permet la desfragmentació des de la terminal. En canvi, la comanda "_dfrgui.exe_" quan escrivimt al buscador amb "Win + R" obre una finestra d'optimització amb la llista de volums i el seu tipus.

b) Cal defragmentar en un entorn Linux? Explica per què i en cas positiu cerca una eina que ho permeti fer.

En sistemes Linux, en canvi no sol ser habitual la desfragmentació, ja que optimitza millor els espais que Windows gràcies als fitxers "ext4". Però existeixen casos concrets en la que es pot fer servir "_e4defrag_" (per ext4) o "_xfs_fsr_" (per xfs_fsr).

## Part 3. Sistemes RAID

La pràctica consisteix a realitzar amb la MV la configuració RAID, d'un disc de dades. Cal tenir la MV configurada amb els discos necessàris:

- Per fer un RAID-1 (volum distribuït) cal un disc extra al de dades. Tindrem un total de 3 per a fer el canvi d'un defectuós.
- En canvi, per fer un RAID-5 farà falta un mínim de tres discos. Tindrem llavors 4 per a fer el canvi d'un defectuós.

> Nota: Per simplificar es crearan els discos de 500MB.

### Apartat A. Sistema RAID en Windows

En versions de Windows 10 no orientades a servidors, el Gestor de discos permet crear volums dinàmics simples, distribuïts i seccionats (un volum seccionat reparteix dades entre discos tipus RAID 0, mentre que RAID 1 és en mirall i no s'ofereix des d'aquesta eina en edicions d'escriptori estàndard):

1. Accedir a: _Panel de control -> Sistema y Seguridad -> Herramientas administrativas_.
2. Seleccionar: _Administración de equipos_.
3. Seleccionar en l'apartat esquerra: _Administración de discos_.
4. Per a crear un volum seccionat a partir de discos amb espai lliure, fem clic amb el botó dret sobre un espai sense assignar. En el menú desplegable, seleccionem _Nuevo volumen seccionado..._ i ens apareixerà l'assistent. Fem clic a _Siguiente_.
5. Seleccionem els discos que volem fer servir per a generar el volum seccionat. Els discos seleccionats guarden de forma repartida els fitxers i directoris que col·loquem en el nou volum seccionat.

> Important: Es pot passar d'un disc bàsic a un de dinàmic sense perdre informació, però no al revés (per tornar a bàsic cal eliminar els volums dinàmics). Quan un disc es converteix en dinàmic, només podrà arrencar el SO que està actiu en el moment de la conversió.

La informació sobre les RAID s'ha extreta d'aquesta [pàgina web](https://ai-es.ugreen.com/blogs/knowledge/tipos-raid-diferencias). Per fer un resum d'elles seria:

- RAID 0 (Rendiment pur): Distribueix les dades entre els discos per treballar en paral·lel. Requereix un mínim de 2 discos, ofereix el 100% de la capacitat útil i no té tolerància a fallades (si falla un disc, es perd tot). És ideal per a dades temporals o fitxers de treball que necessitin màxima velocitat i es puguin recuperar d'un altre lloc.
- RAID 1 (Mirall): Duplica exactament les mateixes dades en dos discos. Requereix un mínim de 2 discos, aprofita el 50% de la capacitat total i tolera la fallada d'1 disc. És habitual en NAS de 2 badies quan prioritzes la redundància per sobre de l'espai disponible.
- RAID 5 (Equilibri): Reparteix les dades i la informació de paritat entre tots els discos. Requereix un mínim de 3 discos, ofereix una capacitat útil equivalent a tots els discos menys un i tolera la fallada d'1 disc. Encaixa bé en NAS de 3 o més badies que busquen un equilibri entre espai, rendiment i protecció.
- RAID 6 (Doble paritat): Funciona com el RAID 5 però utilitza doble paritat per a més protecció. Requereix un mínim de 4 discos, ofereix una capacitat útil equivalent a tots els discos menys dos i tolera la fallada de 2 discos. Resulta útil en NAS amb diverses badies quan prioritzes la tolerància a fallades per sobre de l'espai útil o la velocitat d'escriptura.
- RAID 10 (Rendiment i redundància): Combina RAID 1 i RAID 0 organitzant els discos en parelles en mirall i distribuint-hi les dades. Requereix un mínim de 4 discos (sempre en nombre parell), ofereix el 50% de la capacitat total i tolera la fallada d'1 disc per cada parella en mirall (si fallen els dos d'una mateixa parella, es perd el conjunt). És adequat per a càrregues exigents com màquines virtuals o bases de dades.

> Nota: Cap RAID substitueix una còpia de seguretat independent per protegir les dades davant d'esborrats accidentals, ransomware o avaries generals del NAS.

Ens dirigim llavors al emmagatzematge de configuració de la MV de Windows i li afegim els discos durs de 500MB. Quan seguim tots els passos per arribar a la configuració dels discos, en detectar-los per primera vegada ens pregunta directament si els volem agregar. Acceptem, fem clic dret sobre un d'ells i seleccionem que volem un nou volum seccionat. Dintre la configuració agreguem tots els discos que teniem creats, i un cop fet, ens apareix en el menú.

![ra3-a2-bloc2-374-projecte11-2](./img/ra3-a2-bloc2-374-projecte11-2.png)

![ra3-a2-bloc2-375-projecte11-2](./img/ra3-a2-bloc2-375-projecte11-2.png)

![ra3-a2-bloc2-376-projecte11-2](./img/ra3-a2-bloc2-376-projecte11-2.png)

![ra3-a2-bloc2-377-projecte11-2](./img/ra3-a2-bloc2-377-projecte11-2.png)

![ra3-a2-bloc2-378-projecte11-2](./img/ra3-a2-bloc2-378-projecte11-2.png)

### Apartat B. Sistema RAID en LINUX

Per a fer un RAID5 en Linux (Ubuntu) es pot fer amb la línia de comandes, però també en entorn gràfic si és la versió Desktop. Primer de tot instal·lem uns paquests necessaris per insta·lar "WEBMIN" que serà la nostra aplicació per gestionar el RAID, seguint les següents comandes:

- sudo apt update
- sudo apt install mdadm
- sudo apt install python3 apt-show-versions libapt-pkg-perl libauthen-pam-perl libio-pty-perl libnet-ssleay-perl
- apt install curl
- cd /tmp && curl -L -O https://www.webmin.com/download/deb/webmin-current.deb
- sudo dpkg -i webmin-current.deb

Una vegada fet això podrem iniciar "WEBMIN" des del navegador amb "_http://localhost:10000_" i posant "_root_" com a usuari i contrasenya.

Farem una RAID5 amb tres discos de 500MB.

1. Donem format Ext4 al RAID.
2. Montem el RAID sobre una carpeta.
3. A la unitat muntada "Raid5" crearem una carpeta i crearem dins un arxiu.
4. Apagarem l'equip per afegir un nou disc de 500MB.
5. Una vegada afegit el nou disc al VirtualBox, arrenquem la MV i anem a "WEBMIN".
6. Substituirem un disc del RAID pel nou disc afegit anteriorment.
7. Comprovarem si s'han restaurat els arxius.

Seguim les instruccions i afegim tres nous discos durs amb 500MB de capacitat amb el nom de "_RL_". Entrem a la MV i comprovem les següents instal·lacions:

- python3: ja està instal·lada.
- mdadm: amb la comanda "_sudo apt install mdadm_".
- curl: amb la comanda "_sudo apt install curl_".
- [webmin](<(https://webmin.com/download/)>): amb la comanda "_sudo curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh_"
- webmin: seguida de la comanda "_sudo sh webmin-setup-repo.sh_"
- webmin: seguida de la comanda "_sudo apt-get install --install-recommends webmin usermin_"

Es pot entrar (després de varios intents) amb el nom d'usuari i la contrasenya d'aquest usuari.

![ra3-a2-bloc2-379-projecte11-2](./img/ra3-a2-bloc2-379-projecte11-2.png)

![ra3-a2-bloc2-380-projecte11-2](./img/ra3-a2-bloc2-380-projecte11-2.png)

![ra3-a2-bloc2-381-projecte11-2](./img/ra3-a2-bloc2-381-projecte11-2.png)

Una vegada estem dintre hem de buscar en el lateral esquerra l'apartat de "Hardaware" i en el seu desplegable "Linux RAID". Si per algun motiu no apareix més abaix hi ha l'opció de "Refresh Modules". Apreta i torna a "Hardaware o UN-used Modules". Seleccionem RAID5 i apretem l'opció de "Create RAID device of level". Dintre de la nova pestanya s'han de seleccionar les tres unitats que hem creat i finalitzar el procés. És llavors quan apareixerà la creacio

![ra3-a2-bloc2-382-projecte11-2](./img/ra3-a2-bloc2-382-projecte11-2.png)

![ra3-a2-bloc2-383-projecte11-2](./img/ra3-a2-bloc2-383-projecte11-2.png)

![ra3-a2-bloc2-384-projecte11-2](./img/ra3-a2-bloc2-384-projecte11-2.png)

Un cop confirmat la seva creació, es podrà accedir a la mateixa amb un clic. Només faltarà canviar el "filesystem" a ext4. Es pot fer per la terminal o des de la pròpia web. Per no complicar-nos en la web (ja que no sabem com funciona), es farà altre cop des de la terminal amb "_sudo mkfs.ext4 /dev/md0_". Es crea el directori amb "_sudo mkdir -p /mnt/raid5_". I es monta amb "_sudo mount /dev/md0 /mnt/raid5_" Es comprova finalment amb "_lsblk_" com efectivament s'ha montat en "/mnt/raid5".

![ra3-a2-bloc2-385-projecte11-2](./img/ra3-a2-bloc2-385-projecte11-2.png)

![ra3-a2-bloc2-386-projecte11-2](./img/ra3-a2-bloc2-386-projecte11-2.png)

![ra3-a2-bloc2-387-projecte11-2](./img/ra3-a2-bloc2-387-projecte11-2.png)

Ens ha sortit bé fer en una única comanda:

- La creació del directori amb "sudo mkdir -p /mnt/raid5/carpeta_prueba",
- Escriure una sortida de text amb "echo "primera vegada fent raid5"" i,
- Enviar amb tee al nou arxiu "prueba.txt" amb "| sudo tee /mnt/raid5/carpeta_prueba/prueba.txt".

Apaguem la MV per tal de crear un nou disc dur amb el nom de "R4-subs". Guardem els canvis i tornem a entrar per comprovar amb quin nom apareix ("_sdj_")

![ra3-a2-bloc2-388-projecte11-2](./img/ra3-a2-bloc2-388-projecte11-2.png)

Ens dirigim altre cop a la web de webmin al localhost. Ens dirigim a "_Hardware -> Linux RAID -> Device name -> /dev/md0_" i ens apareixerà el menú de la següent imatge. Aquí caldrà fer: agregar, en el nostre cas, el "disc dur J" com a partició i esborrar (al ser una pràctica es pot agafar qualsevol dels tres que ja tenim) una de les que ja tenim, en aquest cas la H. Degut al reinici ens venen desmuntats, si no fos així primer seria recomanable desmontar-los per evitar errors.

![ra3-a2-bloc2-389-projecte11-2](./img/ra3-a2-bloc2-389-projecte11-2.png)

Aquí es com queda pas a pas:

![ra3-a2-bloc2-390-projecte11-2](./img/ra3-a2-bloc2-390-projecte11-2.png)

![ra3-a2-bloc2-391-projecte11-2](./img/ra3-a2-bloc2-391-projecte11-2.png)

![ra3-a2-bloc2-392-projecte11-2](./img/ra3-a2-bloc2-392-projecte11-2.png)

Faltarà muntar i comprovar que efectivament l'arxiu que hem creat abans encara es conserva amb ls i cat (el primer dona error perquè es va crear, per error, amb un "." final i no em vaig adonar).

![ra3-a2-bloc2-393-projecte11-2](./img/ra3-a2-bloc2-393-projecte11-2.png)
