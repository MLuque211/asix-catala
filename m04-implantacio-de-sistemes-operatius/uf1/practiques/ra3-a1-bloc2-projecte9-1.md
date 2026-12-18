# Projecte 9.1 - Automatització

## Objectius

L’objectiu principal d’aquesta pràctica és conèixer els diferents mètodes d’automatització que ens ofereixen els sistemes operatius.

## Competències professionals, personals i socials

Assegurar el sistema i les dades segons les necessitats d’ús i les condicions de seguretat establertes per prevenir errors i atacs externs.

## Requeriments

* VirtualBox
* 1 MV Ubuntu Desktop 18
* 1 MV Windows 10

## Enunciat

### 1a part: Automatització en Windows

En aquesta activitat hem de crear una tasca amb el **Programador de tasques** en Windows que:

* Alliberi espai del nostre disc una vegada per setmana a les **23:00 h** de cada diumenge utilitzant el *“Liberador de espacio de disco de Windows”* i cada **dia 20 dels mesos imparells a les 6:00 h** del matí.
* Aquesta tasca s’ha de configurar **només per a Windows 10**.
* Aquesta tasca s’ha d’executar amb els **privilegis més alts** per poder tenir accés a qualsevol lloc del disc.
* La tasca s’ha d’**eliminar automàticament passats 6 mesos** de la seva programació.
* En el cas que tinguéssim dos o més discos durs, només ens interessa que aquesta tasca d’alliberament d’espai es faci sobre la **Unitat principal `C:`**, per tant la tasca que esteu programant només s’ha de fer sobre aquesta unitat. Busca els arguments o paràmetres que permet l’alliberador d’espai de Windows i aplica’ls a la teva tasca.
* Executa manualment aquesta tasca, però abans de confirmar cancel·la l’operació.
* Habilita i consulta l’**Historial** de la teva tasca i mostra amb una captura què hi ha.
* **Reflexió:** Quines altres tasques creus que serien útils fer a un sistema Windows amb el programador de tasques que acabes de provar?

### 2a part: Automatització en Linux

**1.** Comprova si el daemon de `cron` està en marxa. Quina comanda has fet servir? *(La tasca s’ha de fer des d’un terminal).*

**2.** Obre el fitxer `/etc/crontab` i explica les programacions que hi ha al sistema. Amb quina comanda es mostra aquesta informació pel terminal? Què surt actualment pel terminal? Per què?

**3.** Fes les accions següents *(La tasca s’ha de fer des d’un terminal)*:

* A la carpeta del teu usuari crea un nou arxiu anomenat `tasca.sh` i posa-li permisos d’execució. Dins d’aquest arxiu, poseu la comanda següent:

  ```bash
  ls -l > /home/elteunomusuari/sortida.txt
  ```
* Programa una tasca que s’executi **cada minut**. Aquesta tasca ha de ser per al vostre usuari i ha d’executar l’arxiu que acabes de crear.
* Després de programar la tasca, mostra l’arxiu corresponent.
* Després de mostrar l’arxiu, comprova que l’arxiu de programació de tasques pel teu usuari s’ha creat correctament.
* Al finalitzar totes les accions i comprovacions, elimina aquest arxiu.

**4.** Fes les accions següents *(La tasca s’ha de fer des d’un terminal)*:

* Esborra l’arxiu `sortida.txt` (si s’ha creat). Fent servir la comanda `at`, executa l’arxiu `tasca.sh` d’aquí a **3 minuts**. Quina comanda has fet servir? Quin resultat dóna? Per què?
* Mentre esperes que la comanda anterior s’executi, mostra la llista de tasques pendents de realitzar i comprova que hi ha la que has programat a l’apartat anterior.

**5.** Quins arguments (paràmetres) accepta l'script `cron` situat a `/etc/init.d`? Reinicia aquesta comanda fent servir la comanda `service`. *(La tasca s’ha de fer des d’un terminal).*

**6.** Està configurat `cron` perquè s’arrenqui automàticament en iniciar el sistema? Quina comanda has fet servir per comprovar-ho? *(La tasca s’ha de fer des d’un terminal).*