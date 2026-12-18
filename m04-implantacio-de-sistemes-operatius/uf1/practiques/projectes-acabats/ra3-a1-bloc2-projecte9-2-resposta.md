# Projecte 9.2 - Automatització Windows i Linux

**Objectiu**

- Configurar automatitzacions avançades tant a Windows com a Linux.
- Investigar eines de sistema i comprendre com reaccionen a esdeveniments.
- Entendre les diferències entre Windows i Linux en mecanismes d’automatització.

**Requeriments**

- VirtualBox
- 1 MV Ubuntu 26.04.1
- 1 MV Windows 10

## Primera part: Automatització en Windows (eines avançades)

### Acció 1 — Configuració d’un esdeveniment d’alt ús de CPU
S'obre el *"Visor de eventos"* i en el lateral esquerre ens dirigim a:
- *Registros de aplicaciones y servicios*
- *Microsoft*
- *Windows*
- *Diagnostics-Performance*
- Accedim al canal *Operativo*

Aquí dintre podem trobar les incidències que ha registrat el sistema des que hem encès la màquina virtual, classificades en:
- *Advertencia*: No és un problema immediat.
- *Crítico*: Problema significatiu.
- *Error*: El sistema no ha pogut recuperar-se.

![ra3-a1-bloc2-280-projecte9-2](./img/ra3-a1-bloc2-280-projecte9-2.png)

![ra3-a1-bloc2-281-projecte9-2](./img/ra3-a1-bloc2-281-projecte9-2.png)

Després de revisar els registres que apareixen, la majoria fan referència a problemes de rendiment i degradació a l'arrencada, mentre que d'altres no (_IsDegradation = False_). Els dos esdeveniments triats per monitorar la degradació de rendiment són els que es veuen a les captures: l'**ID 103** (_windefend_) i l'**ID 101** (_svchost.exe_).

![ra3-a1-bloc2-282-projecte9-2](./img/ra3-a1-bloc2-282-projecte9-2.png)

![ra3-a1-bloc2-283-projecte9-2](./img/ra3-a1-bloc2-283-projecte9-2.png)

### Acció 2 — Creació d’una tasca basada en aquests esdeveniments
Obrim el *"Programador de tareas"* (_taskschd.msc_), seleccionem **Crear tarea...** i li assignem el nom **Alerta RENDIMENT**. A la pestanya *Desencadenadores*, creem un activador nou **Al producirse un evento** → **Personalizada** → **Editar filtro de eventos...**, entrem a la pestanya **XML**, marquem **Editar consulta manualmente** i introduïm aquesta estructura per filtrar únicament els esdeveniments **103** i **101**:

```xml
<QueryList>
  <Query Id="0" Path="Microsoft-Windows-Diagnostics-Performance/Operational">
    <Select Path="Microsoft-Windows-Diagnostics-Performance/Operational">
      *[System[(EventID=103 or EventID=101)]]
    </Select>
  </Query>
</QueryList>
```

![ra3-a1-bloc2-284-projecte9-2](./img/ra3-a1-bloc2-284-projecte9-2.png)

![ra3-a1-bloc2-285-projecte9-2](./img/ra3-a1-bloc2-285-projecte9-2.png)

### Acció 3 — Acció i comportament de la tasca
Configurem el comportament de la tasca **Alerta RENDIMENT** dins les seves propietats:

- **Pestanya *General*:** Marquem **Ejecutar con los privilegios más altos** perquè la tasca tingui permisos elevats.
- **Pestanya *Acciones*:** Inicialment s'ha provat l'ordre _msg * "Alerta: alta càrrega de CPU"_, però com que l'edició de Windows 10 de la màquina virtual no inclou l'executable _msg.exe_, s'ha adaptat l'acció **Iniciar un programa** amb _powershell.exe_ i els arguments _-WindowStyle Hidden -Command "Add-Type -AssemblyName PresentationFramework; [System.Windows.MessageBox]::Show('Alerta: alta càrrega de CPU')"_ per mostrar una finestra emergent a l'usuari.
- **Pestanya *Condiciones*:** Marquem **Iniciar la tarea solo si el equipo está conectado a la corriente alterna** i deixem sense marcar la condició d'inactivitat perquè no es bloquegi ni es limiti per aquest motiu.
- **Pestanya *Configuración*:** Marquem **Detener la tarea si se ejecuta durante más de:** i seleccionem **1 minuto**.

