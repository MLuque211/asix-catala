## Exercicis d'autoavaluació

Respon les preguntes següents per repassar els conceptes clau del tema. Pots desplegar el solucionari al final per comprovar les respostes.

1. **Quina funció té el bus d'adreces en una CPU?**
   * a. Gestionar resultats.
   * b. Emmagatzemar operands.
   * c. Indicar la posició de memòria a la qual s’ha d’accedir.
   * d. Realitzar operacions aritmètiques.

2. **Quina de les característiques següents indica que un mòdul de RAM pot detectar i corregir determinats errors en les dades?**
   * a. DDR.
   * b. ECC.
   * c. SDRAM.
   * d. no-ECC.

3. **Quina memòria s'ha de refrescar constantment per preservar el seu valor?**
   * a. PROM
   * b. ROM
   * c. RAM
   * d. EEPROM

4. **Quins elements inclou un nucli (core) d’una CPU, a banda de la memòria cau, que pot ser compartida?**
   * a. ALU, xipset i memòria RAM.
   * b. Unitat de control, RAM i xipset.
   * c. Unitat de control, ALU i registres.
   * d. Memòria RAM, ALU i registres.

5. **Un sistema disposa d’un bus d’adreces de 20 bits. Quantes posicions de memòria diferents pot adreçar?**
   * a. 20 × 8.
   * b. 20².
   * c. 2²⁰.
   * d. 2 × 20.

6. **Quina afirmació sobre els nivells de memòria cau és correcta?**
   * a. La L1 es troba a la memòria RAM i la L3 dins de la CPU.
   * b. La L3 és més ràpida i petita que la L1.
   * c. La L1 és no volàtil mentre que la L3 és volàtil.
   * d. La L1 és més petita i ràpida que la L3.

7. **Què és un fil d’execució (thread)?**
   * a. Una unitat física de processament de la CPU.
   * b. Un flux d’execució dins d’un procés que pot ser gestionat per la CPU.
   * c. Un conjunt d’instruccions emmagatzemades a la memòria cau.
   * d. Una memòria temporal associada a un nucli.

8. **Què és el xipset?**
   * a. Un xip dedicat únicament a la targeta gràfica.
   * b. El successor de l’antic Southbridge, encarregat de gestionar diverses connexions d’E/S.
   * c. El mòdul que controla exclusivament els ports USB.
   * d. El mòdul que controla la memòria cau.

9. **La memòria DDR utilitzada actualment com a memòria RAM principal és:**
   * a. DRAM i SDRAM.
   * b. SRAM i Flash.
   * c. Flash.
   * d. DRAM i EEPROM.

10. **La memòria RAM pot ser...**
    * a. síncrona i asíncrona.
    * b. estàtica i permanent.
    * c. volàtil i no volàtil.
    * d. ECC i no-ECC.

<details>
<summary>Veure totes les solucions</summary>

1. **c. Indicar la posició de memòria a la qual s’ha d’accedir.** El bus d'adreces transporta l'adreça de la cel·la o posició de memòria (o dispositiu) on la CPU vol realitzar una lectura o escriptura.
2. **b. ECC.** La memòria **ECC** (*Error-Correcting Code*) incorpora circuits addicionals per detectar i corregir determinats errors en les dades, motiu pel qual s'utilitza en servidors i estacions de treball.
3. **c. RAM.** La memòria **RAM** actual es basa en tecnologia **DRAM** (*Dynamic RAM*), que guarda els bits mitjançant càrrega elèctrica en condensadors i necessita un refresc periòdic per mantenir les dades.
4. **c. Unitat de control, ALU i registres.** La CPU integra la **unitat de control**, l'**ALU**, els **registres** i la **memòria cau** (la RAM i el xipset són components externs al nucli de la CPU).
5. **c. 2²⁰.** Amb un bus d'adreces de $n$ bits es poden generar $2^n$ adreces diferents; per tant, amb 20 bits es poden adreçar $2^{20}$ posicions de memòria.
6. **d. La L1 és més petita i ràpida que la L3.** Dins la jerarquia de memòria cau, la **L1** és la més petita i ràpida (menor latència), mentre que la **L3** té més capacitat i una latència més elevada.
7. **b. Un flux d’execució dins d’un procés que pot ser gestionat per la CPU.** Un **fil (*thread*)** és un flux d'execució que pot ser gestionat per la CPU; gràcies a tecnologies com **SMT** (*Simultaneous Multithreading*) o **Hyper-Threading**, un nucli físic pot gestionar més d'un fil alhora.
8. **b. El successor de l’antic Southbridge, encarregat de gestionar diverses connexions d’E/S.** En l'arquitectura actual, les funcions del *Northbridge* s'han integrat a la CPU i el **xipset** (PCH) actua com a successor de l'antic *Southbridge*, gestionant connexions d'entrada/sortida com USB, SATA i línies PCIe addicionals.
9. **a. DRAM i SDRAM.** La memòria RAM principal actual és **DRAM** (emmagatzema càrrega en condensadors i requereix refresc) i, més concretament, **SDRAM** (sincronitzada amb el rellotge del sistema).
10. **d. ECC i no-ECC.** Entre les característiques de la memòria RAM del temari es distingeix entre mòduls **ECC** (amb detecció i correcció d'errors) i **no-ECC** (sense aquesta funció).

</details>