# Activitat 1.3 — Sistema operatiu i SGBD adequats per a un ERP-CRM

1. Per als següents sistemes ERP-CRM, ompliu una taula amb el **sistema operatiu compatible** i el **SGBD compatible** de cadascun (busqueu la informació a la documentació oficial de cada fabricant):

   * SAP S/4HANA (o SAP Business One)
   * Microsoft Dynamics 365
   * Odoo
   * SuiteCRM

   | Sistema | Sistema operatiu compatible | SGBD compatible |
   | :---- | :---- | :---- |
   | SAP S/4HANA (o SAP Business One) | Linux (SUSE, Red Hat) o Windows Server | SAP HANA (en memòria) o Microsoft SQL Server |
   | Microsoft Dynamics 365 | Windows Server | Microsoft SQL Server |
   | Odoo | Linux (més recomenat/especificament Ubuntu/Debian), Windows i macOS | PostgreSQL (compatible de forma nativa  ) |
   | SuiteCRM | Linux (Apache/Nginx + PHP) i Windows | MySQL o MariaDB |

---

2. Si **TechNova S.L.** (vegeu activitat 1) decidís instal·lar un ERP-CRM **on-premise** als seus propis servidors, tenint en compte que l'equip de Desenvolupament ja té coneixements de Linux, quina combinació de **sistema + sistema operatiu + SGBD** recomanaríeu? Justifiqueu-ho.

Si TechNova decidís desplegar l'ERP-CRM en servidors propis, la combinació més adequada seria:
* **Sistema ERP-CRM:** Odoo (seleccionat prèviament)
* **Sistema Operatiu:** Linux (CONCRETAMENT Ubuntu Server)
* **Sistema Gestor de Bases de Dades (SGBD):** PostgreSQL (natiu com he mencionat abans)

Perquè?
- Com l'equip de TechNova domina i tenen coneixements de Linux, si utilitzen Ubuntu Server se'ls facilitarà la instal·lació, el manteniment, la gestió de permisos i la seguretat dels servidors sense necessitat d'aprendre altres entorns propietaris que siguin tancats.
- Linux combinat amb PostgreSQL ofereix un entorn natiu (és a dir, el sistema operatiu i la base de dades que Odoo fa servir per defecte i amb els quals ha estat dissenyat per funcionar) i estable (significa que no es penja i aguanta perfectament que molta gent el faci servir alhora sense fallar) per a Odoo, garantint una arquitectura de 3 capes robusta i un rendiment excel·lent per als 45 empleats.
- En tractar-se de components de codi obert o lliures de cost d'llicenciament s'evita pujar el pressupost d'infraestructura.

---

3. **Expliqueu, en 4-5 línies, què podria passar (a nivell tècnic i de suport) si s'intenta instal·lar un ERP-CRM amb un SGBD que **no** és oficialment compatible segons el fabricant.**
S'exposa el sistema a greus problemes tècnics i de suport, ja que l'aplicació podria utilitzar funcions específiques que no funcionen igual en un altre SGBD i provocar errors de lògica. A més, el fabricant rebutjaria qualsevol assistència o resolució si haguèssin problemes per no complir els requisits, la qual cosa, sumada a fallades i bloquejos de dades, posaria en risc la informació i estabilitat de l'empresa.
