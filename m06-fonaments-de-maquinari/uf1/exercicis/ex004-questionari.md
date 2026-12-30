## Exercicis d'autoavaluació

Respon les preguntes següents per repassar els conceptes clau del tema. Pots desplegar el solucionari al final per comprovar les respostes.

1. **Què caracteritza la transmissió de dades en sèrie?**
   * a. Les dades es transmeten exclusivament en una direcció.
   * b. Les dades es transmeten sense necessitat de sincronització.
   * c. Diversos bits es transmeten simultàniament per línies diferents.
   * d. Els bits es transmeten seqüencialment per un canal de dades.

2. **Quina afirmació sobre els ports externs és correcta?**
   * a. Tots permeten alimentar els perifèrics.
   * b. Habitualment, els connectors de l’ordinador són femella.
   * c. Tots transmeten dades en sèrie.
   * d. Tots permeten connectar perifèrics en calent.

3. **Quina afirmació sobre els SSD M.2 és correcta?**
   * a. Poden utilitzar la interfície SATA o PCIe.
   * b. Tots ofereixen la mateixa velocitat de transferència.
   * c. Utilitzen sempre el protocol NVMe.
   * d. Només es poden connectar mitjançant PCIe.

4. **Quin tipus de connexió permet assolir velocitats de transferència més elevades en un SSD?**
   * a. SATA II.
   * b. USB 3.2.
   * c. PCIe NVMe.
   * d. SATA III.

5. **Què cal per activar el Quad Channel de la memòria RAM?**
   * a. Instal·lar quatre mòduls RAM en dos canals de memòria diferents.
   * b. Instal·lar quatre mòduls RAM en quatre canals diferents d’un sistema compatible.
   * c. Instal·lar quatre mòduls RAM en quatre ranures consecutives.
   * d. Instal·lar quatre mòduls RAM de la mateixa capacitat i freqüència.

6. **Quina afirmació sobre les ranures PCIe és correcta?**
   * a. Una ranura PCIe x4 sempre és més ràpida que una PCIe x1.
   * b. Una ranura PCIe x16 pot funcionar amb menys de 16 línies.
   * c. Una ranura PCIe x1 només permet connectar targetes de xarxa.
   * d. Una ranura PCIe x16 sempre disposa de 16 línies actives.

7. **Quina afirmació sobre els discs HDD i SSD és correcta?**
   * a. Els HDD solen oferir menys latència que els SSD en l’accés a les dades.
   * b. Els HDD solen oferir més operacions d’entrada/sortida per segon (IOPS) que els SSD.
   * c. Els HDD solen oferir més velocitat de lectura que els SSD SATA.
   * d. Els SSD solen oferir menys latència que els HDD en l’accés a les dades.

8. **Quin connector de la placa base s’utilitza per connectar els botons d’encesa i reinici de la caixa?**
   * a. Front Panel (F_PANEL).
   * b. CPU/EPS de 4+4 pins.
   * c. USB intern.
   * d. ATX de 24 pins.

9. **Quina afirmació sobre les ranures PCI és correcta?**
   * a. Permeten connectar targetes d’expansió i són anteriors a PCIe.
   * b. Utilitzen una connexió sèrie, igual que PCIe.
   * c. Són compatibles físicament amb les targetes PCIe x1.
   * d. Ofereixen més amplada de banda que PCIe x16.

10. **Quina afirmació sobre els discs SSHD és correcta?**
    * a. Utilitzen exclusivament connectors PCIe.
    * b. Combinen un disc magnètic amb memòria flaix per accelerar alguns accessos.
    * c. Són sempre més lents que un SSD SATA.
    * d. Utilitzen principalment en entorns de servidors pel seu alt rendiment.

<details>
<summary>Veure totes les solucions</summary>

1. **d. Els bits es transmeten seqüencialment per un canal de dades.** En la transmissió en sèrie els bits s’envien un darrere l’altre (evitant problemes de desincronització entre carrils en freqüències altes, a diferència de la transmissió en paral·lel).
2. **b. Habitualment, els connectors de l’ordinador són femella.** Per conveni de disseny i protecció de pins, la majoria de ports integrats al xassís/placa són femella i els cables porten el connector mascle (no tots alimenten, no tots són en sèrie ni tots admeten *hot-plug*).
3. **a. Poden utilitzar la interfície SATA o PCIe.** El factor de forma **M.2** és mecànic; pot admetre unitats SATA (amb protocol AHCI) o PCIe (habitualment amb protocol NVMe), i el rendiment depèn de la combinació.
4. **c. PCIe NVMe.** Aprofita els carrils directes de PCIe i un protocol dissenyat per a memòria flash, superant àmpliament el límit de SATA III i de connexions externes com USB 3.2.
5. **b. Instal·lar quatre mòduls RAM en quatre canals diferents d’un sistema compatible.** El **Quad Channel** exigeix que la placa i el controlador de memòria suportin quatre canals independents i que s’ocupin els quatre canals (a més, en la pràctica es recomana que els mòduls siguin iguals per evitar limitacions).
6. **b. Una ranura PCIe x16 pot funcionar amb menys de 16 línies.** Per compatibilitat i disseny de placa base, una ranura física x16 pot estar cablejada a menys carrils (p. ex., x8 o x4), i tampoc no és cert que una x4 sigui sempre més ràpida que una x1 si depèn de generacions diferents.
7. **d. Els SSD solen oferir menys latència que els HDD en l’accés a les dades.** L’accés electrònic a cel·les NAND evita el temps de cerca mecànica del capçal i el gir del plat propi dels HDD.
8. **a. Front Panel (F_PANEL).** És la capçalera on es connecten `POWER_SW`, `RESET_SW` i els LED d’activitat/estat de la caixa (ATX de 24 pins i EPS alimenten la placa i la CPU).
9. **a. Permeten connectar targetes d’expansió i són anteriors a PCIe.** El bus **PCI** clàssic és un bus paral·lel anterior a PCI Express, físicament i elèctricament incompatible amb les ranures PCIe.
10. **b. Combinen un disc magnètic amb memòria flaix per accelerar alguns accessos.** Els discs híbrids (**SSHD**) mantenen gran capacitat magnètica i afegeixen una petita memòria NAND/flaix com a cau per als fitxers més usats.

</details>