### Acció 4 — Validacions
Per validar el funcionament de la tasca **Alerta RENDIMENT**, hem dut a terme les comprovacions següents:

1. **Escenari de càrrega alta:** Hem obert diverses aplicacions simultàniament (navegador amb múltiples pestanyes, eines d'ofimàtica i processos en segon pla) per forçar una sobrecàrrega a la màquina virtual, comprovant-ho a l'*Administrador de tareas*.
2. **Confirmació al Visor d'esdeveniments:** Al canal *Microsoft → Windows → Diagnostics-Performance → Operativo* hem actualitzat el registre i hem verificat que apareix un nou esdeveniment dels filtrats (ID **101** / **103**).
3. **Execució automàtica i historial:** Al *Programador de tareas*, hem comprovat a la pestanya **Historial** que la tasca s'executa automàticament i que la finestra emergent amb el missatge _"Alerta: alta càrrega de CPU"_ apareix correctament en pantalla (resultat _0x0_).
4. **Anàlisi d'execucions fallides:** En revisar l'historial d'execucions prèvies, s'ha identificat una execució fallida amb codi d'error **_0x80070002_** (*El sistema no puede encontrar el archivo especificado*). El motiu de la fallada era que la tasca intentava executar _msg.exe_, una utilitat que no ve inclosa en aquesta edició de Windows 10. En substituir l'acció per _powershell.exe_ amb _System.Windows.MessageBox_, la tasca ha passat a completar-se sense errors.

![ra3-a1-bloc2-286-projecte9-2](./img/ra3-a1-bloc2-286-projecte9-2.png)

### Reflexió Windows
La configuració d'alertes automàtiques de rendiment permet passar d'un manteniment reactiu (actuar quan l'equip ja s'ha bloquejat) a un manteniment preventiu i proactiu, evitant pèrdues de dades i interrupcions del servei en diferents entorns:

- **Servidors:** Els servidors acostumen a treballar sense supervisió directa en pantalla i allotgen serveis crítics per a molts usuaris simultanis. Rebre una alerta primerenca davant d'una saturació de CPU, memòria o disc permet als administradors intervenir abans que el sistema col·lapsi o reiniciï de manera inesperada.
  - *Exemple real:* En un servidor web o de bases de dades d'una botiga en línia, una consulta mal optimitzada o un pic de trànsit pot disparar l'ús de CPU al 100 %. L'alerta automàtica avisa l'equip de sistemes abans que el servei deixi de respondre, evitant la caiguda de la web i la pèrdua de vendes.

- **Ordinadors corporatius:** En un entorn d'empresa, el bloqueig sobtat d'un equip es tradueix directament en pèrdua de productivitat i temps d'inactivitat dels treballadors. Les notificacions automàtiques ajuden tant l'usuari (per desar la feina a temps) com el departament de suport tècnic (per detectar aplicacions defectuoses o actualitzacions problemàtiques).
  - *Exemple real:* Durant l'execució d'un procés d'indexació de correu o d'una sincronització massiva al núvol, el rendiment del portàtil d'un empleat cau en picat. L'avís permet tancar el procés secundari i desar els documents oberts abans que l'aplicació es pengi i es perdi la feina no desada.

- **Entorns educatius:** A les aules d'informàtica o als carros de portàtils d'un centre educatiu, desenes d'equips s'utilitzen intensament i de manera encadenada entre classes. Detectar degradacions a l'arrencada o en l'execució d'eines evita que es perdi temps lectiu resolent incidències a l'aula.
  - *Exemple real:* En una aula on s'utilitzen màquines virtuals o entorns de programació pesants, si un alumne deixa processos en segon pla consumint recursos, l'alerta permet detectar-ho de seguida i reiniciar o alliberar l'equip abans que comenci la següent classe o un examen pràctic.

- **Ordinadors compartits:** En equips d'ús públic o rotatiu (biblioteques, recepcions, punts d'atenció al ciutadà o torns de treball), cap usuari se sent responsable del manteniment de l'equip i sovint es deixen sessions obertes o aplicacions penjades. Les alertes automàtiques eviten que l'error d'un usuari afecti els següents.
  - *Exemple real:* A l'ordinador d'un taulell d'atenció al públic o d'una biblioteca, una pestanya del navegador amb una fuita de memòria pot anar alentint el sistema durant hores. L'avís automàtic alerta el personal perquè tanqui el navegador o reiniciï la sessió abans que el següent usuari es trobi l'ordinador totalment bloquejat.

