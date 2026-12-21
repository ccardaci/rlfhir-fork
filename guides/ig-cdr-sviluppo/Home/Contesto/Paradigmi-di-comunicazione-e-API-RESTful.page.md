# Paradigmi di comunicazione e API RESTful


# 1. Introduzione

Il CDR espone un **server FHIR R4** per la consultazione dei dati clinici. Tutte le ricerche avvengono sullo stesso endpoint, con chiamate HTTP GET nella forma:

```
GET <BASE>/<Risorsa>?<parametri di ricerca>
```

```
<BASE> = [api in corso di censimento]
```

Ogni ricerca restituisce un Bundle di tipo `searchset`.

Il server non espone servizi diversi per i diversi casi d'uso. La sezione 5 descrive degli **scenari di consultazione**: combinazioni di parametri suggerite al client per i casi d'uso più comuni. I parametri e i valori riportati negli scenari sono esempi, non vincoli.

L'elenco completo delle risorse e dei parametri di ricerca supportati è disponibile nel CapabilityStatement del server, all'indirizzo `<BASE>/metadata`.

# 2. Autenticazione, fruitori e visibilità

## 2.1 Credenziali e header

L'accesso al server avviene tramite **credenziale**. Il tipo di credenziale identifica il fruitore e permette al server di applicare le policy di accesso descritte nei paragrafi 2.2 e 2.3.

| Fruitore | Tipo di credenziale |
| -------- | ------------------- |
| Assistito | Credenziale SAML |
| Operatore | ACTIVCRED |

Le chiamate devono contenere i seguenti header:

| Nome header | Valore | Descrizione |
| ----------- | ------ | ----------- |
| SAML/ACTIVCRED | `<credenziale>` | Credenziale SAML (fruitore Assistito) o ACTIVCRED (fruitore Operatore) |
| Accept | application/json | Formato della risposta |

Esempio di chiamata:

```
curl -X GET "<BASE>/Condition?patient.identifier=<CODICE_FISCALE>&code=2.16.840.1.113883.6.103|<CODICE>&_sort=-onset-date&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related" \
  -H "SAML/ACTIVCRED: <credenziale SAML>" \
  -H "Accept: application/json"
```

## 2.2 Visibilità per l'assistito

L'assistito, autenticato con credenziale SAML, può consultare tutti i propri dati. Fanno eccezione, i dati provenienti da documenti che sono stati pubblicati come "Oscurati" al cittadino (P97).

## 2.3 Visibilità per l'operatore

L'operatore, autenticato con credenziale ACTIVCRED, può consultare i dati per finalità di cura in base al proprio ruolo.

Ogni ricerca restituisce esclusivamente i dati che provengono da documenti che il ruolo dell'operatore è abilitato a consultare. Il documento di provenienza di ciascun dato è individuato dalla Composition e dalla DocumentReference collegate (vedi paragrafo 3.3).

La tabella seguente riporta la visibilità di ciascun tipo di documento per ruolo. La colonna "Sigla" collega il tipo di documento ai profili della matrice del paragrafo 4.1.

| Tipo documento | Sigla | Codice tipo documento | 6 - MMG/PLS | 14 - Medico RSA | 13 - Medico | 15 - Infermiere | 33 - Ostetrica | 1 - Farmacista |
| -------------- | ----- | --------------------- | ----------- | --------------- | ----------- | --------------- | -------------- | -------------- |
| Referto di laboratorio | LAB | 11502-2 | SI | SI | SI | SI | SI | NO |
| Referto di radiologia | RAD | 68604-8 | SI | SI | SI | SI | SI | NO |
| Referto di specialistica ambulatoriale | RSA | 11488-4 | SI | SI | SI | SI | SI | NO |
| Referto di anatomia patologica | RAP | 11526-1 | SI | SI | SI | NO | NO | NO |
| Verbale di pronto soccorso | VPS | 59258-4 | SI | SI | SI | SI | SI | NO |
| Lettera di dimissione | LDO | 34105-7 | SI | SI | SI | SI | SI | NO |
| Profilo sanitario sintetico | PSS | 60591-5 | SI | SI | SI | SI | SI | NO |
| Scheda singola vaccinazione | VACC | 87273-9 | SI | SI | SI | SI | SI | NO |
| Certificato vaccinale | VACC | 82593-5 | SI | SI | SI | SI | SI | NO |
| Tessera portatore di impianto | TPI | 101881-1 | SI | SI | SI | NO | NO | NO |
| Piano terapeutico | PTI | 77604-7 | SI | SI | SI | NO | NO | SI |
| Piano assistenziale individuale | PAI | 31 | SI | SI | SI | NO | NO | NO |

