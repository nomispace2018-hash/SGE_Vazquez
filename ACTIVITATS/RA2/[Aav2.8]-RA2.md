# Activitat 2.8 - Verificació del funcionament i documentació d'incidències
## 1. Pla de proves

En aquest apartat he seleccionat quatre activitats que he realitzat durant el bloc del RA2. Per a cadascuna he definit una acció, el resultat que esperava obtenir i el resultat que he obtingut després de fer les comprovacions.

### Fitxa de prova 1 → Activitat 2.3: Accés a Odoo per xarxa local

- **Component/activitat provada:** Accés a la instal·lació d'Odoo des d'un altre dispositiu connectat a la mateixa xarxa local.
- **Acció realitzada:** He configurat l'accés a Odoo mitjançant l'adreça IP local del meu ordinador i el port corresponent. També he creat una regla d'entrada al tallafoc de Windows per permetre les connexions al port 8069. Finalment, he provat d'accedir a Odoo des de l'ordinador d'una companya.
- **Resultat esperat:** Que un altre dispositiu connectat a la mateixa xarxa local pugui arribar a la instal·lació d'Odoo introduint la meva adreça IP i el port al navegador.
- **Resultat obtingut:** He pogut accedir correctament a Odoo des de l'ordinador de la meva companya. S'han mostrat les bases de dades disponibles, fet que confirma que la connexió entre els dos dispositius funciona.
- **Correcte (Sí/No):** Sí.

### Fitxa de prova 2 → Activitat 2.5: Actualització del mòdul Contactes

- **Component/activitat provada:** Mòdul Contactes d'Odoo i conservació de les dades després d'una actualització.
- **Acció realitzada:** Abans d'actualitzar el mòdul, he creat dos contactes de prova anomenats Empresa Test 1 i Empresa Test 2. Després he entrat a Aplicacions, he buscat el mòdul Contactes i he seleccionat l'opció Actualitzar des del menú dels tres punts. Quan ha acabat el procés, he tornat al mòdul Contactes per comprovar les dades.
- **Resultat esperat:** Que l'actualització del mòdul es completi correctament i que els contactes que havia creat abans continuïn guardats a la base de dades.
- **Resultat obtingut:** L'actualització s'ha completat correctament. He comprovat que Empresa Test 1 i Empresa Test 2 continuaven apareixent al llistat de contactes. Per tant, les dades s'han conservat després de l'actualització.
- **Correcte (Sí/No):** Sí.

### Fitxa de prova 3 → Activitat 2.6: Accés d'un usuari de tipus Portal

- **Component/activitat provada:** Creació i accés d'un usuari de tipus Portal a Odoo.
- **Acció realitzada:** He creat el contacte Cliente Portal amb el correu "portal@example.com". Després he concedit l'accés al portal, he configurat manualment la contrasenya des de l'apartat d'usuaris i he iniciat sessió amb aquest compte des d'una finestra d'incògnit del navegador.
- **Resultat esperat:** Que el contacte es pugui convertir en un usuari de tipus Portal, iniciar sessió amb les seves credencials i accedir a la seva àrea personal sense tenir els permisos d'un usuari intern.
- **Resultat obtingut:** He pogut iniciar sessió correctament i he accedit a la pàgina de "Mi cuenta". He comprovat que l'usuari pot consultar les seves dades personals, les adreces i les opcions de connexió i seguretat. També he verificat que no té accés al panell intern d'administració ni a les aplicacions internes d'Odoo.
- **Correcte (Sí/No):** Sí.

### Fitxa de prova 4 → Activitat 2.7: Entorns de desenvolupament, preproducció i producció

