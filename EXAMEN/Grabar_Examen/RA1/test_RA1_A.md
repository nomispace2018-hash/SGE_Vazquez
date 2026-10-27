# Test RA1 (Versió A) — Identificació de sistemes ERP-CRM

## AVALUACIÓ TEST
 - Cada pregunta correcta suma 1 punt.
 - Cada resposta incorrecta resta 0,33 punts.

Aquest test consta de 33 preguntes tipus test (opció múltiple, resposta única) basades exclusivament en la teoria i les activitats treballades al RA1:

---

**1.** Una limitació de l'escalat horitzontal esmentada a la teoria és:

    A) Té un límit físic molt baix
    B) Requereix una arquitectura més complexa (balancejadors, sincronització, rèplica)
    C) Si el servidor falla, tot el sistema cau
    D) No millora mai el rendiment

**Resposta: B**

**2.** Per què l'escalat horitzontal es considera l'estàndard en entorns empresarials moderns al núvol, segons la teoria?

    A) Perquè permet créixer de manera sostenible i millora la disponibilitat quan es depassa el límit físic de l'escalat vertical
    B) Perquè és més senzill d'implementar que l'escalat vertical
    C) Perquè no requereix balancejadors ni sincronització
    D) Perquè elimina la necessitat de bases de dades

**Resposta: A**

**3.** Un grup d'alumnes documenta la seva incidència de l'activitat 1.5 dient només: "Python no anava bé, el vam actualitzar i ja està." Segons els criteris de correcció de l'activitat 1.5, aquesta resposta:

    A) És perfecta perquè és breu i clara
    B) No cal documentar mai incidències de Python
    C) Hauria de anar acompanyada d'una factura
    D) Es penalitzaria per ser massa genèrica, sense passos de reproducció, missatge d'error concret ni causa detectada

**Resposta: D**

**4.** Segons el sector de l'activitat, una empresa de pesca es classifica com:

    A) Sector primari
    B) Sector secundari
    C) Sector terciari
    D) Sector quaternari

**Resposta: A**

**5.** Quin seria l'error conceptual d'algú que afirma que "un sistema CRM i un sistema ERP són exactament el mateix, només canvia el nom"?

    A) Cap, són sinònims exactes
    B) Un ERP integra tots els processos i dades de l'empresa (finances, producció, RRHH, etc.) mentre que un CRM se centra específicament en la gestió de la relació amb els clients (comercial, màrqueting, postvenda), i de fet el CRM pot ser un mòdul dins d'un ERP
    C) El CRM sempre és més gran que l'ERP
    D) L'ERP només serveix per a vendes

**Resposta: B**

**6.** SAP Business One, segons la teoria, està orientat principalment a:

    A) PIMES
    B) Grans empreses
    C) Administracions públiques
    D) Startups tecnològiques sense empleats

**Resposta: B**

**7.** Quina relació hi ha entre la mida de TechNova i el pressupost disponible a l'hora de triar entre Odoo Community i SAP Business One?

    A) La mida no influeix mai en la tria d'ERP
    B) SAP Business One és gratuït per a empreses petites
    C) El pressupost només afecta el SGBD, no l'ERP
    D) Com a PIME amb pressupost ajustat, una solució de cost inicial baix com Odoo Community s'ajusta millor que una solució com SAP, molt més cara per a aquest volum

**Resposta: D**

**8.** Un ERP integra les dades i processos de l'empresa mitjançant:

    A) Diversos gestors de bases de dades independents per mòdul
    B) Fulls de càlcul enllaçats
    C) Un únic sistema d'emmagatzematge/gestor de base de dades compartit
    D) Un servidor de correu centralitzat

**Resposta: C**

**9.** Un CRM gestiona normalment tres àrees bàsiques. Quina de les següents NO n'és una?

    A) Gestió comercial
    B) Màrqueting
    C) Servei postvenda / atenció al client
    D) Gestió de nòmines

**Resposta: D**

**10.** Quina diferència de control té l'usuari entre PaaS i IaaS segons la teoria?

    A) En IaaS l'usuari no té cap control sobre res
    B) En PaaS l'usuari no té cap control sobre la infraestructura però sí control parcial sobre la plataforma, mentre en IaaS té control total sobre la plataforma (SO inclòs) però no sobre el maquinari físic
    C) PaaS i IaaS donen exactament el mateix nivell de control
    D) En PaaS l'usuari controla el maquinari físic

**Resposta: B**

**11.** Un tècnic proposa per a una gran multinacional (500+ empleats, diverses seus) mantenir una única instància de base de dades sense rèpliques ni clústers "per simplicitat, com a l'etapa 1 de l'exemple d'escalat". Per què aquesta proposta és inadequada segons l'exemple de la teoria?

    A) Perquè és exactament el que recomana la teoria per a grans empreses
    B) Perquè les bases de dades úniques no existeixen
    C) Perquè la teoria mostra que a l'etapa de gran empresa cal una arquitectura de base de dades distribuïda (clústers, rèpliques, alta disponibilitat) per suportar milers de transaccions en temps real, cosa que una única instància no garanteix
    D) Perquè les multinacionals no necessiten bases de dades