## 2ª part: Automatització en Linux (cron, systemd i at)

### Acció 1 — Exploració inicial
Amb _systemctl status cron_ verifiquem que el servei està actiu (_active (running)_), i amb _systemctl is-enabled cron_ comprovem que retorna _enabled_, la qual cosa confirma que s'inicia automàticament en arrencar el sistema.

Tot seguit analitzem la funció de cada element demanat:
- _/etc/crontab_: És el fitxer de configuració principal de _cron_ a nivell de sistema. A diferència del _crontab_ dels usuaris, inclou una columna extra per especificar amb quin usuari s'executa cada comanda i s'encarrega de cridar periòdicament els directoris _cron.hourly_, _cron.daily_ i _cron.weekly_.
- _/etc/cron.hourly/_: Directori on es desen scripts executables que el sistema llança automàticament cada hora.
- _/etc/cron.daily/_: Directori per a scripts de manteniment del sistema que s'executen una vegada al dia.
- _/etc/cron.weekly/_: Directori destinat a scripts que s'executen una vegada a la setmana per a tasques periòdiques menys freqüents.

![ra3-a1-bloc2-287-projecte9-2](./img/ra3-a1-bloc2-287-projecte9-2.png)

### Acció 2 — Tasca cron
Per programar la tasca periòdica del nostre usuari, obrim l'editor de _crontab_ amb _crontab -e_ i al final del fitxer hi afegim la línia següent perquè s'executi cada 10 minuts (_*/10_) i encadeni dues ordres natives (_echo_ i _date_) sobre un fitxer dins del nostre directori _home_:

```cron
*/10 * * * * echo "--- Registre cron ---" >> /home/miquel/registre_cron.txt && date >> /home/miquel/registre_cron.txt
```

Un cop desat el fitxer, duem a terme les comprovacions requerides:
- **Verificació de la programació:** Executem _crontab -l_ i confirmem que la línia apareix correctament registrada a la taula de tasques de l'usuari.
- **Comprovació del fitxer generat:** Consultem el contingut del fitxer amb _cat /home/miquel/registre_cron.txt_ (o en temps real amb _tail -f ~/registre_cron.txt_) i verifiquem que es va omplint amb el text i la marca horària en cada execució.
- **Validació de l'interval de temps:** Revisem les hores registrades dins de _registre_cron.txt_ i comprovem que entre una entrada i la següent hi ha exactament 10 minuts de diferència (per exemple, _13:00:01 CET_, _13:10:01 CET_), coincidint amb l'interval configurat.

![ra3-a1-bloc2-288-projecte9-2](./img/ra3-a1-bloc2-288-projecte9-2.png)

### Acció 3 — Automatització amb systemd timers
Per programar una tasca periòdica mitjançant _systemd_, hem creat dues unitats dins del directori _/etc/systemd/system/_: el servei (_registre-uptime.service_) i el temporitzador (_registre-uptime.timer_).

1. **Creació de la unitat del servei (_/etc/systemd/system/registre-uptime.service_):**
   Com que _systemd_ no interpreta directament l'operador de redirecció _>>_, utilitzem _/bin/sh -c_ a la directiva _ExecStart_ i definim _Type=oneshot_:

```ini
[Unit]
Description=Registra uptime del sistema

[Service]
Type=oneshot
ExecStart=/bin/sh -c '/usr/bin/uptime >> /var/log/uptime_registre.txt'
```

![ra3-a1-bloc2-289-projecte9-2](./img/ra3-a1-bloc2-289-projecte9-2.png)

2. **Creació del temporitzador (_/etc/systemd/system/registre-uptime.timer_):**
   Configurem el timer perquè s'activi 1 minut després de l'arrencada (_OnBootSec=1min_) i es repeteixi cada 30 minuts (_OnUnitActiveSec=30min_):

```ini
[Unit]
Description=Executa registre-uptime.service cada 30 minuts

[Timer]
OnBootSec=1min
OnUnitActiveSec=30min
Unit=registre-uptime.service

[Install]
WantedBy=timers.target
```

![ra3-a1-bloc2-290-projecte9-2](./img/ra3-a1-bloc2-290-projecte9-2.png)

3. **Activació i comprovació inicial:**
   Recarreguem la configuració de _systemd_ amb _sudo systemctl daemon-reload_, activem el temporitzador amb _sudo systemctl enable --now registre-uptime.timer_ i comprovem amb _systemctl status registre-uptime.timer_ i _systemctl list-timers_ que el timer està actiu (_active (waiting)_) amb el compte enrere fins a la següent execució. També podem revisar el registre d'execucions amb _journalctl -u registre-uptime.service_.

