
<style>
table {
  border-collapse: collapse;
  width: 100%;
  margin: 1.25rem 0;
  font-size: 0.95rem;
  line-height: 1.45;
  color: #1f2328;
  background-color: #ffffff;
}

th,
td {
  border: 1px solid #d0d7de;
  padding: 0.55rem 0.85rem;
  text-align: center;
  vertical-align: middle;
}

th {
  background-color: #f6f8fa;
  font-weight: 600;
  color: #1f2328;
  border-bottom-width: 2px;
}

tbody tr:nth-child(even) {
  background-color: #f9fbfc;
}

tbody tr:hover {
  background-color: #eef4fa;
}
</style>

# RA1 - Arquitectura de sistemes
Aquest mòdul es dedica a l'estudi de l'estructura, composició, funcionament i organització dels components físics (*hardware*) que constitueixen un sistema informàtic o ordinador, així com a la interacció entre aquests components i el programari (*software*) de nivell més baix (com el sistema operatiu o el *firmware*/BIOS).


## 1. Introducció als sistemes informàtics
Un **sistema informàtic** és un conjunt d'elements interrelacionats que permeten el tractament automàtic de la informació mitjançant tres operacions fonamentals: el procés, l'emmagatzematge i la transmissió.

Aquest sistema es divideix en tres grans pilars:
* **Maquinari (*hardware*):** Conjunt de components físics i tangibles de l'equip.
* **Programari (*software*):** Conjunt de programes, dades i instruccions lògiques que indiquen al maquinari què ha de fer.
* **Firmware:** Programari de baix nivell integrat directament en els dispositius físics (en memòries no volàtils) que en controla el funcionament bàsic i la interacció inicial amb el maquinari.

### 1.1. Evolució històrica de la computació
L'evolució dels sistemes de càlcul i computació es divideix en diverses etapes tecnològiques:

* **Antecessors:** Ús dels dits (base 10), ossos amb osques, l'àbac, la màquina analítica dissenyada per **Charles Babbage**, les bases teòriques de la computació establertes per **Alan Turing** i el primer algorisme escrit per **Ada Lovelace**.
* **Naixement de l'era computacional (1940-1945):** Desenvolupament de les primeres màquines electromecàniques i electròniques durant la Segona Guerra Mundial, com el **Z3**, el **Colossus** i l'**ENIAC**.
* **1a generació (1940-1955):** Basada en **tubs o vàlvules de buit** (exemples: UNIVAC, IBM 700, IBM 650).
* **2a generació (1956-1964):** Substitució de les vàlvules per **transistors** i aparició dels primers llenguatges d'alt nivell (exemples: IBM 7000/1401, TRADIC, llenguatge FORTRAN).
* **3a generació (1965-1971):** Introducció dels **circuits integrats** (xips) (exemples: IBM 360, PDP-8 i PDP-11).
* **4a generació (1971-1980s):** Aparició dels **microprocessadors** i la integració a gran escala (**LSI**, *Large-Scale Integration*). Destaquen l'**Intel 4004** (primer microprocessador comercial) i els ordinadors Apple I/II.
* **5a generació (1980s-...):** Expansió dels ordinadors personals (**PC**) i la integració a molt gran escala (**VLSI**, *Very-Large-Scale Integration*), amb equips com l'IBM PC, Apple Macintosh i la família de processadors 286, 386, 486 i Pentium.
* **Actualitat:** Integració a ultra gran escala (**ULSI**, *Ultra-Large-Scale Integration*), sistemes multinucli, computació al núvol (*cloud computing*) i Intel·ligència Artificial (IA).

## 2. Representació de la informació i Àlgebra de Boole

### 2.1. Sistemes de numeració i conversions
Els ordinadors utilitzen la representació binària (base 2) per codificar tota la informació digital, tot i que a nivell tècnic i de baix nivell (adreces de memòria, bolcats hexadecimals, permisos) s'utilitzen habitualment els sistemes octal i hexadecimal.

* **Decimal (base 10) a Binari (base 2) / Octal (base 8) / Hexadecimal (base 16):** Es realitza mitjançant la divisió entera successiva del nombre pel valor de la base objectiu; els residus obtinguts constitueixen els dígits del nou nombre ordenats de menor a major pes (de dreta a esquerra).
* **Binari a Hexadecimal:** Agrupació dels bits de `4` en `4` a partir de la coma decimal cap a l'esquerra (part sencera) i cap a la dreta (part fraccionària), afegint zeros als extrems si cal completar un grup. Cada grup de 4 bits equival a un dígit hexadecimal (`0-9`, `A-F`).
* **Binari a Octal:** Agrupació dels bits de `3` en `3` des de la coma cap a l'esquerra i cap a la dreta. Cada grup de 3 bits equival a un dígit octal (`0-7`).

### 2.2. Àlgebra de Boole i portes lògiques
L'**Àlgebra de Boole** constitueix la base matemàtica per a l'anàlisi i el disseny dels circuits digitals. Opera sobre un conjunt binari $B = \{0, 1\}$ mitjançant dues operacions binàries primàries (**AND**, **OR**) i una operació unària (**NOT**).

