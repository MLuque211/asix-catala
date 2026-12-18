# Projecte 8 - Sistema de fitxers

**Objectiu**

L’objectiu principal d’aquesta pràctica és fer un repàs de comandes dels diferents sistemes de fitxers conèixer més a fons l’estàndard d’estructura de directoris que utilitza el sistema operatiu Linux, el FHS i el sistema Windows.

**Requeriments**
- VirtualBox
- 1 MV Ubuntu Server 26.04.1
- 1 MV Windows Server 2022

## Estructura de directoris
1. Relacioneu cadascun dels directoris de l’FHS amb la seva utilitat:

Per respondre al següent quadre s'ha extret la informació de la pàgina web de [kamilinux](https://kamilinux.com/directorios-principales-y-sus-funciones-en-linux/). La comanda [lost+found](https://www.baeldung.com/linux/lost-found-directory) s'ha extret d'una pàgina diferent.

| **Núm** | **Pregunta** | **Resposta** |
| :--: | :--: | :-- |
| 1 | bin | Executables bàsics pel funcionament del sistema |
| 2 | boot | Nucli de linux i altres arxius d'arrencada |
| 3 | dev | Conté els descriptors dels dispositius utilitzats al sistema  |
| 4 | etc | Conté els fitxers de configuració del sistema  | 
| 5 | lost+found | Conté els fitxers recuperats després d'una fallada del sistema |
| 6 | media | Punts de muntatge per a dispositius |
| 7 | var | Emmagatzema típicament dades amb canvis constants |
| 8 | root | Home del superusuari | 


2. Quin directori de l’FHS conté informació útil sobre l’estat del sistema? Quant d’espai ocupa? Com està organitzat internament?

