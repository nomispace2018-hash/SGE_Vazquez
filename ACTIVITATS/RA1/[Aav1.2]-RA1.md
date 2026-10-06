# Activitat 1.2 — Estudi comparatiu de sistemes ERP-CRM del mercat

## 1. Selecció de sistemes i fitxes tècniques

### SECTOR 1: Sistemes de Codi Obert / Open Source i Freemium

#### Fitxa 1: Odoo
* **Nom i fabricant:** Odoo (Odoo S.A.)
* **Tipus de llicència:** Model Open Core; disposa de la versió Community (que és de codi obert i gratuïta sota la llicència LGPLv3) i la versió Enterprise (propietària, comercialitzada com un servei de subscripció, ja sigui al núvol o en servidors propis).
* **Model de desplegament:** Permet tant la instal·lació en servidors propis (On-premise) per a la versió Community, com l'ús directe al núvol (SaaS o PaaS) en la versió Enterprise
* **Mida d'empresa a la qual s'orienta:** Principalment PIMES (petites i mitjanes empreses).
* **Requisits tècnics de sistema (segons teoria):** Funciona sobre el sistema operatiu Linux (Ubuntu/Debian) i requereix obligatòriament el SGBD PostgreSQL.
* **3 mòduls destacats:**
  1. Gestió de Projectes i Tasques (ideal per a equips de desenvolupament).
  2. CRM i Gestió de Vendes.
  3. Comptabilitat, Facturació i Recursos Humans.
* **Punt fort:** Alta  modularitat i escalabilitat basada en l'arquitectura de 3 capes; permet començar amb pocs mòduls i anar ampliant segons les necessitats de l'empresa.
* **Punt feble:** La versió Community té funcionalitats avançades bloquejades i el cost de la versió Enterprise augmenta en afegir molts usuaris i mòduls.

---

#### Fitxa 2: SuiteCRM
* **Nom i fabricant:** SuiteCRM (SalesAgility).
* **Tipus de llicència:** Codi obert (open source), 100% gratuïta i sense costos per les llicències d'usuari.
* **Model de desplegament:** On-premise o Cloud (es pot instal·lar en servidors propis o allotjar en una infraestructura al núvol).
* **Mida d'empresa a la qual s'orienta:** PIMES que busquen una solució comercial personalitzable sense costos periòdics de llicència.
* **Requisits tècnics de sistema (segons teoria):** S'executa sobre el servidor Linux o Windows amb un entorn web (Apache/Nginx + PHP) i el SGBD de MySQL o MariaDB.
* **3 mòduls destacats:**
  1. Mòdul de Clients Potencials i Oportunitats Comercials.
  2. Mòdul de Suport i Atenció al Client (gestió de tiquets i incidències).
  3. Mòdul de Campanyes de Màrqueting i Informes Gràfics.
* **Punt fort:** Codi totalment accessible i modificable sense cap pagament de subscripció per usuari, oferint independència respecte al proveïdor.
* **Punt feble:** És un CRM especialitzat i no disposa de mòduls natius d'ERP complets per a la gestió avançada de comptabilitat o projectes de desenvolupament.

---

### SECTOR 2: Sistemes Propietaris / Comercials i SaaS

#### Fitxa 3: Salesforce
* **Nom i fabricant:** Salesforce (Salesforce Inc.).
* **Tipus de llicència:** Propietària amb model de subscripció SaaS (pagament mensual/anual per usuari).
* **Model de desplegament:** 100% Cloud (SaaS al núvol, totalment gestionat pel proveïdor).
* **Mida d'empresa a la qual s'orienta:** Mitjanes i grans empreses, tot i que compta amb versions inicials per a PIMES.
* **Requisits tècnics de sistema (segons teoria):** No requereix cap instal·lació local ni servidor en l'empresa; s'hi accedeix directament des de qualsevol navegador web. El fabricant s'encarrega del sistema operatiu i de la base de dades.
* **3 mòduls destacats:**
  1. Sales Cloud (gestió de fluxos comercials i seguiment de clients).
  2. Service Cloud (atenció al client i gestió de tiquets o incidències).
  3. Marketing Cloud (automatització i seguiment de campanyes de màrqueting).
* **Punt fort:** Plataforma líder mundial en CRM, amb altíssima capacitat d'escalabilitat, eines d'analítica avançada i gran ecosistema d'integracions.
* **Punt feble:** Cost de llicenciament elevat per cada usuari i té manca de mòduls d'ERP propis per a la gestió interna d'operacions (comptabilitat adaptada al país o gestió de projectes) sense dependre d'eines externes.

---

#### Fitxa 4: SAP Business One
* **Nom i fabricant:** SAP Business One (SAP SE).
* **Tipus de llicència:** Propietària (comercial) amb opció de subscripció o llicència.
* **Model de desplegament:** Es pot instal·lar tant en servidors locals On-premise com en entorns Cloud.
* **Mida d'empresa a la qual s'orienta:** Dissenyat específicament per a petites i mitjanes empreses (les PIMES).
* **Requisits tècnics de sistema (segons teoria):** S'executa en servidors amb Windows Server o Linux (SUSE/Red Hat), i utilitza SGBD com SAP HANA (base de dades en memòria) o Microsoft SQL Server.
* **3 mòduls destacats:**
  1. Gestió Financera i Comptabilitat integral.
  2. Gestió de Vendes i Oportunitats (CRM integrat).
  3. Control de Compres, Inventari i Operacions.