Dins de la CPU (concretament a l'ALU), aquestes operacions s'implementen físicament mitjançant **portes lògiques**:

#### Taules de veritat de les portes lògiques fonamentals
**Porta lògica AND** (producte lògic: la sortida és `1` només si totes dues entrades són `1`):

| Entrada 1 | Entrada 2 | Resultat (AND) |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Porta lògica OR** (suma lògica: la sortida és `1` si almenys una de les entrades és `1`):

| Entrada 1 | Entrada 2 | Resultat (OR) |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

**Porta lògica NOT** (negació o inversor: inverteix el valor de l'entrada):

| Entrada 1 | Resultat (NOT) |
| :---: | :---: |
| 0 | 1 |
| 1 | 0 |

**Exemple de circuit lògic combinacional:** Per a l'expressió $Q = (A \text{ AND } B) \text{ OR } (\text{NOT } B)$:

| $A$ | $B$ | $X = A \text{ AND } B$ | $Y = \text{NOT } B$ | $Q = X \text{ OR } Y$ |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 1 |

## 3. Arquitectura del computador: Model de Von Neumann
L'arquitectura de **Von Neumann** defineix l'estructura dels ordinadors de propòsit general basant-se en una memòria principal compartida tant per a les dades com per a les instruccions dels programes.

Els quatre blocs principals d'aquesta arquitectura són:
1. **Unitat Central de Procés (CPU):** Encarregada d'interpretar i processar les instruccions, així com de controlar la resta del sistema.
2. **Memòria Principal (RAM):** Emmagatzema temporalment tant les dades com les instruccions dels programes que s'estan executant.
3. **Mòdul o Unitats d'Entrada/Sortida (E/S o I/O):** Interfície de comunicació que gestiona l'intercanvi d'informació amb els **perifèrics** externs i la **memòria auxiliar** (emmagatzematge secundari).
4. **Bus del sistema:** Conjunt de línies de connexió que comuniquen tots els components anteriors, dividit funcionalment en tres busos:
   * **Bus d'adreces:** Indica la ubicació física de memòria o del dispositiu d'E/S on es vol llegir o escriure.
   * **Bus de dades:** Transporta la informació binària (dades i instruccions) entre els components.
   * **Bus de control:** Transmet els senyals de sincronització i ordres de lectura/escriptura per coordinar totes les operacions.

## 4. La Unitat Central de Procés (CPU)
La **CPU** (*Central Processing Unit*) és el component encarregat del control i l'execució de les operacions. Internament es compon de quatre blocs fonamentals:

$$\text{CPU} = \text{Unitat de Control} + \text{ALU} + \text{Registres} + \text{Memòria Cau}$$

### 4.1. Unitat de Control (CU)

Actua com el "director d'orquestra" del processador, orientant l'execució de les instruccions i controlant el flux d'informació entre la CPU, la memòria i els mòduls d'E/S.

* **Elements i registres interns de la CU:**
  * **Comptador de programa (PC, *Program Counter*):** Emmagatzema l'adreça de memòria de la següent instrucció que s'ha d'executar.
  * **Registre d'instrucció (IR, *Instruction Register*):** Conté la instrucció actual que s'està descodificant i processant.
  * **Registre d'estat (*Flags*):** Emmagatzema indicadors binaris sobre el resultat de les operacions (desbordament, resultat zero, signe negatiu, acarrejament, etc.).
  * **Descodificador:** Interpreta el codi d'operació (*opcode*) de la instrucció emmagatzemada a l'IR.
  * **Controlador:** Genera els senyals elèctrics de control (microordres) necessaris per activar els circuits corresponents.
  * **Rellotge:** Genera polsos elèctrics periòdics per sincronitzar tot el procés i assegurar que les operacions s'executin en l'ordre i el moment exactes.

### 4.2. Unitat Aritmeticològica (ALU)
L'**ALU** (*Arithmetic Logic Unit*) és el circuit digital encarregat de realitzar les operacions matemàtiques i lògiques sobre els operands.

* **Operacions aritmètiques:** Suma, resta, multiplicació, divisió, etc.
* **Operacions lògiques:** AND, OR, NOT, XOR, comparacions, desplaçaments de bits, etc.
* **FPU (*Floating-Point Unit*):** L'ALU treballa principalment amb nombres enters; per processar operacions complexes amb nombres reals (en coma flotant), els processadors incorporen una unitat especialitzada anomenada FPU.

### 4.3. Registres del processador
Els **registres** són petites unitats de memòria ultraràpides integrades directament dins de cada nucli de la CPU.

* **Característiques:** Són les memòries més ràpides de tot el sistema (encara més ràpides que la memòria cau), tenen una capacitat molt reduïda, són **volàtils** i estan construïts amb circuits biestables (*flip-flops*).
* **Funció:** Emmagatzemen temporalment dades, operands, adreces de memòria i instruccions que s'estan utilitzant en aquell instant precís durant l'execució.
* **Arquitectura x86 (32 bits):** Inclou registres de propòsit general (com `EAX`, `EBX`, `ECX`, `EDX`, que es poden subdividir en parts de 16 bits com `AX` o de 8 bits com `AH` i `AL`), registres d'índex (`ESI`, `EDI`) i punters de pila (`ESP` - *Stack Pointer*, `EBP` - *Base Pointer*).

### 4.4. El cicle d'execució d'una instrucció
Per executar cada instrucció d'un programa, la CPU segueix de manera repetitiva i sincronitzada un cicle d'instrucció compost per les sis fases següents:

1. **Lectura (*Fetch*):** La Unitat de Control obté la instrucció des de la memòria RAM a partir de l'adreça apuntada pel Comptador de Programa (`PC`) i la carrega al Registre d'Instrucció (`IR`). Tot seguit, el `PC` s'incrementa per apuntar a la instrucció següent.
2. **Descodificació (*Decode*):** El descodificador de la CU interpreta el codi d'operació (*opcode*) de la instrucció emmagatzemada a l'`IR` per determinar quina acció cal realitzar.
3. **Càlcul d'adreces d'operands:** Es determinen les adreces eficaces de memòria o els registres on es troben les dades (operands) necessàries per a l'operació.
4. **Captura d'operands (*Operand Fetch*):** Es llegeixen els valors dels operands des de la memòria principal o des dels registres interns.
5. **Execució (*Execute*):** La CU envia els senyals de control adients i l'ALU (o la FPU) executa l'operació matemàtica o lògica indicada sobre els operands.
6. **Escriptura del resultat (*Writeback*):** El resultat obtingut s'emmagatzema al registre destí o a la posició de memòria RAM corresponent, i s'actualitzen els indicadors del Registre d'Estat (*flags*).

### 4.5. Especificacions tècniques d'una CPU
A l'hora d'analitzar, seleccionar o auditar un processador, cal avaluar els paràmetres següents:

* **Família i gamma:** Identifica l'arquitectura i el segment d'ús (exemples: Intel Core, AMD Ryzen per a consum; **Intel Xeon** i **AMD EPYC** per a servidors; **AMD Ryzen PRO** per a entorns empresarials).
* **Socket (sòcol):** Tipus de connexió física i elèctrica entre el xip de la CPU i la placa base (exemples: `Intel LGA1851`, `AMD AM5`).
* **Tecnologia de fabricació (litografia):** Mesurada en nanòmetres (`3 nm`, `5 nm`, `7 nm`, etc.). Indica la mida dels transistors; processos més reduïts permeten augmentar la densitat de transistors i millorar l'eficiència energètica.
* **Nombre de nuclis (*cores*):** Unitats de processament independents dins d'un mateix encapsulat (`2`, `4`, `8`, `16`...). Cada nucli pot executar instruccions de manera autònoma.
* **Nombre de fils (*threads*):** Fluxos d'execució simultanis (`4`, `8`, `16`, `32`...). Mitjançant la tecnologia **SMT** (*Simultaneous Multithreading*, anomenada **Hyper-Threading** per Intel i **SMT** per AMD), un sol nucli físic pot gestionar múltiples fils alhora (per exemple, una CPU de 4 nuclis i 8 fils gestiona 2 fils per nucli).
* **Freqüència de rellotge:** Nombre de cicles de rellotge per segon, mesurat en gigahertzs (`GHz`). Es distingeix entre la **freqüència base** (funcionament nominal) i la **freqüència turbo** (màxima freqüència puntual sota alta càrrega).
* **TDP (*Thermal Design Power*):** Potència tèrmica de disseny expressada en watts (`W`). Indica la quantitat màxima de calor de referència que genera el processador i que el sistema de refrigeració (dissipador d'aire o líquid) ha de ser capaç d'evacuar.
* **Memòria cau integrada:** Quantitat de memòria L1, L2 i L3 disponible.
* **Processador gràfic integrat (iGPU / APU):** Circuit gràfic inclòs dins el mateix encapsulat de la CPU que permet generar sortida de vídeo sense necessitat d'una targeta gràfica dedicada (és una solució més assequible però menys potent). Els termes **iGPU** (*Integrated GPU*) i **APU** (*Accelerated Processing Unit*, denominació comercial d'AMD) fan referència al mateix concepte.

> **Nota / Important:** El valor del **TDP** condiciona directament l'elecció del sistema de refrigeració. Instal·lar un dissipador amb una capacitat de dissipació inferior al TDP del processador provocarà sobreescalfament (*thermal throttling*) o l'apagada de seguretat de l'equip.

## 5. Jerarquia i tipus de memòria
Els sistemes informàtics organitzen la memòria de manera jeràrquica per equilibrar tres factors oposats: **velocitat**, **capacitat** i **cost**. Com més a prop de la CPU es troba una memòria, més ràpida i cara és per byte, però menor és la seva capacitat.

### 5.1. Memòria Cau (*Cache*)
És una memòria volàtil molt ràpida i de poca capacitat integrada dins del mateix encapsulat de la CPU. Emmagatzema còpies de dades i instruccions de la RAM que el processador utilitza freqüentment o que preveu necessitar aviat, reduint així els temps d'espera d'accés a la memòria principal.

* **Tecnologia:** Utilitza memòria **SRAM** (*Static Random-Access Memory*, no confondre amb SDRAM). És més ràpida i costosa que la DRAM i manté les dades mentre tingui corrent elèctric sense necessitat de cicles de refresc periòdic.
* **Nivells de memòria cau:**
  * **L1 (Nivell 1):** La més petita i ràpida, integrada dins de cada nucli. Capacitat habitual de `32-128 KB` per nucli i latència d'`1 ns`.
  * **L2 (Nivell 2):** Capacitat intermèdia, generalment dedicada per nucli. Entre `256 KB` i `2 MB` per nucli, amb una latència de `3-5 ns`.
  * **L3 (Nivell 3):** La més gran i lenta dels tres nivells, habitualment compartida entre tots els nuclis de la CPU. Entre `8` i `64 MB` totals, amb una latència de `10-20 ns`.

> **Nota / Important:** No totes les arquitectures de CPU disposen dels tres nivells de memòria cau; segons el disseny i la gamma del xip, poden integrar només L1, L1 i L2, o la configuració completa L1, L2 i L3.

### 5.2. Memòria Principal (RAM)
La memòria **RAM** (*Random Access Memory*) emmagatzema de forma volàtil el sistema operatiu, les aplicacions i les dades en ús.

* **Tecnologia actual:** Es basa en **DRAM** (*Dynamic RAM*), concretament en **SDRAM** (*Synchronous DRAM*):
  * **DRAM:** Emmagatzema cada bit (`0` o `1`) com a càrrega elèctrica en petits condensadors. Com que els condensadors es descarreguen amb el temps, necessita un **refresc periòdic** constant per no perdre la informació.
  * **SDRAM:** Treballa de manera sincronitzada amb el senyal de rellotge del sistema.
* **Característiques tècniques principals:**
  * **Format físic:** **DIMM** per a ordinadors d'escriptori i servidors, i **SO-DIMM** (més compacte) per a ordinadors portàtils i mini-PC.
  * **Connexió (nombre de pins/contactes):** Varia segons la generació per evitar errors d'inserció física (exemples històrics i actuals: SIMM de 30 i 72 pins; DIMM de 168, 184, 240 i 288 pins; SO-DIMM de 144, 200 i 204 pins).
  * **Generació:** `DDR3`, `DDR4`, `DDR5`, etc. (incompatibles físicament i elèctricament entre si).
  * **Capacitat:** `8 GB`, `16 GB`, `32 GB`, etc., per mòdul.
  * **Velocitat de transferència:** Es mesura en **MT/s** (milions de transferències per segon), tot i que comercialment sovint s'expressa en MHz (exemple: `DDR5-5600`).
  * **Latència:** Temps de resposta des que es sol·licita una dada fins que la memòria la lliura.
  * **ECC vs. Non-ECC:** Les memòries **ECC** (*Error-Correcting Code*) incorporen circuits addicionals capaços de detectar i corregir automàticament errors d'un bit en les dades emmagatzemades. Són més cares i fiables, imprescindibles en servidors i estacions de treball crítiques.

> **Nota / Important:** Si es barregen mòduls de memòria RAM de diferents velocitats en una mateixa placa base, tots els mòduls passaran a funcionar a la freqüència comuna més baixa suportada, i en alguns casos pot provocar inestabilitat o incompatibilitats d'arrencada.

#### Adreçament de la memòria RAM
La memòria RAM s'organitza com una matriu de posicions o cel·les, cadascuna identificada per una adreça única. El **bus d'adreces** transporta l'adreça de la cel·la a la qual la CPU vol accedir.

* Amb una amplada del bus d'adreces de $n$ bits es poden generar $2^n$ adreces diferents.
* Habitualment, cada adreça de memòria apunta a **1 byte (8 bits)** d'informació.
* Per tant, l'amplada del bus d'adreces determina la quantitat màxima de memòria física que el sistema pot adreçar:

```text
Bus de  3 bits  -->  2^3  adreces = 8 bytes
Bus de 32 bits  -->  2^32 adreces = 4.294.967.296 bytes = 4 GiB (4 GB)
Bus de 64 bits  -->  2^64 adreces = 16 EiB (16 EB, límit teòric)
```

### 5.3. Memòries no volàtils (ROM i derivades)
Aquestes memòries mantenen la informació emmagatzemada encara que es talli el subministrament elèctric:

| Tipus de memòria | Característiques de gravació i esborrat | Aplicacions i exemples habituals |
| :--- | :--- | :--- |
| **ROM** (*Read-Only Memory*) | Només lectura; gravada de fàbrica de manera permanent. | Firmware fix de dispositius electrònics i BIOS dels primers ordinadors. |
| **PROM** (*Programmable ROM*) | Es pot programar una única vegada mitjançant un gravador especial. | Firmware de dispositius electrònics antics fabricats en sèries curtes. |
| **EPROM** (*Erasable PROM*) | Esborrable exposant el xip a **llum ultraviolada** (a través d'una finestra de quars) i reprogramable. | Xips de BIOS i firmware en entorns de desenvolupament o manteniment antic. |
| **EEPROM / E²PROM** (*Electrically Erasable PROM*) | Es pot esborrar i reprogramar mitjançant polsos elèctrics sense treure el xip del circuit. | Emmagatzematge de configuracions, microcontroladors i petits firmwares. |
| **Memòria Flash** | Derivada de l'EEPROM; permet llegir i escriure per blocs a alta velocitat. | Xips **UEFI/BIOS** moderns, unitats **SSD**, memòries USB i targetes SD. |

### 5.4. Altres tipus de memòria del sistema
* **Memòria secundària (o auxiliar):** Destinada a l'emmagatzematge massiu i permanent de dades. És no volàtil, té molta més capacitat que la RAM, però és significativament més lenta. Inclou tecnologies magnètiques (**HDD**), òptiques (**Blu-ray**, DVD) i d'estat sòlid (**SSD** SATA/NVMe, pendrives).
* **VRAM (*Video RAM* / GDDR):** Memòria d'alt rendiment utilitzada exclusivament per la targeta gràfica (**GPU**). Ofereix un gran ample de banda per processar textures, gràfics i càlculs en paral·lel (exemples: `GDDR6`, `GDDR7`).
* **CMOS RAM:** Petita memòria volàtil de baix consum present a la placa base que tradicionalment emmagatzemava els paràmetres de configuració de la BIOS (data, hora, ordre d'arrencada), no el codi de la BIOS en si. Es manté alimentada mitjançant una pila de botó (habitualment model `CR2032` de 3V) i es pot restablir als valors de fàbrica mitjançant un **jumper de reset** (Clear CMOS) o retirant la pila temporalment.

## 6. Evolució de la comunicació entre components (Xipset)
La manera com la CPU es comunica amb la memòria RAM, la targeta gràfica i els perifèrics ha evolucionat radicalment per eliminar colls d'ampolla.

### 6.1. Arquitectura antiga (Pont Nord i Pont Sud)
En les plaques base clàssiques, la gestió de les comunicacions recaia en un **xipset** dividit en dos xips diferenciats:

* **Northbridge (Pont Nord / *Memory Controller Hub*):** Situat prop del sòcol de la CPU (habitualment amb un dissipador d'alumini). Gestionava les comunicacions d'alta velocitat: l'enllaç amb la CPU a través del **FSB** (*Front-Side Bus*), el controlador de memòria RAM i el bus gràfic d'alta velocitat (AGP o PCI Express).
* **Southbridge (Pont Sud / *I/O Controller Hub*):** Situat a la part inferior de la placa base. Gestionava els dispositius d'entrada/sortida més lents: ranures PCI, ports IDE/SATA, USB, Ethernet, còdec d'àudio, memòria CMOS i el xip **Super I/O** (encarregat de ports llegats com sèrie, paral·lel, disquetera, teclat/ratolí i la memòria Flash ROM de la BIOS).

### 6.2. Arquitectura actual
Per reduir al màxim la latència i augmentar l'ample de banda, els fabricants han integrat dins de la mateixa **CPU** la majoria de les funcions que abans realitzava el *Northbridge*:

* **Integrat a la CPU:**
  * Controlador de memòria RAM (comunicació directa amb els mòduls DDR4/DDR5).
  * Línies **PCI Express (PCIe)** d'alta velocitat destinades principalment a la targeta gràfica dedicada i unitats SSD NVMe principals.
* **Funcions del Xipset actual (PCH - *Platform Controller Hub*):**
  * Substitueix l'antic *Southbridge* i es connecta directament a la CPU mitjançant un bus dedicat d'alta velocitat (com **DMI** en Intel).
  * Gestiona les connexions perifèriques i d'expansió secundàries: ports **USB**, ports **SATA**, línies **PCIe** addicionals, controladores de xarxa (Ethernet/Wi-Fi), àudio i interfícies de sistema.

## Exercicis d'autoavaluació

Respon el [qüestionari 1](../exercicis/ex001-questionari.md) per consolidar els conceptes del tema.

## 7. La màquina senzilla
La **màquina senzilla** és una estructura de processador molt bàsica i educativa, pensada per entendre el funcionament intern d'una CPU sense la complexitat dels microprocessadors moderns. Es tracta d'una eina desenvolupada per **Bryan Pierre** en el seu TFG a la Universitat de Girona, sota llicència pública **GNU General Public License v3.0** (M0371 - Bloc 1 - Fonaments de maquinari, CA 1.1 i 1.3).

### 7.1. Arquitectura i blocs principals
El diagrama de la màquina senzilla agrupa el maquinari en tres grans àmbits (memòria, unitat de control i registres de control, i ALU amb els seus registres), connectats mitjançant senyals de control i busos de dades/adreces:

* **Memòria RAM:** Emmagatzema instruccions i dades en un espai compartit. Disposa d'un bus d'adreces de `7` bits, la qual cosa permet adreçar $2^7 = 128$ posicions de memòria (`0` a `127`).
* **Unitat de control i registres de control (`16` bits):** Coordina els senyals de lectura/escriptura, el comptador de programa (`PC`), el multiplexor (`MUX`), la descodificació dels camps de la instrucció i els senyals de càrrega/operació.
* **Unitat aritmèticològica (ALU) i registres operatius:** Rep els operands des dels registres `A` i `B` (busos de `16` bits), executa l'operació indicada i actualitza l'indicador de zero (`FZ`).

### 7.2. Registres, senyals i bits de control
La unitat de control gestiona un conjunt de registres i línies de control per governar cada pas de l'execució:

* **$\overline{\text{L}}/\text{E}$ (lectura / escriptura):** Bit indicador que determina si s'ha de **llegir** (`0`) o **escriure** (`1`) a la memòria RAM.
* **PC (*Program Counter*):** Comptador de programa que apunta a l'adreça de la següent instrucció (amb increment `@+1 -> PC` quan correspon).
* **Camps de la instrucció (`16` bits totals):**
  * **D (adreça destí):** `7` bits.
  * **F (adreça origen):** `7` bits.
  * **CO (codi d'operació):** `2` bits, la qual cosa permet codificar $2^2 = 4$ operacions diferents.
* **Senyals de càrrega des de memòria (`M -> IR`, `M -> A`, `M -> B`):** Indiquen si cal gravar als registres corresponents els valors que arriben des dels busos de dades provinents de la RAM.
* **Flag `FZ` i senyal `Z -> FZ`:** L'ALU executa una operació i actualitza `FZ` si `Z -> FZ` està actiu. Quan el resultat de l'ALU és `0` i `Z -> FZ = 1`, `FZ` passa a `1`; altrament es manté el valor anterior (`0` o `1`).
* **$\text{ALU}_{1-0}$:** Senyal de control de `2` bits que selecciona l'operació a executar a l'ALU.

> **Nota / Important:** A la memòria RAM, si $\overline{\text{L}}/\text{E} = 0$ (lectura), el contingut de la posició indicada pel bus d'adreces es bolca cap a la **Sortida** a través del bus de dades; si $\overline{\text{L}}/\text{E} = 1$ (escriptura), es guarda el valor de l'**Entrada** a la posició indicada.

### 7.3. El multiplexor (`MUX`)
El multiplexor de `4` entrades (controlat per `MUX_{1-0}`) selecciona quina adreça de `7` bits s'envia cap a la memòria RAM en cada cicle de rellotge, permetent alternar entre la lectura de la instrucció i l'accés als operands:

| Valor MUX_{1-0} | Sortida seleccionada (adreça de 7 bits) |
| :---: | :--- |
| 00b (0) | Següent instrucció (PC) |
| 01b (1) | 0 (no es fa servir) |
| 10b (2) | Adreça d'origen (F) |
| 11b (3) | Adreça de destí (D) |

### 7.4. Conjunt d'instruccions acceptades
La màquina senzilla treballa amb un repertori molt reduït de `4` instruccions (enfront de les centenars d'instruccions i milers de variants de les CPU modernes):

| Instrucció | Càlcul / Funció | Sortida (ALU) | Flag Z (FZ) |
| :--- | :--- | :--- | :--- |
| **MOV F, D** | $D = F$ | $O = B(F)$ | $FZ = (B == 0)$ |
| **ADD F, D** | $D = F + D$ | $O = A(D) + B(F)$ | $FZ = (A + B == 0)$ |
| **CMP F, D** | Compara $F == D$ | — | $FZ = (A == B)$ |
| **BEQ D** | *Branch if Equal* (salta si són iguals): si $FZ == 1$, salta a D | — | — |

### 7.5. Cicle d'execució i simulació
En un resum simplificat, l'execució d'instruccions segueix aquestes etapes sota el control del rellotge (*clock speed*, per exemple `6 Hz`, `12 Hz` o `25 Hz` en el simulador):

1. Cercar la següent instrucció (**Fetch**).
2. Analitzar què cal fer amb la instrucció (**Decode**).
3. Carregar els operands.
4. Executar l'operació a l'ALU.
5. Gestionar els resultats.
6. Passar a la següent instrucció.

#### Exemple pràctic de simulació i bucles
En el simulador es pot carregar un programa en assemblador i dades a la RAM (amb controls com `Clock -`, `Clock +`, `Reset` i `Kill`):

* **Instruccions d'exemple:** `mov 100, 103`, `add 101, 103`, `cmp 103, 102`, `beq 6`, `cmp 103, 103`, `beq 0` (amb dades inicials, per exemple: `[100] = 4`, `[101] = 1`, `[102] = 8`).
* **Risc de bucle infinit:** Si la comparació `cmp 103, 102` no fa que el programa surti del salt cap a l'inici (per exemple, en el plantejament de les diapositives on es torna a `beq 0`), el programa pot quedar atrapat en un bucle infinit. Per fer que finalitzi cal ajustar la lògica de sortida/salt perquè, quan es compleixi la condició (per exemple, en arribar a `8`), salti a l'adreça de finalització (`beq 6`) en lloc de reiniciar el cicle.

### 7.6. Comparativa: Màquina senzilla vs. CPU actual
Tot i que el principi bàsic de **fetch – decode – execute** es conserva, les CPU actuals afegeixen una complexitat molt superior:

* **Repertori d'instruccions:** `4` instruccions bàsiques (`MOV`, `ADD`, `CMP`, `BEQ`) a la màquina senzilla davant de centenars d'instruccions (i milers de variants amb extensions en arquitectures com `x86-64`).
* **Extensions habituals en CPU actuals:** Coma flotant, **SIMD / vectors** (vídeo, imatges, IA, càlcul científic), criptografia i virtualització.
* **Escalabilitat:** Múltiples nuclis, diferents nivells de memòria cau i mecanismes avançats d'optimització.

## Exercicis d'autoavaluació

Podeu practicar i fer l'activitat amb aquesta [pàgina web](https://ms.udg.edu/).

Fes l'[activitat 1](../practiques/ra1-activitat1.md) per practicar els conceptes.

Respon el [qüestionari 2](../exercicis/ex002-questionari.md) per consolidar els conceptes del tema.

## 8. Subsistema d'Entrada/Sortida (E/S) i perifèrics
El **subsistema d'E/S** és el conjunt de maquinari i programari que comunica la CPU i la memòria RAM amb els perifèrics i l'emmagatzematge extern. Respon al desfasament crític de velocitat entre el processador (nanosegons) i el món exterior o els dispositius mecànics/humans (mil·lisegons), aïllant la CPU de la lentitud i la complexitat del maquinari extern.

### 8.1. Arquitectura de comunicació i capes
La comunicació amb els perifèrics mai és directa: es reparteix en tres grans àmbits:

* **Subsistema d'E/S (dins del PC):** Inclou els **drivers** (programari traductor de codi), els **controladors d'E/S o *host*** (maquinari, com SATA, USB, PCIe o xarxa) i la **interfície amb la CPU** (busos, registres i mecanismes d'atenció).
* **Enllaç físic (fora del PC):** Ports, connectors i cablejat que transporten les dades i els senyals.
* **Dispositiu extern:** Inclou el **controlador del perifèric** (xip físic que transforma el codi en senyals o voltatge) i el perifèric en si.

El flux de col·laboració entre capes segueix aquest ordre lògic: **Sistema Operatiu** (ordre inicial) → **Driver** (traducció digital) → **Controlador** (senyals/voltatge) → **Perifèric** (acció física).

### 8.2. Mecanismes d'atenció i transferència de dades
Per gestionar quan un dispositiu necessita atenció i com es mouen les dades, s'utilitzen tres mecanismes que **no són excloents** i es poden combinar:

* **Polling (enquesta activa / E/S programada):** La CPU consulta contínuament el registre d'estat del mòdul d'E/S en un bucle (*busy waiting*) fins que el bit `Ready` és `1`. És senzill i no requereix maquinari complex d'interrupcions, però malbarata CPU i dificulta la multitasca (habitual en botons o sensors simples en microcontroladors).
* **Interrupcions (IRQ / INT, avís asíncron):** El perifèric envia un senyal físic per avisar la CPU quan requereix atenció. La CPU desa registres i `PC` a la pila (*stack*, canvi de context), executa la rutina **ISR** (*Interrupt Service Routine*) i reprèn el programa. Elimina l'espera activa, però afegeix *overhead* i risc d'*interrupt storm* (teclat, ratolí, xarxa baixa/mitjana).
* **DMA (*Direct Memory Access*):** Un controlador especialitzat (**DMAC**) transfereix blocs de dades directament entre el perifèric i la RAM (**Bus Mastering** / robatori de cicle) un cop la CPU el configura (origen, destí i mida). Allibera la CPU en transferències massives, tot i que afegeix complexitat de maquinari i competència pel bus (SSD/NVMe, GPU, xarxes d'alta velocitat).

| Mecanisme | Ús de CPU | Complexitat HW | Cas d'ús ideal |
| :--- | :--- | :--- | :--- |
| **Polling** | Alt (bucle actiu) | Baixa | Microcontroladors, botons i sensors bàsics |
| **IRQ** | Mitjà (canvi de context) | Baixa / mitjana | Teclat, ratolí, xarxa de velocitat baixa o mitjana |
| **DMA** | Gairebé nul (delegat) | Alta | Discos SSD/NVMe, GPU, xarxes Gigabit / 10GbE |

#### Col·laboració DMA + IRQ (exemple: descàrrega d'un fitxer)
1. **Recepció:** La targeta de xarxa rep les dades i les desa al buffer (FIFO).
2. **Configuració:** La CPU configura el DMAC de xarxa per moure el bloc a la RAM.
3. **Transferència:** El DMAC copia les dades del buffer a la RAM sense intervenció byte a byte de la CPU.
4. **Notificació:** En acabar, el DMAC de xarxa envia una **IRQ** a la CPU.
5. **Emmagatzematge:** El SO configura el DMAC del disc per passar les dades de la RAM a l'SSD/HDD (i rep l'avís en finalitzar).

### 8.3. Buffers i gestió de velocitats
Un **buffer** és una memòria temporal (a la RAM o al controlador) que esmorteix la diferència de ritme entre dispositius:

* **Overrun:** Es perden dades si el buffer s'omple més ràpid del que es buida.
* **Underrun:** Falta fluïdesa de dades si el buffer es buida abans de rebre'n de noves.
* **Exemples habituals:** Buffer de teclat, cau de disc (SSD, per a ràfegues o *bursts*) i sockets de xarxa (RX/TX).

### 8.4. Ecosistema de perifèrics i transmissió de dades
Segons la direcció i funció, els perifèrics s'agrupen en **Entrada** (teclat, ratolí, escàner), **Sortida** (monitor, impressora, altaveus), **E/S bidireccionals** (pantalla tàctil, ulleres VR), **Emmagatzematge** (HDD, memòria USB) i **Comunicació** (router, targeta de xarxa).

En la transmissió, els busos **paral·lels** clàssics (com LPT o IDE) patien *clock skew* (desfase) i *crosstalk* (interferències) entre línies; els estàndards actuals (USB, PCIe, SATA) aposten per **comunicació sèrie** d'alta velocitat.

### 8.5. Anatomia d'una connexió, ports i interfícies externes
Cal distingir quatre conceptes que sovint es barregen:

* **Connector (mascle):** Element físic a l'extrem del cable.
* **Port (femella):** Receptacle o presa física al xassís o dispositiu.
* **Interfície:** Estàndard d'especificacions físiques i elèctriques.
* **Protocol:** Regles de comunicació lògica (per exemple, USB MSC o NVMe).

> **Nota / Important:** La forma física del connector no determina per si sola la versió, el protocol ni la velocitat. Un port amb forma USB-C no implica necessàriament Thunderbolt.

#### Ports externs i vídeo digital
* **Reconeixement habitual:** USB Type-A, USB Type-C, RJ45 (Ethernet), HDMI, DVI, DisplayPort, VGA (DE-15), Jack 3,5 mm i PS/2.
* **HDMI vs. DisplayPort:** L'HDMI domina l'audiovisual domèstic i les consoles (vídeo + àudio multicanal); el DisplayPort està molt orientat a PC i monitors *gaming* (altes freqüències de refresc, FreeSync/G-Sync i connexió en cadena o *daisy chaining*).
* **Connectors USB:** Type-A, Type-B, Mini-USB (Mini-B), Micro-USB (Micro-B), USB 3.x Micro-B i Type-C. Evolució de velocitat: USB 1.1 (`12 Mbit/s`), USB 2.0 (`480 Mbit/s`), USB 3.x (`5`, `10` o `20 Gbit/s`) i USB4 (`20/40/80 Gbit/s`).
* **Thunderbolt:** Tecnologia de comunicació (no només el connector). Passa de Mini DisplayPort (TB1 fins a `10 Gbit/s`, TB2 fins a `20 Gbit/s`) a USB Type-C (TB3/TB4 fins a `40 Gbit/s`, TB5 fins a `80 Gbit/s` bidireccionals i fins a `120 Gbit/s` asimètrics per a vídeo), combinant dades, vídeo, *daisy chain* i alimentació.

### 8.6. Connexions internes i slots d'expansió
A la placa base conviuen ranures de memòria i expansió (DIMM, PCIe x16/x1, M.2, i històriques com PCI o AGP), alimentació (**ATX 24 pins**, **CPU_EPS 4+4 pins**) i capçaleres (**Front Panel / F_PANEL**, **USB intern**).

#### Evolució PCI → AGP → PCIe
* **PCI:** Bus paral·lel compartit (habitualment 32 bits, `133 MB/s` a 33 MHz).
* **AGP:** Bus paral·lel dedicat per a gràfics (fins a `2,1 GB/s` a AGP 8x).
* **PCI Express (PCIe):** Sèrie punt a punt amb carrils (*lanes*) independents (`x1`, `x4`, `x8`, `x16`), retrocompatible i amb negociació de generació i carrils. Velocitat aproximada per carril i sentit: PCIe 1.0 (`250 MB/s`), 2.0 (`500 MB/s`), 3.0 (`1 GB/s`), 4.0 (`2 GB/s`), 5.0 (`4 GB/s`) i 6.0 (`8 GB/s`).

### 8.7. Emmagatzematge: unitats, connectors i formats M.2
* **Tipus d'unitats:** **HDD SATA** (mecànic, SATA, ATA), **HDD SAS** (mecànic, SAS, SCSI, habitual en servidors), **SSHD** (HDD + memòria flash de cau, SATA, ATA), **SSD SATA 2,5"**, **SSD M.2 SATA** i **SSD M.2 NVMe** (flash, format M.2, interfície PCIe, protocol NVMe).
* **Connectors de placa base:** **PATA / IDE** (40 pins, cinta ampla), **SATA** (7 pins de dades; 22 pins totals amb els 15 d'alimentació) i **M.2** (fins a 75 pins segons *key*, pot suportar SATA o PCIe). **SAS** utilitza connectors de 29 pins (continu físicament entre zones, a diferència del separador de SATA).
* **M.2 no és sinònim de NVMe:** M.2 és el format físic; SATA o PCIe són la interfície; AHCI, ATA o NVMe són el protocol. Un **M.2 SATA** arriba a `~550 MB/s` (protocol ATA), mentre que un **M.2 NVMe** aprofita PCIe (per exemple, PCIe 4.0 x4).
* **Keys (osques) M.2:** **B Key** (habitualment SATA o PCIe fins a x2), **M Key** (habitual en NVMe PCIe x4) i **B+M Key** (molt habitual en M.2 SATA i alguns PCIe x2).

### 8.8. Comunicació sense fils i resum final
* **Wi-Fi:** Xarxes locals i alta capacitat.
* **Bluetooth:** Curta distància i perifèrics.
* **NFC:** Comunicació a molt curta distància.

En síntesi, el subsistema d'E/S combina **Polling/IRQ** (notificació), **DMA i buffers** (transferència i ritmes), **interfícies sèrie/sense fils** (USB, PCIe, SATA, Thunderbolt, Wi-Fi/Bluetooth/NFC) i **connectors físics** (USB-C, M.2, SATA) sota el control del *driver* i el maquinari.

## Exercicis d'autoavaluació

Fes l'[activitat 2](../practiques/ra1-activitat2.md) per practicar els conceptes.

Respon el [qüestionari 3](../exercicis/ex003-questionari.md) per consolidar els conceptes del tema.

Respon el [qüestionari 4](../exercicis/ex004-questionari.md) per consolidar els conceptes del tema.

Fes l'[activitat 3](../practiques/ra1-activitat3.md) per practicar els conceptes.

## 9. Comunicacions sense fils entre dispositius
Les **comunicacions sense fils** permeten la transmissió de dades mitjançant **ones electromagnètiques** (principalment radiofreqüències i microones, o llum infraroja en casos molt concrets) utilitzant l'aire com a medi no guiat. S'emmarquen dins del mòdul M0371 (CA 1.9) i ofereixen mobilitat, flexibilitat, desplegament ràpid i menor cost de cablejat, a canvi de reptes com interferències, atenuació per obstacles, ample de banda compartit, latència variable i més exposició a amenaces de seguretat.

### 9.1. Models de xarxa i fonaments físics de l'ona
Per situar les tecnologies sense fils dins de l'arquitectura de xarxes, cal tenir en compte la correspondència entre els models **OSI** (7 capes: Física, Enllaç de dades, Xarxa, Transport, Sessió, Presentació, Aplicació) i **TCP/IP** (4 capes: Accés a la xarxa, Internet, Transport, Aplicació). La majoria d'estàndards *wireless* operen principalment en les capes **Física** i d'**Enllaç de dades** (Accés a la xarxa).

* **Modulació i demodulació:** El senyal digital o d'informació es combina amb una ona portadora (per exemple, modulant-ne l'amplitud o la freqüència) a l'emissor i es recupera al receptor.
* **Paràmetres de l'ona:** Les ones electromagnètiques es desplacen a la velocitat de la llum i es relacionen mitjançant la **freqüència** ($f$, en hertzs, nombre de cicles per segon) i la **longitud d'ona** ($\lambda$, distància entre dos punts homòlegs consecutius). Com més alta és la freqüència, més curta és la longitud d'ona: permet més cabal teòric, però té menor abast i pitjor penetració en obstacles.
* **Abast, velocitat i interferències:** L'abast és la distància màxima útil del senyal; la velocitat és el volum de dades per unitat de temps; les interferències i l'atenuació (obstacles, dispositius propers o saturació de canal) degraden la qualitat de l'enllaç.

#### Classificació per cobertura
* **WPAN** (*Wireless Personal Area Network*): Abast curt (aproximadament `1-10 m`), com Bluetooth.
* **WLAN** (*Wireless Local Area Network*): Àmbit local (orientativament `10-100 m` en entorns favorables), com Wi-Fi.
* **WMAN** (*Wireless Metropolitan Area Network*): Cobertura urbana o metropolitana (fins a `50 km`), com WiMAX.
* **WWAN** (*Wireless Wide Area Network*): Cobertura extensiva o global, com xarxes mòbils (`4G`/`5G`) i satèl·lit.

> **Nota / Important:** En les diapositives apareixen algunes imprecisions que cal corregir en estudiar:
> * **Wi-Fi 1/2/3:** La denominació comercial oficial de la Wi-Fi Alliance comença a **Wi-Fi 4** (`802.11n`); els estàndards `802.11a`, `802.11b` i `802.11g` no van rebre numeració comercial retroactiva oficial.
> * **Canals a 2,4 GHz:** No és cert que a Europa hi hagi 4 canals totalment independents amb amplada estàndard de 20-22 MHz; la regla clàssica lliure de solapament és **1, 6 i 11** (tot i que en espectres molt concrets es parla de combinacions alternatives com 1, 5, 9 i 13 amb separacions reduïdes, que introdueixen solapament).
> * **Zigbee i Matter:** Zigbee no s'integra de forma nativa sense pont en Matter; requereix un *bridge*/hub compatible per traduir el protocol.
> * **Beamforming:** En el PDF apareix escrit com a "Confirmació de Feixos", que és un error de traducció; el terme correcte és **conformació de feixos** (*beamforming*).

### 9.2. Principals tecnologies i protocols sense fils

| Tecnologia / Protocol | Estàndard / Base | Abast i medi | Característiques clau | Aplicacions habituals |
| :--- | :--- | :--- | :--- | :--- |
| **Wi-Fi** | IEEE 802.11 | WLAN (mitjà) | Ràdio (2,4 / 5 / 6 GHz), alt cabal, suport multiusuari i seguretat WPA2/WPA3 | Xarxes domèstiques i empresarials, portàtils, *streaming* |
| **Bluetooth** | IEEE 802.15.1 (històric) | WPAN (curt, ~1-10 m) | *Classic* i *BLE* (baix consum), *pairing*, *piconet* i *scatternet* | Àudio, ratolins/teclats, *wearables*, IoT |
| **NFC** | *Near Field Communication* | Molt curt (< 10 cm) | Camp electromagnètic / RF; dispositius actius i passius; requereix autorització | Pagaments *contactless*, transport, control d'accés |
| **RFID** | *Radio Frequency Identification* | Curt a mitjà (segons freqüència) | Etiquetes actives/passives i lector; sense línia de visió directa; lectura múltiple | Logística, inventari, retail, identificació animal |
| **Infrarojos (IrDA)** | Comunicació òptica | Curt, línia de visió | Llum infraroja; no travessa murs ni obstacles; en desús per a dades generals | Comandaments antics, enllaços puntuals llegats |
| **Zigbee** | Orientat a IoT / malla | Curt-mitjà (baix consum) | Topologia centralitzada/malla amb *hub* o coordinador; ecosistemes madurs | Domòtica, il·luminació, sensors de baix consum |
| **Thread** | Orientat a IoT / IPv6 | Curt-mitjà (baix consum) | Xarxa en malla IPv6 distribuïda amb *border routers* i redundància | Llar intel·ligent, integració directa amb Matter |

#### Detalls operatius de les tecnologies no Wi-Fi
* **Bluetooth:** El procés d'*aparellament* (*pairing*) vincula dispositius compartint claus de seguretat. En una **piconet**, un dispositiu mestre (*master*/cap) coordina fins a diversos esclaus; en una **scatternet**, s'interconnecten piconets mitjançant nodes pont que combinen rols.
* **NFC:** El lector genera un camp electromagnètic que activa els elements passius (targetes o etiquetes) per intercanviar dades; l'abast reduït ajuda, però no substitueix l'autenticació ni el bloqueig del dispositiu.
* **RFID:** Permet lectures massives i automatitzades sense necessitat de veure l'etiqueta, amb alta durabilitat en entorns industrials.
* **Zigbee vs. Thread:** Zigbee depèn d'un *hub*/coordinador que pot esdevenir un punt únic de fallada si no hi ha redundància específica, mentre que Thread utilitza adreçament **IPv6** distribuït i *border routers* (com altaveus o *hubs* compatibles) per evitar un punt únic de fallada.

### 9.3. Xarxes Wi-Fi: estàndards, bandes i canals
Un **Punt d'Accés** (**AP**, *Access Point*) fa de pont entre el medi sense fils i la xarxa cablejada, i emet l'**SSID** (identificador del nom de la xarxa).

#### Evolució dels estàndards IEEE 802.11

| Estàndard | Nom comercial | Any (aprox.) | Bandes habituals | Velocitat teòrica màx. | Notes principals |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **802.11** | — | 1997 | 2,4 GHz | 2 Mbps | Especificació original |
| **802.11b** | — | 1999 | 2,4 GHz | 11 Mbps | Expansió inicial en 2,4 GHz |
| **802.11a** | — | 1999 | 5 GHz | 54 Mbps | Primer salt a 5 GHz |
| **802.11g** | — | 2003 | 2,4 GHz | 54 Mbps | Compatibilitat amb 802.11b i més cabal |
| **802.11n** | Wi-Fi 4 | 2009 | 2,4 / 5 GHz | 600 Mbps | Introdueix MIMO i canals de 40 MHz |
| **802.11ac** | Wi-Fi 5 | 2013-2014 | 5 GHz | 6,9 Gbps | Canals de 80/160 MHz i MU-MIMO de baixada |
| **802.11ax** | Wi-Fi 6 / 6E | 2019-2020 | 2,4 / 5 GHz (6E: +6 GHz) | 9,6 Gbps | OFDMA, alta densitat de clients i banda de 6 GHz a 6E |
| **802.11be** | Wi-Fi 7 | 2024 | 2,4 / 5 / 6 GHz | 46 Gbps | Canals de 320 MHz i MLO (*Multi-Link Operation*) |
| **802.11bn** | Wi-Fi 8 | En desenvolupament (~2028) | Per definir | Per definir | Prioritza fiabilitat, continuïtat i baixa latència |

#### Bandes de freqüència, canals i saturació
* **2,4 GHz:** Màxima penetració en parets i compatibilitat àmplia, però molt saturada i amb interferències (altres xarxes, Bluetooth, microones); 13 canals separats 5 MHz amb amplades de `20-22 MHz` que es solapen.
* **5 GHz:** Més ample de banda i menys interferències domèstiques que 2,4 GHz, amb menor abast a través de murs gruixuts.
* **6 GHz:** Més canals no solapats i absència de dispositius llegats, però abast més curt i requeriment de maquinari compatible.
* **Amplada de canal (*channel bonding*):** Passar de `20 MHz` a `40`, `80`, `160` o `320 MHz` (a 6 GHz en Wi-Fi 7) augmenta el cabal teòric màxim, però redueix el nombre de canals lliures i augmenta el risc d'interferències.
* **Interferències vs. saturació:** Les interferències provoquen talls i errors de trama; la saturació (massa dispositius compartint canal/temps) provoca lentitud i més latència. Per reduir-les: canviar de canal, prioritzar 5/6 GHz quan sigui viable i limitar connexions innecessàries.

### 9.4. Arquitectures, topologies i millores de rendiment
* **Mode Infraestructura:** Els clients es comuniquen a través d'un node central (router o AP) amb gestió centralitzada.
* **Mode Ad Hoc:** Connexió directa *peer-to-peer* entre dispositius sense AP central.
* **Ampliació de cobertura:** Un **AP cablejat** ofereix màxima velocitat i estabilitat; un **repetidor Wi-Fi** captura i reemet sense fils (fàcil d'instal·lar, però penalitza el rendiment); una xarxa **Mesh** connecta nodes sense fils (només el *gateway* requereix enllaç cablejat) amb rutes redundants, tot i que cada salt sense fils redueix el rendiment.
* **Roaming entre AP:** Transició contínua sota el mateix SSID i seguretat amb solapament de celles (aproximadament `15-20%`), agilitzada per **802.11k**, **802.11v** i **802.11r**.
* **MIMO (SU-MIMO i MU-MIMO):** Evoluciona des de **SISO** (1 antena, 1 flux) a múltiples antenes/fluxos (`2x2`, `2x3`, `4x4`). **SU-MIMO** concentra els fluxos en un sol client a la vegada; **MU-MIMO** atén múltiples clients simultàniament (només baixada a Wi-Fi 5 fins a 4 usuaris; baixada i pujada a Wi-Fi 6 fins a 8 usuaris, segons compatibilitat).
* **OFDMA:** Divideix el canal en subportadors (*subcarriers*) i unitats de recursos per atendre diversos clients en paral·lel, especialment útil en paquets petits i entorns densos.
* **Beamforming:** Orienta el feix del senyal cap al receptor en lloc de dispersar-lo uniformement.
* **MLO (*Multi-Link Operation*):** Funció de Wi-Fi 7 que permet a router i client compatibles usar diverses bandes o canals simultàniament (per exemple, 5 GHz i 6 GHz) per guanyar cabal, estabilitat i menys latència.

### 9.5. Seguretat Wi-Fi, riscos i bones pràctiques
Com que el medi aeri és compartit, la seguretat combina **xifratge** (confidencialitat i integritat) i **autenticació** (identitat del client/dispositiu).

#### Protocols i mètodes d'autenticació
* **WEP:** Protocol obsolet i insegur (basat en RC4); no s'ha d'utilitzar.
* **WPA:** Millora transitòria de WEP (RC4 + TKIP) amb mancances conegudes i obsolet.
* **WPA2:** Estàndard molt estès basat en **AES-CCMP**; segur si la contrasenya és robusta i el maquinari està actualitzat.
* **WPA3:** Incorpora autenticació **SAE** (més resistent a atacs de força bruta o diccionari) i millores de protecció en xarxes públiques compatibles.
* **OWE (*Enhanced Open*):** Aporta xifratge individualitzat en xarxes sense contrasenya compatibles.
* **Personal (PSK):** Clau compartida única per a tots els dispositius (àmbit domèstic).
* **Enterprise (802.1X / EAP):** Credencials o certificats individuals gestionats per un servidor d'autenticació (com **RADIUS** o Microsoft Entra ID), indicat per a empreses i centres.

#### Amenaces i mesures de protecció
* **Riscos habituals:** Intercepció de dades (*eavesdropping*), atacs de força bruta, *Man-in-the-Middle* (MitM), xarxes falses (*evil twin*), robatori de credencials i distribució de *malware* en xarxes obertes.
* **Mesures bàsiques a l'encaminador:** Canviar la contrasenya d'administració, modificar l'SSID, usar una contrasenya robusta, actualitzar el *firmware*, configurar **WPA2/WPA3**, desactivar **WPS** (per les seves vulnerabilitats històriques) i habilitar una xarxa de convidats.
* **Mesures complementàries i d'ús:** Activar **PMF** (protecció de trames de gestió), aplicar filtratge MAC (com a capa addicional, no substitutiva del xifratge), acotar el rang DHCP, ajustar la potència d'emissió, desactivar l'administració remota i **UPnP**, revisar clients connectats i, en xarxes públiques, verificar l'SSID, prioritzar **HTTPS** i emprar una **VPN** fiable.

## Exercicis d'autoavaluació

Respon el [qüestionari 5](../exercicis/ex005-questionari.md) per consolidar els conceptes de tot el que s'ha fet fins ara.