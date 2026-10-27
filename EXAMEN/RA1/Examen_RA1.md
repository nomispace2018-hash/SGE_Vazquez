# Examen pràctic RA1 — Identificació de sistemes ERP-CRM

## MÒDUL: Sistemes de Gestió Empresarial

RA1: Identifica sistemes de planificació de recursos empresarials i de gestió de relacions amb clients (ERP-CRM) reconeixent-ne les característiques i verificant la configuració del sistema informàtic.

## INSTRUCCIONS

 - Durada: **1 hora**.
 - Examen individual i sense apunts.
 - **Totes les respostes s'han de justificar.** Una resposta correcta sense justificació no puntua.
 - Les justificacions han de ser breus (1-3 línies), però han de fer servir els conceptes treballats a classe.
 - Puntuació total: **100 punts**.
 - **Obligatòri** l'ús d'OBS Studio per grabar tota la sessió de l'examen (test i pràctic).

| Pregunta |Puntuació | Temps orientatiu |
| :---- | :----: | :----: |
| 1. Classificació d'empreses | 25 | 15 min |
| 2. Tipus de programari empresarial i mòduls | 15 | 8 min |
| 3. Models de desplegament i llicències | 20 | 10 min |
| 4. Arquitectura, escalat i verificació | 20 | 12 min |
| 5. Cas integral: anàlisi d'una proposta | 20 | 15 min |

---

## PREGUNTA 1 — Classificació d'empreses (25 punts)

Llegeix la descripció d'aquestes cinc empreses:

**A) Bicicletes Pep Soler**
En Pep és l'únic propietari d'una botiga i taller de bicicletes a Vic. Té 3 treballadors i factura uns 280.000 € l'any. Els seus clients són particulars del poble.

**B) Fruites del Segrià SCCL**
38 socis treballadors que cultiven i cullen préssecs i pomes. Els socis prenen les decisions en assemblea i es reparteixen els beneficis segons la seva participació. Venen tota la producció a cadenes de supermercats de tot l'Estat. Volum de negoci: 7 M€. Balanç: 5 M€.

**C) Metal·lúrgica del Ripollès SA**
Fabrica peces d'acer per a fabricants de cotxes d'Espanya, França i Alemanya. Té 46 treballadors, un volum de negoci de 14 M€ i un balanç de 12 M€. El capital està dividit en accions en mans d'inversors privats.

**D) Aigües del Penedès SA**
Gestiona el subministrament d'aigua a les llars de 12 municipis de la comarca. El 55% del capital és del Consell Comarcal i el 45% d'una empresa privada, que cobra dividends cada any. Té 120 treballadors i factura 22 M€.

**E) Associació Rebost Solidari del Raval**
Recull aliments i els reparteix a famílies vulnerables del barri del Raval (Barcelona). Té 7 treballadors contractats i 40 voluntaris. Es finança amb donacions i subvencions, i tot el que ingressa es reinverteix en l'activitat.

**1.a)** (1,5 p) Omple la taula classificant cada empresa segons tots els criteris treballats. Si algun criteri no és aplicable o és dubtós, indica-ho i justifica-ho a l'apartat 1.d.

| Empresa | Sector | Mida | Propietat del capital | Àmbit | Destí dels beneficis | Forma jurídica | Model de negoci (B2B, B2C...) |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| A | Terciari | Microempresa | Privada | Local | Ànim de lucre | Unipersonal | B2C |
| B | Primari | Petita | Privada | Provincial/Regional | Ànim de lucre | Societat Col·lectiva | B2B |
| C | Secundari | Mitjana | Privada | Internacional | Ànim de lucre | Societat Anònima | B2B |
| D | Mitjana | Mitjana | Mixta | Provincial | Ànim de lucre | Societat Anònima | B2G |
| E | Terciari | Microempresa | Pública | Local | Sense ànim de lucre | Cooperativa | C2C |

**1.b)** Si només mirem el nombre de treballadors, l'empresa **C** seria petita. Quina mida li correspon realment? Justifica-ho amb la regla que s'aplica per determinar la mida d'una empresa.

**Resposta:** Li correspon ser una empresa mitjana pel fet de que compleix amb 2 dels 3 requisits per determinar el tamany d'una empresa (és a dir, el balanç i volum superan les quantitats considerades per ser una petita empresa, que son menys de 10M).

<br><br><br>

**1.c)** Per què és important per a una empresa saber en quina categoria de mida es troba? Dona dos motius.

