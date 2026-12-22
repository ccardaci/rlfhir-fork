# RLImmunizationRecommendationINVVACC

- [RLImmunizationRecommendationINVVACC](#RLImmunizationRecommendationINVVACC)
  - [Descrizione](#descrizione)
  - [ValueSet](#valueset)

## Descrizione
Il profilo RLImmunizationRecommendationINVVACC è stato strutturato a partire dalla risorsa generica FHIR [ImmunizationRecommendation](http://hl7.org/fhir/R4/immunizationrecommendation.html) e descrive la raccomandazione vaccinale oggetto della lettera di invito: malattia bersaglio, numero di dose e stato della raccomandazione nel contesto della Lettera di invito per Vaccinazione – Regione Lombardia.

Di seguito è presentato il contenuto del profilo in diversi formati. La corrispondente definizione è consultabile al seguente link: {{link:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLImmunizationRecommendationINVVACC}}.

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
{{tree:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLImmunizationRecommendationINVVACC, snapshot}}
</div>

<div id="Differential View" class="tabcontent">
  <h3>Differential View</h3>
{{tree:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLImmunizationRecommendationINVVACC, diff}}
</div>

<div id="Hybrid View" class="tabcontent" style="display:block">
  <h3>Hybrid View</h3>
{{tree:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLImmunizationRecommendationINVVACC, hybrid}}
</div>

<div id="Table View" class="tabcontent">
  <h3>Table View</h3>
{{table:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLImmunizationRecommendationINVVACC, snapshot}}
</div>

<div id="XML View" class="tabcontent">
  <h3>XML View</h3>
{{xml:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLImmunizationRecommendationINVVACC, snapshot}}
</div>

<div id="JSON View" class="tabcontent">
  <h3>JSON View</h3>
{{json:https://fhir.siss.regione.lombardia.it/StructureDefinition/RLImmunizationRecommendationINVVACC, snapshot}}
</div>

<div id="Esempi" class="tabcontent">
 <h3>Esempi</h3>
Example-ImmunizationRecommendation-1-INVVACC: {{link:ImmunizationRecommendation/Example-ImmunizationRecommendation-1-INVVACC}}
<br>
Example-ImmunizationRecommendation-2-INVVACC: {{link:ImmunizationRecommendation/Example-ImmunizationRecommendation-2-INVVACC}}
<br>
</div>

<!-- ===================================================FINE SEZIONE=================================================== -->

## ValueSet
Il profilo RLImmunizationRecommendationINVVACC non utilizza ValueSet dedicati: 

| Nome | Descrizione | Riferimento al dettaglio della codifica |
|---|---|---|
| code | Codice | La codifica è definita dal sistema `http://loinc.org`, OID 2.16.840.1.113883.6.1 |
