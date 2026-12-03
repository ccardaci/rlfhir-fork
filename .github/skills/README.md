# Skill del repository

Le skill sono istruzioni specializzate che aiutano a svolgere attività ricorrenti sul progetto in modo coerente e controllato. Ogni skill definisce il proprio ambito, i passaggi da seguire e le verifiche da effettuare.

## Flusso di lavoro consigliato

Quando una richiesta parte da documenti di modifica e riguarda la Guida Implementativa, il flusso teorico è:

1. **`excel-yellow-changes`** — usare per un file `.xlsx` con modifiche a profili o altri artefatti FHIR, come StructureDefinition, CodeSystem, ValueSet o esempi. Interpreta le celle evidenziate in giallo, prepara un'anteprima e applica solo le modifiche approvate.
2. **`word-highlighted-changes`** — usare per modifiche alle pagine della Guida Implementativa indicate in un documento `.docx` o `.xlsx`. Analizza il testo evidenziato, individua le pagine interessate, mostra un'anteprima e applica solo le modifiche approvate.
3. **`ig-rl-sviluppo-versioning`** — dopo aver aggiornato e verificato i contenuti destinati a IG-RL-Sviluppo, aggiorna esclusivamente la data `Data ultimo aggiornamento` in `master.html` e incrementa `version` in `guide.yaml` secondo la categoria scelta dall'utente.
4. **`ig-rl-promote-draft-live`** — dopo che le modifiche di Sviluppo sono state validate e committate, ne promuove la sola data e la versione a IG-RL-Draft e IG-RL-Live, preservando il resto dei rispettivi file.

Le prime due skill non sono necessariamente consecutive: selezionare quella corrispondente al documento e all'ambito della modifica. `excel-yellow-changes` tratta gli artefatti FHIR, mentre `word-highlighted-changes` tratta le pagine della guida, anche quando il documento sorgente è un foglio Excel. Usarle entrambe solo se la richiesta comprende entrambi gli ambiti; non applicare una modifica a entrambi per default.

Le skill di versionamento e promozione riguardano il ciclo successivo: aggiornare IG-RL-Sviluppo e, una volta validate e committate le modifiche, promuoverle negli insiemi Draft e Live. La promozione non sostituisce la validazione e richiede di verificare la provenienza delle modifiche.