**Resposta:** Perque alhora de prendre decisions sobre la gestió de l'empresa, aquesta pugui fer-ho segons els criteris que ella compleix i segons el que és (per exemple, alhora de incorporar un ERP, no es recomendable incorporar qualsevol, si no aquell que va d'acord amb el volum i la càrrega de treball actual del negoci).

<br><br>

**1.d)** Quina de les cinc empreses t'ha costat més de classificar? En quin criteri i per què? Justifica la decisió que has pres.

**Resposta:** Honestament, la E, ja que quan es menciona el concepte d'empresa sense ànim de lucre, és difícil assignar certs aspectes com;
- El tamany: te 7 treballadors i 40 voluntaris, el que fa difícil decidir si s'hauria de considerar petita o micro (ja que els empleats realment contractats son 7 i son els que assumeixen la major part de la responsablitat de l'associació).
- El tipus: segons el que se'm va ensenyar a economia, son agrupacions d'empreses que s'ajunten amb un propòsit social, medioambiental, entre altres... Com son empleats, i no empreses (previament independents) agrupades, se'm fa difícil saber la seva classificació en quest aspecte.

<br><br><br>

---

## PREGUNTA 2 — Tipus de programari empresarial i mòduls d'un ERP (15 punts)

**2.a)** Indica quin tipus de programari empresarial fa servir cada empresa (*aplicacions genèriques, programari a mida, programari estàndard* o *ERP*) i justifica-ho:

1. Una gestoria de 4 persones ho gestiona tot amb Excel, Word i Gmail.
2. Un laboratori va encarregar a una consultora un programa fet expressament per al seu procés de control de qualitat. Fa 14 mesos que hi treballen i encara apareixen errors. Cada canvi que demanen té un cost elevat.
3. Una botiga fa servir un programa de facturació, un altre per a les nòmines i un altre per a l'estoc, cadascun d'un fabricant diferent. Cada setmana algú ha de copiar dades d'un programa a l'altre manualment.
4. A una distribuïdora, quan un comercial registra una venda, l'estoc del magatzem i la comptabilitat s'actualitzen automàticament.

| Cas | Tipus de programari | Justificació |
| :---- | :---- | :---- |
| 1 | Aplicacions genèriques | Segons les aplicacions mencionades, NO utilitzen cap programari pensat per adaptar-se a qualsevol empresa segons el seu sector, simplement utilitzen aplicacions d'ús general les quals podrien ser utilitzades per qualsevol altre usuari final. |
| 2 | Programari a mida | El laboratori ha demanat ESPECÍFICAMENT la creació d'una aplicació que s'adapti a les seves necessitats, un ERP es un programa amb moduls predefinits que pot adaptar-se a una empresa, aquest està dissenyat ESPECÍFICAMENT per al laboratori. |
| 3 | Programari estàndar | Utilitzen programes creats per diferents desenvolupadors i es menciona que no hi ha comunicació entre aquests programes (per lo qual la migració de dades es fa manualment).|
| 4 | ERP | Es mencionen dos departaments diferents, on la gestió d'un d'ells (estoc) sol ser propi d'un mòdul de ERP, no integrat nativament i inicialment al sistema ERP. Al utilitzar mòduls està clar que parlem d'un ERP.|

**2.b)** Quina característica tècnica d'un ERP fa possible el que passa al cas 4?

**Resposta:** El funcionament modular. Bàsicament, permet afegir mòduls per extendre i especificar les funcions del sistema ERP, ja que les empreses tenen diferents departaments (i no totes tenen els mateixos), per lo qual, l'incorporació d'una funció específica com ho és l'estoc en forma de mòdul es pròpia d'un ERP.

<br><br>

**2.c)** Una cadena de 3 fleques amb un obrador propi on es fa tot el pa vol implantar un ERP. Tria **4 mòduls** que necessitaria i explica per a què faria servir cadascun **en aquest negoci concret**.

**Resposta:** 
- Modul de producció: per saber la quantitat de pa / menjar produït en un període de temps i si surt rentable segons els aliments comprats.
- Modul de ventes: per saber les ganàncies que ha obtingut a través de la venta i poder comparar-lo amb els gastos del mes (per determinar els beneficis).
- MRP: per saber l'estoc dels ingredients per a la fabricació dels aliments que proporciona.
- Mòdul d'estadístiques de la competència: per saber la popularitat de les empreses de la competència del seu entorn proper (del barri, per exemple), i prendre decisions (millorar receptes, incorporar aliments nous).

