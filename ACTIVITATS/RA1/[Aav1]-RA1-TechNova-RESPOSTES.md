## **Autora:** Mia Vázquez de Jesús     -     **Data:** 29/09/2026 (Dimarts)

**1\. Anàlisi legal i comercial** (Escollir una opció):

- Tipus d’empresa:

[X] Societat Limitada (S.L.)  
[ ] Societat Anònima (S.A.)  
[ ] Altres: \_\_\_\_\_\_\_\_\_\_\_

**Justificació**:
Tal com indica el seu nom comercial (TechNova S.L.), es tracta d'una Societat de Responsabilitat Limitada.


- Classificació per mida:

[ ] Microempresa  
[X] Petita empresa  
[ ] Mitjana empresa  
[ ] Gran empresa

**Justificació**:
L'empresa compta amb un total de 45 empleats (4 RRHH, 6 Vendes, 5 Màrqueting, 25 Desenvolupament i 5 Administració). Segons la classificació, les petites empreses tenen entre 10 i 49 treballadors.

- Tipus de servei:

[X] B2B  
[ ] B2C  
[ ] B2G

**Justificació**: 
Ofereixen serveis de consultoria tecnològica i desenvolupament de programari a mida per a altres empreses (Business to Business).

---

**2\. Preguntes de diagnòstic**

1. Quines eines utilitza actualment TechNova per gestionar els seus processos?

**Resposta:** 
Els seus diferents departaments utilitzen eines independents i desactualitzades, entre elles:
* RRH: fulls de càlcul d'Excel per a nòmines i gestió d'absències.
* VENDES: correu electrònic i documents de Word per a gstionar pressupostos i contractes.
* MÀRQUETING: eines pròpies per a campanyes sense connexió directa amb Vendes ni mètriques integrades.
* DESENVOLUPAMENT: trello per la gstió de projectes.
* ADMINISTRACIÓ: programari comptable local sense comunicació amb els altres departaments.

2. Quins problemes podrien sorgir per utilitzar eines no integrades?

**Resposta:** 

* TASQUES DUPLICADES: cal introduir manualment les mateixes dades en diferents programes.
* INCONSISTÈNCIA DE LA INFO: risc que les dades s'actualitzin en un lloc però no en un altre.
* PÈRDUA DE TRAÇABILITAT: dificultats al fer el seguiment d'un procés (des que entra un projecte  fins que es crea, s'entrega i es cobra).
* *PÈRDUA DE TEMPS: la manca de comunicació entre eines augmenta la càrrega de treball administrativa i el risc d'error per part del personal (ineficiència).
* *NO VISIBILITAT EN TEMPS REAL: no es poden obtenir informes globals ni prendre decisions r àpidament.
  
3. Quins processos s’estan gestionant per separat en diversos departaments i podrien beneficiar-se d’una gestió integrada?  

**Resposta:** 
* Vendes i Desenvolupament: quan un client accepta un pressupost, no es crea directament el projecte ni les tasques a Trello.
* *Finalització de feina i facturació (desenvolupament i administració): l'equip de desenvolupament acaba tasques o fa hores que després s'han de passar manualment a comptabilitat per facturar.
* Gestió de personal (RRHH i la resta): Les baixes o vacances no estan connectades amb la planificació de projectes ni amb les nòmines.

Tots aquests processos podrien beneficiar-se d'una gestió integrada, no únicament comunicant-se entre els diferents aparaments, però també per a qualsevol consulta els treballadors de cada apartament podrien visualitzar la informació correspondent que necessitin en temps real i de forma organitzada, estructurada i centralitzada.

4. Quines conseqüències pot tenir aquesta situació si l’empresa continua creixent? 

**Resposta:** 
Si l'empresa creix, la càrrega de feina manual serà inassumible, el que provocarà més errors en els lliuraments i la facturació, retards en l'atenció als clients i una pèrdua d'eficiència. A més, no podran escalar el negoci sense haver de contractar contínuament personal només per a tasques administratives.
  
5. Quins processos haurien d’estar connectats per millorar l’eficiència?

**Resposta:** 
Hauria d'haver-hi un flux integrat:

* Màrqueting amb Vendes: passar els contactes de les campanyes directament a l'equip comercial.
* Vendes amb Desenvolupament: convertir el pressupost d'un projecte amb tasques assignades.
* Desenvolupament amb Administració: vincular el treball fet amb la generació de la factura.
* RRHH amb Resta de departaments: tenir la disponibilitat del personal integrada amb la gestió dels projectes i les nòmines.

---


**3\. Diagnòstic tècnic**

1. Quin model de servei al núvol seria més adequat per a TechNova?  
     
    [ ] IaaS  
    [ ] PaaS  
    [X] SaaS  
   

**Justificació**:
Per a una PIME de 45 treballadors el millor és un model SaaS (software com a servei). D'aquesta manera només paguen per l'ús d'un ERP/CRM integrat al núvol i no s'han de preocupar de mantenir servidors, instal·lar programes ni fer actualitzacions. Així, els seus 25 desenvolupadors poden centrar-se en els projectes dels clients.

2. Quina arquitectura d’ERP seria més adequada?  
     
    [ ] ERP de 2 capes (client-servidor)  
    [X] ERP de 3 capes (presentació, lògica, dades)  
   

**Justificació**: 
L'arquitectura de 3 capes separa la interfície d'usuari, les regles de l'ERP i la base de dades. És l'opció correcta perquè permet treballar des de qualsevol lloc mitjançant un navegador, és molt més segura, fàcil de mantenir i permet a l'empresa creixer sense problemes.

