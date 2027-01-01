# 1. Activitats del ra2

## 1.1 activitat guiada

### Activitat: Pla VLSM i comunicació ARP

Una empresa disposa de la xarxa 192.168.50.0/24 i necessita:

* Administració: 50 hosts
* Professorat: 25 hosts
* Servidors: 10 hosts
* Gestió de xarxa: 6 hosts.

Realitza les tasques següents:

1. dissenya un pla VLSM i indica xarxa, prefix, rang de hosts i broadcast
2. assigna la primera adreça utilitzable de cada subxarxa al router
3. assigna una adreça a un host de cada subxarxa
4. dibuixa un mapa lògic amb les quatre subxarxes
5. indica quina adreça MAC necessita un host d'Administració per comunicar-se amb: (a) un altre host d'Administració (b) un servidor de la subxarxa de Servidors

<details><summary><strong>Veure solució</strong></summary>

1. **Pla VLSM** (ordenat de més gran a més petit, amb els 6 hosts de gestió arrodonits a /28 = 14 hosts útils):

| Departament | Hosts necessaris | Xarxa | Prefix | Rang de hosts | Broadcast |
| :--- | :---: | :--- | :---: | :--- | :--- |
| Administració | 50 | 192.168.50.0 | /26 | 192.168.50.1 – 192.168.50.62 | 192.168.50.63 |
| Professorat | 25 | 192.168.50.64 | /27 | 192.168.50.65 – 192.168.50.94 | 192.168.50.95 |
| Servidors | 10 | 192.168.50.96 | /28 | 192.168.50.97 – 192.168.50.110 | 192.168.50.111 |
| Gestió de xarxa | 6 | 192.168.50.112 | /28 | 192.168.50.113 – 192.168.50.126 | 192.168.50.127 |

2. **Adreces del router** (primera utilitzable de cada subxarxa):
   * Administració: 192.168.50.1
   * Professorat: 192.168.50.65
   * Servidors: 192.168.50.97
   * Gestió de xarxa: 192.168.50.113

3. **Exemple d'adreça per a un host de cada subxarxa** (fora de la IP del router i del broadcast):
   * Administració: 192.168.50.10
   * Professorat: 192.168.50.70
   * Servidors: 192.168.50.100
   * Gestió de xarxa: 192.168.50.115

4. **Mapa lògic** (4 subxarxes penjant del router):

```text
                    [ Router ]
         /         |          |          \
   .50.1/26   .50.65/27   .50.97/28   .50.113/28
   [Admin]   [Profess.]  [Servidors]  [Gestió]
```

5. **Adreça MAC necessària des d'un host d'Administració:**
   * **(a) Un altre host d'Administració:** la MAC del mateix host destí (comunicació local dins del mateix /26).
   * **(b) Un servidor de la subxarxa de Servidors:** la MAC de la interfície del router corresponent a la subxarxa d'Administració (192.168.50.1), perquè és una destinació en una altra subxarxa.

</details>

### 1.2 Activitat de repàs

#### 1.2 Adreçament, màscares i subnetting

1. Per a 192.168.4.213/24, calcula l'adreça de xarxa, el broadcast i el rang de hosts.
2. Indica si 172.16.20.10/20 i 172.16.31.200/20 pertanyen a la mateixa xarxa. Justifica-ho.
3. Divideix 192.168.30.0/24 en vuit subxarxes iguals. Indica el nou prefix i els rangs complets.
4. Calcula quants hosts utilitzables tenen les xarxes /25, /26, /27 i /28.
5. Dissenya un pla VLSM per a 10.10.0.0/24 amb necessitats de 100, 50, 20 i 10 hosts.

<details><summary><strong>Veure solució</strong></summary>

1. 192.168.4.213/24:

   * xarxa: 192.168.4.0
   * broadcast: 192.168.4.255
   * hosts: 192.168.4.1 - 192.168.4.254.

2. Un /20 equival a 255.255.240.0, la mida de bloc al tercer octet és 16. Tant 20 com 31 pertanyen al bloc 16–31. Per tant, totes dues adreces són a 172.16.16.0/20.

3. Per obtenir vuit subxarxes calen 3 bits: /24 $\rightarrow$ /27. La mida de bloc és 32. Les xarxes són:

   * 192.168.30.0/27
   * 192.168.30.32/27
   * 192.168.30.64/27
   * 192.168.30.96/27
   * 192.168.30.128/27
   * 192.168.30.160/27
   * 192.168.30.192/27
   * 192.168.30.224/27.

   Cada subxarxa té 32 adreces totals i 30 hosts utilitzables.

4. Hosts utilitzables:

   * /25 - 126
   * /26 - 62
   * /27 - 30
   * /28 - 14

5. Una possible solució VLSM és:

| Hosts | Xarxa | Prefix | Rang | Broadcast |
| :---: | :---: | :---: | :---: | :---: |
| 100 | 10.10.0.0 | /25 | 10.10.0.1–126 | 10.10.0.127 |
| 50 | 10.10.0.128 | /26 | 10.10.0.129–190 | 10.10.0.191 |
| 20 | 10.10.0.192 | /27 | 10.10.0.193–222 | 10.10.0.223 |
| 10 | 10.10.0.224 | /28 | 10.10.0.225–238 | 10.10.0.239 |

El rang 10.10.0.240–255 queda disponible.

</details>

#### 1.3 Entrega de paquets i ARP

6. Un host té 192.168.1.20/24 i passarel·la 192.168.1.1. Indica a quina MAC dirigirà la trama quan vulgui comunicar-se amb: (a) 192.168.1.80 (b) 192.168.2.80 (c) 8.8.8.8.
7. Explica la diferència entre ARP Request i ARP Reply.
8. Consulta la taula ARP del teu sistema. Identifica quines entrades són dinàmiques i quina pot correspondre a la passarel·la.

<details><summary><strong>Veure solució</strong></summary>

6. (a) Per a 192.168.1.80, la trama es dirigeix a la MAC del mateix host 192.168.1.80. (b) Per a 192.168.2.80, la trama es dirigeix a la MAC de 192.168.1.1. (c) Per a 8.8.8.8, la trama també es dirigeix a la MAC de 192.168.1.1.

7. L'ARP Request pregunta, en broadcast, qui té una determinada IPv4. L'ARP Reply respon, normalment en unicast, indicant la MAC corresponent.

8. La resposta depèn de la xarxa de l'alumne. La passarel·la acostuma a aparèixer associada a la IP configurada com a ruta predeterminada.

</details>