# Projecte 7.3 – Assistència Remota i gestió d’incidències
#### Objectiu

L'objectiu principal d'aquesta pràctica és conèixer les diferents eines d'assistència remota i de gestió d'incidències disponibles al mercat.

#### Requisits

- VirtualBox
- 1 MV Windows 10
- 2 MV Ubuntu 24

#### Apartat 1: Assistència remota

1. Feu un testeig de les eines d'assistència remota _REMOTE DESKTOP_ de windows i Teamviewer. Fes proves de connexió a altres equips amb les dues eines.
2. Instal·la l'eina de gestió remota _REMMINA_ en Ubuntu. Fes una prova de connexió a altres equips Ubuntu amb el protocol VNC.

#### Apartat 2: Gestió d'incidències (opcional)

Fes una instal·lació i unes proves de l'eina de gestió de tickets _OSTICKET_ per Ubuntu. Feu proves de creació i manipulació de tickets creant usuaris de prova. Aquí teniu els enllaços necessaris:
  - https://osticket.com/download/
  - https://computingforgeeks.com/how-to-install-osticket-on-ubuntu-18-04-bionic-beaver/

#### Presentació
- Informació i explicació dels recursos necessaris per a cada activitat.
- Documentació gràfica de les activitats amb proves.
- Conclusió
- Webgrafia

# Apartat 1: Assistència remota
Fem una clonació total de la nostra màquina virtual base de Windows 10. Els elements que s'han fet servir, indicats per l'exercici, per aquesta pràctica són:
- Programari: VirtualBox (versió 7.2.22_RPMFUSION), escriptori remot natiu de Windows, TeamViewer i Remmina a Ubuntu (utilitzant el protocol RDP per compatibilitat amb Wayland).
- Maquinari virtual: 1 MV amb Windows 10 i 2 MV amb Ubuntu 26.04.
- Configuració de xarxa: totes les màquines s'han configurat amb el mode "adaptador pont" per poder obtenir la IP de la màquina host i poder-se comunicar entre elles.

#### Preparacions "Remote Desktop"
Un cop dintre de la nova, que hem anomenat _"RA8.Act3"_ ens dirigim al buscador principal per escriure i accedir a _configuració_. Dintre del nou apartat ens dirigim a _Sistema_ i posteriorment a _escriptori remot_. Activem l'opció principal i ens demanarà confirmació.

![ra8-a1-211-projecte7-3](./img/ra8-a1-211-projecte7-3.png)

A continuació hem de buscar _"Permitir las conexiones remotas a este equipo"_. Ens apareixerà la pestanya per a programadors, i si ens desplacem cap avall fins que  trobem l'apartat d'_escritorio remoto_. No ens permet aplicar cap canvi inicial, però si li donem a _mostrar configuració_ podem veure com en el nostre cas les opcions de permetre ja ens venen activades per defecte.

![ra8-a1-212-projecte7-3](./img/ra8-a1-212-projecte7-3.png)

Ara ens dirigim a la pestanya del pas previ; escriptori remot, en el sistema, en la configuració, per poder modificar els usuaris que tindran accés remot. Ens dirigim a la seva pròpia configuració i agreguem un usuari. En el moment en què se li dona a l'opció de comprovar noms, hi ha dues possibilitats. La primera, que el sistema no reconegui el nom amb un avís. La segona, que sí el reconegui i llavors el subratlla. I quan s'accepta apareixerà el nom en la pantalla anterior on també s'haurà d'acceptar. Com a petita curiositat, en ser una pràctica no tenim més usuaris, per això el propi admin ja té permisos per fer les connexions remotes i no faria falta agregar cap més.

![ra8-a1-213-projecte7-3](./img/ra8-a1-213-projecte7-3.png)

![ra8-a1-214-projecte7-3](./img/ra8-a1-214-projecte7-3.png)

Ens dirigim al firewall per comprovar que la connexió remota estigui permesa per posteriorment poder fer la connexió. Ens apareix un error "MMC no puede crear el complemento".

![ra8-a1-215-projecte7-3](./img/ra8-a1-215-projecte7-3.png)

Investigant una mica en el panell de control, buscant l'opció del firewall, s'ha trobat que l'opció remota ja està activada en el propi firewall. Per arribar s'ha de seguir aquesta ruta: anar al _panel de control_, després a _sistema y seguridad_, després a _Firewall de Windows Defender_ i per últim a _aplicaciones permitidas_.

![ra8-a1-216-projecte7-3](./img/ra8-a1-216-projecte7-3.png)

Per provar, es mira d'accedir al firewall com a administrador, i tampoc.

![ra8-a1-217-projecte7-3](./img/ra8-a1-217-projecte7-3.png)

Com que res d'això ens ha solucionat el problema, anem a internet a buscar una resposta. Trobem aquesta [pàgina web](https://es.windows.day/?p=71149) i decidim seguir els seus passos a veure si així podem arreglar el MMC (Consola d'Administració de Microsoft).