I codici sono LOINC (`http://loinc.org`), tranne il codice del Piano assistenziale individuale, che appartiene al system `urn:oid:2.16.840.1.113883.2.9.2.30.3.1.6.10`.

# 3. Convenzioni comuni

## 3.1 Identificazione dell'assistito

Il parametro `patient.identifier` contiene il codice fiscale dell'assistito.

## 3.2 Parametri di tipo codice e data

- I parametri di tipo codice si valorizzano nel formato `[system]|[codice]`, dove il system è un OID (per esempio `2.16.840.1.113883.6.103|<CODICE>` per ICD-9-CM).
- Le date si valorizzano nel formato `YYYY-MM-DD`. Gli intervalli si esprimono ripetendo il parametro con i prefissi `ge` e `le`, per esempio `date=ge2025-01-01&date=le2025-12-31`.

## 3.3 Documento di provenienza del dato

Per recuperare insieme al dato anche il documento da cui proviene, si usano i parametri:

```
_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

In questo modo il Bundle di risposta contiene anche la Composition e la DocumentReference, che riportano i metadati e i dati del documento di provenienza.

## 3.4 Ordinamento e paginazione

- `_sort` ordina i risultati per data. Il prefisso `-` indica l'ordine decrescente, per esempio `_sort=-date`.
- `_count` indica il numero di risultati per pagina. Negli esempi è valorizzato a `10`.
- Per ottenere solo il dato più recente si usano `_sort` decrescente e `_count=1`.

# 4. Risorse e profili

## 4.1 Profili RL per risorsa

La matrice seguente indica, per ogni risorsa, per quali tipi di documento esiste almeno un profilo RL. Le sigle corrispondono a quelle della tabella del paragrafo 2.3. L'elenco completo dei profili è nella {{pagelink:Home/Profili-ed-Estensioni/Libreria-Profili.page.md, text:Libreria profili}}.

La colonna "Scenari" indica se la risorsa è interrogata direttamente in almeno uno degli scenari della sezione 5.

| Risorsa | Core | RAD | RSA | RAP | VPS | LDO | PSS | VACC | TPI | PTI | PAI | Scenari |
| ------- | :--: | :-: | :-: | :-: | :-: | :-: | :-: | :--: | :-: | :-: | :-: | :-----: |
| AllergyIntolerance | ✓ | | | | | | | | | | ✓ | Sì |
| AuditEvent | | | | | | | | | | | | Sì |
| CarePlan | | | | | ✓ | | ✓ | | | ✓ | ✓ | No |
| ChargeItem | | | | | | | | | | | ✓ | No |
| CommunicationRequest | | | | | | | | | | | ✓ | No |
| Composition | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | No |
| Condition | ✓ | | | | | | | | | ✓ | ✓ | Sì |
| Coverage | | | | | | | ✓ | | | | | No |
| Device | | | | | | | | | ✓ | | | No |
| DeviceRequest | | | | | | | | | | | ✓ | No |
| DeviceUseStatement | | | | | | | | | ✓ | | | No |
| DiagnosticReport | | | | | | | ✓ | | | | | Sì |
| Encounter | ✓ | | | | | | | | | | ✓ | Sì |
| FamilyMemberHistory | ✓ | | | | | | | | | | | No |
| Goal | | | | | | | | | | | ✓ | No |
| ImagingStudy | | ✓ | | ✓ | | | | | | | | Sì |
| Immunization | | | | | | | ✓ | ✓ | | | | Sì |
| ImmunizationRecommendation | | | | | | | | | | | | Sì |
| Location | ✓ | | | | | | | | | | | Sì |
| Media | | | | ✓ | | | | | | | | No |
| Medication | | | ✓ | ✓ | | | | | | ✓ | ✓ | No |
| MedicationAdministration | | | ✓ | | ✓ | ✓ | | | | | | Sì |
| MedicationDispense | | | | | | | | | | | | Sì |
| MedicationRequest | | | ✓ | | ✓ | ✓ | ✓ | | | ✓ | ✓ | Sì |
| MedicationStatement | | ✓ | ✓ | ✓ | | | ✓ | | | | | Sì |
| Observation | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ | ✓ | Sì |
| Organization | | | | | | | | | | | ✓ | No |
| OrganizationAffiliation | | | | | | | | | | | ✓ | No |
| Procedure | | | | ✓ | | ✓ | ✓ | | | | ✓ | Sì |
| ServiceRequest | ✓ | | | | | | | | | | ✓ | No |
| Specimen | | | | ✓ | | | | | | | | No |

Le risorse `AuditEvent`, `ImmunizationRecommendation` e `MedicationDispense` non hanno profili RL.

Le risorse `Composition` sono restituite insieme ai dati tramite il parametro `_revinclude=Composition:entry` (vedi paragrafo 3.3).

# 5. Scenari di consultazione

Gli scenari seguenti sono esempi di ricerca per i casi d'uso più comuni. I parametri e i valori riportati possono essere adattati dal client. La visibilità dei dati restituiti dipende sempre dal fruitore e, per l'operatore, dal ruolo (sezione 2).

| Scenario | Assistito | Operatore | Risorse |
| -------- | :-------: | :-------: | ------- |
| [5.1 Dati clinici](#51-dati-clinici) | ✓ | | Condition, AllergyIntolerance, MedicationStatement, MedicationDispense, Observation, Procedure, DiagnosticReport, Immunization |
| [5.2 Andamento dati clinici](#52-andamento-dati-clinici) | ✓ | ✓ | Observation |
| [5.3 Sintesi eventi](#53-sintesi-eventi) | ✓ | ✓ | Encounter, Condition |
| [5.4 Dettaglio sintesi eventi](#54-dettaglio-sintesi-eventi) | ✓ | ✓ | Observation, Immunization, ImagingStudy |
| [5.5 Dossier farmaceutico](#55-dossier-farmaceutico) | ✓ | ✓ | AllergyIntolerance, MedicationDispense, MedicationRequest, MedicationAdministration |
| [5.6 Accesso ai dati](#56-accesso-ai-dati) | ✓ | | AuditEvent |
| [5.7 Vaccinazioni](#57-vaccinazioni) | | ✓ | Immunization, ImmunizationRecommendation |
| [5.8 Ricovero e pronto soccorso](#58-ricovero-e-pronto-soccorso) | | ✓ | Encounter, Condition, Location |
| [5.9 Prestazioni](#59-prestazioni) | | ✓ | Encounter |
| [5.10 Parametri clinici rilevanti](#510-parametri-clinici-rilevanti) | | ✓ | Condition, AllergyIntolerance, MedicationStatement, MedicationDispense, Observation, Procedure, DiagnosticReport, Immunization |

## 5.1 Dati clinici

Consultazione dei dati clinici dell'assistito per codice, con ordinamento per data.

**Condition**: codice ICD-9-CM.

```
GET <BASE>/Condition?patient.identifier=<CODICE_FISCALE>&code=2.16.840.1.113883.6.103|<CODICE>&_sort=-onset-date&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**AllergyIntolerance**: codice WHO ATC (`2.16.840.1.113883.6.73`), AIC (`2.16.840.1.113883.2.9.6.1.5`) o IPSNoAllergiesInfo (`2.16.840.1.113883.11.22.9`).

