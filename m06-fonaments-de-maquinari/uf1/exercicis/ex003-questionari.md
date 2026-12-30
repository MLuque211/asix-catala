## Exercicis d'autoavaluació

Respon les preguntes següents per repassar els conceptes clau del tema. Pots desplegar el solucionari al final per comprovar les respostes.

1. **Quina funció té una interrupció (IRQ)?**
   * a. Aturar l’execució d’un procés fins que acabi una transferència.
   * b. Avisar la CPU que un dispositiu necessita atenció.
   * c. Suspendre temporalment les transferències del bus.
   * d. Consultar l’estat del perifèric.

2. **Què és un driver o controlador de dispositiu?**
   * a. Un programa que substitueix el controlador físic del perifèric.
   * b. Un programa que permet al sistema operatiu comunicar-se amb el controlador físic del dispositiu.
   * c. Un programa que gestiona directament els senyals elèctrics del perifèric.
   * d. Un component de maquinari que interpreta les ordres del sistema operatiu.

3. **Quin avantatge ofereix un DMA?**
   * a. Transferir dades entre la CPU i la RAM sense utilitzar busos.
   * b. Transferir dades entre perifèrics i RAM sense intervenció contínua de la CPU.
   * c. Transferir dades entre perifèrics sense utilitzar la memòria RAM.
   * d. Transferir dades entre perifèrics sense necessitat de controladors.

4. **Quan es pot buidar un buffer?**
   * a. Quan es consumeixen les dades i no n’arriben de noves.
   * b. Quan el dispositiu receptor redueix la velocitat de processament.
   * c. Quan les dades arriben més ràpidament del que es consumeixen.
   * d. Quan el dispositiu emissor augmenta la velocitat de processament.

5. **Què passa si un buffer es buida (underrun) i no arriben dades noves?**
   * a. El controlador d’E/S suspèn la recepció de dades.
   * b. El receptor redueix la velocitat de processament.
   * c. El receptor queda sense dades per processar.
   * d. El sistema augmenta les consultes al buffer.

6. **En general, per a què serveixen els mecanismes de Polling, IRQ i DMA?**
   * a. Per gestionar l’emmagatzematge temporal de dades als buffers.
   * b. Per regular la velocitat de transmissió dels perifèrics.
   * c. Per establir la connexió física entre els perifèrics i l’ordinador.
   * d. Per gestionar la comunicació i transferència de dades entre el sistema i els perifèrics.

7. **Quina és la funció principal del subsistema d’E/S?**
   * a. Controlar directament l’execució de les instruccions dels perifèrics.
   * b. Sincronitzar la freqüència de treball de la CPU amb la dels perifèrics.
   * c. Gestionar la comunicació entre la CPU i els perifèrics.
   * d. Gestionar la comunicació entre la CPU i la memòria RAM.

8. **Quan es pot omplir un buffer?**
   * a. Quan les dades es consumeixen més ràpidament del que arriben.
   * b. Quan el dispositiu receptor augmenta la velocitat de processament.
   * c. Quan les dades arriben més ràpidament del que es consumeixen.
   * d. Quan el dispositiu emissor redueix la velocitat de transmissió.

9. **Quina diferència hi ha entre un driver i un controlador d’E/S?**
   * a. Tots dos són maquinari, però tenen funcions diferents.
   * b. El driver és maquinari i el controlador és programari.
   * c. Tots dos són programari, però actuen en nivells diferents.
   * d. El driver és programari i el controlador és maquinari.

10. **Quan s’utilitza el mecanisme de Polling?**
    * a. Quan la CPU consulta repetidament l’estat d’un perifèric.
    * b. Quan un controlador transfereix dades directament a la RAM.
    * c. Quan un perifèric genera una interrupció per avisar la CPU.
    * d. Quan un perifèric necessita sincronitzar-se amb la CPU.

<details>
<summary>Veure totes les solucions</summary>

1. **b. Avisar la CPU que un dispositiu necessita atenció.** Una interrupció (**IRQ**) és un senyal asíncron que permet al perifèric notificar a la CPU que ha completat una tasca o que requereix servei, sense que la CPU hagi d’estar esperant-lo.
2. **b. Un programa que permet al sistema operatiu comunicar-se amb el controlador físic del dispositiu.** El *driver* actua com a capa de programari intermèdia que tradueix les peticions genèriques del SO a les ordres específiques del maquinari.
3. **b. Transferir dades entre perifèrics i RAM sense intervenció contínua de la CPU.** El **DMA** (*Direct Memory Access*) allibera el processador en blocs grans de dades, deixant-lo lliure per executar altres tasques.
4. **a. Quan es consumeixen les dades i no n’arriben de noves.** El *buffer* es va descarregant a mesura que el consumidor en llegeix; si l’entrada és més lenta o s’atura, s’acaba buidant.
5. **c. El receptor queda sense dades per processar.** Quan es produeix un *underrun*, el consumidor no té informació disponible per continuar el flux (p. ex., talls en àudio o vídeo).
6. **d. Per gestionar la comunicació i transferència de dades entre el sistema i els perifèrics.** Són tres estratègies diferents de coordinació i moviment d’informació (consulta activa, notificació per senyal o accés directe a memòria).
7. **c. Gestionar la comunicació entre la CPU i els perifèrics.** El subsistema d’E/S abstrau i coordina l’intercanvi d’informació tenint en compte les diferències de velocitat i protocols.
8. **c. Quan les dades arriben més ràpidament del que es consumeixen.** Si el productor omple el *buffer* més de pressa del que el pot buidar el receptor, s’acumula fins a saturar-se (*overflow*).
9. **d. El driver és programari i el controlador és maquinari.** El *driver* és el programari del sistema operatiu i el controlador d’E/S (*controller*) és el circuit/maquinari del dispositiu o placa que governa el senyal físic.
10. **a. Quan la CPU consulta repetidament l’estat d’un perifèric.** El *polling* (o espera activa) consisteix a fer comprovacions periòdiques en un bucle fins que el dispositiu indica que està llest.

</details>