El "/proc" i el "/sys" s'encarreguen d'exposar informació en temps real del contingut que està en execució, per això no ocupen espai (si es vol persistir en algún canvi s'ha de fer des de la configuració). El "/proc" està organitzat numèricament amb el número de procés (PID) al qual correspon. El "/sys", en canvi, només presenta onze directoris ordenats de la següent manera, extrets de [Managing Kernels and System Boot](https://docs.oracle.com/en/operating-systems/oracle-linux/9/boot/boot-VirtualDirectoriesUnderthesysDirectoryVirtualDirectoriesUndersys.html) aquesta pàgina web:
  - block: conté subdirectoris per a dispositius de bloc.
  - bus: conté subdirectoris per a cada tipus de bus físic.
  - class: conté subdirectoris per a cada classe de dispositiu registrada al nucli.
  - dev: conté els directoris _block/ i char/_ amb enllaços simbòlics (_major:minor_) que apunten al directori corresponent del dispositiu dins de _/sys_.
  - devices: conté la jerarquia global de tots els dispositius del sistema.
  - firmware: contñe subdirectoris per a objectes de microprogramari.
  - fs: conté subdirectoris per a objectes de sistemes de fitxers.
  - hypervisor: conté interaccions amb les màquines virtuals.
  - kernel: conté subdirectoris per a altres objectes del nucli.
  - module: conté subdirectoris per a cada mòdul carregat al nucli.
  - power: conté atributs que controlen l'estat d'energia del sistema.


![ra3-a1-bloc1-231-projecte8](./img/ra3-a1-bloc1-231-projecte8.png)

![ra3-a1-bloc1-232-projecte8](./img/ra3-a1-bloc1-232-projecte8.png)

3. Raona quin seria el lloc més adequat per guardar una base de dades en una màquina Linux. Per què?

Per descobrir quin és el lloc més adequat per guardar una base de dades, he anat a lo pràctic: buscar on es guarden els exercicis que fem precisament de l'assignatura "Gestió de Base de Dades". Per tant, he buscat a l'arrel del directori "mysql" y m'ha aparegut, i per tant el lloc més adequat, dintre del directori "var/lib", ja que retornant a l'exercici 1, "Emmagatzema típicament dades amb canvis constants".

![ra3-a1-bloc1-233-projecte8](./img/ra3-a1-bloc1-233-projecte8.png)

## Camins absoluts i relatius
4. Donats els camins d’origen següents, de Windows i de Linux, escriviu l’ordre necessària per arribar als directoris destí indicats. Feu el canvi de directori mitjançant rutes relatives.

| **Orígen** | **Destí** | **Ordre** |
| :--: | :--: | :-- |
| / | /home/estudiant | cd ./home/estudiant |
| /home/estudiant | / | cd ../../ |
| /etc | /home/estudiant | cd ../home/estudiant |
| /home/estudiant | /boot/grub | cd ../../boot/grub |
| C:\Windows | C:\Users\Estudiant | cd ..\users\Estudiant |

5. Indiqueu si els camins següents són absoluts o relatius.

| **Camí** | **Absolut** | **Relatiu** |
| :--: | :--: | :--: |
| home/estudiant | [ ] | [x] |
| C:\Windows\System32 | [X] | [ ] |
| /etc/passwd | [X] | [ ] |
| C:\Program files\Microsoft | [X] | [ ] |

6. Marqueu si són vertaderes (V) o falses (F) les opcions següents:

| **Núm** | **Pregunta** | **V** | **F** |
| :--: | :-- | :--: | :--: |
| 1 | **/var/log/messages** és un camí absolut | [x] | [ ] |
| 2 | **/etc/passwd** és un camí absolut | [x] | [ ] |
| 3 | **fitxer.pdf** és un camí relatiu| [x] | [ ] |
| 4 | **C:\Windows\System32** és un camí relatiu | [ ] | [x] |

7. Marqueu si són vertaderes (V) o falses (F) les opcions següents:

| **Núm** | **Pregunta** | **V** | **F** |
| :--: | :-- | :--: | :--: |
| 1 | A Windows es pot fer servir la contrabarra ("\") per als noms dels fitxers | [ ] | [x] |
| 2 | A Linux es pot fer servir la contrabarra ("\") per als noms dels fitxers| [ ] | [x] |
| 3 | Windows fa servir l'extensió per conèixer el tipus d'un fitxer | [x] | [ ] |
| 4 | Linux fa servir l'extensió per conèixer el tipus d'un fitxer | [ ] | [x] |
| 5 | Els fitxers _meu.txt_ i _mèu.txt_ són el mateix a Windows | [x] | [ ] |
| 6 | Els fitxers _Meu.txt_ i _meu.txt_ són el mateix a Linux | [ ] | [x] |

## Operacions bàsiques

Es consulta el manual amb la comanda "--help" després de la comanda que volem consultar. D'aquesta manera es busca la comanda exacte que demanen els pròxims exercicis

8. L’ordre **ls** no mostra per defecte els arxius ocults. Consulteu el manual del sistema i esbrineu què cal fer perquè els mostri.

La comanda "ls -a" és la que ens mostra tant els fitxers i que s'ha de fer servir per esbrinar quins fitxers ocults tenim.

![ra3-a1-bloc1-234-projecte8](./img/ra3-a1-bloc1-234-projecte8.png)

9. Quina és l’opció de l’ordre **cp** que permet copiar una estructura de directoris completa?

La comanda "cp -r" ja que permet fer-ho de manera recursiva.

![ra3-a1-bloc1-235-projecte8](./img/ra3-a1-bloc1-235-projecte8.png)

10. Si executeu l’ordre **cd** sense cap paràmetre, on us envia?

La comanda "cd" t'envia directament al directori personal (equivalent a "cd ~".

![ra3-a1-bloc1-236-projecte8](./img/ra3-a1-bloc1-236-projecte8.png)

11. Experimenteu amb les ordres següents el funcionament dels metacaràcters de Unix. Expliqueu què fa cadascuna de les ordres següents:
  - **ls /bin/l*n**: el nom del fitxer (dintre de /bin) comença per l i acaba per n, amb qualsevol caràcter entre mig (o cap).
  - **ls /bin/l???n**: el nom del fitxer (dintre de /bin) comença per l i acaba per n, amb exactament només tres caràcters entre mig. 
  - **ls /bin/[aeiou]*[a-f]**: El nom del fitxer (dintre de /bin) comença per qualsevol vocal i acaba abm qualsevol caràcters entre la a i la f, amb qualsevol caràcter entremig. 
  - **ls /bin/*[!0-9]***: El nom del fitxer (dintre de /bin) que no tingui com a mínim un caràcter que sigui entre el 0 i el 9. Només els fitxers exclusivament amb números com a nom no apareixerien.
  - **ls ~**: Un llistat dels directoris i fitxers visibles que hi hagin al directori personal.

![ra3-a1-bloc1-237-projecte8](./img/ra3-a1-bloc1-237-projecte8.png)

![ra3-a1-bloc1-238-projecte8](./img/ra3-a1-bloc1-238-projecte8.png)

12. Mitjançant el terminal dueu a terme les accions següents:
  - Situeu-vos en el directori arrel del sistema.
  - Sense canviar de directori, creeu un nou directori dins del vostre directori d’usuari.
  - Copieu l’arxiu /etc/passwd al directori que heu creat, sense moure-us de directori.

![ra3-a1-bloc1-239-projecte8](./img/ra3-a1-bloc1-239-projecte8.png)

13. Trieu les opcions correctes. Si, en el terminal de Linux, us trobeu a /home/estudiant1 i voleu anar a /home/estudiant2, quines de les següents ordres us hi portaran?
  - **cd estudiant2**: Aquesta no perquè no surts d'estudiant1
  - **cd ../estudiant2**: Aquesta sí perquè primer es puja un directori per entrar al segon.
  - **ls /home/estudiant2**: Aquesta no perquè estas llistant què hi ha dintre d'estudiant2, no desplaçant-se.
  - **cd ..\estudiant2**: Aquesta no perquè s'ha fet servir la contrabarra en comptes de la barra.
  - **cd ~estudiant2**: Aquesta sí perquè estudiant2 està dintre del directori personal.

14. Escriviu una ordre que llisti tots els fitxers que comencin per “a” i tinguin extensió txt del directori actual.

La comanda seria: "ls a*.txt".

15. Quin paràmetre de l’ordre cp de Linux permet copiar l’estructura completa d’un directori?

Tal com s'ha dit en la pregunta número nou, la comanda "cp -r /origen /desti" ja que permet fer-ho de manera recursiva.

16. Marqueu si són vertaderes (V) o falses (F) les opcions següents:

| **Núm** | **Pregunta** | **V** | **F** |
| :--: | :-- | :--: | :--: |
| 1 | L’ordre utilitzada a Linux per canviar el nom a un fitxer és **mv** | [x] | [ ] |
| 2 | L’ordre **rmdir** es pot utilitzar per esborrar qualsevol directori | [ ] | [x] |

## Operacions bàsiques a Windows

17. Llisteu els fitxers que compleixin les condicions indicades:
  - Fitxers de tipus jpg: La comanda seria "ls *.jpg".
  - Fitxers que comencin per win: La comanda seria "ls win*".
  - Fitxers que continguin una z en el seu nom: La comanda seria "ls *z*".
  - Fitxers amb noms de 5 posicions o menys: Entenc que la comanda seria "ls ? ?? ??? ???? ????".

S'ha provat de fer l'última en el directori arrel i han aparegut massa informació, per això s'ha anat al directori personal i s'ha tornat a provar, donat com a resultat dos opcions:

![ra3-a1-bloc1-240-projecte8](./img/ra3-a1-bloc1-240-projecte8.png)

18. Elimineu tots els arxius de tipus *.txt del directori actual.

La comanda seria "rm *.txt".

19. Escriu les ordres Windows que es necessiten per realitzar les següents accions:

| **Núm** | **Pregunta** | **Resposta** |
| :--: | :-- | :--: |
| 1 | Desplaçar-se pel sistema | chdir |
| 2 | Llistar el contingut d'un directori | dir |
| 3 | Crear directoris | mkdir |
| 4 | Canviar el nom a un fitxer | ren |
| 5 | Copiar fitxers i directoris | copy/xcopy |
| 6 | Moure fitxers i directoris | move* |
| 7 | Eliminar fitxers | del |
| 8 | Eliminar directoris | rmdir |

*La definició de "move" dintre del pdf "Comandes CMD Windows" és errònea. Avisat per correu al professor.

## Enllaços i redireccionaments Linux

20. Crear el directori PROVA.

Amb la comanda "mkdir prova".

21. Crear el fitxer fitx1 en el directori PROVA.

Amb la comanda "touch prova/fitx1".

22. Crear els directoris dir1 i dir2 en el directori PROVA.

Amb la comanda "mkdir prova/{dir1,dir2}".

23. Crear un enllaç simbòlic al directori dir1 dintre del directori dir2 anomenat enllasdir1.

Per fer aquest s'ha extret la informació d'aquesta [pàgina web](https://www.hostinger.com/es/tutoriales/crear-enlace-simbolico-linux/). Amb la comanda "ln -s prova/dir1 prova/dir2/enllasdir1".

![ra3-a1-bloc1-241-projecte8](./img/ra3-a1-bloc1-241-projecte8.png)

24. Posicionar-se en dir2 i, emprant l'enllaç creat en l'exercici anterior, crear el directori nou1 dintre de dir1.

Pensava que l'enllaç simbòlic apareixia en vermell per diferenciar-lo, però al intentar crear un nou directori a través de l'enllaç directa m'he adonat: estava mal creat perquè l'havia fet des del directori personal (com els primers punts d'aquest apartat) i al desplaçar-me dintre de "dir2", no el detectava. Per tant s'ha esborrat i tornat a crear des de "dir2", llavors si m'ha deixat crear el directori "nou1".

![ra3-a1-bloc1-242-projecte8](./img/ra3-a1-bloc1-242-projecte8.png)

25. Utilitzant l'enllaç creat copiar els arxius que comencin per u del directori /bin en el directori nou1.

Amb la comanda "/bin/u*". Hi ha dos arxius amb permissos especials que no s'han copiat, però la resta sí.

![ra3-a1-bloc1-243-projecte8](./img/ra3-a1-bloc1-243-projecte8.png)

26. Crear un enllaç dur del fitxer fitx1, anomenar-lo enllas, en el directori dir1.

Informació extreta d'aquesta[pàgina web](https://www.ionos.es/digitalguide/servidores/configuracion/comando-ln-de-linux/). Per crear l'enllaç dur s'ha de tornar al directori personal. Amb la comanda "ln prova/fitx1 prova/dir1/enllas". La diferència principal entre enllaç simbòlic i dur és: el primer crea una drecera (nou fitxer que apunta a la ruta del primer) i si s'esborra o mou l'arxiu principal deixarà de funcionar. El segon, crea un nou arxiu però que apunta a la mateixa posició del disc que el primer, per això si l'original es mou o borra, l'enllaç dur continuarà funcionant. 

![ra3-a1-bloc1-244-projecte8](./img/ra3-a1-bloc1-244-projecte8.png)

27. Posicionar-se en dir1 i, mitjançant l'enllaç creat, copiar l'arxiu fitx dintre de dir2.

Amb la comanda "cp enllas ../dir2/fitx".

28. Seguir en dir1 i, mitjançant l'enllaç creat, treure per pantalla les línies que té l'arxiu fitx1.

Amb la comanda "cat enllas". Addicionalment, s'ha escrit amb "echo" una paraula per comprovar que efectivament l'enllaç funcionava correctament.

29. Redireccionar la sortida estandar de l'ordre ls –al a l'arxiu llistat.txt.

Amb la comanda "ls -al > llistat.txt".

30. Veure el contingut de l'arxiu amb l'ordre cat i explicar què s'hi veu.

Amb la comanda "cat llistat.txt". Es veu el llistat detallat amb permisos i propietaris de tot el que s'ha creat dins el directori "dir1" ("nou1/", "enllas" i "llistat.txt"), el propi directori (".") i el directori pare (".."). El detall principal es troba en "enllas" ja que presenta dos enllaços, dos arxius diferents que apunten al mateix espai de disc.

31. Utilitzar l'ordre find per trobar en el directori /etc i en els seus subdirectoris aquells arxius que comencin per “sa”, que tinguin una mida inferior als 2 kbytes i redirigir l'error estandar a un arxiu anomenat errors.txt. Explicar què s'hi veu en aquest arxiu.

Amb la comanda "find /etc -name "sa*" -size -2k > errors.txt".

32. Tornar a fer la cerca anterior limitant-la només al directori /etc redirigint aquest cop l'error estandar a un arxiu anomenat errors2.txt. Explicar en què es diferencien els resultats entre l'exercici anterior i aquest.

Amb la comanda "find /etc -maxdepth 1 -name "sa*" -size -2k 2> errors2.txt".

![ra3-a1-bloc1-245-projecte8](./img/ra3-a1-bloc1-245-projecte8.png)

## El sistema d'arxius en Linux

33. Visualitzeu l'ajuda sobre les ordres cat i find en una única ordre.

Amb la comanda "cat --help; find --help".

34. Comprova a quin punt de la ruta de directoris estàs.

Amb la comanda "pwd".

35. Mitjançant la interfície gràfica, crea dos arxius anomentats llista.txt i error.txt.

S'han creat a través de la interfície gràfica.

![ra3-a1-bloc1-246-projecte8](./img/ra3-a1-bloc1-246-projecte8.png)

36. Crear un nou directori anomenat M01a.

Amb la comanda "mkdir M01a".

37. Fer una còpia de l'arxiu llista.txt al directori M01a.

Amb la comanda "cp llistat.txt M01a/".

38. Moure l'arxiu errors.txt al directori M01a.

Amb la comanda "mv error.txt M01a/".

39. Esborrar l'arxiu inexistent no_existeix.txt (com és lògic aquesta ordre donarà un error).

Amb la comanda "rm no_existeix.txt". Efectivament, dona error.

40. Reanomenar l'arxiu error.txt en M01a com errors.txt

Amb la comanda "mv M01a/error.txt M01a/errors.txt".

![ra3-a1-bloc1-247-projecte8](./img/ra3-a1-bloc1-247-projecte8.png)

41. Mitjançant la interfície gràfica, crea un directori anomenat M01b.

Igual que amb els ".txt", es fa clic dret i llavors s'escull "carpeta nova" a través de la interfície gràfica.

42. Fes una còpia del contingut del directori M01a a M01b. (Has d'indicar tot el directori com a origen).

Amb la comanda "cp -r M01a/ M01b/".

43. Entra en el directori M01b, edita el fitxer errors.txt i afegeix-ne una línia.

Amb la comanda "echo "hola" >> errors.txt". M'he adonat un cop fet que només havia posat un ">" i afegir una línia són dos ">>".

44. Fes una còpia de seguretat de M01b a M01a utilitzant l'opció -u. Quins fitxers creus que es copiaran realment. Perquè?

Amb la comanda "cp -ur M01b/ M01a/". Entenc que copiarà tot el directori b dintre del a.

![ra3-a1-bloc1-248-projecte8](./img/ra3-a1-bloc1-248-projecte8.png)

45. Copia el directori M01b en el directori arrel del sistema amb el nom M01c.

Amb la comanda "sudo cp -r M01b /M01c".

46. Elimina el directori M01c (fes-ho sense situar-te en el directori arrel).

Amb la comanda "sudo rm -r /M01c".

47. Copia tots els fitxer amb l'extensió txt del directori M01a al directori UF2. Fes que copiï sense preguntar si volem sobreescriure (còpia forçada).

Es crea primer el directori per posteriorment fer servir la comanda "cp -f M01a/*.txt UF2/".

48. Copia el fitxer errors.txt de UF2 a M01b canviant-li el nom a errors2.txt.

Amb la comanda "cp UF2/errors.txt M01b/errors2.txt".

49. Llista el contingut del directori /home diferenciant entre arxius i directoris, i mostrant els subdirectoris.

Amb la comanda "ls -lR /home".

Es tan llarga la llista que he perfut les comandes anteriors per fer captura de pantalla. En tot cas, així es veu l'última comanda.
![ra3-a1-bloc1-249-projecte8](./img/ra3-a1-bloc1-249-projecte8.png)

## Comparativa de sistemes d'arxius LINUX i WINDOWS

50. Heu de fer una comparativa de velocitatas entre els dos sistemes de fitxers:
  - Haureu de baixar o disposar d’una ISO de aprox. uns 4Gb de capacitat.
  - Haureu de crear dues màquines virtuals (una màquina UBUNTU SERVER i una màquina WINDOWS SERVER 2012) amb un disc dur cadascuna de 50 Gb. Aquest disc dur estarà dividit en dues particions de 25Gb.

Què hem de fer?
a) Heu de fer una còpia de la ISO des d’una partició a l’altre i mesurar el temps que triga en copiar.
b) Heu d’esborrar la ISO d’una partició i mesurar el temps que triga en fer-ho.
c) Heu de fer un quadre comparatiu del temps que ha trigat cada operació en fer-se a cada SO.
d) Heu de fer una petita conclusió d’aquesta comparativa i explicar el perquè dels diferents temps mesurats.

Descarreguem de les pàgines oficals l'[Ubuntu Server](https://ubuntu.com/download/server), el [Windows Server](https://www.microsoft.com/es-es/evalcenter/download-windows-server-2022). S'ha fet servir la versió del 2022 perquè la del 2025 t'obligava a registrar-te. Creem les dues màquines virtuals assignant 50GB a cada una en el moment de la instal·lació manual.

![ra3-a1-bloc1-250-projecte8](./img/ra3-a1-bloc1-250-projecte8.png)

![ra3-a1-bloc1-251-projecte8](./img/ra3-a1-bloc1-251-projecte8.png)

![ra3-a1-bloc1-252-projecte8](./img/ra3-a1-bloc1-252-projecte8.png)

Aprofitant el temps es fan les dues al mateix moment
![ra3-a1-bloc1-253-projecte8](./img/ra3-a1-bloc1-253-projecte8.png)

Un cop dintre d'ubuntu server i windows server es veuen així
![ra3-a1-bloc1-254-projecte8](./img/ra3-a1-bloc1-254-projecte8.png)

![ra3-a1-bloc1-255-projecte8](./img/ra3-a1-bloc1-255-projecte8.png)

Aprofitarem una de les ISO (amb un pes de 5'7GB) que ja tenim i l'agregarem als dos servers a través d'una carpeta compartida. I dintre del servidor fer servir la següent comanda "sudo mount -t vboxsf SERVER iso/" La primera carpeta es com es diu fora del server i la segona dintre.

![ra3-a1-bloc1-256-projecte8](./img/ra3-a1-bloc1-256-projecte8.png)

Per mesurar el temps que triga realment s'han de fer servir dues comandes, "time" per cronometrar amb exactitud quan triga en fer la còpia i "sync" per assegurar-se que les dades s'han gravat al disc físic. Per tant s'ha d'escriure "time (cp home/user/iso/Win10.iso /mnt/dades/Windows10.iso && sync)". I per l'esborrat "time (rm /mnt/dades/Windows10.iso && sync).

![ra3-a1-bloc1-257-projecte8](./img/ra3-a1-bloc1-257-projecte8.png)

![ra3-a1-bloc1-258-projecte8](./img/ra3-a1-bloc1-258-projecte8.png)

![ra3-a1-bloc1-259-projecte8](./img/ra3-a1-bloc1-259-projecte8.png)

Per tant, un quadre comparatiu quedaria de la següent manera:
| **Operació** | **Ubuntu Server** | **Windows server** \
| :---: | :---: | :---: |
| **Còpia** | 48'308s | 46'149s |
| **Eliminació** | 0'064s | 0'062s |

**Conclusió**
En aquesta prova la còpia en tots dos sistemes (ext4 a Ubuntu i NTFS a Windows) ha anat molt a la par: la diferència amb un arxiu .iso de 5,7 GB ha estat de menys de dos segons. En ser dues màquines virtuals que comparteixen i fan servir el mateix maquinari físic de l'ordinador amfitrió, el coll d'ampolla el marca el disc real i la velocitat de còpia resulta molt semblant. En canvi, l'esborrat ha estat pràcticament instantani en tots dos casos, ja que cap dels dos sistemes esborra físicament les dades del disc en aquell moment, sinó que simplement elimina la referència al seu índex i marca aquell espai com a lliure per poder-lo sobreescriure.