![ra3-a1-bloc2-291-projecte9-2](./img/ra3-a1-bloc2-291-projecte9-2.png)

4. **Tasques addicionals:**
- **Execució manual del servei:** Executem _sudo systemctl start registre-uptime.service_ i comprovem amb _cat /var/log/uptime_registre.txt_ que les línies amb l'hora i el temps d'activitat s'hi han afegit correctament.

![ra3-a1-bloc2-292-projecte9-2](./img/ra3-a1-bloc2-292-projecte9-2.png)

- **Desactivació i reactivació del timer:** Aturem i deshabilitem el temporitzador amb _sudo systemctl stop registre-uptime.timer_ i _sudo systemctl disable registre-uptime.timer_. En executar _systemctl list-timers registre-uptime.timer_ comprovem que mostra _0 timers listed_ i que no hi ha noves execucions. Finalment, el tornem a activar amb _sudo systemctl enable --now registre-uptime.timer_ per deixar-lo operatiu de nou.

![ra3-a1-bloc2-293-projecte9-2](./img/ra3-a1-bloc2-293-projecte9-2.png)

### Acció 4 — Automatització puntual amb at
Per programar tasques puntuals d'una sola execució, comprovem primer amb _systemctl status atd_ que el servei _atd_ està actiu (_active (running)_):

1. **Programació de _date_ d'aquí a 20 minuts:**
   Enviem l'ordre _date_ a _at_ perquè s'executi 20 minuts més tard (_echo "date >> /home/miquel/resultat_at.txt" | at now + 20 minutes_), quedant registrada com el treball número _2_ a la cua.
2. **Segona tasca per a demà a les 9:00:**
   Afegim una segona ordre puntual per a l'endemà al matí (_echo "echo 'Tasca de les 9:00' >> /home/miquel/resultat_at.txt" | at 09:00 tomorrow_), que rep l'identificador de treball _3_.
3. **Gestió de la cua i comprovació del resultat:**
   Mitjançant _atq_ llistem les dues tasques pendents (_2_ i _3_), eliminem únicament la segona amb _atrm 3_ i tornem a executar _atq_ per confirmar que només es manté el treball _2_. Un cop arribada l'hora programada, consultem _cat /home/miquel/resultat_at.txt_ per verificar que la data s'hi ha escrit correctament.

![ra3-a1-bloc2-294-projecte9-2](./img/ra3-a1-bloc2-294-projecte9-2.png)

### Reflexió Linux
Tot i que _cron_, _systemd timers_ i _at_ permeten automatitzar tasques a Linux, cadascuna d'aquestes eines està pensada per a un escenari diferent segons la freqüència i el nivell de control que necessitem:

- **Quan és millor utilitzar _cron_:** És l'opció més pràctica i directa per a tasques periòdiques senzilles basades en el calendari o en intervals fixos, especialment per a automatitzacions d'usuari que no requereixen controlar dependències complexes del sistema.
  - *Exemple real:* Programar una còpia de seguretat comprimida d'una carpeta de documents o projectes cada divendres a les 20:00 h, o executar un script que netegi fitxers temporals cada matinada.

- **Quan és millor utilitzar _systemd timers_:** És la millor elecció quan necessitem una integració completa amb el sistema operatiu i més control sobre l'execució. Permet definir dependències (com esperar que la xarxa estigui activa), revisar tots els registres de manera centralitzada amb _journalctl_, limitar el consum de recursos del procés o recuperar tasques pendents si l'ordinador estava apagat a l'hora prevista (_Persistent=true_).
  - *Exemple real:* Llançar un procés de sincronització d'arxius amb un servidor remot cada hora, assegurant que només s'executi quan el servei de xarxa estigui operatiu i deixant constància detallada al _journalctl_ per poder auditar si hi ha hagut algun error de connexió.

- **Quan és millor utilitzar _at_:** Està pensat exclusivament per a execucions puntuals d'una sola vegada en un moment concret, sense haver d'editar fitxers de configuració ni recordar-nos d'esborrar la tasca un cop feta.
  - *Exemple real:* Programar el reinici d'un servei web o l'aplicació d'una actualització a les 3:00 de la matinada per evitar interrompre els usuaris durant l'horari laboral.