- **Component/activitat provada:** Creació i funcionament de les bases de dades `empresa_DEV`, `empresa_PRE` i `empresa_PROD`.
- **Acció realitzada:** He duplicat la base de dades original `miadb` des del gestor de bases de dades d'Odoo per crear els tres entorns. Després he entrat a cadascun d'ells i he instal·lat el mòdul Projecte. He comprovat que es podia obrir correctament a DEV, després a PRE i finalment a PROD.
- **Resultat esperat:** Que les tres bases de dades es creïn correctament i que el mòdul Projecte es pugui instal·lar i utilitzar en cadascun dels entorns.
- **Resultat obtingut:** He creat correctament les tres bases de dades i he instal·lat el mòdul Projecte a totes tres. He pogut accedir a l'aplicació i comprovar que funciona en els tres entorns.
- **Correcte (Sí/No):** Sí.

## 2. Informe d'operacions realitzades

Durant el bloc del RA2 he realitzat diferents operacions relacionades amb la instal·lació, configuració, manteniment i comprovació d'Odoo. A continuació, documento algunes de les tasques principals que he dut a terme.

### Operació 1 — Instal·lació d'Odoo amb Docker

- **Operació:** Instal·lació i configuració d'una nova instància d'Odoo.
- **Acció/comanda executada:** He creat els fitxers "docker-compose.yml" i "odoo.conf" per configurar els contenidors d'Odoo i PostgreSQL. Després he iniciat els serveis des de PowerShell amb la comanda `docker compose up -d` i he comprovat el seu funcionament amb `docker ps`.
- **Resultat obtingut:** He aconseguit iniciar correctament. També he pogut accedir a Odoo des del navegador mitjançant http://localhost:807 i crear la base de dades de 'miadb'.
- **Data:** 29/11/2026

### Operació 2 — Còpia de seguretat de la base de dades

- **Operació:** Creació d'una còpia de seguretat de la base de dades "miadb".
- **Acció/comanda executada:** Primer he comprovat les bases de dades disponibles amb `docker exec -it odoo24-db psql -U odoo -l`. Després he entrat al contenidor de PostgreSQL i he executat `pg_dump -U odoo -Fc miadb > /tmp/backup.dump`. Finalment, he copiat el fitxer al meu ordinador amb `docker cp odoo24-db:/tmp/backup.dump .`.
- **Resultat obtingut:** He generat correctament el fitxer backup.dump i l'he copiat a la carpeta del projecte. He comprovat que el fitxer existia i que ocupava apox. uns 2.38MB.
- **Data:** 29/11/2026

### Operació 3 — Actualització i instal·lació de mòduls

- **Operació:** Actualització del mòdul de Contactes i la instalació d'un mòdul nou.
- **Acció/comanda executada:** Des de l'apartat Aplicacions d'Odoo he seleccionat l'opció Actualitzar del mòdul Contactes. Posteriorment, he buscat el mòdul Calendari i he seleccionat l'opció Activar per instal·lar-lo.
- **Resultat obtingut:** He comprovat que Contactes continuava funcionant després de l'actualització i que els registres creats anteriorment es conservaven. També he pogut obrir correctament el mòdul Calendari i comprovar que mostrava la vista setmanal.
- **Data:** 29/11/2026

### Operació 4 — Creació i configuració d'un usuari Portal

- **Operació:** Creació d'un usuari amb accés al portal d'Odoo.
- **Acció/comanda executada:** He creat el contacte Cliente Portal, després he instal·lat el mòdul Portal del client des de l'apartat Aplicacions i he utilitzat l'opció "d'Otorgar acces al portal", però com que no tenia configurat cap servidor de correu, he establert manualment la contrasenya des de l'apartat Usuaris, mitjançant l'opció CANVIAR LA CONTRASENYA.
- **Resultat obtingut:** He pogut iniciar sessió amb el compte Portal i accedir a la pàgina de "Mi cuenta". He comprovat que l'usuari només pot consultar les opcions corresponents al seu compte personal i no pot accedir a l'administració interna d'Odoo.
- **Data:** 3/12/2026

### Operació 5 — Creació dels entorns DEV, PRE i PROD

