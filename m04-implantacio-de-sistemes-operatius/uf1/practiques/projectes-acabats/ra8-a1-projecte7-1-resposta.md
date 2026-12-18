# Projecte 7.1 – Instal·lacions desateses i personalitzades
#### **Objectiu**

L'objectiu principal d'aquesta pràctica és estudiar tot allò que està relacionat amb les instal·lacions desateses i personalitzades de diferents sistemes. 

#### **Requisits**
- VirtualBox
- MV Windows 10
- NTLite

#### **Passos a seguir**
Per fer-ho s'han de seguir els següents passos:
Es crearà una imatge ISO personalitzada a partir de l'ISO que ja tenim de Windows 10.

1. Hem d’extreure tots els arxius de l'ISO amb WinRAR.
2. Obrim NTLite i afegim una nova carpeta que serà la que acabem d’extreure.
3. Farem doble clic sobre l’edició de Windows 10 que volem crear i esperem una bona estona mentre es carrega.
4. Personalització:
  - COMPONENTS:
    - Només instal·larem l’idioma ESPAÑOL i/o CATALÀ
    - Desactivarem el suport de Windows 10 per a TABLET PC
  - CARACTERÍSTIQUES:
    - No instal·larem el REPRODUCTOR DE WINDOWS MEDIA
    - No Instal·larem WINDOWS POWERSHELL
  - SERVEIS:
    - Desactivarem el Servei de Telefonia
    - Deixarem automàtic els serveis d’escriptori remot
  - EQUIP LOCAL
    - Desactivem WINDOWS DEFENDER
    - Buscarem ACTUALITZACIONS MANUALMENT (Windows Update)
    - Els usuaris no podran iniciar sessió amb comptes MICROSOFT
    - Desactivem ONEDRIVE de Microsoft
  - USUARI
    - Quan l’usuari obri sessió apareixeran per defecte a l’escriptori les icones de:
      - MI EQUIPO - PANEL DE CONTROL - XARXA
		  - La paperera de reciclatge no ha d’aparèixer.
    - Desactivarem antigament CORTANA, actualment Copilot.
  - ACTUALITZACIONS
    - Afegiu un paquet d’idioma per a Windows 10
  - DESATESA
    - Omple totes les opcions necessàries perquè quan s’instal·li Windows sigui de forma desatesa sense demanar dades.
    - Afegeix un compte d’usuari local.

5. Per últim crearem una nova màquina virtual Windows 10 amb l'ISO que acabem de generar i comprovarem les característiques implementades en configurar l'ISO.

#### Preparacions prèvies
Abans d'entrar en matèria s'han fet tres coses: clonar, enllaçar carpetes i descarregar NTLite. La primera és clonar a partir de la màquina virtual de Windows 10 Base que ja tenim; l'hem anomenada Windows10 RA8. La segona és connectar un directori de l'ordinador host amb el convidat, abans d'obrir la nova màquina, per poder traslladar l'ISO de Windows 10 normal que necessitarem posteriorment (i que ja tenim). S'agafa la ruta absoluta d'on tenim l'ISO i l'adjuntem al lloc indicat a la imatge; la configuració de les carpetes compartides de la màquina virtual que farem servir. S'ha d'aclarar que es pot fer de les dues maneres: descarregar-la directament en la màquina virtual o traspassar-la, tal com s'ha fet en aquesta pràctica.

![ra8-a1-145-projecte7-1](./img/ra8-a1-145-projecte7-1.png)

Iniciem la màquina virtual i un cop dintre, anem a la part superior de la màquina virtual, a _"dispositius"_ i en _"carpetes compartides"_ seleccionem amb quin directori enllaçar el directori del _host_. D'aquesta manera podem, ara sí, adquirir l'ISO per no haver-la de descarregar un altre cop en la nova màquina virtual.

![ra8-a1-146-projecte7-1](./img/ra8-a1-146-projecte7-1.png)

Per últim descarregarem de la pàgina web oficial l'[enllaç directa](http://downloads.ntlite.com/files/NTLite_setup_x64.exe) que ens han proporcionat, el programa NTLite per poder personalitzar directament la ISO que farem servir. Un cop descarregada (no s'han fet captures de pantalla) s'han seguit les especificacions predeterminades on cada punt equival a una pantalla:
- Acceptar llicència
- Acceptar la ubicació "C:\Program Files\NTLite
- Crear un accés directe en el escritorio (ja que volem treballar amb ell)
- Finalitzar