<br><br><br><br>

---

## PREGUNTA 3 — Models de desplegament i llicències (20 punts)

**3.a)** Per a cada empresa, tria el model de desplegament més adequat (*on-premise, IaaS, PaaS* o *SaaS*) i justifica-ho. Cada model s'ha de fer servir **una sola vegada**.

1. Una gestoria de 8 persones sense cap informàtic. Volen accedir a l'ERP des de casa i pagar una quota mensual per usuari.
2. Una empresa de desenvolupament vol desplegar Odoo amb uns mòduls propis que ha programat. Volen centrar-se en el codi i no haver de gestionar ni el sistema operatiu ni els servidors.
3. Una empresa té un equip de sistemes que vol control total sobre el sistema operatiu i sobre la configuració de PostgreSQL. No vol comprar ni mantenir servidors físics.
4. Un hospital té l'obligació que les dades dels pacients no surtin de les seves instal·lacions i disposa d'un CPD propi amb personal tècnic.

| Cas | Model | Justificació |
| :---- | :---- | :---- |
| 1 | SaaS | El SaaS ofereix una aplicació predefinida (ja creada per algú previament), només han de configurar els parametres generals, no tenen control sobre la resta d'aspectes (i tampoc és menciona que vulguin). Simplement tenen acces a l'aplicació, la qual, al ser un SaaS té la característica de poder ser accesible a través de qualsevol lloc i es cobra per usuari afegit. |
| 2 | PaaS | Com el propòsit es la creació de mòduls propis però no volen gestionar cap infraestructura tecnològica, el PaaS es perfecte perquè disposa d'aquestes característiques i llibertats. |
| 3 | IaaS | Com l'empresa vol el control total del SO instal·lat, el SGBD instal·lat i les eines per a la desenvolupació d'un sistema sense haver de comprar i mantenir els servidors, el IaaS es perfecte ja que ofereix tot això. |
| 4 | On-premise | On premise permet l'instal·lació del sistema en local i la llibertat total, que es el que l'hospital vol. |

**3.b)** Completa la taula indicant qui gestiona cada element, el **client** o el **proveïdor**:

| Element | IaaS | PaaS | SaaS |
| :---- | :---- | :---- | :---- |
| Aplicació (ERP) | Client | Client | Client |
| Sistema operatiu | Client | Proveïdor | Proveïdor |
| Servidors / virtualització | Proveïdor | Proveïdor | Proveïdor |

**3.c)** El gerent d'una PIME diu: *"Odoo Community té llicència de codi obert, per tant implantar-lo a la nostra empresa no ens costarà res."* És correcte? Raona-ho i indica quins costos hauria de tenir en compte.

**Resposta:** És correcte, però depenent dels processos que gestioni, potser li caldrà millor Odoo Enterprise amb més funcions i mòduls a afegir, el que supondrà un cert cost.
En el cas d'Odoo Community, al ser un SaaS, realment no gestiona cap infraestructura tecnològica, els costos no serien d'implantació, si no d'altres aspectes de l'empresa (nomines dels treballadors, producció, etc...).

<br><br><br>

---

## PREGUNTA 4 — Arquitectura, escalat i verificació de la instal·lació (20 punts)

**Logística Montseny SL** va instal·lar fa 10 anys un ERP als ordinadors de les oficines. Cada ordinador té el programa instal·lat i es connecta directament a una base de dades central que conté també la lògica de negoci. Ara l'empresa té 80 treballadors i 15 comercials que treballen fora de l'oficina amb el mòbil. El sistema va molt lent i, quan el servidor cau, tota l'empresa s'atura.

**4.a)**  Quina arquitectura té l'ERP actual? Justifica-ho.

**Resposta:** Utilitzen el sistema de dues capes (Two-tier) ja que es menciona que els usuaris es connecten directament amb el servidor que conté les bases de dades, per lo tant, no hi ha un sistema intermedi (com ho es un ERP).

<br><br>

**4.b)**  Dona **dues raons** per les quals aquesta arquitectura ja no és adequada per a Logística Montseny.

**Resposta:** Al haver crescut, la càrrega de treball es superior, per lo qual necessiten una arquitectura més robusta i segura, com la de 3 capes, permetent que els usuaris es connecten desde una aplicació que NO connecti amb la base de dades (el sistema més important de l'empresa) i gestionant l'accès i funcions que cadascú pot realitzar.

<br><br>

**4.c)** Proposa una nova arquitectura i descriu què hi hauria a cada capa **en el cas d'aquesta empresa**.

