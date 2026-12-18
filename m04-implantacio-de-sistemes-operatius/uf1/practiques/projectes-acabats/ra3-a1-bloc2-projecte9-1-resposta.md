# Projecte 9.1 - Automatització

**Objectiu**

L'objectiu principal d'aquesta pràctica és conèixer, configurar i comparar els diferents mètodes d'automatització de tasques que ofereixen els sistemes operatius Windows i Linux.

**Competències professionals, personals i socials**

Assegurar el sistema i les dades segons les necessitats d'ús i les condicions de seguretat establertes per prevenir errors i atacs externs.

**Requeriments**
- VirtualBox
- 1 MV Ubuntu 26.04.1 (_RA3-ACT2-UBU_)
- 1 MV Windows 10 (_RA3-ACT-WIN_)

## Primera part: Automatització en Windows

En aquesta primera part creem una tasca programada amb el **Programador de tareas** de Windows 10 seguint totes les especificacions demanades.

Tal com es veu a la captura inicial, obrim el *Programador de tareas* (_taskschd.msc_) i seleccionem **Crear tarea...** al panell d'accions per obrir la finestra de configuració avançada amb totes les pestanyes.

![ra3-a1-bloc2-260-projecte9-1](./img/ra3-a1-bloc2-260-projecte9-1.png)

### General

A la pestanya **General** configurem les especificacions bàsiques i de seguretat de la tasca:

- **Nom i descripció:** Assignem el nom **Alliberar espai disc C** i indiquem a la descripció la planificació prevista (*Alliberar espai del disc una vegada per setmana a les 23 h, cada diumenge, i cada dia 20 dels mesos imparells a les 6 h*).
- **Especificació núm. 2:** Al desplegable **Configurar para:** seleccionem **Windows 10**.
- **Especificació núm. 3:** Marquem la casella **Ejecutar con los privilegios más altos** perquè la tasca tingui permisos d'administrador i pugui accedir a qualsevol ubicació del disc, i seleccionem **Ejecutar tanto si el usuario inició sesión como si no**.

![ra3-a1-bloc2-261-projecte9-1](./img/ra3-a1-bloc2-261-projecte9-1.png)

### Desencadenadores

A la pestanya **Desencadenadores** configurem la planificació temporal de la tasca:

- **Especificació núm. 1:** Creem dos desencadenadors diferents:
  1. **Semanalmente:** Programat cada **diumenge** a les **23:00:00 h**.
  2. **Mensualmente:** Programat el dia **20** dels mesos imparells (**gener, març, maig...**) a les **06:00:00 h**.
- **Especificació núm. 4:** Dins la configuració avançada de cada desencadenador, marquem la casella **Expiración** i establim la data a **6 mesos** vista des de la creació (_07/06/2027_) perquè la tasca deixi d'executar-se automàticament passat aquest període.

![ra3-a1-bloc2-262-projecte9-1](./img/ra3-a1-bloc2-262-projecte9-1.png)

![ra3-a1-bloc2-263-projecte9-1](./img/ra3-a1-bloc2-263-projecte9-1.png)

### Acciones

A la pestanya **Acciones** definim el programa que s'ha d'executar:

- **Especificació núm. 5:** Seleccionem l'acció **Iniciar un programa** i indiquem l'executable de l'alliberador d'espai de Windows (_cleanmgr.exe_). Per assegurar que s'executi únicament sobre la unitat principal **C:** (en cas que l'equip disposi de més discos durs), indiquem _C:\_ al camp *Iniciar en (opcional)* o apliquem els paràmetres corresponents de _cleanmgr.exe_ (com _/d C_ o _/sagerun:1_ prèviament configurat amb _cleanmgr /sageset:1_ sobre la unitat _C:_).

![ra3-a1-bloc2-264-projecte9-1](./img/ra3-a1-bloc2-264-projecte9-1.png)

### Condiciones

A la pestanya **Condiciones** ajustem els requisits d'energia i estat de l'equip:

- Configurem les opcions d'energia marcant **Iniciar la tarea solo si el equipo está conectado a la corriente alterna**, **Detener si el equipo empieza a usar la batería** i **Activar el equipo para ejecutar esta tarea** per garantir que l'equip surti de l'estat de suspensió si cal fer el manteniment a l'hora programada.

![ra3-a1-bloc2-265-projecte9-1](./img/ra3-a1-bloc2-265-projecte9-1.png)

### Configuración

A la pestanya **Configuración** establim el comportament addicional de la tasca:

- **Especificació núm. 6:** Ens assegurem que estigui marcada l'opció **Permitir que la tarea se ejecute a petición** per poder llançar-la manualment en qualsevol moment. També deixem marcada l'opció per aturar la tasca si supera 1 hora d'execució i evitar iniciar una instància nova si ja n'hi ha una en marxa.
- Per provar la cancel·lació prèvia a l'execució manual, fem clic dret sobre la tasca a la *Biblioteca del Programador de tareas*, seleccionem **Ejecutar** (o des del panell dret *Acciones → Ejecutar*) i cancel·lem l'operació abans de confirmar-la.