#### **Recordatori**
Apaguem un moment la màquina virtual perquè ens hem oblidat d'una cosa important. Se li ha de canviar la mida del disc per prevenir quedar-nos sense espai posteriorment a l'hora de muntar la nova ISO. En les imatges es poden veure els passos seguits.

![ra8-a1-147-projecte7-1](./img/ra8-a1-147-projecte7-1.png)

![ra8-a1-148-projecte7-1](./img/ra8-a1-148-projecte7-1.png)


Ara que ja ho tenim enllestit, podem començar la pràctica com a tal.

## NTLite
Obrim el programa NTLite. Li agreguem (_"Add File"_) l'ISO de Windows 10 que ja tenim preparada. Escollim quina de totes les opcions de Windows disponibles que tenim hem de triar. Com que estem en un ambient acadèmic s'ha escollit el "Windows 10 Pro N". En la imatge apareix triat el Windows 10 Pro de quan es va fer l'activitat per primera vegada. Quan es va intentar accedir per segona vegada (tot i haver fet instantàneas) no s'obria el programa. Així que es va haver de fer tot per segona vegada. Aquesta és la raó per la qual quan arribem a la creació de l'ISO apareixerà el Windows 10 Pro N. L'avantatge de tornar-ho a fer ha estat que ja teníem les captures de pantalla fetes i ha sigut molt més ràpid trobar les especificacions necessàries, que no pas la primera vegada.

Un cop triat el Windows apareix un missatge que diu: _"Creates a new copy of a reference image..."_, això indica que crearà una còpia en el subdirectori de NTLite per poder treballar en ella. En aquest punt s'obren ja tots els arxius que (aparentment) es poden modificar. Posteriorment es veurà que hi ha opcions que estan limitades.
<br>

![ra8-a1-149-projecte7-1](./img/ra8-a1-149-projecte7-1.png)


## Especificacions a modificar
La primera vegada que es fa servir aquest programa dona la sensació d'anar molt perdut, ja que no ets conscient d'on buscar allò que es necessita trobar. Ara bé, tens les "facilitats" d'un buscador pràcticament a cada apartat diferent que et facilita la troballa (si saps com es diu l'especificació que es busca). Tot i que s'han anat trobant en l'ordre que ens indica l'exercici, es desenvolupen a continuació segons els diferents apartats per tenir un ordre més lògic de les diferents especificacions. 

#### Features
A Features trobarem les següents especificacions de la llista que tenim per fer:

##### Idioma
En l'opció de _"Features On Demand"_ l'espanyol ja ens ve per defecte seleccionat, per aquesta raó també s'activa l'opció del català. 

![ra8-a1-150-projecte7-1](./img/ra8-a1-150-projecte7-1.png)

Més endavant ens salta un missatge de què no podem afegir el català, per aquesta raó s'acaba desactivant i deixant només per defecte l'espanyol.

![ra8-a1-151-projecte7-1](./img/ra8-a1-151-projecte7-1.png)

##### Windows Media Player
En l'opció de _"Features On Demand"_ ve per defecte activada aquesta opció, així que s'ha de desactivar.

![ra8-a1-152-projecte7-1](./img/ra8-a1-152-projecte7-1.png)

##### Power Shell
En l'opció de _"Features On Demand"_ aquesta opció ve activada per defecte, així que s'ha de desactivar. Com que també apareix en _"Optional Features"_ la desactivem.

![ra8-a1-153-projecte7-1](./img/ra8-a1-153-projecte7-1.png)

![ra8-a1-154-projecte7-1](./img/ra8-a1-154-projecte7-1.png)

#### Components
A Components trobarem les següents especificacions de la llista que tenim per fer:

##### Tablet PC
A l'opció de _"Hardware support"_ desactivarem (i això ens permet) la tablet PC.

![ra8-a1-155-projecte7-1](./img/ra8-a1-155-projecte7-1.png)

#### Settings - Tweaks
A _Settings_ trobem en _"Tweaks"_ les següents especificacions de la llista que tenim per fer:

##### Escriptori
Desactivem totes les opcions relacionades amb Copilot. També activem (_"Control Panel"_, _"Network"_ i _"This PC"_) i desactivem ("Recycle Bin") que volem determinar en l'escriptori.

![ra8-a1-156-projecte7-1](./img/ra8-a1-156-projecte7-1.png)

##### Compte Microsoft
En _"Sign-in"_ trobem l'opció de "Microsoft Account". S'ha de triar l'última opció que denega directament als usuaris la creació i l'inici de sessió de comptes microsoft.

![ra8-a1-157-projecte7-1](./img/ra8-a1-157-projecte7-1.png)

##### OneDrive
En "System" és on trobem l'opció de OneDrive i la desactivem.

![ra8-a1-158-projecte7-1](./img/ra8-a1-158-projecte7-1.png)

#### Settings - Services
A _Settings_ trobem en _"Services"_ les següents especificacions de la llista que tenim per fer:

##### Telefonia
Desactivem les opcions sobre els serveis de telefonia. 

![ra8-a1-159-projecte7-1](./img/ra8-a1-159-projecte7-1.png)

##### Escriptori remot
Deixem en automàtic la configuració de l'escriptori remot.

![ra8-a1-160-projecte7-1](./img/ra8-a1-160-projecte7-1.png)

##### Windows Defender
Desactivem el servei d'antivirus de Windows 10.

![ra8-a1-161-projecte7-1](./img/ra8-a1-161-projecte7-1.png)

##### Windows update
Les actualitzacions ja venen predeterminades en manual, d'aquesta manera no ha sigut necessari canviar res.

![ra8-a1-162-projecte7-1](./img/ra8-a1-162-projecte7-1.png)

#### Settings - Events
A _Settings_ trobem en _Events_ més opcions sobre OneDrive, per tant, també es desactiven.

![ra8-a1-163-projecte7-1](./img/ra8-a1-163-projecte7-1.png)

# Unattended
Una vegada configurada la futura ISO amb les especificacions ja descrites, s'ha d'anar a l'apartat **unattended** per acabar de modificar les especificacions finals. D'aquesta manera podrem instal·lar Windows de forma desatesa, sense necessitat de cap especificació manual posterior.

Es modifica l'idioma que es farà servir.

![ra8-a1-164-projecte7-1](./img/ra8-a1-164-projecte7-1.png)

S'activen totes les opcions que et permeten fer un "skip". Se li dona un nom per tal de no deixar l'espai en blanc.

![ra8-a1-165-projecte7-1](./img/ra8-a1-165-projecte7-1.png)

Agreguem un usuari local.

![ra8-a1-166-projecte7-1](./img/ra8-a1-166-projecte7-1.png)

Un cop feta les especificacions generals, s'han d'aplicar (_"Apply"_) els canvis seleccionats i se'ns obrirà una nova pantalla.

![ra8-a1-167-projecte7-1](./img/ra8-a1-167-projecte7-1.png)

