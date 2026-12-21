# {{page-title}}

## Clinical Data Repository
Regione Lombardia (RL), al fine di favorire la progettazione di un’architettura integrata con un ecosistema FSE 2.0 orientato ai dati, intende valorizzare il patrimonio informativo sanitario disponibile attraverso la progressiva introduzione, nei contesti aziendali, di Clinical Data Repository (CDR) quali punti di acquisizione e consolidamento dei dati prodotti dai sistemi dipartimentali. 

Il CDR è un sistema centralizzato partizionato per Ente Sanitario in grado di abilitare una più efficace ed efficiente valorizzazione del patrimonio informativo disponibile per analisi su tematiche specifiche legate ad esigenze di operatività clinica o di governance sanitaria.

Questo scenario di trasformazione di servizi e tecnologie a disposizione dei professionisti (clinici e amministrativi) garantirà un utilizzo efficiente delle risorse disponibili utilizzando i canali d’integrazione tra il livello centrale e quello periferico in funzione della frequenza e del livello di granularità dei dati con cui questi necessitano di essere analizzati.

Al fine di consentire un’adeguata ideazione, prototipazione e avvio di servizi innovativi abilitati dal Clinical Data Repository è necessario definire le esigenze informative di business a cui i servizi innovativi del CDR devono rispondere e identificare casi d’uso funzionali abilitati dall’adozione del CDR, anche attraverso la valorizzazione di eventuali esperienze già maturate in contesti sanitari. Coerentemente con le esigenze di Regione Lombardia, nell’individuazione dei casi d’uso prioritari viene effettuata una distinzione - a seconda del destinatario del servizio - in casi d’uso clinici (migliore gestione delle cure e migliore assistenza sanitaria ai pazienti in cura) e di governo (monitoraggio di dati aggregati ai fini di governo e programmazione). 


## IG CDR
I profili definiti in questa guida implementativa (IG) rappresentano il modello dati adottato dalla soluzione CDR e pertanto potranno essere utilizzati nella forma e nelle modalità definite in questa guida e nello standard HL7 FHIR international.


## Fonte del dato
In una prima fase, i dati raccolti nel CDR sono esclusivamente i dati dei documenti prodotti a livello aziendale per assistiti in regione o fuori regione. 

I documenti da cui sono estratti i dati sono:

- Referto di Medicina di Laboratorio (tag: LAB),
- Referto di Radiologia (tag: RAD),
- Referto di Anatomia Patologica (tag: RAP),
- Verbale di Pronto Soccorso (tag: VPS),
- Lettera di dimissione Ospedaliera (tag: LDO),
- Certificato Vaccinale (tag: VACC),
- Piano Terapeutico Individuale (tag: PTI),
- Piano Assistenziale Individuale (tag: PAI),
- Profilo Sanitario Sintetico (tag: PSS),
- Tessera Portatore di Impianti (tag: PTI),
- Lettera di invito per screening o ad altri percorsi di prevenzione (tag: INVSCR),
- Lettera di invito alla vaccinazione (tag: INVVACC).

## Fruitori

La fruizione dei dati conservati nei CDR è ad uso delle aziende che hanno prodotto il dato. 