**Resposta:** Proposo l'arquitectura de 3 capes (Three-tier), ja que està composta de 3 capes essencials com be diu el seu nom:
- Capa de presentacio: aqui els usuaris es connecten amb una aplicació client que està directament connectada amb el sistema ERp, tenen funcions limitades sobre les dades i l'accès es gestiona millor.
- Capa de logica: en aquest acpaa es troba el sistema ERP que conté tota la lògica del negoci i gestiona les connexions (amb la capa client i el servidor amb les dades).
- Capa de dades: aquí trobem al servidor amb la base de dades protegida i sense accès directe per part dels empleats, augmentant la seguretat en les dades.

<br><br><br>

**4.d)** El responsable d'informàtica proposa *"comprar més RAM i una CPU més potent per al servidor"*.
 - Quin tipus d'escalat és?
 - Resoldria el problema de la lentitud? I el de *"quan el servidor cau, tota l'empresa s'atura"*?
 - Quin tipus d'escalat proposaries a mitjà termini i quin inconvenient té?

**Resposta:** El tipus d'escalat es el vertical (millorar els components del servidor principal). No solucionaria el problema de la lentitud, ja que el servidor té massa càrrega (ja que l'empresa ha crescut i la seva càrrega també). El que necessiten es un escalat horitzontal (afegir més servidors que treballin de forma paral·lela amb el servidor principal per repartir la càrrega de treball i si un es cau, la resta segueixen funcionant, per lo que s'asseguren de que el servei mai caigui).

<br><br><br><br>

**4.e)** Abans d'instal·lar Odoo al nou servidor, un tècnic ha executat aquestes comandes. El fabricant demana com a mínim **Python 3.10**, **PostgreSQL instal·lat** i **10 GB lliures** en disc, i els ports **5432** i **8069** lliures.

```
$ cat /etc/os-release | grep PRETTY
PRETTY_NAME="Ubuntu 24.04.1 LTS"

$ python3 --version
Python 3.12.3

$ psql --version
Command 'psql' not found, but can be installed with:
sudo apt install postgresql-client-common

$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        50G   48G  2,0G  96% /

$ sudo lsof -i :5432

$ sudo lsof -i :8069
COMMAND  PID  USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
python3 2210 jordi    3u  IPv4  41237      0t0  TCP *:8069 (LISTEN)
```

1. Omple el checklist:

| Requisit | Valor obtingut | Compleix (Sí/No) |
| :---- | :---- | :---- |
| Sistema operatiu | Ubuntu 24.04.1 LTS | Si |
| Versió de Python | 3.12.3 | Sí |
| PostgreSQL instal·lat/versió |Command 'psql' not found, but can be installed with: sudo apt install postgresql-client-common |No |
| Espai lliure en disc | 2,0G| No|
| Port 5432 lliure | No retorna cap, està lliure|Si |
| Port 8069 lliure | Python l'utilitza|No |

2. Tria **una** de les incidències detectades i documenta-la amb aquests camps: *descripció del problema, missatge d'error o evidència, causa detectada i solució proposada*.

**Resposta:** El problema es que no hi ha suficient espai lliure al disc, s'ha utilitzat un 96% de l'espai i només queden 2GB disponibles, els quals s'indiquen en el missatge: "$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        50G   48G  2,0G  96% /" , quan Odoo necessita un mínim de 10GB lliures. La causa seria probablement massa brossa , al ser una empresa, tenen massa arxius, per lo que la solució seria comprar més emmagatzament.

<br><br><br><br>

---

## PREGUNTA 5 — Cas integral: anàlisi d'una proposta (20 punts)

**VetCare Catalunya SL** és una cadena de 6 clíniques veterinàries repartides per Catalunya. Té 70 treballadors, un volum de negoci de 12 M€ i un balanç de 9 M€. A les clíniques es fan visites, operacions i vacunacions, i cada clínica té una petita botiga on es venen pinsos i medicaments. Cal guardar l'historial clínic de cada animal i enviar recordatoris de vacunes als propietaris.

Actualment cada clínica fa servir un programa diferent per a les visites, dues clíniques encara guarden els historials en paper, les nòmines es fan amb Excel i la comptabilitat la porta una gestoria externa.

Una consultora els ha fet aquesta proposta:

> 1. *"Com que el vostre balanç és inferior a 10 M€, sou una petita empresa i podeu optar a ajudes per a petites empreses."*
> 2. *"Us recomanem un ERP vertical genèric com Odoo, que s'adapta a qualsevol sector."*
> 3. *"L'instal·larem amb MySQL, que és el SGBD que coneix el nostre equip."*
> 4. *"Muntarem una arquitectura de 2 capes, que és la més robusta per a empreses amb diverses seus i molts usuaris."*
> 5. *"El contractareu en mode SaaS, així el vostre informàtic podrà actualitzar el sistema operatiu del servidor quan ho cregui convenient."*
> 6. *"L'ERP és tan intuïtiu que no caldrà fer cap formació: el personal s'hi adaptarà sol."*

**5.a)** Detecta i corregeix **com a mínim 4 errors** de la proposta. Per a cada error, explica per què és incorrecte i què seria correcte.

**Resposta:**
- No son una petita empresa, encara que el balanç sigui inferior, compleixen amb dos requisits (tenen +50 treballadors i un volum superior a 10M pero inferior a 50M), motiu pel qual son una empresa mitjana, les ajudes no seran suficients, necessiten vendre més productes i millorar la seva campanya.
- No es pot instal·lar Odoo amb el SGBD de MySQL perquè utilitza PostgreSQL i es poden corrompre les dades o el sistema, s'ha d'instal·lar el seu SGBD oficial.
- La arquitectura de 2 capes no és la més robusta, s'hauria d'implementar una de 3 capes, que permeti dividir la aplicació amb la qual es connecten els clients, amb el ERP que gestiona la logica empresarial, i el servidor amb les bases de dades. Aquest model ofereix més seguretat i robustesa per a una empresa amb tants treballadors i ganàncies.
- Encara que odoo s'adapta a l'empresa, al ser genèric pot ser que algun departament hagi de canviar el seu funcionament per adaptar-se al sistema.

<br><br><br><br><br><br>

**5.b)** Per a VetCare, és millor un ERP **vertical** o un d'**horitzontal**? Dona un avantatge i un inconvenient de cada opció **aplicats a aquest cas** i pren una decisió justificada.

**Resposta:** Un ERP vertical totalment, ja que s'adapta especificament a la seva empresa, la qual es d'un sector específic i gestiona processos que altres empreses no ho fan.
El ERP vertical es perfecte perquè està dissenyat per empreses d'un sector i que gestionen processos específics, el problema es que te menys configuracions generals. Una veterinaria es una empresa específica.
El ERP horitzontal s'adapta a empreses de qualsevol sector pero no cubreix totes les seves necessitats ja que no està creat per a una empresa específica.

<br><br><br><br>

**5.c)** Amb un CRM n'hi hauria prou? Indica quines necessitats de VetCare cobriria un CRM i quines no.

**Resposta:** Un CRM cobriria només la relació amb els clients, pe lo qual necessitarien més d'un per gestionar estoc dels productes que venen, les consultes finalitzades, factures, nòmines, campanyes, historial de vacunacions i RRHH, amb lo qual un CRM no cobriria totes aquestes. 

<br><br><br>

**5.d)** Identifica **3 reptes** concrets que trobarà VetCare en implantar l'ERP (de tipus diferents) i proposa una mesura per a cadascun.

**Resposta:** Com que els treballadors estan acostumats a eines molt tradicionals i senzilles, pot ser que aquest nou ERP se'ls hi faci díficil d'adaptar-se, que necessitin formació, que l'instal·lació sigui complexa al inici (ja que requereix d'un gran analisis de la veterinaria) o que els treballadors s'oposin a les noves tecnologies / prefereixin les eines/sistemes utilitzats prèviament.

<br><br><br><br>

**5.e)** Proposa **un indicador (KPI)** que permeti demostrar a la direcció, al cap d'un any, que l'ERP ha millorat el funcionament de l'empresa. Justifica per què és un bon indicador.

**Resposta:** Un KPI que permeti mesurar la diferencia d'errors en els historials mèdics (errors humans). Un altre també, podria ser un KPI que permeti mesurar la reducció d'errors en nòmines o més punctualitat.

Si hi ha més punctualitat significa que el treball es realita millor, que es triga menys temps i que l'empresa es més eficient. Si hi ha menys errors en els historials i hauran menys queixes dels clients i en la gestió de les nòmines dels treballadors.

<br><br>