**Resposta: C**

**12.** Què significa DMS en el context dels mòduls d'un ERP?

    A) Data Management System
    B) Gestió documental
    C) Distribution Management Service
    D) Direct Marketing System

**Resposta: A**

**13.** Quina llicència es caracteritza per un pagament únic que dona dret d'ús indefinit, amb cost addicional de manteniment anual?

    A) Llicència freemium
    B) Subscripció SaaS
    C) Llicència perpètua (on-premise)
    D) Llicència de codi obert

**Resposta: C**

**14.** Quina diferència hi ha entre verificar el sistema operatiu i verificar el SGBD durant la fase de verificació de la instal·lació?

    A) Verificar el SO implica comprovar serveis, connectivitat i recursos, mentre que verificar el SGBD implica comprovar que el servei de base de dades està actiu i que es pot connectar amb l'usuari creat
    B) Són exactament el mateix procés
    C) El SGBD no necessita verificar-se mai
    D) El SO no té serveis

**Resposta: A**

**15.** Quina seria la conseqüència més probable de saltar-se el pas de "proves de funcionament" abans de posar en producció un ERP-CRM recentment instal·lat, segons l'ordre de passos de la teoria?

    A) Cap, aquest pas és opcional i no afecta res
    B) Es podrien detectar en producció (amb dades i usuaris reals) errors de configuració que s'haurien pogut trobar i corregir abans, en un entorn controlat
    C) El sistema es tornaria automàticament més ràpid
    D) Els mòduls s'instal·larien sols

**Resposta: B**

**16.** Segons els criteris de la teoria, com s'ha de classificar TechNova per mida, tenint 45 treballadors i sense dades que indiquin que supera els llindars de volum de negoci i balanç?

    A) Petita empresa, perquè té entre 10 i 49 treballadors i no consta que superi els límits en dos dels tres criteris
    B) Mitjana empresa, perquè està a prop del límit superior de petita empresa i té una estructura funcional completa
    C) Microempresa, perquè té menys de 50 treballadors
    D) Gran empresa, perquè té cinc departaments

**Resposta: A**

**17.** Segons l'activitat 1.4, quina comanda es fa servir per comprovar la versió de PostgreSQL instal·lada?

    A) postgres --version
    B) pg_version
    C) sql --version
    D) psql --version

**Resposta: D**

**18.** Per què és important que la combinació de SO i SGBD triada a l'activitat 1.3 sigui coherent amb el sistema ERP-CRM triat a l'activitat 1.2?

    A) Perquè no té cap importància, es poden triar independentment
    B) Perquè cada ERP-CRM té requisits tècnics oficials propis de compatibilitat amb SO i SGBD
    C) Perquè tots els ERP funcionen amb qualsevol SGBD indistintament
    D) Perquè el fabricant obliga a triar sempre Linux

**Resposta: B**

**19.** Per què instal·lar un ERP amb un SGBD no oficialment suportat pel fabricant pot comportar pèrdua de suport tècnic?

    A) Perquè el fabricant sempre dona suport a qualsevol configuració
    B) Perquè els SGBD no suportats són sempre gratuïts
    C) Perquè no afecta el suport, només el rendiment
    D) Perquè el fabricant o partner de manteniment pot negar-se a donar suport si la instal·lació no segueix la configuració oficial

**Resposta: D**

**20.** Si dues empreses tenen la mateixa mida (45 empleats) però una és una consultora de software B2B (com TechNova) i l'altra és una botiga online B2C amb milers de comandes diàries, per què podria no ser vàlid recomanar el mateix ERP i la mateixa arquitectura a totes dues sense matisos?

    A) Perquè la mida és l'únic factor rellevant en qualsevol cas
    B) Perquè les botigues online no poden usar ERP
    C) Perquè els requisits tècnics (volum de transaccions, necessitat d'escalat, tipus de mòduls prioritaris com TPV/logística en el cas B2C) depenen també de l'activitat i del volum d'operacions, no només del nombre d'empleats
    D) Perquè B2B i B2C sempre necessiten el mateix programari

**Resposta: C**

**21.** Si una empresa com TechNova decidís, en comptes d'Odoo, apostar per un desenvolupament de programari a mida fet pel seu propi departament de Desenvolupament (25 persones) per digitalitzar tots els processos, quin inconvenient clau de la teoria sobre "programari a mida" hauria de tenir en compte abans de decidir-ho?

    A) Cap, ja tenen l'equip tècnic
    B) Que el programari a mida sempre és més barat que un ERP estàndard
    C) Que el programari a mida no es pot fer mai en local
    D) Que el programa no s'ha provat mai (a diferència d'un ERP estàndard ja testat en molts clients) i qualsevol canvi futur implicarà cost de desenvolupament intern, allunyant l'equip de la seva feina principal (projectes de clients)

**Resposta: D**