```
GET <BASE>/AllergyIntolerance?patient.identifier=<CODICE_FISCALE>&code=<SYSTEM>|<CODICE>&date=ge<YYYY-MM-DD>&_sort=-date&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**MedicationStatement**: codice ATC (`2.16.840.1.113883.6.73`), AIC (`2.16.840.1.113883.2.9.6.1.5`) o GE (`2.16.840.1.113883.2.9.6.1.51`).

```
GET <BASE>/MedicationStatement?patient.identifier=<CODICE_FISCALE>&code=<SYSTEM>|<CODICE>&_sort=-effective&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**MedicationDispense**: codice AIC.

```
GET <BASE>/MedicationDispense?patient.identifier=<CODICE_FISCALE>&code=2.16.840.1.113883.2.9.6.1.5|<CODICE>&_sort=-whenhandedover&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**Observation**: codice LOINC (`2.16.840.1.113883.6.1` o `http://loinc.org`) o ICD-9-CM (`2.16.840.1.113883.6.103`).

```
GET <BASE>/Observation?patient.identifier=<CODICE_FISCALE>&code=<SYSTEM>|<CODICE>&_sort=-date&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**Procedure**: codice ICD-9-CM procedura.

```
GET <BASE>/Procedure?patient.identifier=<CODICE_FISCALE>&code=2.16.840.1.113883.6.104|<CODICE>&date=ge<YYYY-MM-DD>&_sort=-date&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**DiagnosticReport**: codice LOINC del referto.

