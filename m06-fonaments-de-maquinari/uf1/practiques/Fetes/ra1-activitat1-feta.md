## Activitat 1 - La màquina senzilla

Aquesta activitat es pot fer en parelles. Entregueu un sol .PDF responent a les següents qüestions.

Carregueu la següent informació al simulador de la [UdG](https://ms.udg.edu):

**Programa:**
add 110, 111
cmp 111, 112
beq 6
mov 111, 113
cmp 111, 113
beq 0

**Dades:**
110: 1
111: 0
112: 3

**A) Emprant el simulador, i només per les tres primeres instruccions del programa (no els tres primers *clocks*), detalleu a cada cicle de rellotge el què està passant a la simulació i documenteu-ho fent captures de pantalla.**

#### Base teòrica
Qualsevol cicle fonamental d'una CPU consisteix en ***Fetch – Decode – Execute*** (cercar, descodificar i executar).

1. **Fetch (Cerca):** Consulta la memòria RAM per obtenir la següent instrucció que toca executar i la desa al registre d'instruccions. Components implicats:
   * **RAM:** Emmagatzema tant les instruccions com les dades.
   * **Comptador de programa (PC):** Conté l'adreça de memòria de la següent instrucció.
   * **Busos d'adreces i de dades:** Canals per on circulen l'adreça sol·licitada i la instrucció llegida.
   * **Registre d'instruccions (IR):** Desa la instrucció rebuda de la RAM (M -> IR).
2. **Decode (Descodificació):** Interpreta el codi d'operació (CO) en binari i activa només les línies de control necessàries per a aquella instrucció. Components implicats:
   * **Descodificador d'instruccions:** Interpreta l'operació i selecciona els camins/senyals adequats (desactivant la resta).
3. **Execute (Execució):** Realitza l'operació indicada i gestiona el resultat. Components implicats:
   * **ALU:** Efectua els càlculs aritmètics i lògics.
   * **Registres de treball (A i B):** Emmagatzemen temporalment els operands.
   * **Unitat de control (CU):** Coordina els senyals de lectura/escriptura ($\overline{\text{L}}/\text{E}$) i l'actualització de *flags* (FZ).

#### Resum de la primera iteració (3 primeres instruccions)

![ra1-act1-001](./img/ra1-act1-001.png)

| PC | Instrucció executada | Valor [110] | Valor [111] | Valor [112] | Explicació |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 0 | add 110, 111 | 1 | 0 → 1 | 3 | Suma [110] + [111] (1 + 0 = 1) i desa el resultat a [111] |
| 1 | cmp 111, 112 | 1 | 1 | 3 | Compara si 1 == 3 (FZ = 0, no són iguals) |
| 2 | beq 6 | 1 | 1 | 3 | Comprova FZ: com que és 0, no fa el salt a l'adreça 6 |

#### [PC = 0] add 110, 111

* **Fetch:** El senyal $\overline{\text{L}}/\text{E}$ està en **lectura (0)**. El multiplexor (MUX) selecciona l'entrada del PC (0) i envia l'adreça al bus d'adreces de la RAM. La instrucció add 110, 111 viatja pel bus de dades i es desa al registre d'instruccions (IR). Simultàniament, el PC s'incrementa de 0 a 1 per apuntar a la següent instrucció.

![ra1-act1-002](./img/ra1-act1-002.png)

* **Decode:** El senyal $\overline{\text{L}}/\text{E}$ continua en **lectura (0)**. La unitat de control descodifica el codi d'operació (ADD) i prepara els senyals de control. A través del MUX i els busos, llegeix els valors de les adreces d'origen (110 → 1) i de destí (111 → 0) i els carrega als registres de treball B i A, respectivament.

![ra1-act1-003](./img/ra1-act1-003.png)

* **Execute:** L'ALU realitza la suma (0 + 1 = 1). Per desar el nou valor a l'adreça de destí (111), el senyal $\overline{\text{L}}/\text{E}$ commuta a **escriptura (1)**. El resultat viatja des de la sortida de l'ALU fins a la RAM i actualitza la posició [111], que passa de 0 a 1. A continuació, el sistema es prepara per tornar al mode de lectura a la següent instrucció.

![ra1-act1-004](./img/ra1-act1-004.png)

#### [PC = 1] cmp 111, 112

* **Fetch:** En mode **lectura (0)**, el PC (que val 1) envia l'adreça a la RAM a través del MUX. La instrucció cmp 111, 112 arriba pel bus de dades i es guarda a l'IR. El PC s'incrementa de 1 a 2.

![ra1-act1-005](./img/ra1-act1-005.png)

* **Decode:** En mode **lectura (0)**, la unitat de control descodifica l'operació (CMP). Tot seguit, envia les adreces 111 i 112 a la RAM i carrega els seus valors actuals (1 i 3) als registres de treball A i B mitjançant el bus de dades.

![ra1-act1-006](./img/ra1-act1-006.png)

* **Execute:** L'ALU compara els operands (1 == 3). Com que no són iguals, el resultat lògic és fals i el *flag* **FZ** queda a **0** (si s'activa Z -> FZ). A diferència de l'ADD, aquesta instrucció no modifica la memòria RAM, de manera que $\overline{\text{L}}/\text{E}$ es manté en lectura (0) i es passa directament a la instrucció següent.

![ra1-act1-007](./img/ra1-act1-007.png)

#### [PC = 2] beq 6

* **Fetch:** En mode **lectura (0)**, el PC (2) envia l'adreça pel bus d'adreces i carrega la instrucció beq 6 a l'IR. El PC s'incrementa de 2 a 3.

* **Decode:** La unitat de control descodifica la instrucció de salt condicional **BEQ** (*Branch if Equal*) amb adreça de destí 6.

* **Execute:** L'ALU no necessita fer cap càlcul. La unitat de control consulta l'estat del *flag* **FZ** generat per la comparació anterior (CMP). Com que FZ = 0, la condició no es compleix: **no es produeix el salt** a l'adreça 6 i el programa continua normalment amb la següent instrucció (PC = 3, mov 111, 113).

![ra1-act1-008](./img/ra1-act1-008.png)

### B) Expliqueu a grans trets quin resultat s’està calculant i com.

El programa realitza un **procés iteratiu de suma acumulada amb comprovació de finalització**. Concretament, suma repetidament el valor de l'adreça 110 (que val 1) a l'adreça 111 (inicialment 0) i, després de cada suma, compara el resultat de [111] amb el límit guardat a l'adreça 112 (que val 3).

Mentre no siguin iguals, torna a repetir la suma. Quan [111] assoleix el valor 3 (després de **3 iteracions**), la comparació resulta certa (FZ = 1) i el programa salta a l'adreça 6 per finalitzar.

### C) Què fa aquest programa?

Aquest programa implementa l'equivalent en assemblador d'un **bucle condicional** (com un while en Python):

* Mentre el valor de [111] (comptador) no sigui igual al valor de [112] (límit), continua incrementant [111] sumant-li [110].
* Les instruccions mov 111, 113 i cmp 111, 113 asseguren que la comparació sigui sempre certa (FZ = 1) per forçar un salt incondicional (beq 0) que reinicia el bucle des de la instrucció 0.
* Quan [111] arriba a 3, el salt beq 6 s'activa, el programa surt del bucle i s'acaba.