- **Operació:** Duplicació de la base de dades original per crear tres entorns de treball independents.
- **Acció/comanda executada:** He accedit al gestor de bases de dades d'Odoo i he utilitzat l'opció DUPLICAR sobre `miadb`. He creat les bases de dades `empresa_DEV`, `empresa_PRE` i `empresa_PROD`. Després he entrat a cadascuna i he instal·lat el mòdul projecte.
- **Resultat obtingut:** He creat bé les tres bases de dades i he comprovat que el mòdul "projecte" funcionès en cadascuna. Així he pogut seguir el procés de desenvolupament, preproducció i producció.
- **Data:** 3/12/2026

## 3. Documentació d'una incidència

Durant les activitats del RA2 no he tingut gaires errors greus que impedissin el funcionament d'Odoo. Tot i això, durant l'activitat 2.6 vaig trobar una incidència relacionada amb la configuració de l'accés al portal. Vaig dedicar força temps a buscar l'opció per concedir accés al contacte, però no apareixia a Odoo.

### Fitxa de la incidència

- **Data i hora:** 03/12/2026 a les 12:33

- **Activitat/component afectat:** Activitat 2.6 Serveis d'accés al sistema ERP-CRM. Mòdul Portal del client i gestió d'usuaris de tipus Portal.

- **Descripció del problema:**
  Després de crear el contacte Cliente Portal, vaig intentar trobar l'opció de "Concedir accés al portal" des de la seva fitxa de contacte, però no apareixia en cap dels menús que havia consultat.

  També vaig entrar a l'apartat "Ajustes, Usuarios y compañías, Usuarios" per comprovar si el compte ja existia, però no trobava cap usuari Portal creat.

  Durant força estona vaig revisar diferents apartats d'Odoo i vaig intentar localitzar l'opció, però no aconseguia trobar-la. El problema no era que el contacte estigués mal creat, sinó que faltava una funcionalitat necessària per poder concedir aquest accés.

- **Passos per reproduir-lo:**

  1. Utilitzar una nova base de dades.
  2. Entrar a l'aplicació Contactes d'Odoo.
  2. Crear un contacte nou i assignar-li el correu que vulguem.
  3. Obrir la fitxa del contacte i buscar l'opció per concedir-li accés al portal. No el trobarem.
  4. Corroborem **Ajustes → Usuarios y compañías → Usuarios** i comprovem que encara no hi ha cap usuari Portal associat al contacte.

- **Missatge d'error / log:**
  No s'ha mostrat cap missatge d'error tècnic ni cap registre de log. La incidència consistia en què l'opció "Otorgar acceso al portal" no apareixia a la fitxa del contacte perquè el mòdul corresponent encara no estava instal·lat.

- **Causa detectada:**
  Després de revisar les aplicacions disponibles, he descobert que el mòdul "Portal del client"" no estava instal·lat en el meu Odoo. Per aquest motiu, la funcionalitat per concedir accés al portal no estava disponible. Per tant, no era un problema de les dades del contacte ni de la configuració del correu electrònic, sinó que faltava instal·lar el mòdul necessari.

- **Solució aplicada:**
  He entrat a l'apartat Aplicacions d'Odoo, he buscat el mòdul de Portal del client i he seleccionat l'opció ACTIVAR per instalar-lo.

  Un cop finalitzada la instal·lació, he tornat a la fitxa del contacte Cliente Portal i ja he pogut trobar l'opció. L'he seleccionat i he concedit l'accés correctament.

  Com que no tenia configurat cap servidor de correu, no podia rebre la invitació per correu electrònic. Per això, he anat a l'apartat d'usuaris i he establert manualment la contrasenya. Finalment, he iniciat sessió amb l'usuari Portal des d'una finestra d'incògnit i he comprovat que podia accedir a la seva pàgina personal.

Aquesta incidència m'ha permès descobrir que, abans de buscar una funcionalitat dins dels menús d'Odoo, també és important comprovar si el mòdul que la proporciona està instal·lat. D'aquesta manera, he pogut solucionar el problema i completar la configuració de l'usuari Portal.