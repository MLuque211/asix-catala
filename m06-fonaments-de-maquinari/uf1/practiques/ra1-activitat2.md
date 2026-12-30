# Activitat 2 - Desmuntatge i muntatge d’un ordinador

En aquesta activitat es treballen els criteris d'avaluació (CA):
* **1.1:** Identifica i caracteritza els dispositius que constitueixen els blocs funcionals d’un equip microinformàtic.
* **1.2:** Descriu la funció dels elements físics i lògics que intervenen en el procés de posada en marxa d’un equip.
* **1.3:** Analitza l’arquitectura general d’un equip i els mecanismes de connexió entre dispositius.
* **1.6:** Executa utilitats de revisió i diagnòstic.
* **1.7:** Identifica avaries i les seves causes.

## 1. Procés de desmuntatge
A partir de l’ordinador assignat, seguiu els passos següents en l’ordre esmentat i feu fotografies de tot el procés:

1. Treure la tapa de l’ordinador, vigilant de no perdre els cargols que serveixen per fixar-la a l’estructura de la caixa.
2. Desconnectar els cables de la font d’alimentació de la placa base i de cadascun dels dispositius que necessiten alimentació. Observar amb deteniment com estan connectats i anotar-ho si cal.
3. Treure la font d’alimentació de la caixa.
4. Desendollar els cables IDE/SATA/Disquetera. Observar amb deteniment com estan connectats i anotar-ho si cal.
5. Descargolar els cargols corresponents i treure el disc dur, disquetera i lector CD/DVD (si n’hi ha) de la caixa.
6. Treure les targetes d’expansió que hi pugui haver al bus ISA/PCI/AGP/PCI-e.
7. Treure els mòduls de memòria dels seus sòcols.
8. Desmuntar el sistema de refrigeració del microprocessador, si s’escau.
9. Finalment, si és possible, treure el microprocessador del seu *socket*/*slot*.

## 2. Identificació i muntatge
* Un cop desmuntat l’ordinador, identifiqueu tots els components que hi trobeu i completeu la fitxa de l’annex amb la màxima informació possible. Feu una fotografia de cada component i identifiqueu-lo a la mateixa fotografia o al peu d’imatge indicant-ne el nom.
* A continuació, torneu a muntar l’ordinador seguint el procés invers i comproveu que tots els components i cables quedin connectats correctament.
* En aquest punt, identifiqueu els connectors de la placa base corresponents al panell frontal de la torre i elaboreu un esquema que mostri com s’hi connecten els cables `Power SW`, `Reset SW`, `Power LED`, `HDD LED` i `Speaker`, així com els connectors USB frontals, sempre que sigui possible. Indiqueu la posició i la polaritat (+/−) quan sigui necessària. Podeu utilitzar el manual de la placa base com a referència.

## 3. Diagnòstic de l'ordinador
Finalment, feu un petit diagnòstic de l’ordinador:

* Identifiqueu si falta algun component necessari per a l'arrencada o el funcionament normal de l’ordinador. En cas afirmatiu, indiqueu quin component falta i de quin tipus hauria de ser (per exemple, HDD/SSD SATA, mòdul DDR3, targeta gràfica PCIe, etc.).
* Comproveu si amb els components disponibles l’ordinador es pot engegar.
* Si s’engega, indiqueu fins on arriba el procés d’arrencada (POST/BIOS, detecció dels dispositius, sistema operatiu...).
* Si no funciona correctament, intenteu determinar quina n’és la causa i si algun component pot estar defectuós.
* Expliqueu breument quines comprovacions heu fet per arribar al diagnòstic.

## 4. Lliurament i documentació
* Amb tota la informació recollida, elaboreu un informe en format **PDF** que inclogui la fitxa de característiques, fotografies del procés de desmuntatge i muntatge, fotografies i identificació dels components, l’esquema del cablejat, el diagnòstic final i les dificultats que hàgiu trobat.
* Si és possible, localitzeu a Internet el manual de la placa base i la documentació dels components principals identificats. Aquesta documentació us pot ajudar a determinar les característiques i compatibilitats dels components i a diagnosticar possibles problemes de maquinari. Adjunteu a l’informe els manuals o els enllaços corresponents.

## Annex: Fitxa de característiques de l’ordinador analitzat

### Característiques del microprocessador
| Paràmetre | Dades |
| :--- | :--- |
| **Marca** | |
| **Model** | |
| **Velocitat** | |

### Característiques de la placa base
| Paràmetre | Dades |
| :--- | :--- |
| **Marca** | |
| **Model** | |
| **Format (AT/ATX/uATX)** | |
| **BIOS** | |
| **Tipus de socket de CPU** | |
| **Xipset** | |
| **Controladora IDE? Quants ports?** | |
| **Controladora SATA? Quants ports?** | |
| **Altres tipus de controladores de disc?** | |
| **Nombre de bancs de memòria i tipus** | |
| **Tipus de slots d’expansió i nombre (ISA / PCI / AGP / PCIe)** | |
| **Tipus de connector de teclat (PS/2, USB)** | |
| **Tipus de connector de ratolí (PS/2, USB)** | |
| **Nº de ports sèrie i paral·lel** | |
| **Nº de ports USB i versió** | |

### Memòria
| Paràmetre | Dades |
| :--- | :--- |
| **Tipus de memòria instal·lada** | |
| **Quantitat de mòduls instal·lats** | |
| **Marca i velocitat** | |
| **Quantitat total de RAM** | |

### Targeta gràfica
| Paràmetre | Dades |
| :--- | :--- |
| **És integrada?** | |
| **Tipus de connector (si no està integrada: ISA / VLB / PCI / AGP / PCI-e)** | |
| **Marca i model** | |
| **Xip de la gràfica / GPU** | |
| **Quantitat de memòria RAM de vídeo** | |

### Targeta de so
| Paràmetre | Dades |
| :--- | :--- |
| **És integrada?** | |
| **Tipus de connector (si no està integrada)** | |
| **Marca i model** | |

### Targeta de xarxa
| Paràmetre | Dades |
| :--- | :--- |
| **Està integrada?** | |
| **Tipus de connector (si no està integrada)** | |
| **Marca i model** | |
| **Xipset de xarxa** | |

### Altres targetes d’expansió
| Paràmetre | Dades |
| :--- | :--- |
| **Anomena quines i les seves característiques principals** | |

### Disc dur
| Paràmetre | Dades |
| :--- | :--- |
| **Tipus de disc dur (IDE / SCSI / SATA / NVMe)** | |
| **Marca i model** | |
| **Capacitat** | |

### Altres unitats d’emmagatzematge
| Paràmetre | Dades |
| :--- | :--- |
| **Lector de CD i tipus (IDE / SATA). Anotar marca, model i velocitats (L/E)** | |
| **Disquetera (3.5 / 5.25)** | |

### Font d’alimentació
| Paràmetre | Dades |
| :--- | :--- |
| **Tipus i font d’alimentació** | |
| **Nombre i tipus de cable d’alimentació (Disquetera, SATA, Molex, PCIe, Auxiliars de placa...)** | |