Després de seguir cada una de les possibles opcions, no s'ha pogut solucionar que ens aparegui el MMC del Firewall, per això s'ha decidit que en aquest punt ja no fan falta les captures de pantalla. Com que anteriorment s'ha comprovat igualment que el Firewall té permès la connexió remota ho deixarem aquí.

#### Comprovacions "Remote Desktop"
Per comprovar si podem fer la connexió correctament, obrim l'_escriptori remot_ i apuntem la IP d'un company per connectar-nos-hi.

![ra8-a1-218-projecte7-3](./img/ra8-a1-218-projecte7-3.png)

Escrivim les credencials, en aquest cas, que el company ha creat (i posteriorment li donem les nostres a ell perquè pugui fer el mateix posteriorment).

![ra8-a1-219-projecte7-3](./img/ra8-a1-219-projecte7-3.png)

Acceptem la connexió perquè sabem a quin ordinador ens estem connectant. 

![ra8-a1-220-projecte7-3](./img/ra8-a1-220-projecte7-3.png)

La connexió s'estableix correctament i entrem a l'ordinador del company. El que personalment desconeixia era que a ell, en establir-se la connexió, se li tanca automàticament la sessió. M'ha semblat curiós perquè efectivament has de confiar al 100% a la persona a qui li dones permisos, ja que et pot estar fent qualsevol cosa sense tu saber-ho. I tan bon punt el company ha entrat altre cop a la seva sessió, automàticament m'ha fet fora de la connexió, posant punt final a la connexió i a aquest apartat. 

![ra8-a1-221-projecte7-3](./img/ra8-a1-221-projecte7-3.png)

#### Preparacions "TeamViewer"
S'ha d'instal·lar el TeamViewer a les dues màquines virtuals. Entrem primer a la de Windows i ens descarreguem l'aplicació de la [pàgina oficial](https://www.teamviewer.com/es/download/windows/).

![ra8-a1-222-projecte7-3](./img/ra8-a1-222-projecte7-3.png)

Sense tancar-ne cap, ara obrim la màquina virtual d'Ubuntu per descarregar l'aplicació, també des de la [pàgina oficial](https://www.teamviewer.com/es/global/support/knowledge-base/teamviewer-remote/download-and-installation/linux/install-teamviewer-classic-on-ubuntu/). S'ha de recordar que en ser Linux s'ha de fer des de la terminal. 

Per poder-ho fer s'ha hagut de canviar la configuració de xarxa de la màquina virtual a _adaptador pont_ per tenir accés a internet a través del host (com ja s'ha vist en pràctiques anteriors), i s'han actualitzat els repositoris i paquets del sistema amb la comanda "sudo apt update && sudo apt upgrade".

Un cop descarregat l'arxiu _.deb_ anem a la terminal i escrivim la següent comanda, especificant el directori on tenim l'arxiu i acceptem la instal·lació:

"sudo apt install ./Descargas/teamviewer_15.83.3_amd64.deb"

![ra8-a1-223-projecte7-3](./img/ra8-a1-222-projecte7-3.png)

#### Comprovacions "TeamViewer"
Com que ja tenim les dues màquines virtuals obertes i amb l'aplicació instal·lada i operativa, només farà falta col·locar l'_ID_ i la contrasenya. No hi havia manera d'establir la connexió. Al final era una ximpleria. Havies de registrar-te (obligatòriament) com a usuari per poder iniciar sessió en una de les dues màquines. Si us hi fixeu veureu com un dels dos TeamViewers està com a usuari i l'altre demana encara obrir sessió. En la que tenim oberta com a usuari, agreguem la ID i la contrasenya del que no per poder-hi accedir.

![ra8-a1-224-projecte7-3](./img/ra8-a1-222-projecte7-3.png)

Connexió establerta.

![ra8-a1-225-projecte7-3](./img/ra8-a1-222-projecte7-3.png)

#### Remmina (VNC)
Aprofitem la màquina virtual ja clonada d'Ubuntu per instal·lar _Remmina_ a través de la terminal. En aquesta [pàgina web](https://ubunlog.com/remmina-remote-desktop-client-instalaciones/) es pot veure la informació bàsica sobre el programa i com fer la instal·lació.

![ra8-a1-226-projecte7-3](./img/ra8-a1-222-projecte7-3.png)

Mentrestant, busquem informació a la web de com s'ha de fer i trobem aquesta [pàgina web](https://ubunlog.com/remmina-remote-desktop-client-instalaciones/): 

_"Virtual Network Computing (VNC) és un protocol que s'utilitza habitualment per compartir un escriptori gràfic a través d'una xarxa. Els usos més populars del VNC inclouen el suport tècnic i compartir la pantalla."_

