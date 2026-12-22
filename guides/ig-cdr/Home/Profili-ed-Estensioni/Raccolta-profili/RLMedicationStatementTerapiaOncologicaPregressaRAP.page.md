# RLMedicationStatementTerapiaOncologicaPregressaRAP

- [RLMedicationStatementTerapiaOncologicaPregressaRAP](#RLMedicationStatementTerapiaOncologicaPregressaRAP)
  - [Descrizione](#descrizione)
  - [ValueSet](#valueset)

## Descrizione
Il profilo RLMedicationStatementTerapiaOncologicaPregressaRAP è stato strutturato a partire dalla risorsa generica FHIR [MedicationStatement](http://hl7.org/fhir/R4/medicationstatement.html) e descrive la terapia oncologica pregressa del paziente nel contesto del Referto di Anatomia Patologica (RAP) – Regione Lombardia.

Di seguito è presentato il contenuto del profilo in diversi formati. La corrispondente definizione è consultabile al seguente link: {{link:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLMedicationStatementTerapiaOncologicaPregressaRAP}}.

<br>
<div class="tab">
  <button class="tablinks active" onclick="openTab(event, 'Hybrid View')">Hybrid View</button>
  <button class="tablinks" onclick="openTab(event, 'Snapshot View')">Snapshot View</button>
  <button class="tablinks" onclick="openTab(event, 'Differential View')">Differential View</button>
  <button class="tablinks" onclick="openTab(event, 'Table View')">Table View</button>
  <button class="tablinks" onclick="openTab(event, 'XML View')">XML View</button>
  <button class="tablinks" onclick="openTab(event, 'JSON View')">JSON View</button>
  <button class="tablinks" onclick="openTab(event, 'Esempi')">Esempi applicati al profilo</button>
</div>

<div id="Snapshot View" class="tabcontent">
  <h3>Snapshot View</h3>
{{tree:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLMedicationStatementTerapiaOncologicaPregressaRAP, snapshot}}
</div>

<div id="Differential View" class="tabcontent">
  <h3>Differential View</h3>
{{tree:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLMedicationStatementTerapiaOncologicaPregressaRAP, diff}}
</div>

<div id="Hybrid View" class="tabcontent" style="display:block">
  <h3>Hybrid View</h3>
{{tree:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLMedicationStatementTerapiaOncologicaPregressaRAP, hybrid}}
</div>

<div id="Table View" class="tabcontent">
  <h3>Table View</h3>
{{table:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLMedicationStatementTerapiaOncologicaPregressaRAP, snapshot}}
</div>

<div id="XML View" class="tabcontent">
  <h3>XML View</h3>
{{xml:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLMedicationStatementTerapiaOncologicaPregressaRAP, snapshot}}
</div>

<div id="JSON View" class="tabcontent">
  <h3>JSON View</h3>
{{json:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLMedicationStatementTerapiaOncologicaPregressaRAP, snapshot}}
</div>

<div id="Esempi" class="tabcontent">
 <h3>Esempi</h3>
MedicationStatementTerapiaOncologicaPregressa: {{link:MedicationStatement/Example-MedicationStatementTerapiaOncologicaPregressa-1-RAP}}
<br>
</div>

<!-- ===================================================FINE SEZIONE=================================================== -->

## ValueSet
Il profilo RLMedicationStatementTerapiaOncologicaPregressaRAP non utilizza ValueSet dedicati: 

| Nome | Descrizione | Riferimento al dettaglio della codifica |
|---|---|---|
| code | Codice | La codifica è definita dal sistema `http://loinc.org`, OID 2.16.840.1.113883.6.1 |
