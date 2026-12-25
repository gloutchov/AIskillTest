# Piano di evoluzione

Questo piano governa le prossime modifiche del progetto `AIskillTest`. Ogni milestone deve essere sviluppata su un branch dedicato, validata, poi committata, mergiata su `main`, pushata e taggata quando produce una nuova versione dell'app.

Versione di partenza: `1.0.0`.

Versione candidata `3.5.9` (ultimo tag pubblicato `v3.5.8`), con le milestone 0–29 completate. Il maintainer ha validato il diff della patch editoriale il `2026-11-27`.

## Regole di release

- Modifica piccola: incremento `0.0.1`.
- Modifica media: incremento `0.1.0`.
- Modifica grossa: incremento `1.0.0`.
- Ogni tag GitHub deve essere annotato nel formato `vX.Y.Z`.
- Il tag va creato solo dopo merge su `main` e push del branch principale.
- Se una milestone cambia solo documentazione e non il comportamento dell'app, non richiede tag salvo decisione esplicita.

## Flusso operativo per ogni milestone

1. Partire da `main` aggiornato e pulito.
2. Creare un branch dedicato con nome descrittivo.
3. Implementare una sola milestone per branch.
4. Validare localmente.
5. Far validare la modifica al maintainer.
6. Solo dopo validazione, eseguire commit.
7. Eseguire merge su `main`.
8. Pushare `main`.
9. Creare e pushare il tag se la milestone produce una nuova versione.
10. Eliminare il branch locale e remoto solo dopo conferma del maintainer che la milestone è chiusa.

## Inventario attuale del test

Il completo M22 contiene 50 unità di risposta in ogni forma A/B/C e IT/EN. Le sei decisioni E appartengono a due casi, già inclusi nelle 50 unità.

| Area primaria | Q | D | T | E | Totale |
| --- | ---: | ---: | ---: | ---: | ---: |
| F — Fondamenti | 11 | 1 | 0 | 0 | 12 |
| U — Uso operativo e multimodale | 8 | 3 | 2 | 3 | 16 |
| A — Agenti | 9 | 1 | 0 | 2 | 12 |
| H — Harness | 8 | 1 | 0 | 1 | 10 |
| Totale | 36 | 6 | 2 | 6 | 50 |

I 36 Q includono sei prove di comprensione e trenta scenari, con tutti i 25 obiettivi direttamente coperti. D e T non producono punti; E resta separato. Nessun conteggio aggiuntivo dai tag trasversali. Durata completa 40–55 minuti, stima editoriale da verificare; nessuna misura umana è stata comunicata nel messaggio di approvazione.

La banca tematica contiene 130 ID Q/D/T attivi, dopo lo spostamento di AG1–AG15 nell’[archivio storico](docs/archive/agents-original.json). Il completo usa 44 ID dedicati con riusi espliciti e sei ID LAB, per un totale di 180 ID classificati. Modern AI, Agents e Harness mantengono dieci Q con matrice vincolata; gli altri tematici e Primi passi conservano le proprie forme; il laboratorio autonomo resta da due casi/sei decisioni. Quattordici percorsi in totale. [Revisione bilingue e report campione](docs/M22_REVIEW.md).

### Evoluzione pianificata: AI moderne, agenti, harness e valutazione

- Revisione del piano: `2026-11-24`.
- Branch di questa proposta documentale: `plan/modern-ai-assessment-roadmap`.
- Stato della roadmap: approvata dal maintainer il `2026-11-25` e integrata su `main`; milestone 16 completata con blueprint `1.0.0`; milestone 17 completata e approvata, release `v3.0.0`; milestone 18 completata e approvata, release `v3.1.0`; milestone 19 completata e approvata, release `v3.2.0`; milestone 20 completata e approvata, release `v3.3.0`; milestone 21 completata e approvata, release `v3.4.0`; milestone 22 completata e approvata il `2026-11-26`, release `v3.5.0`.
- Finalità: mantenere il valore introduttivo del test e distinguere conoscenze, pratica dichiarata ed evidenze ottenute in esercizi simulati.
- Destinatari: persone che iniziano, utilizzatori operativi e persone che configurano o supervisionano agenti; i livelli devono essere riconoscibili senza imporre un percorso lineare.

La revisione della versione `2.4.1` ha rilevato questi punti di partenza:

- la banca contiene 115 domande base; nel test completo 21 domande su 50 sono dichiarative e solo 4 sono dedicate agli agenti
- le rubriche delle risposte aperte assegnano punti tramite presenza di parole chiave; un elenco pertinente può ottenere il massimo senza costituire una soluzione operativa
- nella simulazione con punteggio minimo sui quattro item Agents e massimo sugli altri item, il risultato globale è `92/100` con profilo `Champion`
- multimodalità, scelta di modelli e strumenti, MCP, skill e funzionamento complessivo degli harness non hanno una copertura dedicata adeguata

Per harness si intende qui il sistema di esecuzione che coordina modello, istruzioni, strumenti, ambiente, permessi, contesto, stato, avanzamento, recupero dagli errori e verifiche. Un eventuale harness usato per valutare agenti deve essere distinto da quello che ne governa l'esecuzione.

| Ordine | Milestone | Risultato atteso | Dipendenza | Versione target |
| --- | --- | --- | --- | --- |
| 1 | 16 - Matrice delle competenze e valutazione | Blueprint approvato per contenuti, prove e significato dei risultati | 15 completata | Nessun bump |
| 2 | 17 - Scoring, profili e storico | Evidenze separate e risultati senza qualifiche operative non supportate | 16 approvata | `3.0.0` |
| 3 | 18 - AI moderne e scelta degli strumenti | Percorso su capacità, modalità e compromessi operativi | 17 chiusa | `3.1.0` |
| 4 | 19 - Attività e workflow agentici | Scenari su delega, strumenti, supervisione ed errori | 18 chiusa | `3.2.0` |
| 5 | 20 - Harness, contesto e integrazioni | Percorso dedicato a esecuzione, stato, MCP e skill | 19 chiusa | `3.3.0` |
| 6 | 21 - Laboratorio operativo locale | Esercizi simulati con esiti verificabili nel browser | 20 chiusa | `3.4.0` |
| 7 | 22 - Test completo e validazione integrata | Copertura bilanciata e verifica dei percorsi aggiornati | 21 chiusa | `3.5.0` |

Le versioni sono target sequenziali: eventuali release intermedie richiedono di riallineare i target prima dell'implementazione. Il passaggio a `3.0.0` segnala il cambiamento del modello di valutazione; non implica una validazione psicometrica. Ogni milestone applicativa deve essere utilizzabile e documentata autonomamente; il test completo resta a 50 domande e i percorsi esistenti a 10 fino alla revisione prevista nella milestone 22. Le coperture non ancora introdotte devono essere dichiarate come tali.

Vincoli comuni alle milestone 16-22:

- una milestone per branch, con validazione del maintainer prima di commit e chiusura secondo il flusso operativo
- applicazione statica senza build o dipendenze runtime aggiuntive salvo necessità approvata e documentata
- dati iniziali facoltativi, risposte e storico locali; nessuna API AI, telemetria o valutazione esterna delle risposte
- esercizi con dati sintetici e strumenti simulati; nessuna azione reale su account, file del dispositivo o sistemi aziendali
- contenuti, interfaccia, feedback ed export in italiano e inglese; forme A/B/C con matrice e difficoltà progettate in modo coerente
- risultati limitati alle aree e al tipo di evidenza effettivamente raccolti, senza equivalenza fra simulazione e prestazione sul lavoro
- aggiornamento dei Markdown impattati, della bibliografia e dei metadati; nessun cambiamento al percorso Primi passi senza motivazione e aggiornamento di `LEARNING_PATH.md`

Riferimenti tecnici iniziali consultati per la revisione; ricontrollare pertinenza e aggiornamento quando si progettano i singoli contenuti:

- [Anthropic - Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Anthropic - Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- [OpenAI - Evaluate agent workflows](https://developers.openai.com/api/docs/guides/agent-evals)
- [OpenAI - Model selection](https://developers.openai.com/api/docs/guides/model-selection)
- [Model Context Protocol - Introduzione](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Agent Skills - Panoramica](https://agentskills.io/home)

## Milestone 0 - Documentazione di governance

- Branch: `plan/milestones-and-agents`
- Tipo: documentazione
- Versione target: nessun bump applicativo
- Scope:
  - aggiungere `PLAN.md`
  - aggiungere `AGENTS.md`
  - fissare regole di branch, validazione, merge, tag e versioning
- Validazione:
  - lettura del maintainer
  - `git status --short --branch`
- Stato: completata su `main`

## Milestone 1 - Refactor file statici

- Branch: `feature/static-file-refactor`
- Tipo: modifica media
- Versione target: `1.1.0`
- Obiettivo:
  - spezzare `ai_skill_test.html` in file più leggibili senza cambiare comportamento.
- Scope consigliato:
  - `index.html` o `ai_skill_test.html` come shell HTML principale
  - `assets/styles.css` per gli stili
  - `assets/app.js` per stato, navigazione, scoring ed export
  - `assets/questions.js` per banca domande, forme e override
  - eventuale `assets/bibliography.js` o markup dedicato se conviene
- Vincoli:
  - il sito deve restare statico e pubblicabile senza build step
  - evitare bundler e dipendenze se non strettamente necessari
  - preferire script classici caricabili anche da file locale; se si usano module script, documentare che serve server locale
  - nessun cambio funzionale intenzionale in questa milestone
- Validazione:
  - apertura pagina principale
  - avvio test
  - completamento rapido di un percorso campione
  - export JSON e CSV
  - accesso alla bibliografia
- Stato: completata su `main`

## Milestone 2 - Nuova pagina iniziale e step dati

- Branch: `feature/landing-and-profile-flow`
- Tipo: modifica media
- Versione target: `1.2.0`
- Obiettivo:
  - separare la landing descrittiva dallo step di raccolta dati facoltativi.
- Scope:
  - home iniziale con descrizione del test
  - riepilogo delle 50 domande e distribuzione per tema
  - pulsante `Inizia`
  - pulsante `Bibliografia`
  - click su `Bibliografia` porta alla pagina bibliografia
  - click su `Inizia` porta allo step dati
  - step dati con nome, ruolo, team/area e autovalutazione skill
  - nota chiara: le informazioni restano locali nella cache/localStorage del browser
  - nota privacy: nessun invio automatico a server esterni
  - spiegazione: le skill dichiarate servono a confrontare aspettative e risultati ottenuti
  - campi tutti facoltativi
  - pulsante finale per iniziare realmente il test
- Decisione UX:
  - versione e metadati restano visibili nella home/hero, non nel titolo del browser
  - bibliografia resta disponibile anche dai risultati finali
- Validazione:
  - landing visibile al primo accesso
  - bibliografia raggiungibile dalla landing
  - ritorno dalla bibliografia funzionante
  - dati facoltativi non bloccano l'avvio
  - i dati inseriti appaiono nel report/export
  - nessun dato lascia il browser
- Stato: completata su `main`

## Milestone 3 - Avanzamento automatico sulle scelte singole

- Branch: `feature/auto-advance-single-choice`
- Tipo: modifica piccola
- Versione target: `1.2.1`
- Obiettivo:
  - nelle domande a scelta singola, passare automaticamente alla domanda successiva dopo la risposta.
- Scope:
  - auto-advance per `choice`, `scenario`, `knowledge` e Likert, se rappresentati come scelta singola
  - mantenere il pulsante `Indietro`
  - evitare auto-advance per `multi`
  - evitare auto-advance per `text`
  - mantenere il pulsante `Avanti` dove necessario
  - gestire ultima domanda senza salto improprio
- Dettagli UX:
  - usare un delay breve solo se serve a far percepire la selezione
  - se l'utente torna indietro e cambia risposta, il comportamento deve restare prevedibile
- Validazione:
  - scelta singola avanza da sola
  - scelta multipla richiede `Avanti`
  - testo/prompt richiede `Avanti`
  - `Indietro` conserva la risposta precedente
  - completamento test ancora possibile
- Stato: completata su `main`

## Milestone 4 - Modalità di test

- Branch: `feature/test-modes`
- Tipo: modifica grossa
- Versione target: `2.0.0`
- Obiettivo:
  - offrire un test completo e test tematici più brevi.
- Modalità previste:
  - test completo da 50 domande
  - Literacy da 10 domande
  - Fondamenti tecnici LLM da 10 domande
  - Fluency - Delegation da 10 domande
  - Fluency - Description da 10 domande
  - Fluency - Discernment da 10 domande
  - Fluency - Diligence da 10 domande
  - Mindset da 10 domande
  - Practical Lab da 10 domande
- Decisioni applicate:
  - i test tematici includono solo le domande della sezione scelta; il Practical Lab resta una modalità dedicata
  - i test brevi mostrano un profilo tematico, non il profilo globale Beginner/Curious/Expert/Champion
  - lo storico distingue chiaramente `complete` e `topic`
  - la rotazione A/B/C resta attiva anche sui test tematici
  - ogni test tematico estrae casualmente 10 domande dal pool della sezione, ampliato dove necessario
  - la banca domande passa a 100 domande base, pari a 300 item erogabili sulle tre forme A/B/C
- Scope:
  - selettore di modalità nella landing o nello step dati
  - conteggio domande aggiornato in base alla modalità
  - scoring coerente anche quando alcune dimensioni non sono presenti
  - dashboard adattata ai test brevi
  - export JSON/CSV con `testMode`
  - storico report con modalità visibile
- Validazione:
  - test completo resta a 50 domande
  - ogni test tematico contiene 10 domande della sezione attesa
  - due sessioni consecutive dello stesso tema possono mostrare set di domande diversi
  - risultati non mostrano aree assenti come punteggi fuorvianti
  - export include modalità e versione
  - bibliografia resta raggiungibile
- Stato: completata su `main`

## Milestone 5 - Revisione README e documentazione pubblica

- Branch: `feature/readme-test-modes`
- Tipo: modifica piccola
- Versione target: `2.0.1`
- Obiettivo:
  - aggiornare README e documentazione dopo l'introduzione delle modalità di test.
- Scope:
  - descrivere test completo e test tematici
  - indicare privacy/localStorage
  - aggiornare distribuzione domande
  - aggiornare le istruzioni di pubblicazione statica
  - allineare riferimenti a versione e tag
- Validazione:
  - README coerente con UI e comportamento reale
  - link principali funzionanti
- Stato: completata su `main`

## Milestone 6 - Carosello scelta test in landing

- Branch: `feature/landing-carousel`
- Tipo: modifica piccola
- Versione target: `2.0.2`
- Obiettivo:
  - sostituire l'elenco verticale dei test e il riquadro separato dei temi con un carosello orizzontale a scorrimento automatico ogni 5 secondi.
- Scope:
  - una sezione unica `Scegli il tuo percorso` nella landing
  - slide per test completo e percorsi tematici
  - autoplay ogni 5 secondi con pulsante `Pausa`
  - frecce, indicatori e swipe touch per scorrere i percorsi
  - durata stimata, output atteso e temi affrontati dentro ogni slide
  - avvertenza chiara: i percorsi tematici non producono profilo globale
  - aggiornamento del conteggio nel riquadro hero in base alla modalità selezionata
  - versione app e documentazione aggiornate
- Validazione:
  - carosello visibile al primo accesso
  - autoplay cambia percorso con ritmo leggibile
  - pulsante `Pausa`, frecce, indicatori e swipe touch controllano il percorso
  - `Inizia questo test` apre lo step dati con la modalità selezionata
  - test completo resta a 50 domande
  - percorsi tematici restano a 10 domande e mostrano report tematico
  - layout leggibile su desktop e mobile
- Stato: completata su `main`

## Milestone 7 - Riconoscimento licenza GitHub

- Branch: `fix/apache-license-detection`
- Tipo: correzione repository metadata
- Versione target: nessun bump applicativo
- Obiettivo:
  - sostituire il file `LICENSE` incompleto con il testo canonico completo Apache License 2.0.
- Scope:
  - aggiornare solo `LICENSE`
  - mantenere invariata la versione dell'app
  - nessun tag applicativo
- Validazione:
  - presenza di `END OF TERMS AND CONDITIONS`
  - presenza dell'appendice canonica Apache 2.0
  - repository pulito dopo commit e merge
- Stato: completata su `main`

## Milestone 8 - Localizzazione italiano/inglese

- Branch: `feature/english-localization`
- Tipo: modifica media
- Versione target: `2.1.0`
- Obiettivo:
  - aggiungere la variante inglese del test e una scelta lingua manuale, mantenendo il comportamento statico e locale dell'app.
- Scope:
  - selettore `IT` / `EN` nella pagina di avvio
  - default lingua da impostazioni browser: italiano se il browser è in italiano, inglese per inglese o qualunque altra lingua
  - salvataggio della preferenza manuale nel `localStorage`
  - testi principali di landing, step dati, test, dashboard, bibliografia ed export localizzati
  - traduzione inglese della banca domande base
  - forma `EN` per gli assessment in inglese
  - rotazione A/B/C preservata per gli assessment in italiano
  - metadati lingua e origine scelta lingua negli export
  - versione app e documentazione aggiornate
- Vincoli:
  - nessuna chiamata di rete
  - nessun tracciamento o invio automatico dei risultati
  - cambio lingua da fare prima dell'avvio del test, per evitare report con domande e risposte miste
- Validazione:
  - browser italiano apre di default la versione italiana
  - browser inglese o non italiano apre di default la versione inglese
  - selettore manuale `IT` / `EN` cambia lingua e mantiene la preferenza localmente
  - test italiano continua a usare forme A/B/C
  - test inglese usa forma `EN` e domande tradotte
  - percorsi tematici restano a 10 domande
  - test completo resta a 50 domande
  - dashboard ed export includono lingua, origine lingua e versione `2.1.0`
  - documentazione aggiornata
- Stato: completata su `main`

## Milestone 9 - Cache busting asset statici

- Branch: `fix/english-dashboard-strings`
- Tipo: modifica piccola
- Versione target: `2.1.1`
- Obiettivo:
  - evitare che browser e hosting statico riusino versioni obsolete di JavaScript e CSS dopo patch di localizzazione.
- Scope:
  - aggiornare la versione app a `2.1.1`
  - aggiungere query string di versione a `assets/styles.css`, `assets/questions.js`, `assets/i18n.js` e `assets/app.js`
  - mantenere invariati banca domande, privacy, export e logica di scoring
  - aggiornare README e piano
- Validazione:
  - apertura della pagina con badge `2.1.1`
  - caricamento degli asset con query string `v=2.1.1`
  - full test inglese da 50 domande con controlli e dashboard localizzati
  - sintassi JavaScript valida
- Stato: completata su `main`

## Milestone 10 - Rotazione forme e varianti pratiche

- Branch: `feature/form-rotation-all-modes`
- Tipo: modifica media
- Versione target: `2.2.0`
- Obiettivo:
  - ridurre la ripetizione percepita dei quesiti quando una persona ripete lo stesso test o lo stesso percorso tematico.
- Scope:
  - usare la rotazione A/B/C per italiano e inglese
  - separare il ciclo delle forme per lingua e modalità di test
  - mantenere test completo a 50 domande e percorsi tematici a 10 domande
  - arricchire gli slot pratici aperti con varianti equivalenti su action plan, dashboard dati, deep search, creazione documenti e verifica dashboard
  - localizzare in inglese le varianti pratiche form-specific B/C
  - aggiornare versione app, versione banca domande, versione forma, query string asset, README e piano
- Vincoli:
  - nessuna chiamata di rete
  - nessun tracciamento o invio automatico dei risultati
  - rubriche degli slot pratici mantenute a 6 criteri con red flag equivalenti
- Validazione:
  - test completo italiano ruota A/B/C e resta a 50 domande
  - test completo inglese ruota A/B/C e resta a 50 domande
  - percorsi brevi ruotano A/B/C per lingua e modalità
  - le varianti pratiche aperte B/C sono localizzate in inglese
  - export/report includono forma A/B/C, lingua, versione `2.2.0`, banca `2026.06-m5` e forma `1.1`
  - sintassi JavaScript valida
- Stato: completata su `main`

## Milestone 11 - AI Agents e README bilingue

- Branch: `feature/ai-agents-assessment`
- Tipo: modifica media
- Versione target: `2.3.0`
- Obiettivo:
  - introdurre una sezione dedicata agli AI Agents senza superare le 50 domande nel test completo e rendere il README bilingue.
- Scope:
  - aggiungere il percorso tematico `AI Agents` da 10 domande
  - aggiungere 15 domande base sugli agenti in italiano e inglese
  - inserire 4 domande AI Agents nel test completo mantenendo il totale a 50 domande
  - aggiungere varianti equivalenti B/C per gli item Agents presenti nel completo
  - includere punteggio, barre, raccomandazioni e guida sezione per AI Agents
  - mantenere il carosello in autoplay ogni 5 secondi salvo pausa esplicita
  - aggiungere `Interrompi il test` con conferma e annullamento della sessione corrente
  - aggiornare UI, cache busting, versione app, banca domande e forma assessment
  - trasformare `README.md` in documentazione bilingue italiano/inglese
- Vincoli:
  - nessuna chiamata di rete
  - nessun tracciamento o invio automatico dei risultati
  - dati e storico restano locali nel browser
  - il test non deve essere presentato come psicometricamente validato
- Validazione:
  - test completo italiano e inglese restano a 50 domande
  - percorso AI Agents italiano e inglese mostra 10 domande dal pool dedicato
  - forme A/B/C ruotano anche per il percorso AI Agents
  - il carosello avanza automaticamente ogni 5 secondi quando non è in pausa
  - `Interrompi il test` chiede conferma, scarta le risposte correnti e torna alla home
  - report ed export includono versione `2.3.0`, banca `2026.06-m6` e forma `1.2`
  - README bilingue coerente con comportamento pubblico
  - sintassi JavaScript valida
- Stato: completata su `main`

## Milestone 12 - Chiarezza delle risposte dichiarative

- Branch: `fix/declarative-answer-details`
- Tipo: modifica piccola
- Versione target: `2.3.1`
- Obiettivo:
  - rendere più distinguibili i livelli delle domande dichiarative senza reintrodurre numeri, ordine crescente o altri segnali che favoriscano la selezione automatica del livello massimo.
- Motivazione:
  - nei test preliminari, la scala ordinata induceva alcuni partecipanti molto esposti a tutorial, newsletter e contenuti AI a scegliere sistematicamente il livello più alto
  - il mescolamento delle alternative ha favorito risposte più meditate, ma la differenza tra autonomia occasionale, metodo stabile e pratica trasferibile può risultare poco chiara
  - la revisione deve preservare la frizione utile, riducendo l'ambiguita' semantica e il carico di decodifica
- Scope:
  - mantenere il mescolamento delle alternative dichiarative e l'assenza di etichette numeriche o livelli espliciti
  - riscrivere titoli e dettagli delle cinque alternative usando evidenze comportamentali osservabili
  - distinguere con chiarezza: comportamento non applicato, applicazione con supporto, autonomia caso per caso, metodo stabile e pratica verificata/trasferibile
  - evitare che familiarita' con il linguaggio AI, capacita' di spiegare un concetto o consumo di contenuti siano presentati come prova sufficiente di pratica operativa
  - sostituire `Mostra suggerimenti` / `Nascondi suggerimenti` con `Mostra i dettagli` / `Nascondi i dettagli`, e con equivalenti naturali in inglese
  - aggiungere una breve istruzione che inviti a rispondere in base a ciò che si fa abitualmente e a usare i dettagli quando due alternative sembrano simili
  - verificare che il comando sia visibile prima della selezione, considerato l'auto-advance delle scelte singole
  - aggiornare localizzazione italiana e inglese, versione app, cache busting, versione banca/forma se necessario, README e piano
- Vincoli:
  - non rendere visibile quale alternativa assegna il punteggio più alto
  - non modificare pesi, scoring o composizione dei percorsi salvo necessità documentata
  - non presentare la scala come psicometricamente validata
  - nessuna chiamata di rete e nessun cambiamento alla gestione locale dei dati
- Validazione:
  - alternative dichiarative mostrate in ordine casuale in italiano e inglese
  - dettagli comprensibili anche fuori dall'ordine gerarchico originale
  - differenza riconoscibile tra autonomia, metodo ripetibile e trasferibilità
  - comando `Mostra i dettagli` apre e richiude correttamente i testi
  - selezione, auto-advance, ritorno con `Indietro` e cambio risposta restano prevedibili
  - test completo e percorsi interessati mantengono conteggi e scoring attesi
  - report, export, privacy e bibliografia restano invariati salvo versionamento
  - README italiano/inglese e metadati di versione allineati
- Criterio di validazione del maintainer:
  - lettura comparativa delle cinque alternative senza numeri e in almeno tre ordini differenti
  - conferma che la scala richieda attenzione ma non la ricostruzione ambigua della gerarchia
- Stato: completata su `main`

## Milestone 13 - Blueprint del percorso introduttivo

- Branch: `plan/novice-learning-path`
- Tipo: documentazione e progettazione contenuti
- Versione target: nessun bump applicativo
- Obiettivo:
  - definire prima dell'implementazione la matrice didattica, le tre forme parallele, le unità di apprendimento e le fonti del percorso rivolto a persone con poca o nessuna esperienza di AI.
- Posizionamento:
  - il percorso è un'esperienza di apprendimento, non una versione facile dell'assessment e non una certificazione
  - nome di lavoro italiano: `Primi passi con l'AI`
  - nome di lavoro inglese: `AI First Steps`
  - il risultato non è confrontabile con l'indice AI Skill del test completo
- Deliverable documentali:
  - aggiungere un documento dedicato, per esempio `LEARNING_PATH.md`, mantenuto in italiano e con le stringhe pubbliche previste anche in inglese
  - definire dieci obiettivi verificabili distribuiti in cinque aree: possibilità della GenAI, limiti/falsa sicurezza, richieste e contesto, verifica di fonti/output, privacy/responsabilità
  - progettare tre forme A/B/C da 10 domande con la stessa matrice di aree e difficoltà, per una banca minima di 30 domande introduttive
  - definire quali domande siano di comprensione, scenario o scelta operativa; limitare gli item dichiarativi perché non producono errori didattici interpretabili
  - definire un insieme ridotto di unità didattiche riutilizzabili, collegate a più domande e condivise tra le tre forme
  - per ogni unità specificare: principio, errore tipico, spiegazione, esempio, micro-azione, fonte, lingua, difficoltà, tempo stimato e data di verifica della fonte
  - classificare le letture in tre livelli: spiegazione locale breve, approfondimento introduttivo, studio avanzato
  - mappare le fonti già presenti che possono essere riutilizzate e identificare le lacune, in particolare privacy/dati, verifica delle fonti, copyright e uso proporzionato al rischio
  - preferire fonti primarie, istituzionali, gratuite, accessibili e stabili; distinguere la bibliografia metodologica dai materiali consigliati al neofita
  - documentare la logica con cui errori e risposte corrette alimentano il tutorial personalizzato
- Vincoli:
  - equivalenza delle forme progettata ma non dichiarata come dimostrata psicometricamente
  - nessuna domanda deve richiedere gergo tecnico non spiegato o conoscenze specialistiche estranee agli obiettivi introduttivi
  - il tutorial locale deve essere comprensibile senza obbligare l'utente ad aprire collegamenti esterni
  - nessuna incorporazione automatica di video, widget o contenuti di terze parti
- Validazione:
  - ogni forma contiene esattamente 10 domande e copre la stessa matrice 2+2+2+2+2
  - ogni domanda è collegata ad almeno un obiettivo e a un'unità didattica
  - ogni unità didattica ha almeno una fonte tracciabile e una spiegazione locale autonoma
  - revisione del linguaggio da parte del maintainer con attenzione a neofiti e persone non appassionate di AI
  - controllo che fonti metodologiche e letture consigliate siano presentate con funzioni distinte
- Criterio di validazione del maintainer:
  - approvazione della matrice, delle 30 domande, delle unità didattiche e della selezione delle fonti prima di iniziare l'implementazione applicativa
- Stato: completata su `main`

## Milestone 14 - Percorso guidato Primi passi con l'AI

- Branch: `feature/novice-learning-path`
- Tipo: modifica media
- Versione target: `2.4.0`
- Dipendenza:
  - milestone 13 validata dal maintainer
- Obiettivo:
  - introdurre un percorso statico e bilingue da 10 domande che trasformi gli errori in un tutorial personalizzato e offra una continuazione di studio graduata.
- Scope percorso:
  - aggiungere `Primi passi con l'AI` / `AI First Steps` al selettore dei percorsi in landing
  - descrivere chiaramente destinatari, durata, finalità didattica e non confrontabilità con il test completo
  - mantenere facoltativi gli eventuali dati iniziali e mostrare la nota privacy esistente
  - selezionare a ogni sessione una forma A/B/C completa da 10 domande secondo il ciclo locale già adottato, separato per lingua e modalità
  - mescolare ordine delle domande e alternative senza alterare la copertura fissa delle cinque aree
  - usare scenari quotidiani, domande di comprensione e scelte operative con linguaggio accessibile
  - non mostrare indice AI Skill, profilo globale Beginner/Curious/Expert/Champion o punteggi di dimensioni non misurate
  - presentare un risultato denominato `Preparazione sulle basi` o equivalente validato nella milestone 13
- Scope tutorial personalizzato:
  - mostrare al termine le unità didattiche collegate agli errori, senza duplicare la stessa spiegazione per domande diverse
  - per ogni errore mostrare situazione, limite della scelta, principio da ricordare, esempio e micro-azione concreta
  - riconoscere anche le risposte corrette con un rinforzo breve e non celebrativo
  - mantenere disponibili localmente tutte le spiegazioni essenziali
  - proporre approfondimenti in livelli di impegno, con tempo stimato e indicazione della fonte
  - aprire fonti esterne solo dopo un'azione esplicita dell'utente e in una nuova scheda
  - offrire al termine la possibilità di ripetere il percorso con una forma successiva o passare a un test tematico, chiarendo che la ripetizione ha finalità didattica
- Struttura tecnica consigliata:
  - mantenere compatibilita' diretta con hosting statico, senza build tool o dipendenze runtime
  - separare, se utile, banca domande introduttive, unità didattiche e fonti in file statici dedicati
  - collegare domande e unità tramite identificatori stabili, senza generare contenuti o spiegazioni tramite servizi esterni
  - salvare report e storico solo in `localStorage`, usando la modalità e la forma per distinguere il percorso introduttivo dagli assessment
  - includere in JSON/CSV almeno modalità, forma, lingua, versione, risposte e identificatori delle unità consigliate, senza esportazioni automatiche
- Bibliografia e studio:
  - mantenere la bibliografia metodologica attuale
  - aggiungere una sezione distinta per le risorse di apprendimento introduttive
  - indicare per ogni risorsa livello, lingua, tempo stimato e data dell'ultima verifica
  - includere solo collegamenti scelti nella milestone 13 e verificati prima della release
- Privacy e accessibilità:
  - nessun dato del rispondente, errore o risultato inviato a server esterni
  - nessun analytics, tracking, embed o caricamento preventivo di risorse esterne
  - link esterni attivati solo dal click dell'utente e descritti come tali
  - tutorial leggibile su desktop e mobile, navigabile da tastiera e comprensibile senza affidarsi solo a colore o icone
- Documentazione e versioning:
  - aggiornare UI, `assessmentVersion`, versione banca domande, versione forme, cache busting e tag previsti
  - aggiornare `README.md` in italiano e inglese con modalità, finalità, privacy, storico, export e pubblicazione statica
  - aggiornare `PLAN.md` con esito e versione finale
  - aggiornare `AGENTS.md` solo se l'implementazione introduce nuove regole operative o vincoli permanenti
  - mantenere `LEARNING_PATH.md` allineato a domande, unità e fonti effettivamente pubblicate
- Validazione funzionale:
  - percorso introduttivo italiano e inglese contiene esattamente 10 domande
  - tre sessioni complete possono attraversare A/B/C senza rompere il ciclo delle altre modalità
  - ogni forma rispetta la matrice 2+2+2+2+2 approvata
  - tutorial finale mostra contenuti pertinenti agli errori e non duplica unità condivise
  - risposte corrette ricevono un rinforzo coerente e gli errori una spiegazione non giudicante
  - nessun profilo o punteggio globale fuorviante appare nel percorso
  - ripetizione del percorso e passaggio ai test tematici funzionano
  - storico, JSON e CSV distinguono percorso, forma, lingua e versione
  - bibliografia e approfondimenti sono raggiungibili dalla landing e dal risultato
- Validazione tecnica e privacy:
  - apertura diretta di `ai_skill_test.html` e pubblicazione statica funzionano senza build
  - test manuale equivalente su desktop e mobile per landing, avvio, navigazione, risultato, tutorial, storico, export e bibliografia
  - ispezione del traffico conferma assenza di richieste esterne durante test e tutorial; sono ammesse solo navigazioni esplicite dopo click su una fonte
  - refresh e ritorno non inviano né perdono dati oltre il comportamento locale documentato
  - sintassi JavaScript valida e nessun errore in console nei flussi principali
- Criterio di validazione del maintainer:
  - completamento manuale di almeno una forma in italiano e una in inglese, includendo risposte corrette ed errate
  - revisione del tutorial come esperienza di apprendimento autonoma, accessibile e capace di suggerire un passo successivo senza obbligarlo
- Stato: completata e approvata dal maintainer; release `v2.4.0`

## Milestone 15 - Dominio pubblico e pulizia riferimenti di hosting

- Branch: `fix/custom-domain-references`
- Tipo: correzione piccola
- Versione target: `2.4.1`
- Obiettivo:
  - indicare `https://aiskilltest.glaucosilvestri.it` come indirizzo pubblico ufficiale
  - rimuovere dalla documentazione e dai vincoli tecnici i riferimenti al precedente indirizzo di hosting
  - aggiungere accanto al selettore della lingua un collegamento accessibile a `https://www.glaucosilvestri.it`
  - usare `aiskilltest_icon.png` come favicon e icona per i collegamenti salvati su dispositivo
  - mantenere invariati comportamento, contenuti e versioni delle banche domande e delle forme
- Validazione:
  - nessuna citazione del precedente servizio di hosting resta nei file del progetto
  - badge UI, `assessmentVersion`, cache busting e README riportano `2.4.1`
  - il dominio in `CNAME` coincide con quello documentato
  - l'icona della home è raggiungibile da tastiera e apre `https://www.glaucosilvestri.it`
  - `index.html` e `ai_skill_test.html` usano `aiskilltest_icon.png` come favicon e `apple-touch-icon`, senza icone incorporate obsolete
  - apertura locale, navigazione principale ed export continuano a funzionare
- Criterio di validazione del maintainer:
  - revisione manuale del diff e controllo del sito prima di commit, merge, tag e push
- Stato: completata e approvata dal maintainer; release `v2.4.1`

## Milestone 16 - Matrice delle competenze e contratto di valutazione

- Branch: `plan/assessment-competency-blueprint`
- Tipo: documentazione e progettazione contenuti
- Versione target: nessun bump applicativo
- Dipendenza: milestone 15 completata; proposta di roadmap validata dal maintainer.
- Obiettivo:
  - definire quali capacità il test intende esplorare e quali evidenze possono sostenere ciascun risultato, prima di cambiare scoring e domande.
- Deliverable:
  - creare `ASSESSMENT_BLUEPRINT.md` con livelli, aree, obiettivi osservabili, tipi di prova e collegamenti alle modalità esistenti e future
  - classificare gli item attuali e i nuovi slot come conoscenza/scenario, autovalutazione, esercizio simulato o testo con feedback formativo
  - definire una matrice per fondamenti, uso operativo e multimodale, agenti e harness, con una proposta di distribuzione per il completo da 50 domande
  - stabilire il limite degli item dichiarativi e la copertura minima per area, con un asse primario per i conteggi e tag secondari per gli item trasversali
  - definire i percorsi AI moderne e Harness da 10 domande e numero, durata e struttura del laboratorio; prevedere almeno due casi pratici per forma
  - specificare rubriche, descrizioni dei risultati, gestione delle aree assenti e delle lacune critiche; motivare pesi e soglie come scelte editoriali da verificare
  - definire metadati per versione dello scoring, tipo di evidenza e copertura, e regole di compatibilità con lo storico `2.x`
  - preparare esempi di risposta corretta, parziale, errata e di semplice elenco di parole chiave per verificare i limiti delle rubriche
  - mappare le fonti primarie agli obiettivi, distinguendo principi stabili da dettagli legati a prodotti o versioni; registrare data e motivi della revisione
- Vincoli:
  - familiarità con marchi, sigle e tutorial non costituisce da sola competenza operativa
  - le forme sono equivalenti per progetto, senza dichiararne equivalenza psicometrica
  - Primi passi conserva finalità didattica e risultati separati dall'assessment
- Validazione:
  - ogni obiettivo ha almeno un tipo di prova, una fonte e un criterio di esito leggibile
  - matrice, conteggi, durata e corrispondenza A/B/C sono espliciti e verificabili
  - il blueprint spiega come evitare i due casi limite dello scoring rilevati nella revisione
- Criterio di validazione del maintainer:
  - approvazione di destinatari, matrice, rubriche, significato dei risultati e regole sullo storico prima della milestone 17.
- Documenti prodotti:
  - [ASSESSMENT_BLUEPRINT.md](ASSESSMENT_BLUEPRINT.md): blueprint `1.0.0` approvato, con 25 obiettivi in quattro aree, tipologie di evidenza, 50 slot, percorsi, casi simulati, scoring e regole sullo storico.
  - [docs/ASSESSMENT_ITEM_MAP.md](docs/ASSESSMENT_ITEM_MAP.md): classificazione esaustiva dei 115 item della banca attuale.
  - README IT/EN: collegamenti ai documenti e distinzione fra comportamento pubblicato e proposta futura.
- Decisioni approvate dal maintainer il `2026-11-25`:
  - completo target con 12 unità Fondamenti, 16 Uso operativo e multimodale, 12 Agenti e 10 Harness
  - 36 quiz/scenari, 6 dichiarazioni, 2 testi formativi e 6 decisioni in due simulazioni; durata editoriale stimata 40-55 minuti
  - risultati separati per evidenza, senza indice globale né profili Expert/Champion nei nuovi report
  - storico 2.x conservato senza ricalcolo o confronti diretti con 3.x
- Verifiche del `2026-11-25`:
  - controllati 115 ID senza duplicati, 25 obiettivi, 50 slot, quote, tabelle e collegamenti locali; ricontrollate 18 fonti primarie
  - eseguita la logica locale, senza DOM e con storage sintetico, su 60 composizioni correnti (10 modalità assessment, IT/EN, A/B/C): conteggi 50/10 confermati
  - riprodotti i due limiti legacy: Agents minimo con 92/100 e Champion; elenco di parole chiave con 5/5 in P_DS_1
  - verifica visiva/interattiva non eseguita: nessun browser disponibile nel runtime; nessun cambiamento a file applicativi, versioni o Primi passi
  - dettagli e limiti della verifica nella sezione 12 del blueprint
- Stato: completata e approvata dal maintainer il `2026-11-25`; blueprint `1.0.0`, nessun bump applicativo e nessun tag. Il blueprint è il riferimento per la milestone 17.

## Milestone 17 - Scoring trasparente, profili e compatibilità dello storico

- Branch: `feature/evidence-based-scoring`
- Tipo: modifica grossa
- Versione target: `3.0.0`
- Dipendenza: milestone 16 approvata dal maintainer.
- Obiettivo:
  - rendere i risultati coerenti con il tipo di evidenza raccolta e impedire che un punteggio aggregato attribuisca capacità operative non verificate.
- Scope:
  - separare conoscenze/scenari, pratica dichiarata ed esercizi simulati nei calcoli e nella presentazione; non chiamare comportamento osservato una risposta ipotetica
  - trattare il testo libero con feedback e checklist trasparenti; non usarne la sola corrispondenza lessicale come prova di qualità o come contributo al punteggio oggettivo
  - rivedere indice globale, pesi e profili secondo il blueprint; rimuovere o circoscrivere etichette come Expert e Champion quando mancano evidenze sufficienti
  - mostrare copertura, limiti e lacune per area; nessuna qualifica di competenza agentica o sugli harness se le relative evidenze sono assenti o insufficienti
  - aggiungere versione dello scoring e metadati delle evidenze a report, storico, JSON e CSV, documentando i nuovi campi
  - mantenere leggibili i report precedenti senza ricalcolarli; distinguere versioni e modalità ed evitare confronti o medie fra risultati incompatibili
  - aggiungere verifiche deterministiche mirate per scoring, dati mancanti, profili e caricamento dei report `2.x`, senza introdurre un framework se non necessario
  - aggiornare UI IT/EN, `assessmentVersion`, cache busting, README e piano; aggiornare banca e forma solo se cambiano gli item
- Validazione:
  - un elenco di parole chiave non produce un punteggio di competenza pratica
  - minimo su tutti gli item Agents e massimo sugli altri non attribuisce qualifiche agentiche né nasconde la lacuna nel risultato
  - risposte dichiarative e testo formativo non alzano il punteggio delle prove oggettive
  - report vecchi, percorsi brevi e aree assenti restano leggibili senza ricostruire evidenze inesistenti
  - storico, JSON e CSV conservano modalità, lingua, forma e versioni necessarie a interpretare il risultato
- Criterio di validazione del maintainer:
  - revisione di report campione con profili divergenti fra conoscenza, autovalutazione e prove; approvazione della nuova terminologia e della non confrontabilità con `2.x`.
- Implementazione:
  - `assets/assessment.js`: regole pure, mappa dei 115 item, credito Q e medie per obiettivo, versioni e copertura; D/T senza contributo numerico ed E esplicitamente assente
  - `assets/report-ui.js`: quadro delle evidenze bilingue, senza indice globale o qualifiche operative; risposte, checklist formative, lacune e limiti consultabili
  - storico senza medie, con apertura dei singoli report e conservazione dei dati 2.x; formati sconosciuti esportabili e protezione dello storico danneggiato
  - JSON completo e CSV `type,field,value` con metadati, risposte ed evidenze; versione app e cache busting `3.0.0`, banca `2026.07-m7` e forme `1.3` invariate
  - documentazione del contratto implementato e checklist in [docs/SCORING.md](docs/SCORING.md), esempi sintetici in [tests/fixtures/m17-reports.json](tests/fixtures/m17-reports.json)
- Verifiche del `2026-11-25`:
  - `node tests/assessment.test.mjs`: 19 controlli superati; inclusi 60 assessment IT/EN A/B/C, 6 forme didattiche, assenze, pesi, rubriche, casi limite, storico misto, export e navigazione
  - startup, markup e collegamento eventi verificati con adattatore DOM in memoria; nessun dato del browser reale letto
  - verifica visiva/interattiva non eseguita: runtime Browser senza browser disponibile; desktop/mobile, download, console e traffico reali restano nella checklist manuale
- Validazione del maintainer: approvata il `2026-11-25`, con autorizzazione a commit, merge, push e release. Gli esiti dettagliati della checklist manuale non sono stati riportati nella conversazione; resta documentato il limite della verifica dell'agente senza browser reale.
- Stato: completata e approvata dal maintainer; release `v3.0.0`. La milestone 18 è descritta di seguito.

## Milestone 18 - AI moderne, multimodalità e scelta degli strumenti

- Branch: `feature/modern-ai-capabilities`
- Tipo: modifica media
- Versione target: `3.1.0`
- Dipendenza: milestone 17 chiusa.
- Obiettivo:
  - verificare la scelta di capacità e strumenti adatti al compito, oltre alla conoscenza del chatbot testuale.
- Scope:
  - introdurre il percorso AI moderne da 10 domande con copertura fissa degli obiettivi approvati e forme A/B/C in IT/EN
  - distinguere capacità del modello, modalità di input/output, applicazione, architettura del sistema e ambiente di esecuzione; chiarire che queste caratteristiche possono coesistere
  - includere comprensione e generazione di immagini, documenti scansionati, grafici, audio e video, con i relativi limiti e controlli
  - includere scelta fra chat, ricerca documentale/web, esecuzione di codice, uso di browser/computer e workflow; distinguere comprensione di una schermata da azione sull'interfaccia
  - proporre scenari su livello di ragionamento, qualità, tempo, costo, località dell'elaborazione e riservatezza, senza richiedere listini o nomi di modelli a memoria
  - distinguere quando servono generazione, classificazione, previsione o una semplice procedura deterministica
  - mantenere le domande introduttive comprensibili e riservare i dettagli tecnici agli obiettivi pertinenti
  - aggiornare descrizioni dei percorsi, feedback, bibliografia, versioni di app/banca/forme, export e README bilingue
- Validazione:
  - ogni forma copre gli stessi obiettivi con dati e alternative plausibili, senza rendere sistematicamente corretta la risposta più lunga
  - il percorso distingue scelta dello strumento da capacità pratica di utilizzarlo
  - avvio, navigazione, risultati, storico, export e bibliografia funzionano nelle due lingue
- Criterio di validazione del maintainer:
  - revisione di tutte le nuove domande e completamento di una forma IT e una EN, con verifica dell'utilità per un utilizzatore operativo.
- Implementazione approvata (`2026-11-25`):
  - app `3.1.0`, banca `2026.11-m18`, forme `1.4`; scoring `3.0.0`, schema `3`, blueprint `1.0.0` invariati
  - dieci slot MA01–MA10, ciascuno con varianti A/B/C IT/EN: U01×2, U02×2, U03–U08×1, tutti Q diretti di livello O; selezione vincolata anche con ordine casuale
  - nuovo asset statico separato `assets/modern-ai.js`; nessuna dipendenza, API, esecuzione reale di strumenti o invio di risposte
  - contesti sintetici, compromessi espliciti e crediti 1/0,5/0 con motivazioni dopo il test; dodici fonti primarie ricontrollate, letture solo su click
  - completo da 50 e nove tematici precedenti conservati; integrazione del completo prevista nella M22; Primi passi invariato
  - report ed export conservano contesto, scelta, motivazione e fonti; storico 2.x/3.0.0 leggibile senza ricalcolo
  - [revisione bilingue completa](docs/MODERN_AI_REVIEW.md), [scoring e checklist](docs/SCORING.md), README, mappa e note QA aggiornati.
- Verifiche eseguite:
  - 25 controlli automatici passati; 66 composizioni assessment e 6 forme didattiche
  - matrice, traduzioni, allineamento opzioni/crediti, copertura, risultati 100/50/0, credito parziale, assenze, auto-advance/Indietro, storico, JSON/CSV e bibliografia con adattatore DOM
  - confronto con `main` `27d6245`: 115 item nelle sei forme e loro mappa, 60 composizioni precedenti e forme didattiche invariati
  - risposta corretta più lunga in meno della metà dei casi di ciascuna combinazione forma/lingua; equivalenza e durata restano scelte editoriali, non validate empiricamente
  - verifica visiva/interattiva non eseguita: runtime Browser senza browser disponibile; layout desktop/mobile, interazioni/download reali, console e traffico nella checklist manuale.
- Validazione del maintainer: approvata il `2026-11-25`, con autorizzazione a commit, merge, push e release. Gli esiti dettagliati della checklist manuale non sono stati riportati nella conversazione; resta documentato il limite della verifica dell'agente senza browser reale.
- Stato: completata e approvata dal maintainer; release `v3.1.0`. La M19 è descritta di seguito.

## Milestone 19 - Attività agentiche, supervisione e diagnosi dei workflow

- Branch: `feature/agentic-workflow-assessment`
- Tipo: modifica media
- Versione target: `3.2.0`
- Dipendenza: milestone 18 chiusa.
- Obiettivo:
  - ampliare il percorso AI Agents dalla conoscenza dei controlli iniziali alla gestione di decisioni ed errori lungo un processo.
- Scope:
  - rivedere il pool Agents secondo la matrice approvata, garantendo in ogni forma da 10 domande la copertura richiesta anziché affidarla al solo campionamento casuale
  - valutare quando bastano un workflow predefinito o un singolo agente e quando più agenti giustificano costo, coordinamento e complessità
  - proporre casi su scelta dello strumento, verifica degli argomenti e dell'esito, approvazioni proporzionate all'impatto e gestione delle eccezioni
  - includere lettura di brevi tracce operative, diagnosi dei loop, dati mancanti, criteri di stop, escalation e verifica del completamento
  - includere prompt injection in documenti o output degli strumenti, separazione fra dati e istruzioni, e prevenzione di divulgazioni o azioni non autorizzate
  - conservare e approfondire permessi minimi, credenziali revocabili, memoria, log e rollback; distinguere ciò che può essere annullato da ciò che richiede prevenzione o compensazione
  - usare alternative realistiche e casi con compromessi, evitando che un elenco più lungo di cautele sia sempre la soluzione migliore
  - aggiornare IT/EN, raccomandazioni, fonti, versioni di app/banca/forme, export e README
- Validazione:
  - ogni forma include scelta del processo, supervisione, diagnosi e sicurezza secondo il blueprint
  - almeno un caso richiede riconoscere un'istruzione non autorizzata presente in una fonte
  - il report espone gli obiettivi esplorati e distingue giudizio su scenario da esecuzione reale
  - il test completo conserva i conteggi previsti fino alla milestone 22
- Criterio di validazione del maintainer:
  - revisione delle tracce e delle motivazioni delle alternative, con completamento IT/EN di casi corretti, parziali ed errati.
- Implementazione approvata (`2026-11-25`):
  - app `3.2.0`, banca `2026.11-m19`, forme `1.5`; scoring `3.0.0`, schema `3`, blueprint `1.0.0` invariati
  - nuovo asset statico `assets/agentic-workflows.js`: AW01–AW10 con tre varianti IT/EN per slot, due Q diretti per A01–A05, livelli 2 O e 8 S
  - AI Agents seleziona sempre la matrice completa e non campiona più dieci domande dal pool AG1–AG15; i quindici item originari e AG1–AG4 nel completo restano invariati
  - scelte motivate fra workflow, agente singolo e delega multipla; tool/argomenti/esiti, approvazioni proporzionate, eccezioni, prompt injection, dati, credenziali, log/memoria/rollback e diagnosi/stop
  - contesti e tracce soltanto ipotetici: nessuno strumento eseguito, nessuna connessione AI, installazione o credenziale richiesta; risposte e storico restano locali
  - motivazioni dopo il test e suggerimenti per gli obiettivi con scelte parziali/errate, salvati nel report e negli export senza ricalcolo all'apertura; otto fonti primarie ricontrollate con link facoltativi
  - [revisione bilingue completa](docs/AGENTIC_WORKFLOWS_REVIEW.md), README, mappa, scoring, blueprint e note QA aggiornati; completo da 50, AI moderne, altri tematici e Primi passi conservati.
- Verifiche eseguite:
  - 30 controlli automatici passati, 66 composizioni assessment e 6 forme didattiche
  - matrice e livelli, traduzioni/layout/crediti, risultati 100/50/0, assenze, suggerimenti deduplicati e originali nello storico, JSON/CSV, auto-advance/Indietro e bibliografia con adattatore DOM
  - confronto con `main` `e28a0d2`: contenuti e metadati dei 125 item precedenti nelle sei forme, 60 composizioni non Agents e forme didattiche invariati
  - risposta corretta più lunga in 1–3 casi su 10 per ciascuna forma/lingua; carico medio progettato 85–91 parole per scenario, durata stimata 8–12 minuti; nessuna equivalenza psicometrica o durata empirica dimostrata
  - verifica visiva/interattiva non eseguita: il tentativo Browser restituisce «No browser is available»; desktop/mobile, download, console e traffico reali restano nella checklist manuale.
- Validazione del maintainer: approvata il `2026-11-25`, con autorizzazione a commit, merge, push e release. Gli esiti dettagliati della checklist manuale non sono stati riportati nella conversazione; resta documentato il limite della verifica dell'agente senza browser reale.
- Stato: completata e approvata dal maintainer; release `v3.2.0`. La M20 è descritta di seguito.

## Milestone 20 - Harness, gestione del contesto e integrazioni

- Branch: `feature/agent-harness-assessment`
- Tipo: modifica media
- Versione target: `3.3.0`
- Dipendenza: milestone 19 chiusa.
- Obiettivo:
  - introdurre un percorso Harness da 10 domande che esplori il sistema di esecuzione dell'agente e la continuità delle attività lunghe.
- Scope:
  - distinguere modello, prompt, agente, harness di esecuzione e strumenti di valutazione mediante casi concreti
  - includere selezione delle fonti, limiti del contesto, compattazione, memoria persistente e passaggi di consegne fra sessioni
  - distinguere istruzioni applicative, dati non fidati e permessi effettivamente imposti dall'ambiente; un divieto nel prompt non equivale a un controllo degli accessi
  - includere contratti di input/output degli strumenti, validazione degli schemi, timeout, tentativi limitati e prevenzione delle azioni duplicate
  - includere stato salvato, checkpoint, ripresa dopo interruzione, isolamento dell'esecuzione e verifica indipendente degli artefatti prodotti
  - distinguere tool/API, collegamenti MCP, skill con procedure e risorse, e file di istruzioni come `AGENTS.md`; nessuno di questi rende automaticamente affidabile o autorizzata un'azione
  - esplorare metriche di successo, errori, interventi umani, costo e durata, oltre a casi di prova ripetibili e regressioni dopo modifiche a modello o harness
  - offrire fonti e spiegazioni locali con termini tecnici definiti; aggiornare IT/EN, versioni, report/export e README
- Validazione:
  - ogni forma copre la stessa matrice di esecuzione, contesto, stato, integrazioni e verifica
  - un caso verifica la ripresa senza ripetere un'azione già completata e un altro distingue permesso tecnico da istruzione testuale
  - il report distingue conoscenza dell'harness da capacità dimostrata di costruirlo o amministrarlo
  - tutti gli strumenti descritti restano simulati; il percorso non richiede installazioni, credenziali o connessioni reali
- Criterio di validazione del maintainer:
  - revisione di copertura, correttezza tecnica e comprensibilità delle forme IT/EN, evitando dipendenze da una singola piattaforma.
- Implementazione approvata (`2026-11-25`):
  - app `3.3.0`, banca `2026.11-m20`, forme `1.6`; scoring `3.0.0`, schema `3`, blueprint `1.0.0` invariati
  - nuovo asset statico `assets/harness.js`: HR01–HR10 con varianti A/B/C IT/EN, matrice H01, H02×2, H03×2, H04×2, H05×2, H06; tutti Q diretti di livello S
  - componenti e valutatore, selezione di fonti/contesto, compattazione/memoria/consegne, API/MCP/skill/AGENTS.md, permessi locali e remoti, schemi e limiti, checkpoint/ricevute/ripresa, metriche e regressioni
  - termini e contratti espliciti nei casi, nessuna installazione, credenziale reale, chiamata AI o valutatore remoto; tracce soltanto ipotetiche, senza E o qualifiche di amministrazione
  - report, storico e JSON/CSV riusano contesti, motivazioni, fonti e suggerimenti salvati nella lingua della sessione; nessun ricalcolo dei record precedenti
  - tredicesimo percorso nel carosello e bibliografia bilingue con nove fonti primarie ricontrollate; [revisione di tutte le varianti](docs/HARNESS_REVIEW.md), README, mappa, scoring e QA aggiornati
  - completo da 50 e tutte le composizioni precedenti conservati; laboratorio E e completo target restano nelle M21/M22.
- Verifiche eseguite:
  - 35 controlli automatici passati, 72 composizioni assessment e 6 forme didattiche
  - matrice, livelli, traduzioni/layout/crediti, risultati 100/50/0, peso per obiettivo, assenze, avvio/navigazione/Indietro, storico, suggerimenti salvati, JSON/CSV e bibliografia con adattatore DOM
  - confronto con `main` `dcf6428`: contenuti e metadati dei 135 item precedenti nelle sei forme, 66 composizioni precedenti e forme didattiche invariati
  - risposta corretta più lunga in 0–4 casi su 10 per forma/lingua; carico medio progettato 91–103 parole per scenario, durata stimata 8–12 minuti, senza equivalenza o durata empiricamente validate
  - verifica visiva/interattiva non eseguita: Browser restituisce «No browser is available» e non elenca browser disponibili; desktop/mobile, tredici indicatori, download, console e traffico reali nella checklist manuale.
- Validazione del maintainer: approvata il `2026-11-25`, con autorizzazione a commit, merge, push, tag e rimozione del branch. Gli esiti dettagliati della checklist manuale non sono stati riportati nella conversazione; resta documentato il limite della verifica dell'agente senza browser reale.
- Stato: completata e approvata dal maintainer; release `v3.3.0`.

## Milestone 21 - Laboratorio operativo con simulazioni locali

- Branch: `feature/local-operational-lab`
- Tipo: modifica media
- Versione target: `3.4.0`
- Dipendenza: milestone 20 chiusa.
- Obiettivo:
  - raccogliere evidenze di esecuzione in esercizi controllati, preservando funzionamento statico e privacy.
- Scope:
  - introdurre il laboratorio definito nel blueprint, coordinandolo con il Practical Lab esistente e distinguendo chiaramente quiz, testo formativo ed esercizi simulati
  - preparare almeno due casi per forma con dati sintetici, esiti attesi e più decisioni osservabili; mantenere obiettivi e difficoltà coerenti fra A/B/C
  - includere un caso su documenti o dati con un errore da individuare e un caso agentico su tracce, permessi, interruzione e ripresa
  - far scegliere o correggere configurazioni e sequenze di azioni, verificare artefatti e decidere quando un'attività è conclusa
  - valutare azioni ed esiti tramite regole locali esplicite, con credito parziale motivato e senza ricorrere a valutatori AI esterni
  - documentare gli errori critici e i loro effetti sul risultato secondo il blueprint, senza confondere un errore di conoscenza con un'azione rischiosa simulata
  - lasciare il testo libero come spiegazione formativa quando manca una verifica affidabile; feedback consultabile dopo il completamento senza suggerire le risposte durante la prova
  - registrare nei report solo le decisioni necessarie alla spiegazione del risultato; salvare lo stato degli esercizi localmente per navigazione e recupero nei limiti documentati
  - rendere gli esercizi usabili da tastiera e su mobile; aggiornare IT/EN, fonti, versioni, export, privacy documentata e README
- Validazione:
  - casi corretti, parziali, errati e sequenze alternative ammesse producono esiti ripetibili
  - un elenco di parole chiave non sostituisce le decisioni richieste dall'esercizio
  - ritorno alla decisione precedente, modifica della scelta e recupero dello stato non duplicano azioni né lasciano punteggi obsoleti
  - il risultato dichiara che l'evidenza proviene da una simulazione, senza attestare prestazioni in produzione
  - nessuna risposta o traccia lascia il browser; apertura diretta, storico ed export funzionano senza account o server
- Criterio di validazione del maintainer:
  - esecuzione di almeno un caso corretto e uno con errore critico, nelle due lingue e su desktop/mobile, con revisione del feedback.
- Stato: completata e approvata dal maintainer il `2026-11-25`; release `v3.4.0`, scoring `3.1.0`, schema `4`, banca `2026.11-m21`, forma `1.7`, casi `1.0.0`.
- Validazione del maintainer: approvata con autorizzazione a commit, merge, push, tag e rimozione del branch. Gli esiti dettagliati della checklist manuale non sono stati riportati nella conversazione; resta documentato il limite della verifica dell’agente senza browser reale.
- Risultato: due casi, sei decisioni E per forma IT/EN, calcolatore/artefatto, azioni locali e checkpoint, credito parziale e quattro criticità, bozza locale distinta dallo storico. Completo e percorsi precedenti invariati.
- Verifica automatica: 50 controlli passati, 72 composizioni precedenti, 6 forme laboratorio e 6 didattiche; 864 configurazioni K1 e 216 K2.
- Revisione: [varianti, contratto e checklist manuale](docs/OPERATIONAL_LAB_REVIEW.md). Browser non disponibile all’agente; l’approvazione del maintainer non riporta gli esiti dettagliati di desktop/mobile, download, console e traffico.

## Milestone 22 - Ribilanciamento del completo e validazione integrata

- Branch: `feature/balanced-complete-assessment`
- Tipo: modifica media
- Versione target: `3.5.0`
- Dipendenza: milestone 21 chiusa.
- Obiettivo:
  - applicare al test completo la copertura approvata e verificare che l'esperienza complessiva mantenga promesse comprensibili e risultati interpretabili.
- Scope:
  - ricomporre il completo da 50 domande secondo la matrice approvata nella milestone 16, riducendo la prevalenza dichiarativa e includendo AI moderne, agenti, harness ed evidenze simulate
  - garantire la copertura minima per area in tutte le forme IT/EN, con selezione vincolata degli obiettivi e senza duplicare il contributo di item trasversali
  - aggiornare landing, conteggi, durata, descrizioni dei livelli, dashboard e raccomandazioni alle capacità effettivamente esplorate
  - mantenere separati il percorso didattico Primi passi, le autovalutazioni e i risultati delle prove; verificare la continuità delle modalità tematiche
  - verificare scoring e profili su casi limite: conoscenza alta con esercizi deboli, autovalutazione alta con prove deboli, lacune agentiche e aree non misurate
  - completare le verifiche mirate per composizione delle forme, scoring e compatibilità dello storico; aggiornare un'unica checklist manuale riutilizzabile in `docs/QA.md`
  - sottoporre domande, alternative e feedback a una revisione editoriale del maintainer; eventuali prove con volontari e raccolta di feedback richiedono un accordo esplicito su dati e modalità, senza aggiungere raccolta automatica
  - aggiornare README bilingue, inventario iniziale di questo piano, blueprint, bibliografia e versioni di app/banca/forme; modificare AGENTS o LEARNING_PATH solo se effettivamente impattati
- Validazione integrata:
  - completo da 50 domande, percorsi da 10 e laboratorio rispettano i conteggi e la matrice documentati in IT/EN e A/B/C
  - avvio, navigazione, auto-advance reversibile, interruzione, risultati, storico, JSON, CSV e bibliografia funzionano su desktop e mobile
  - report `2.x` e `3.x` restano leggibili e non vengono confrontati o mediati come se usassero lo stesso metro
  - nessun profilo suggerisce capacità non esplorate o una certificazione; ogni lacuna critica resta visibile
  - apertura locale e hosting statico funzionano, console senza errori nei flussi verificati e traffico privo di invii di risposte o caricamenti esterni automatici
  - fonti ricontrollate e limiti delle prove documentati; annotare ciò che non è stato possibile verificare
- Criterio di validazione del maintainer:
  - approvazione della distribuzione finale e di report campione; completamento manuale di almeno una forma IT e una EN prima di commit, merge, push e tag.
- Implementazione M22 (`2026-11-26`, approvata dal maintainer):
  - corretto il riepilogo obsoleto che indicava M21 non avviata; nuova app `3.5.0`, banca `2026.11-m22`, forma `1.8`, scoring/schema/blueprint/casi invariati
  - modulo statico `assets/complete-assessment.js`, matrice C01–C50, 36 Q + 6 D + 2 T + 6 E; 12 F, 16 U, 12 A, 10 H, tutti i 25 obiettivi con Q diretto
  - 44 ID Q/D/T dedicati, 31 riusi tracciati con originSourceId e 13 nuovi contenuti (11 F, due D); sei ID LAB con slotId, K1/K2 raggruppati senza doppio conteggio
  - quiz rimescolati entro area, due casi finali, inversione verifica/calcolo senza perdita degli altri item; contatore unità/caso e riconferma della consegna dopo modifiche
  - bozza locale unica condivisa con laboratorio, completo draft schema 2: risposte/testi/azioni confermate e ordine, senza dati iniziali del profilo; ripresa senza consumo della forma, incompatibilità esplicita
  - landing, distribuzione e nota privacy bilingui; criticità E già nel riepilogo del report; storico ed export conservano gli originali, slot e origini dei riusi
  - [revisione di 300 unità bilingui e sei report campione](docs/M22_REVIEW.md), [checklist unica](docs/QA.md), README, scoring, blueprint, inventario e QA aggiornati; fonti primarie ricontrollate
- Verifiche locali: 58 controlli automatici passati, 72 composizioni assessment, 6 forme laboratorio e 6 didattiche; matrice completa nelle sei forme, scenari limite, recupero, JSON/CSV e confronto con contenuti originali `v3.4.0` (`afb0887`). Il browser non è disponibile all'agente; desktop/mobile, tastiera reale, download/stampa, console/rete e durata umana restano da verificare.
- Validazione del maintainer: approvata il `2026-11-26` con autorizzazione esplicita a commit, merge, tag, push e rimozione del branch. Gli esiti dettagliati delle prove manuali IT/EN e desktop/mobile non sono stati riportati nella conversazione; restano documentati i limiti della verifica dell’agente senza browser reale e della stima di durata.
- Stato: completata e approvata dal maintainer, release `v3.5.0`. Roadmap M16–M22 conclusa.

## Interventi emersi dalla review di v3.5.0

Base della review `8a98a8f`. I target sono indicativi e seguono l'ordine delle milestone. Ogni intervento mantiene l'app statica, i percorsi IT/EN e il trattamento locale di risposte e storico.

| Milestone | Intervento | Target | Stato |
| --- | --- | --- | --- |
| 23 | Recupero dei risultati e interruzione con storage indisponibile | `3.5.1` | Completata |
| 24 | Bozze tra schede, compatibilità tra versioni e stile dei link bibliografici | `3.5.2` | Completata |
| 25 | Export CSV sicuro e protezione degli export dal versionamento | `3.5.3` | Completata |
| 26 | Report storici danneggiati e gestione sicura dei campi | `3.5.4` | Completata |
| 27 | Navigazione da tastiera e distribuzione sulla landing | `3.5.5` | Completata |
| 28 | Pulizia del codice orfano e archivio dei quesiti Agents originali | `3.5.6` | Completata |
| 29 | Pubblicazione selettiva e protezioni GitHub Pages | `3.5.7` | Completata |

### M23 — Recupero dei risultati e interruzione con storage indisponibile

- Branch `fix/recover-unsaved-assessment`, target patch `3.5.1`.
- Separare il salvataggio dei nuovi report dalla consultazione. Se lo storico è pieno, bloccato o non scrivibile, conservare l'eventuale bozza e mostrare come esportare il report o riprovare. Permettere di riaprire il report pendente dopo aver consultato lo storico. Chiedere conferma prima di abbandonarlo e avvisare alla chiusura della pagina quando il browser lo consente.
- Consentire l'interruzione anche se il browser blocca la rimozione della bozza. Segnalare che una copia precedente può essere rimasta. Mantenere la compatibilità con le bozze `3.5.0` che usano le stesse versioni di dati e scoring.
- Verificare completo e laboratorio, percorsi senza bozza, fallimenti di lettura/scrittura/rimozione, ripetizione del salvataggio senza duplicati, uscita annullata e storico originale preservato. Documentare i limiti della verifica in browser.
- Implementazione approvata. Avviso e comandi di recupero in cima ai risultati, lettura dello storico separata dal salvataggio e recupero delle bozze compatibili `3.5.0`.
- Verifica locale con 61 test passati. Il browser integrato non era disponibile per la prova dell’avviso nativo, del download e della resa visiva. Vedi la [checklist M23](docs/QA.md#m23--recupero-e-storage).
- Stato completata. Il maintainer ha approvato la release `v3.5.1` il `2026-11-26` e autorizzato commit, merge, tag, push e rimozione del branch. Gli esiti delle prove manuali non sono stati comunicati.

### M24 — Bozze tra schede e compatibilità tra versioni

- Branch `fix/draft-concurrency-and-compatibility`, target patch `3.5.2`.
- Assegnare un'identità alla sessione e rilevare revisioni, sostituzioni e cancellazioni da altre schede. Impedire che una scheda obsoleta sovrascriva o ricrei la bozza. Verificare anche le interazioni con il salvataggio dello storico e la cancellazione dati.
- Legare la compatibilità allo schema della bozza e alle versioni che cambiano domande, forme, scoring o casi. Valutare migrazioni solo per formati compatibili e verificabili.
- Uniformare i link Apri la fonte in «Completo: fondamenti e matrice» e «Laboratorio: stato, ripresa e limiti» allo stile e all'etichetta delle altre fonti in IT/EN.
- Verificare con due schede la ripresa, le scritture concorrenti, il completamento e la cancellazione. Una patch di sola interfaccia deve permettere la ripresa.
- La ripresa acquisisce la revisione della bozza, le scritture locali sono coordinate tramite Web Locks e i conflitti mantengono disponibile l'export del report. Le bozze compatibili delle release precedenti passano al formato corrente alla prima ripresa con salvataggio.
- Verifica locale con 69 test passati e prova in Edge con due schede e bibliografia IT/EN. Il maintainer ha verificato la modifica e approvato la chiusura della M24 per la release `v3.5.2` il `2026-11-26`. [Esiti e checklist M24](docs/QA.md#m24--bozze-tra-schede-e-bibliografia).

### M25 — Export CSV sicuro e protezione dal versionamento

- Branch `fix/safe-csv-exports`, target patch `3.5.3`.
- Proteggere le celle testuali da interpretazione come formule nei lettori supportati. Coprire metadati, risposte, chiavi e contenuti legacy, preservando numeri, separatori e nuove righe. Conservare l'export JSON fedele al record.
- Allineare `.gitignore` ai nomi realmente scaricati e verificare i nomi con e senza dati del profilo. Provare l'importazione in un foglio di calcolo con dati sintetici.
- L'export applica la protezione testuale a tutte e tre le colonne, compresi i report storici. Git ignora i CSV e JSON con prefisso `ai-skill-`. [Verifiche M25](docs/QA.md#m25--export-csv-e-file-locali).
- Verifica locale con 71 test passati, importazione in Excel e quattro download in Edge. Il maintainer ha approvato la chiusura della M25 per la release `v3.5.3` il `2026-11-26`.

### M26 — Report storici danneggiati e gestione sicura dei campi

- Branch `fix/safe-history-rendering`, target patch `3.5.4`.
- Validare i dati usati dai renderer attuali e legacy, comprese checklist, date, punteggi, raccomandazioni e risultati del laboratorio. Inserire i dati archiviati come testo e offrire la vista del record originale se il formato è incompleto.
- Verificare che un record danneggiato non blocchi consultazione, export o salvataggi successivi. Preservare i dati originali dei report `2.x` e degli schemi `3` e `4`.
- I report con campi di visualizzazione non validi si aprono nella vista «Dati originali», con export JSON e CSV. La tabella mostra un trattino per i metadati assenti o inutilizzabili. Un record danneggiato in uno storico leggibile resta al suo posto quando si aggiunge un nuovo report.
- Il pulsante «Risultati precedenti» accanto a «Bibliografia» nella pagina iniziale apre l’elenco dei report locali.
- La bibliografia usa la stessa spaziatura per tutti i riquadri. Le descrizioni IT/EN presentano i temi delle fonti e la nota metodologica include gli esercizi simulati.
- Esiti e procedura di verifica nella [checklist M26](docs/QA.md#m26--report-storici-danneggiati).
- Il maintainer ha approvato la chiusura della M26 e la release `v3.5.4` il `2026-11-27`.

### M27 — Navigazione da tastiera e distribuzione sulla landing

- Branch `fix/assessment-keyboard-and-distribution`, target patch `3.5.5`.
- Ripristinare il riepilogo F/U/A/H 12/16/12/10 nel markup della landing. Usare test che distinguono un elemento mancante da un elemento esistente.
- Gestire il focus durante avanzamento, ritorno, modifica, conferma dei casi e cambi di vista. Preservare il focus quando si cambia slide o si aggiornano gli indicatori. Sospendere l'autoplay durante l'interazione da tastiera.
- Verificare desktop e mobile, IT/EN, tastiera e preferenza per movimento ridotto. Conservare l'auto-advance reversibile e Avanti nei flussi che lo richiedono.
- Il riepilogo del completo è presente nell’HTML iniziale e segue il percorso selezionato e la lingua. La navigazione porta il focus alla domanda, conserva il controllo durante la modifica e restituisce il focus al pulsante di apertura quando si torna dalla bibliografia o dallo step dati.
- Gli indicatori del carosello conservano il proprio elemento quando cambia la selezione o la lingua. L’interazione da tastiera sospende l’autoplay fino a «Riprendi». La preferenza per movimento ridotto avvia il carosello in pausa e disattiva la transizione di scorrimento. [Checklist M27](docs/QA.md#m27--tastiera-e-distribuzione-sulla-landing).
- Il maintainer ha approvato la chiusura della M27 e la release `v3.5.5` il `2026-11-27`.

### C28 — Pulizia del codice orfano e archivio Agents

- Branch `fix/remove-unused-assessment-code`, versione `3.5.6`, tag di versione `v3.5.6` e checkpoint `milestone/C28` verificati su `main` al commit `cb9df9c`. Deploy Pages verificato e branch rimosso.
- Rimosse le funzioni prive di chiamanti `localizedProfileName`, `sourceQuestionId`, `scoreText` e rami e stili inutilizzati. Aggiornate versione e cache degli asset.
- L’[archivio AG1–AG15](docs/archive/agents-original.json) conserva definizioni, traduzioni, varianti IT/EN e classificazione. Le 84 combinazioni attive corrispondono alla `v3.5.5`. Verificati anche i report 2.x, la conservazione dei dati storici e la compatibilità delle bozze.
- Il maintainer ha approvato il diff locale il `2026-11-27`. Superati 79 test e la verifica dei sei generatori. In Edge sono stati verificati percorsi, storico ed export da localhost e apertura da file locale. La prova mobile ha usato un viewport emulato. [Verifiche M28](docs/QA.md#m28--pulizia-e-compatibilità).

### C29 — Pubblicazione selettiva e protezioni GitHub Pages

- Branch `fix/github-pages-artifact-and-csp`, versione `3.5.7`, tag `v3.5.7` e checkpoint `milestone/C29` verificati su `main` al commit `44dce70`. Deploy selettivo, HTTPS ed esclusioni verificati. Branch rimosso. [Run Pages](https://github.com/gloutchov/AIskillTest/actions/runs/46025385061)
- Il workflow esegue i test e distribuisce un artefatto di 18 file da `main`, con pagine, risorse locali e licenza. La CSP nelle due pagine blocca script inline e connessioni avviate dall’app. L’avvio da file resta disponibile. Le direttive che richiedono header HTTP sono indicate nel [modello di sicurezza](SECURITY_MODEL.md).
- Il maintainer ha approvato il diff locale il `2026-11-27`. Superati 82 test e `actionlint`. Verificati in Edge storico, bibliografia, export, blocchi CSP e navigazione da file e localhost. La prova mobile ha usato un viewport emulato. Le risorse interne risultano assenti dall’artefatto locale.
- Durante la pubblicazione, passare a GitHub Actions come sorgente Pages e verificare HTTPS, root, apertura diretta, asset e risposta `404` per fixture e script sul dominio pubblico. La visibilità dei file nel repository segue i permessi GitHub. [Verifiche M29](docs/QA.md#m29--artefatto-pages-e-csp)

## Patch 3.5.8 — Chiarezza di domande e risultati

- Branch `fix/assessment-editorial-clarity`, versione `3.5.8`. Diff validato dal maintainer. La pubblicazione richiede la verifica di `main`, del tag `v3.5.8` e del deploy Pages.
- Alternative e spiegazioni di Primi passi riscritte in IT/EN A/B/C. I quiz mostrano istruzioni neutre e conservano le motivazioni nei risultati. La dichiarazione `F_DG_1` nella forma EN B valuta la stessa pratica della variante IT B.
- Primi passi mostra il numero di risposte corrette e spiega le scelte. I resoconti dei quiz distinguono il credito parziale. Il Laboratorio operativo porta in apertura la prima decisione da rivedere.
- Banche `2026.11-editorial-1` e `2026.11-first-steps-2`. Forme, chiavi, rubriche e storico preservati. Nel completo EN B, una bozza con la domanda `C22` già compilata riparte da quella domanda e conserva le altre risposte. [Compatibilità](docs/SCORING.md#patch-358--testi-e-report)

## Patch – Configurazione Dependabot standard / Standard Dependabot configuration

- Obiettivo: abilitare gli aggiornamenti di versione delle GitHub Actions con la configurazione standard mensile, limitata al workflow reale `pages.yml`.
- Objective: enable GitHub Actions version updates with the standard monthly configuration, limited to the real `pages.yml` workflow.
- Branch: `patch/dependabot-standard`, creato da `main` (`4419bd1`).
- Branch: `patch/dependabot-standard`, created from `main` (`4419bd1`).
- Incremento versione / Version bump: nessuno. La versione applicativa resta **3.5.8**. Nessun tag `vX.Y.Z`. / None. The application version stays **3.5.8**. No `vX.Y.Z` tag.
- Attività: aggiungere `.github/dependabot.yml` per il solo ecosistema `github-actions`, con `directory: "/"`, cadenza mensile alle 08:00 Europe/Rome, limite di 2 pull request, cooldown di 7 giorni, messaggi `ci(deps)` e un solo gruppo. Non aggiungere altri ecosistemi: nel repository non ci sono manifest di dipendenze. Aggiungere in `MAP.md` la riga del nuovo file accanto a `.github/workflows/pages.yml`.
- Work: add `.github/dependabot.yml` for the `github-actions` ecosystem only, with `directory: "/"`, a monthly schedule at 08:00 Europe/Rome, an open pull request limit of 2, a 7-day cooldown, `ci(deps)` messages, and one group. Do not add other ecosystems: the repository has no dependency manifests. Add the new file to `MAP.md` next to `.github/workflows/pages.yml`.
- Criteri di accettazione: il file è `version: 2` e usa soltanto chiavi documentate per questo ecosistema; la directory corrisponde a `.github/workflows/`; nessuna dipendenza runtime, nessun comportamento del test e nessuna impostazione di alert o security update cambia.
- Acceptance: the file is `version: 2` and uses only keys documented for this ecosystem; the directory matches `.github/workflows/`; no runtime dependency, test behavior, alert setting, or security-update setting changes.
- Test: controlli locali già previsti dal repository, solo per confermare che la configurazione non rompe nulla. Nessuna CI remota parte da questo commit locale.
- Tests: the repository's existing local checks, only to confirm the configuration breaks nothing. This local commit starts no remote CI.
- Documentazione: questa voce in italiano e in inglese, e una riga in `MAP.md` accanto al workflow già elencato. `SECURITY_MODEL.md` descrive il pin dei commit delle action, non la gestione degli aggiornamenti, e resta invariato.
- Documentation: this Italian and English entry, and one line in `MAP.md` next to the workflow already listed. `SECURITY_MODEL.md` describes action commit pins, not update management, and stays unchanged.
- Release: nessuna. La modifica riguarda soltanto la configurazione CI. / None. The change is CI configuration only.
- Verifiche locali 2026-12-09: sintassi YAML e chiavi controllate sulla Dependabot options reference; 87 test Node riusciti con `node --test --experimental-test-isolation=none tests/*.test.mjs` (Node v22.23.5 rifiuta il flag stabile `--test-isolation=none`) e `git diff --check` senza errori. / Local checks on 2026-12-09: YAML syntax and keys checked against the Dependabot options reference; 87 Node tests passed with `node --test --experimental-test-isolation=none tests/*.test.mjs` (Node v22.23.5 rejects the stable `--test-isolation=none` flag) and `git diff --check` reported no errors.
- Stato / Status: **C**. Il branch è pubblicato con la PR #1 (https://github.com/gloutchov/AIskillTest/pull/1); revisioni di Vesta e Vulcano; chiusura approvata da Glauco con merge normale e cancellazione del branch, senza tag né release. / **C**. The branch is published with PR #1 (https://github.com/gloutchov/AIskillTest/pull/1); reviews by Vesta and Vulcano; closure approved by Glauco with a normal merge and branch deletion, with no tag or release.

## Patch 3.5.9 — Navigazione da tastiera / Keyboard navigation

- Branch proposto `fix/keyboard-radio-advance`; rilievo AI-01. Riprodotto sul sito 3.5.8 (Pages da `bf6b9a2`): freccia verso il basso su radio nativo nella prima domanda di Primi passi seleziona l'alternativa e dopo 280 ms passa alla seconda domanda senza Avanti.
- Conservare l'avanzamento rapido solo per nuovo clic con puntatore; selezione da tastiera o senza puntatore richiede Avanti. Indietro conserva risposta, focus al titolo quando cambia domanda. Nessuna modifica a scoring, banca, forma, schema, privacy o salvataggio.
- Preserve fast advancement for a new pointer click only; keyboard and non-pointer selection require Next. Back keeps the selection and question changes focus the heading. No changes to scoring, bank, form, schema, privacy or storage.
- Stato: candidato in revisione; nessun merge, tag o deploy autorizzato.

## Backlog opzionale

- Estendere la checklist `docs/QA.md` prevista dalla milestone 22 quando emergono nuovi casi.
- Aggiungere un piccolo smoke test Playwright se il progetto passa a una struttura servita da dev server.
- Estrarre le fonti bibliografiche in un formato dati riutilizzabile.
- Aggiungere una pagina changelog.