```
GET <BASE>/DiagnosticReport?patient.identifier=<CODICE_FISCALE>&code=2.16.840.1.113883.6.1|<CODICE>&_sort=-date&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**Immunization**: codice del vaccino AIC (`2.16.840.1.113883.2.9.6.1.5`) o ATC (`2.16.840.1.113883.6.73`).

```
GET <BASE>/Immunization?patient.identifier=<CODICE_FISCALE>&vaccine-code=<SYSTEM>|<CODICE>&_sort=-date&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

## 5.2 Andamento dati clinici

Andamento nel tempo di un'osservazione in un intervallo di date. Per l'assistito si suggeriscono intervalli di 3, 6 o 12 mesi. Per l'operatore, con `_sort=-date` e `_count=1` si ottiene l'ultimo dato disponibile.

**Observation**

```
GET <BASE>/Observation?patient.identifier=<CODICE_FISCALE>&code=<SYSTEM>|<CODICE>&date=ge<YYYY-MM-DD>&date=le<YYYY-MM-DD>&_sort=-date&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

## 5.3 Sintesi eventi

Elenco degli eventi sanitari dell'assistito, con le strutture, i reparti e i professionisti coinvolti.

**Encounter** (assistito e operatore)

```
GET <BASE>/Encounter?patient.identifier=<CODICE_FISCALE>&_sort=-date&_count=10&_include=Encounter:location&_include=Encounter:participant&_include:iterate=Location:organization&_include:iterate=PractitionerRole:practitioner&_include:iterate=Organization:partof&_include:iterate=Composition:author&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**Condition** (operatore): condizioni con l'Encounter collegato e le relative strutture e professionisti.

```
GET <BASE>/Condition?patient.identifier=<CODICE_FISCALE>&_sort=-onset-date&_count=10&_include=Condition:encounter&_include:iterate=Encounter:location&_include:iterate=Location:organization&_include:iterate=Encounter:participant&_include:iterate=PractitionerRole:practitioner&_include:iterate=Organization:partof&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

## 5.4 Dettaglio sintesi eventi

Dati collegati a uno specifico evento, a partire dall'id dell'Encounter ottenuto con lo scenario 5.3.

**Observation**

```
GET <BASE>/Observation?patient.identifier=<CODICE_FISCALE>&encounter=<ID_ENCOUNTER>&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**Immunization**

```
GET <BASE>/Immunization?patient.identifier=<CODICE_FISCALE>&encounter=<ID_ENCOUNTER>&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**ImagingStudy**

```
GET <BASE>/ImagingStudy?patient.identifier=<CODICE_FISCALE>&encounter=<ID_ENCOUNTER>&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

## 5.5 Dossier farmaceutico

Consultazione di allergie, prescrizioni, erogazioni e somministrazioni di farmaci.

**AllergyIntolerance**

```
GET <BASE>/AllergyIntolerance?patient.identifier=<CODICE_FISCALE>&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**MedicationDispense**: con il farmaco e la prescrizione collegati.

```
GET <BASE>/MedicationDispense?patient.identifier=<CODICE_FISCALE>&whenhandedover=ge<YYYY-MM-DD>&whenhandedover=le<YYYY-MM-DD>&_sort=-whenhandedover&_count=10&_include=MedicationDispense:medication&_include=MedicationDispense:prescription&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**MedicationRequest**: con il farmaco, il prescrittore e l'Encounter collegati.

```
GET <BASE>/MedicationRequest?patient.identifier=<CODICE_FISCALE>&authoredon=ge<YYYY-MM-DD>&authoredon=le<YYYY-MM-DD>&_sort=-authoredon&_count=10&_include=MedicationRequest:medication&_include=MedicationRequest:requester&_include=MedicationRequest:encounter&_include:iterate=Encounter:location&_include:iterate=Location:organization&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**MedicationAdministration**: con il farmaco, il contesto e la richiesta collegati.

```
GET <BASE>/MedicationAdministration?patient.identifier=<CODICE_FISCALE>&effective-time=ge<YYYY-MM-DD>&effective-time=le<YYYY-MM-DD>&_sort=-effective-time&_count=10&_include=MedicationAdministration:medication&_include=MedicationAdministration:context&_include=MedicationAdministration:request&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