![ra3-a1-bloc2-266-projecte9-1](./img/ra3-a1-bloc2-266-projecte9-1.png)

### Execució manual

- **Especificació núm. 7:** Al panell dret d'*Acciones* del *Programador de tareas*, fem clic a **Habilitar el historial de todas las tareas** (si no estava activat) i consultem la pestanya **Historial** dins les propietats de la tasca **Alliberar espai disc C**. En aquesta pestanya s'hi mostren tots els esdeveniments registrats de la tasca (com l'inici, l'execució de l'acció i la finalització correcta amb codi de resultat _0x0_, o bé els avisos en cas de cancel·lació).

### Reflexió final

- **Quines altres tasques creus que serien útils de fer en un sistema Windows amb el Programador de tasques?**
  - **Còpies de seguretat periòdiques:** Automatitzar còpies incrementals de carpetes crítiques cap a una unitat externa o recurs de xarxa mitjançant _robocopy_ (per exemple, cada divendres al final de la jornada).
  - **Actualització de programari i manteniment:** Executar periòdicament _winget upgrade --all --silent_ per mantenir les aplicacions actualitzades sense intervenció manual.
  - **Comprovació i reparació d'errors del sistema:** Programar revisions amb _sfc /scannow_ o _chkdsk_ fora de l'horari laboral per detectar fitxers corruptes o sectors defectuosos abans que provoquin fallades greus.
  - **Reinicis programats:** Reiniciar equips compartits o servidors de matinada un cop per setmana per alliberar memòria RAM i aplicar actualitzacions pendents de Windows Update.

## Segona part: Automatització en Linux

### 1. Comprova si el dimoni de cron està en marxa. Quina comanda has fet servir?

Per comprovar si el servei _cron_ està en funcionament des de la terminal, executem:

```bash
systemctl status cron
```

Tal com es veu a la captura de pantalla, la sortida mostra _Active: active (running)_ en verd, fet que confirma que el dimoni està actiu i funcionant correctament.

![ra3-a1-bloc2-267-projecte9-1](./img/ra3-a1-bloc2-267-projecte9-1.png)

### 2. Obre el fitxer /etc/crontab i explica les programacions que hi ha al sistema. Amb quina comanda es mostra aquesta informació pel terminal? Què surt actualment pel terminal? Per què?

Per visualitzar el contingut del fitxer de configuració global de _cron_ pel terminal fem servir la comanda:

```bash
cat /etc/crontab
```

![ra3-a1-bloc2-268-projecte9-1](./img/ra3-a1-bloc2-268-projecte9-1.png)

**Què surt pel terminal?**
- Les variables d'entorn per defecte amb què s'executen les tasques (_SHELL=/bin/sh_ i _PATH=..._).
- La llegenda explicativa amb el format de les **7 columnes** del _crontab_ del sistema: _minut (0-59)_, _hora (0-23)_, _dia del mes (1-31)_, _mes (1-12)_, _dia de la setmana (0-6)_, **_usuari_** i **_comanda_**.
- Quatre línies de programació activa sota l'usuari _root_ que fan servir _run-parts_ (coordinades amb _anacron_ en el cas de les diàries, setmanals i mensuals) per executar tots els scripts ubicats dins els directoris _/etc/cron.hourly_, _/etc/cron.daily_, _/etc/cron.weekly_ i _/etc/cron.monthly_.

**Per què surt això?**
Perquè _/etc/crontab_ és la taula de planificació global del sistema (a diferència dels _crontab_ individuals dels usuaris, incorpora el camp _usuari_ per indicar amb quins permisos s'executa cada ordre) i s'utilitza per centralitzar les tasques periòdiques de manteniment del sistema operatiu.

### 3. Creació d'un script i programació amb crontab

#### 3.1 Creació de tasca.sh i assignació de permisos d'execució

Al directori personal de l'usuari (_/home/miquel_), creem l'arxiu _tasca.sh_, li assignem permisos d'execució (_+x_) i hi escrivim la comanda demanada:

```bash
cd ~
touch tasca.sh
chmod +x tasca.sh
echo "ls -l > /home/miquel/sortida.txt" > tasca.sh
ls -l
```

En comprovar-ho amb _ls -l_, veiem que l'arxiu canvia a _-rwxrwxr-x_ (i es mostra de color verd a la terminal), confirmant que té permisos d'execució.

![ra3-a1-bloc2-269-projecte9-1](./img/ra3-a1-bloc2-269-projecte9-1.png)

#### 3.2 Programació de la tasca cada minut

Obrim el _crontab_ del nostre usuari executant _crontab -e_ (seleccionant l'editor _nano_ amb l'opció _1_) i hi afegim la línia següent perquè s'executi cada minut:

```cron
- * * * * /home/miquel/tasca.sh
```

![ra3-a1-bloc2-270-projecte9-1](./img/ra3-a1-bloc2-270-projecte9-1.png)

#### 3.3 Visualització de l'arxiu de programació de l'usuari

Un cop desat, comprovem que la tasca ha quedat registrada correctament a la taula de _cron_ de l'usuari amb:

```bash
crontab -l
```

La sortida mostra al final del fitxer la línia _* * * * * /home/miquel/tasca.sh_.

![ra3-a1-bloc2-271-projecte9-1](./img/ra3-a1-bloc2-271-projecte9-1.png)

#### 3.4 Comprovació de l'execució i de l'arxiu de crontab del sistema

Passat un minut, verifiquem tant la creació de _sortida.txt_ (i l'actualització de la seva marca horària minut a minut) com l'existència del fitxer de _crontab_ de l'usuari al directori del sistema _/var/spool/cron/crontabs/_:

```bash
ls -la /home/miquel/sortida.txt
sudo ls -la /var/spool/cron/crontabs/miquel
```

Comprovem que _sortida.txt_ s'actualitza automàticament cada minut i que existeix el fitxer _/var/spool/cron/crontabs/miquel_ amb propietari _miquel_ i grup _crontab_.

![ra3-a1-bloc2-272-projecte9-1](./img/ra3-a1-bloc2-272-projecte9-1.png)

#### 3.5 Eliminació dels arxius i de la tasca programada

Un cop finalitzades les comprovacions, eliminem la taula de tasques de l'usuari amb _crontab -r_ i esborrem els fitxers creats amb _rm -f tasca.sh sortida.txt_:

```bash
crontab -r
rm -f tasca.sh sortida.txt
crontab -l
ls
```

Verifiquem amb _crontab -l_ (_no crontab for miquel_) i _ls_ que tant la tasca programada com els dos arxius han quedat completament eliminats.

![ra3-a1-bloc2-273-projecte9-1](./img/ra3-a1-bloc2-273-projecte9-1.png)

### 4. Execució puntual amb la comanda at

Prèviament tornem a crear l'script _tasca.sh_ amb permisos d'execució (_touch tasca.sh && echo "ls -l > /home/miquel/sortida.txt" > tasca.sh && chmod +x tasca.sh_) i instal·lem el paquet _at_ amb _sudo apt install at_, ja que no ve instal·lat per defecte a Ubuntu.

#### 4.1 Programació de tasca.sh d'aquí a 3 minuts

Ens assegurem que _sortida.txt_ no existeix i programem l'execució puntual de l'script amb la comanda:

```bash
echo "~/tasca.sh" | at now + 3 minutes
```

- **Quin resultat dóna?** El sistema retorna l'avís _warning: commands will be executed using /bin/sh_ seguit de la confirmació _job 1 at Thu Dec  3 09:44:00 2026_.
- **Per què?** Perquè _at_ encua la comanda per executar-la una única vegada al cap de 3 minuts exactes utilitzant la shell estàndard _/bin/sh_, li assigna un identificador de treball (_job 1_) i indica l'hora exacta en què es llançarà.

![ra3-a1-bloc2-274-projecte9-1](./img/ra3-a1-bloc2-274-projecte9-1.png)

#### 4.2 Comprovació de la cua de tasques pendents (atq) i del resultat

Mentre esperem que arribi l'hora programada, llistem les tasques pendents a la cua amb:

```bash
atq
```

La sortida mostra _1 Thu Dec 3 09:44:00 2026 a miquel_, confirmant que la tasca està en espera. Un cop passats els 3 minuts, tornem a executar _atq_ (que ja surt buit perquè el treball s'ha completat i eliminat de la cua) i _ls_, comprovant que s'ha tornat a generar l'arxiu _sortida.txt_.

![ra3-a1-bloc2-275-projecte9-1](./img/ra3-a1-bloc2-275-projecte9-1.png)

![ra3-a1-bloc2-276-projecte9-1](./img/ra3-a1-bloc2-276-projecte9-1.png)

### 5. Arguments de /etc/init.d/cron i reinici amb service

Per consultar els arguments que accepta l'script d'inicialització de _cron_ situat a _/etc/init.d/cron_, l'executem sense paràmetres:

```bash
/etc/init.d/cron
```

El sistema mostra la línia d'ús amb tots els arguments admesos:
_Usage: /etc/init.d/cron {start|stop|status|restart|reload|force-reload}_

Tot seguit reiniciem el servei mitjançant la comanda _service_ i verifiquem que torna a estar operatiu:

```bash
sudo service cron restart
sudo service cron status
```

Comprovem que apareix _Active: active (running)_ amb un nou identificador de procés (_Main PID_), confirmant que s'ha reiniciat correctament.

![ra3-a1-bloc2-277-projecte9-1](./img/ra3-a1-bloc2-277-projecte9-1.png)

![ra3-a1-bloc2-278-projecte9-1](./img/ra3-a1-bloc2-278-projecte9-1.png)

### 6. Està configurat cron perquè s'arrenqui automàticament en iniciar el sistema? Quina comanda has fet servir per comprovar-ho?

Sí, el servei _cron_ està configurat per iniciar-se automàticament cada vegada que arrenca el sistema. Per comprovar-ho des de la terminal fem servir la comanda:

```bash
systemctl is-enabled cron
```

La sortida retorna **_enabled_**, la qual cosa confirma que el servei està habilitat a l'arrencada del sistema.

![ra3-a1-bloc2-279-projecte9-1](./img/ra3-a1-bloc2-279-projecte9-1.png)