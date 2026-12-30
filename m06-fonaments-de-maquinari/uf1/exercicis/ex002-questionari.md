## Exercicis d'autoavaluació

Respon les preguntes següents per repassar els conceptes clau del tema. Pots desplegar el solucionari al final per comprovar les respostes.

1. **Després d’una instrucció de comparació (CMP), FZ val 1. Aquest flag indica que…**
   * a. el primer valor és més gran que el segon.
   * b. s’ha produït un error durant la comparació.
   * c. els valors comparats són diferents.
   * d. els valors comparats són iguals.

2. **Què succeeix quan s’activa el senyal M → A?**
   * a. El contingut llegit de la memòria es carrega al registre A de l’ALU.
   * b. El contingut del registre A de l’ALU es carrega al registre d’instruccions.
   * c. L’adreça del registre A de l’ALU es copia al comptador de programa.
   * d. El contingut del registre A de l’ALU s’escriu a la memòria.

3. **Quina seqüència permet prendre una decisió segons si dos valors són iguals?**
   * a. BEQ i després MOV.
   * b. ADD i després MOV.
   * c. CMP i després BEQ.
   * d. MOV i després ADD.

4. **Què passa quan el senyal L/E de la memòria RAM té el valor 0?**
   * a. Es llegeix la posició de memòria indicada i el seu contingut s’obté a l’entrada de la RAM.
   * b. S’escriu el contingut de l’entrada de la RAM a la posició de memòria indicada.
   * c. Es llegeix la posició de memòria indicada i el seu contingut s’obté a la sortida de la RAM.
   * d. S’escriu el contingut de la sortida de la RAM a la posició de memòria indicada.

5. **En la instrucció mov 100, 105, què representen els valors 100 i 105?**
   * a. 100 és l’adreça de memòria origen i 105 és l’adreça de memòria destí.
   * b. 100 és el codi d’operació i 105 és el valor a assignar.
   * c. 100 és el valor a assignar a l’adreça de memòria 105.
   * d. 100 és l’adreça de memòria destí i 105 és el valor a assignar.

6. **Quins dels següents elements funcionals podem identificar a la Màquina Senzilla?**
   * a. Unitat de control, memòria RAM, memòria cau i registres.
   * b. Unitat de control, memòria ROM, ALU i memòria cau.
   * c. Memòria RAM, xipset, ALU i registres.
   * d. Unitat de control, memòria RAM, ALU i registres.

7. **Tenint en compte els valors inicials de memòria següents: Posició 100 → 4, Posició 101 → 3, Posició 105 → 0. S’executa el programa: `mov 100,105` i `add 101,105`. Quin serà el valor final emmagatzemat a la posició de memòria 105?**
   * a. 3
   * b. 7
   * c. 0
   * d. 4

8. **Quins dels següents elements podem trobar a la Màquina Senzilla?**
   * a. FPU, memòria cau, registre de pila i senyal M→B.
   * b. Multiplexor, senyal M→A, ALU i memòria cau.
   * c. Multiplexor, registre d’instruccions (IR), memòria cau i registre de pila.
   * d. Multiplexor, senyal L/E, ALU i registre d’instruccions (IR).

9. **Respecte d’una CPU actual, la Màquina Senzilla…**
   * a. simplifica el funcionament d’una CPU per facilitar-ne la comprensió.
   * b. utilitza el mateix conjunt d’instruccions que una CPU actual.
   * c. totes són correctes.
   * d. disposa dels mateixos registres i unitats de processament que una CPU actual.

10. **Quin component de la Màquina Senzilla s’encarrega d’activar i desactivar els diferents elements en cada fase de l’execució d’una instrucció?**
    * a. Unitat de Control (CU)
    * b. Bus d’adreces
    * c. ALU
    * d. Seqüenciador

<details>
<summary>Veure totes les solucions</summary>

1. **d. els valors comparats són iguals.** La instrucció `CMP` fa una resta interna entre els dos operands; si el resultat és zero, s’activa el flag zero (**FZ = 1**), indicant igualtat.
2. **a. El contingut llegit de la memòria es carrega al registre A de l’ALU.** El senyal de control `M → A` governa la transferència d’una dada procedent de la memòria cap a l’acumulador/registre `A` de l’ALU.
3. **c. CMP i després BEQ.** Primer cal comparar (`CMP`) per actualitzar els flags (com `FZ`) i tot seguit fer el salt condicional si són iguals (`BEQ`, *Branch if Equal*).
4. **b. S’escriu el contingut de l’entrada de la RAM a la posició de memòria indicada.** En el conveni del senyal `L/E` (Lectura/Escriptura), `0` correspon a **escriptura** (i `1` a lectura), de manera que la dada de l’entrada es desa a l’adreça seleccionada.
5. **a. 100 és l’adreça de memòria origen i 105 és l’adreça de memòria destí.** En aquesta notació de la Màquina Senzilla, el primer operand indica l’origen de la dada i el segon la posició de destí on es copia.
6. **d. Unitat de control, memòria RAM, ALU i registres.** El model funcional bàsic combina aquests quatre blocs; elements com la memòria cau o el xipset no formen part de l’esquema simplificat.
7. **b. 7.** Amb `mov 100,105`, la posició `105` passa a valer `4`; després, `add 101,105` hi suma el contingut de `101` (`3`), donant `4 + 3 = 7`.
8. **d. Multiplexor, senyal L/E, ALU i registre d’instruccions (IR).** Són components propis del camí de dades i control del model (en canvi, no incorpora memòria cau ni FPU).
9. **a. simplifica el funcionament d’una CPU per facilitar-ne la comprensió.** És un model didàctic amb menys registres, senyals i complexitat que un processador comercial actual.
10. **a. Unitat de Control (CU).** Coordina l’execució cicle a cicle generant els senyals d’habilitació i selecció sobre la resta de components.

</details>