Afegim el directori on el volem descarregar a la part inferior. En canvi, en la part superior ens indica una sèrie d'avisos. En el primer intent ha aparegut l'avís del llenguatge (recordem que no s'ha pogut fer). En el segon intent ja no. Així que s'han esborrat els altres dos que no ens influeixen per poder procedir a la creació de l'ISO.

![ra8-a1-168-projecte7-1](./img/ra8-a1-168-projecte7-1.png)

Abans de començar ens demanarà desactivar temporalment l'antivirus perquè no ens salti durant la creació. Així que es desactiva i es comença. Amb l'espai assignat anteriorment i sense presses, en algun moment finalitzarà el procés. Depenent de les especificacions de l'ordinador host trigarà més o menys.

![ra8-a1-169-projecte7-1](./img/ra8-a1-169-projecte7-1.png)

# Comprovacions

#### Creació de la màquina virtual
Una vegada que tenim l'ISO construïda, a través del directori entre el _host_ i el convidat que ja havíem preparat i fet servir prèviament, el traslladem per tenir-lo guardat en el mateix directori "/VirtualMachinesM1/iso/" on teniem les altres. Així ho tenim tot ben organitzat.

Un cop fet, obrim una nova màquina virtual seleccionant l'ISO que hem creat per comprovar que efectivament, tot el que hem preparat funciona tal com ho tenim previst. I procedim a la instal·lació.

![ra8-a1-170-projecte7-1](./img/ra8-a1-170-projecte7-1.png)

Tal com es pot veure en les següents imatges, la pròpia instal·lació efectivament es fa de manera desatesa (_"unattended"_) i només s'ha de acceptar els termes i l'espai de disc que es vol. A partir d'aquí fa la instal·lació i arribar fins a la sessió d'usuari on posem la contrasenya que hem creat durant el procés anterior.


![ra8-a1-171-projecte7-1](./img/ra8-a1-171-projecte7-1.png)
![ra8-a1-172-projecte7-1](./img/ra8-a1-172-projecte7-1.png)
![ra8-a1-173-projecte7-1](./img/ra8-a1-173-projecte7-1.png)
![ra8-a1-174-projecte7-1](./img/ra8-a1-174-projecte7-1.png)
![ra8-a1-175-projecte7-1](./img/ra8-a1-175-projecte7-1.png)
![ra8-a1-176-projecte7-1](./img/ra8-a1-176-projecte7-1.png)



#### Comprovacions internes
Al investigar tots els canvis ens hem adonat de que no totes les especificacions han sortit tal com esperavem. Aquestes s'han classificat en les que han sortit bé a la primera i les que no.

#### Les que hem fet bé
Només entrar com a usuari podem veure que efectivament, en l'escriptori ens apareixen (i no) aquelles que vam seleccionar (i desactivar). En idiomes podem comprovar també que no ens apareixen cap més del que fenia per defecte, l'espanyol.

![ra8-a1-177-projecte7-1](./img/ra8-a1-177-projecte7-1.png)

El programa Windows Media Player no ens apareix com a instal·lada, per tant s'ha desactivat correctament.

![ra8-a1-178-projecte7-1](./img/ra8-a1-178-projecte7-1.png)

A través de "Windos+R" i "services.msc" entrems als serveis per comprobar l'estat de telefonia. Efectivament està deshabilitat. En aquest apartat també s'han intentat comprovar els serveis d'escriptori remot però no s'ha trobat res relacionat amb ells.

![ra8-a1-179-projecte7-1](./img/ra8-a1-179-projecte7-1.png)

Les actualitzacions de "Windows Update" es comprova que efectivament estan en manual ja que li demana al usuari fer-ho ell.

![ra8-a1-180-projecte7-1](./img/ra8-a1-180-projecte7-1.png)

El futur usuari no podrà crear una compte de Microsoft ja que s'ha deshabilitat correctament.

![ra8-a1-181-projecte7-1](./img/ra8-a1-181-projecte7-1.png)

A cortana apareix el símbol dintre les aplicacions de Windows però al accedir el següent missatge: _"Lo sentimos, pero Cortana no está disponible en Español (España) en este momento. Tot i que no hauria d'aparèixer el símbol, donarem per bo el fet de que està desactivada per l'usuari. La IA Copilot està desactivada des d'un inici.

![ra8-a1-182-projecte7-1](./img/ra8-a1-182-projecte7-1.png)

Amb l'aplicació de OneDrive passa el mateix que amb Cortana. El símbol apareix però no executa res. Així que donem per bo que s'ha desactivat correctament.

![ra8-a1-183-projecte7-1](./img/ra8-a1-183-projecte7-1.png)

A través de "Windors + R" i "optionalfeatures" es volia comprobar la part de la tablet però el programa no ens permet accedir com a usuari, ja que ens apareix aquest missatge.

![ra8-a1-184-projecte7-1](./img/ra8-a1-184-projecte7-1.png)

#### Les que no hem fet bé
Aquestes s'hauran de revisar quan es pugui per tal de solucionar les "incidències" al no estructurar bé les especificacions de l'ISO. 

Un cop comprovada la resta ens adonem que només la PowerShell encara està activada. Segurament això significa que només es va desactivar alguna versió antiga i no l'actual. Recordem que tampoc s'ha pogut comprovar els serveis d'escriptori remot.

![ra8-a1-185-projecte7-1](./img/ra8-a1-185-projecte7-1.png)