**22.** Segons la forma jurídica, una societat amb el capital dividit en participacions i responsabilitat limitada és una:

    A) Societat Anònima (SA)
    B) Societat col·lectiva
    C) Cooperativa
    D) Societat Limitada (SL)

**Resposta: D**

**23.** Què significa RPC segons la teoria?

    A) Remote Process Control
    B) Remote Procedure Call
    C) Rapid Process Configuration
    D) Remote Program Connection

**Resposta: B**

**24.** Per què no seria correcte recomanar sempre "escalat horitzontal des del primer dia" a qualsevol empresa que comença a implantar un ERP petit, segons el patró que descriu la teoria ("es comença amb escalat vertical per simplicitat")?

    A) Perquè per a una empresa petita l'escalat horitzontal suposa una arquitectura més complexa i un cost inicial més elevat que no es correspon amb les seves necessitats reals en aquell moment, sent més raonable començar per l'escalat vertical i migrar quan calgui
    B) Perquè l'escalat horitzontal és il·legal en fases inicials
    C) Perquè l'escalat vertical no existeix per a ERPs
    D) Perquè totes les empreses han de tenir sempre el mateix tipus d'escalat

**Resposta: A**

**25.** Quin ERP de la llista és descrit com "especialitzat en retail i distribució"?

    A) Sage 200/X3
    B) Oracle NetSuite
    C) Microsoft Dynamics 365
    D) Openbravo

**Resposta: A**

**26.** Quina relació hi ha entre el model de llicència freemium i el cas de HubSpot CRM?

    A) HubSpot és totalment de pagament des del primer usuari
    B) HubSpot és de codi obert
    C) HubSpot ofereix una versió gratuïta amb funcionalitats limitades i mòduls de pagament ampliats, típic del model freemium
    D) HubSpot no permet cap ús gratuït

**Resposta: C**

**27.** Odoo.sh es classifica, segons la teoria, com un exemple de:

    A) PaaS
    B) IaaS
    C) SaaS
    D) On-premise

**Resposta: A**

**28.** En una arquitectura de dues capes (two-tier), els components són:

    A) Presentació, lògica de negoci i dades
    B) Només base de dades
    C) Client i servidor
    D) Presentació i dades, sense lògica de negoci

**Resposta: C**

**29.** Per què la recomanació d'Odoo per a TechNova (activitat 1.2) es considera més adequada que SAP Business One?

    A) Perquè SAP Business One no té mòduls de vendes
    B) Perquè SAP no permet gestionar RRHH
    C) Perquè SAP suposaria un sobredimensionament i un cost més elevat per a una PIME de 45 treballadors
    D) Perquè Odoo és l'únic ERP amb CRM integrat

**Resposta: C**

**30.** Una empresa com TechNova (45 empleats, PIME, pressupost ajustat) rep la proposta de contractar Salesforce Sales Cloud com a únic sistema per digitalitzar TOTA l'empresa (RRHH, comptabilitat, projectes i vendes). Quin és l'error principal d'aquesta proposta, segons el raonament aplicat al cas?

    A) Salesforce és fonamentalment un CRM (orientat a vendes/relació amb clients) i no cobriria per si sol RRHH, comptabilitat ni gestió de projectes, que és el que necessita realment TechNova
    B) Salesforce no existeix en format SaaS
    C) Salesforce només funciona amb PostgreSQL
    D) Salesforce no permet integrar-se amb cap altre sistema

**Resposta: A**

**31.** Per què es recomana una arquitectura de 3 capes en comptes de 2 capes per a l'ERP de TechNova?

    A) Perquè és més barata d'implementar
    B) Perquè no requereix base de dades
    C) Perquè només permet un usuari connectat alhora
    D) Perquè separa presentació, lògica de negoci i dades, facilitant escalabilitat, manteniment i seguretat en una empresa amb diversos departaments

**Resposta: D**

**32.** Una empresa de 3 treballadors que ven directament a particulars des d'una única botiga local decideix implantar un ERP complet tipus SAP S/4HANA amb arquitectura de tres capes distribuïda en clústers. Segons els criteris de la teoria, aquesta decisió és:

    A) Adequada, perquè tot ERP ha de tenir sempre arquitectura distribuïda
    B) Obligatòria per llei
    C) Un possible sobredimensionament, ja que una arquitectura tan complexa i un ERP orientat a grans empreses no es correspon amb les necessitats d'una microempresa
    D) Irrellevant, l'arquitectura no depèn de la mida de l'empresa

**Resposta: C**

**33.** Una empresa que factura 60 milions d'euros anuals però només té 200 treballadors, segons els criteris de classificació per mida (superar els límits en dos de tres criteris), s'hauria de considerar:

    A) Sempre mitjana empresa, perquè el nombre de treballadors mana sobre la resta
    B) Possiblement gran empresa, si a més de superar el llindar de facturació (50M) també supera el de balanç (43M), ja que cal superar els límits en dos dels tres criteris
    C) Microempresa
    D) No es pot classificar mai una empresa amb aquestes dades

**Resposta: B**