## 5.6 Accesso ai dati

Eventi di accesso ai dati dell'assistito.

**AuditEvent**

```
GET <BASE>/AuditEvent?patient.identifier=<CODICE_FISCALE>&date=ge<YYYY-MM-DD>&_sort=-date&_count=10
```

## 5.7 Vaccinazioni

Vaccinazioni eseguite e raccomandate.

**Immunization**: con la struttura in cui è stata eseguita la vaccinazione.

```
GET <BASE>/Immunization?patient.identifier=<CODICE_FISCALE>&vaccine-code=<SYSTEM>|<CODICE>&_sort=-date&_count=10&_include=Immunization:location&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**ImmunizationRecommendation**: tipo di vaccino AIC o ATC.

```
GET <BASE>/ImmunizationRecommendation?patient.identifier=<CODICE_FISCALE>&vaccine-type=<SYSTEM>|<CODICE>&_sort=-date&_count=10
```

## 5.8 Ricovero e pronto soccorso

Ricoveri (`IMP`) e accessi in pronto soccorso (`EMER`), con diagnosi, strutture e reparti.

**Encounter**: con le Condition e le Composition collegate all'Encounter. Si può filtrare per struttura con `location.organization.identifier`, per valore di Observation con `_has:Observation:encounter:value-concept` e per codice di Condition con `_has:Condition:encounter:code`.

```
GET <BASE>/Encounter?patient.identifier=<CODICE_FISCALE>&class=IMP,EMER&date=ge<YYYY-MM-DD>&_sort=-date&_count=10&_include=Encounter:location&_include=Encounter:participant&_include:iterate=Location:organization&_include:iterate=PractitionerRole:practitioner&_include:iterate=Organization:partof&_include:iterate=Composition:author&_revinclude=Composition:entry&_revinclude=Composition:encounter&_revinclude=Condition:encounter&_revinclude:iterate=DocumentReference:related
```

**Condition**

```
GET <BASE>/Condition?patient.identifier=<CODICE_FISCALE>&encounter.class=IMP,EMER&_count=10&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

**Location**: strutture e reparti associati agli Encounter di ricovero o pronto soccorso.

```
GET <BASE>/Location?_has:Encounter:location:patient.identifier=<CODICE_FISCALE>&_has:Encounter:location:class=IMP&_count=10&_include=Location:organization&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

## 5.9 Prestazioni

Prestazioni ambulatoriali (`AMB`) per branca specialistica.

**Encounter**: con le ServiceRequest, le Condition e le Composition collegate all'Encounter.

```
GET <BASE>/Encounter?patient.identifier=<CODICE_FISCALE>&class=AMB&date=ge<YYYY-MM-DD>&_has:ServiceRequest:encounter:category=<SYSTEM>|<COD_BRANCA>&_sort=-date&_count=10&_include=Encounter:location&_include=Encounter:participant&_include:iterate=Location:organization&_include:iterate=PractitionerRole:practitioner&_include:iterate=Organization:partof&_include:iterate=Composition:author&_revinclude=Composition:entry&_revinclude=Composition:encounter&_revinclude=ServiceRequest:encounter&_revinclude=Condition:encounter&_revinclude:iterate=DocumentReference:related
```

## 5.10 Parametri clinici rilevanti

Ultimo dato disponibile per un codice. Le ricerche sono le stesse dello scenario 5.1, con `_sort` decrescente e `_count=1`. Per Observation è utilizzabile anche il Nomenclatore tariffario Min./Reg. (`2.16.840.1.113883.2.9.2.30.4.1`).

Esempio con **Condition**:

```
GET <BASE>/Condition?patient.identifier=<CODICE_FISCALE>&code=2.16.840.1.113883.6.103|<CODICE>&_sort=-onset-date&_count=1&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```

Esempio con **Observation**:

```
GET <BASE>/Observation?patient.identifier=<CODICE_FISCALE>&code=<SYSTEM>|<CODICE>&_sort=-date&_count=1&_revinclude=Composition:entry&_revinclude:iterate=DocumentReference:related
```