---

**4\. Alternatives estratègiques**

1. És necessari implantar un ERP complet?

    [X] Sí  
    [ ] No

**Justificació**: 
Sí, és necessari ja que TechNova té un problema  on la informació està aïllada en pràcticament tots els departaments (RRHH, Vendes, Desenvolupament i Administració). Un ERP complet permet integrar totes aquestes àrees (projectes, facturació, personal i comptabilitat) en una sola plataforma centralitzada, evitant que la feina es dupliqui i fer errors manuals.

2. Seria suficient implantar només un CRM?

 	[ ] Sí  
 	[X] No

**Justificació**: 
No seria suficient ja que un CRM només resol la part comercial, el màrqueting i la relació amb els clients. No obstant això, deixaria fora la gestió interna de projectes de Desenvolupament (el Trello), la gestió de nòmines i absències de RRHH (l'excel) i el programari de comptabilitat que utilitza Administració.
---


**5\. Respon de forma argumentada:**

1. Quin impacte tindria l’ERP en la cultura de l’empresa? 

**Resposta:** 
L'impacte serà positiu a llarg termini, tot i que s'hauràn d'adaptar. Suposarà canviar la forma en la que porten treballant tot aquest temps; es passarà de departaments aïllats que utilitzen les seves pròpies eines (Excel, Word, Trello) a un entorn de treball col·laboratiu on la informació es comparteix en temps real. Això millorarà la comunicació interna, tot i que al principi caldrà acabar amb alguns hàbits de treball.

2. Quines resistències podrien sorgir i com es podrien gestionar?  

**Resposta:** 
La por al canvi, la por a no saber utilitzar la nova eina o sentir-se més controlats. Per gestionar-ho l'empresa hauria de:

* Oferir formació: és a dir, formar els treballadors segons el seu rol abans de començar a utilitzar el sistema.
* Comunicar els beneficis: explicar com l'ERP els estalviarà feina repetitiva i manuals en el seu dia a dia.
  
3. Com justificaries la inversió davant la direcció?  

**Resposta:** 
La inversió es justifica demostrant la millora o creixement de l'eficiència i la reducció de costos:

* Estalvi de temps: hi haurà menys hores dedicades a introduir dades manualment en documents diferents.
* Reducció d'errors cars: menys equivocacions en factures i pressupostos.
* Millora de la facturació: ara la facturació serà automàtica quan s'assoleixin les fites dels projectes.
* Poder escalar: l'empresa podrà gestionar més volum de negoci i clients sense haver d'augmentar el personal administratiu.
---

**6\. Test de seguiment – Indicadors clau (KPIs)**

1. Quin indicador reflecteix millor la millora en la gestió de factures després d’implantar l’ERP?  
     
    [ ] Nombre de clients nous al mes  
    [X] Reducció d’errors en facturació (%)  
    [ ] Temps mitjà de resposta a xarxes socials  
    [ ] Nombre de campanyes actives  
   

**Justificació**:
Com que Administració treballava amb eines aïllades i intoduïen les dades manualment, si es mesura el percentatge de d'errors reduïts en les factures es demostra directament la millora en la gestió i la precisió del nou sistema implementat.

2. Si l’ERP connecta Vendes amb Desenvolupament, quin KPI seria més útil per mesurar-ne l’impacte?  
     
    [X] Projectes lliurats a temps (%)  
    [ ] Nombre de reunions internes  
    [ ] Taxa de conversió de leads  
    [ ] Cost mitjà per campanya  
   

**Justificació**:
Integrar vendes amb desenvolupament permet que les condicions i fites pactades al contracte passin directament a la planificació del projecte. Mesurar el percentatge de projectes fets i entregats a temps permet veure si aquesta coordinació ha millorat el complir els terminis. 

3. Quin indicador ajuda a avaluar si RRHH gestiona millor les absències després de l’ERP?  
     
    [X] Absències registrades correctament (%)  
    [ ] Nombre d’empleats contractats  
    [ ] Temps mitjà de formació per empleat  
    [ ] Cost mensual de nòmines  
   

**Justificació**: 
Com que RRHH utilitzava fulls d'Excel sense cap traçabilitat ni control centralitzat, mesurar el percentatge d'absències que s'han registrat correctament demostra la millora en el control i el seguiment del personal de l'emprea.

4. Quin KPI reflecteix millor l’eficiència comercial després d’integrar CRM i ERP?  
     
    [X] Taxa de conversió de clients (%)  
    [ ] Nombre de correus enviats  
    [ ] Temps mitjà de càrrega del web  
    [ ] Nombre d’incidències tècniques  
   

**Justificació**: 
La integració entre el CRM i l'ERP permet fer un seguiment continu des del primer contacte comercial fins a la signatura del contracte i el cobrament. La taxa de conversió és el percentatge de gent interessada que acaba comprant de veritat.

5. Quin indicador seria útil per justificar la inversió davant la direcció?  
     
    [X] Reducció d’errors, millora en lliuraments i augment de conversió  
    [ ] Nombre d’empleats que utilitzen l’ERP  
    [ ] Quantitat de mòduls contractats  
    [ ] Temps dedicat a formació  
   

**Justificació**: 
Aquesta opció és la més completa per convèncer la direcció perquè demostra que els diners invertits en l'ERP han valgut la pena. En lloc de mirar una sola cosa, junta la millora en la feina diària (menys errors), el compliment de terminis (lliurar a temps) i el benefici econòmic (guanyar més clients).