Pel que he pogut llegir en aquestes pàgines:
- [How to use Remmina](https://vnc.com/how-to-use-remmina/)
- [Conexion escritorio remoto con Remmina](https://www.conlasredes.info/2023/04/conexion-escritorio-remoto-con-remmina.html)
- [Acceso remoto por VNC](https://www.youtube.com/watch?v=YxodO52p94U)

Per poder establir la connexió el sistema ens obliga a canviar de sistema _Wayland_ a _Xorg_. Per no estendre'ns massa en aquest apartat, s'han fet diverses proves fins que s'ha descobert que a partir de la versió 24 ja no es podia canviar; obligatòriament s'ha de fer servir el _Wayland_ per més seguretat ("Therefore, GNOME X11 sessions cannot be installed on Ubuntu 26.04 regardless of Xorg installation"). Si algú té una versió més antiga i ho vol fer, ha de seguir [aquests passos](https://linuxconfig.org/how-to-install-x11-on-ubuntu-26-04). La instal·lació del Xorg triga uns minuts.

És per aquesta raó que en comptes de fer un VNC s'ha fet servir el protocol que ve per defecte amb Remmina: el RDP.

##### Remmina (RDP)
El RDP és el protocol d'escriptori remot que ve per defecte. Abans de poder-ho fer servir és necessari anar a configuració, a sistema i canviar, acceptar i donar permisos als accessos remots. Llavors sí que la connexió es podrà establir.

![ra8-a1-227-projecte7-3](./img/ra8-a1-227-projecte7-3.png)

Entrem a Remmina i premem el "+" per a una nova connexió. En aquesta, després de diverses proves, s'ha descobert que s'han de posar els diferents apartats:
- Servidor: "IP:PORT"
- Nom d'usuari: el nom de la màquina a la qual et vols connectar. En el cas del company era "miquelalex".
- Contrasenya: en el nostre cas li vam posar tots dos "1234".

![ra8-a1-228-projecte7-3](./img/ra8-a1-228-projecte7-3.png)

Quan guardes les especificacions tècniques, es connectarà automàticament si no hi ha cap problema. Et demana acceptar les credencials que es creen per aquesta connexió.

![ra8-a1-229-projecte7-3](./img/ra8-a1-229-projecte7-3.png)

Un cop fet s'establirà la connexió, i a diferència de l'escriptori remot de Windows, tant aquí com a TeamViewer pots veure els dos escriptoris al mateix temps. Inclús el company pot interactuar al mateix temps.

![ra8-a1-230-projecte7-3](./img/ra8-a1-230-projecte7-3.png)

# Apartat 2: Gestió d'incidències (opcional)
No va donar temps a fer-la.

# Conclusions
En aquesta pràctica s'han posat a prova diferents solucions d'assistència remota tant en entorns Windows com Linux, assolint l'objectiu principal de l'activitat (l'apartat 2 amb osTicket no s'ha realitzat en no haver tingut temps suficient en tractar-la com mereix).

L'experiència ha permès comprovar les diferències clau entre les eines natives i les aplicacions externes:
- Connexió de Windows a Windows: l'escriptori remot de Windows ofereix un rendiment molt fluid dins de la xarxa local sense necessitat d'instal·lar programari extern, però té com a limitació que bloqueja la sessió local de l'usuari que rep l'assistència, fet que impedeix veure què fa el tècnic en temps real.
- Connexió de Windows a Ubuntu: TeamViewer facilita molt la connexió entre sistemes operatius diferents (Windows i Ubuntu) sense haver de configurar cap especte tècnic (ideal per a usuaris), tot i que la persona que fa la connexió està obligada a tenir una compte registrada.
- Connexió d'Ubuntu a Ubuntu: Remmina ha resultat ser un client molt versàtil en Linux. Tot i que inicialment es plantejava fer servir el protocol VNC, l'evolució d'Ubuntu cap al servidor gràfic Wayland (en detriment d'Xorg) ha fet que l'ús de _RDP_ sigui l'opció més directa, estable i segura, permetent a més compartir pantalla i interactuar simultàniament amb l'usuari remot.

L'elecció del programari adequat dependrà sempre de l'escenari contemporani: solucions natives com RDP són ideals per a l'administració interna dins d'una xarxa corporativa, mentre que eines com TeamViewer són més pràctiques per donar suport tècnic extern a usuaris finals.

# Webgrafia
- [Diferents solucions a "MMC no puede crear el complemento"](https://es.windows.day/?p=71149)
- [TeamViewer per Windows](https://www.teamviewer.com/es/download/windows/)
- [TeamViewer per Ubuntu](https://www.teamviewer.com/es/global/support/knowledge-base/teamviewer-remote/download-and-installation/linux/install-teamviewer-classic-on-ubuntu/)
- [Remmina per Ubuntu](https://ubunlog.com/remmina-remote-desktop-client-instalaciones/)
- [How to use Remmina](https://vnc.com/how-to-use-remmina/)
- [Escriptori remot amb Remmina](https://www.conlasredes.info/2023/04/conexion-escritorio-remoto-con-remmina.html)
- [Accés remot per VNC](https://www.youtube.com/watch?v=YxodO52p94U)
- [How to install x11](https://linuxconfig.org/how-to-install-x11-on-ubuntu-26-04): En aquesta vaig descobrir el perquè no funcionava.