* **Punt fort:** Alta fiabilitat, és robust i disposa d'integració completa de les àrees financeres i d'operacions sota la garantia d'un gran fabricant.
* **Punt feble:** El procés d'implantació i configuració inicial és més complex per als usuaris i té un cost d'adquisició superior a les altres opcions que hi ha que són de codi obert.


## 2. Taula comparativa de sistemes ERP-CRM

| Sistema i Fabricant | Tipus de llicència | Model de desplegament | Mida d'empresa | 3 Mòduls destacats | Punt fort | Punt feble |
| --- | --- | --- | --- | --- | --- | --- |
| **Odoo** <br>*(Odoo S.A.)*. | Model "Open Core" (Community de codi obert, Enterprise amb subscripció). | On-premise / Cloud SaaS / PaaS Odoo.sh. | PIMES. | 1. Gestió de Projectes <br>2. CRM i Vendes <br>3. Comptabilitat i RRHH. | Gran modularitat i escalabilitat per afegir aplicacions segons les necessitats. | La versió Community és limitada i la versió Enterprise augmenta de preu segons usuaris. |
| **SuiteCRM** <br>*(SalesAgility)*. | Codi obert (Open Source, 100% gratuït). | On-premise / Cloud. | PIMES. | 1. Oportunitats Comercials <br>2. Atenció al Client (Tiquets) <br>3. Campanyes de Màrqueting. | Gratuït sense costos per llicència d'usuari i codi totalment modificable. | No disposa de mòduls natius d'ERP complet com comptabilitat o gestió de projectes. |
| **Salesforce** <br>*(Salesforce Inc.)*. | Propietària (Subscripció SaaS per usuari). | 100% Cloud. | Mitjana i Gran empresa (amb adaptacions per PIMES). | 1. Sales Cloud <br>2. Service Cloud <br>3. Marketing Cloud. | Líder del mercat en CRM, escalable i amb alta analítica. | Preu elevat per llicència i manca de mòduls d'ERP propis per a gestió interna. |
| **SAP Business One** <br>*(SAP SE)*. | Propietària (Subscripció o llicència ). | On-premise / Cloud. | PIMES. | 1. Gestió Financera <br>2. Vendes i CRM <br>3. Inventari i Compres. | Alta fiabilitat i molta ingegració en les àrees de finances. | Més díficil d'implementar, car i més díficil adaptar-se/d'aprendre a utilitzar-lo. |

## 3. Recomanació i justificació per a TechNova S.L.

Tenint en compte la diagnosi prèvia realitzada a TechNova S.L., el sistema recomanat per a la seva implantació és **Odoo**[cite: 3, 4]. Aquesta elecció es fonamenta en la combinació d'eficiència econòmica, integració total i escalabilitat[cite: 3, 4]:

### 1. Adaptació a la mida de l'empresa (45 empleats)
TechNova és una petita empresa (PIME) de 45 treballadors en ple desenvolupament[cite: 3]. Optar per un gegant corporatiu com SAP o Salesforce suposaria introduir una eina sobredimensionada i massa complexa per a la seva estructura actual[cite: 4]. Odoo destaca per la seva arquitectura modular de 3 capes i la seva flexibilitat[cite: 4]: permet a l'empresa començar implantant només els mòduls essencials i anar afegint noves funcionalitats a mesura que l'equip creixi, sense haver de canviar de plataforma[cite: 4].

### 2. Ajust al pressupost disponible (PIME)
Com a PIME de serveis, TechNova no pot assumir l'alt cost de les llicències per usuari/mes de programaris propietaris privatius[cite: 1, 3, 4]. Odoo ofereix un model econòmic molt més sostenible[cite: 4]: permet fer servir la seva versió de codi obert (Community) sense cost de llicenciament, o bé optar per la versió Enterprise/SaaS amb unes tarifes per usuari molt més competitives i assequibles que la resta d'opcions del mercat[cite: 4].

### 3. Coberta integral de les necessitats dels departaments
Després d'estar considerant els diversos sistemes, he arribat a la següent conclusió.
A diferència d'un CRM total (com ho són SuiteCRM o Salesforce) que deixaria fora les operacions internes, Odoo permet agrupar en un sol entorn de treball tots els departaments de TechNova que actualment utilitzen eines aïllades i no connectades. 

Al ser una empresa petita (no supera els 50 treballadors) i no disposar d'un patrimoni elevat, no es poden permetre invertir una gran quantitat de diners en lliçències per usuaris, motiu pel qual questa es la millor opció, no només per ser de codi obert (gratuïta), però perquè també ofereix una gran personalització e incorporació de mòduls.

* **Desenvolupament (25 treballadors):** Substitueix Trello pel mòdul de *Projectes*, permetent imputar hores i tasques directament connectades amb la facturació.
* **Vendes (6 treballadors) i Màrqueting (5 treballadors):** Redirigeix els contactes de les campanyes cap al CRM i genera pressupostos de forma automatitzada.
* **Administració (5 treballadors):** Connecta l'execució dels projectes amb la generació automàtica de factures i la comptabilitat, eliminant o evitant generar errors humans a través de l'introducció manual de les dades.
* **Recursos Humans (4 treballadors):** Elimina els fulls d'Excel descentralitzats, permetent el control de les absències i vacances amb la planificació dels projectes i les nòmines.