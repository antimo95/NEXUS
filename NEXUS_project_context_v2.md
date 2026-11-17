# NEXUS — Project Context & Product Vision

| | |
|---|---|
| **Documento** | NEXUS Project Context |
| **Versione** | 2.0 |
| **Data** | 11 novembre 2026 |
| **Stato** | Revisione critica della versione 1.0. Contiene decisioni ereditate, proposte di revisione non ancora approvate e questioni aperte, sempre marcate come tali |
| **Sostituisce** | `NEXUS_project_context_v1.md` (non è necessario allegarlo) |
| **Nome del prodotto** | NEXUS, nome in codice (vedi §3.5) |
| **Lingua** | Italiano |

---

## Indice

1. Versione, stato e convenzioni del documento
2. Sintesi esecutiva
3. Visione, missione e posizionamento
4. Problema che NEXUS intende risolvere
5. Target e user personas
6. Value proposition e differenziazione competitiva
7. I tre pilastri: Collection, Social, Discovery
8. Roadmap funzionale evolutiva
9. Perimetro e requisiti dell'MVP
10. Architettura software di riferimento
11. Decomposizione in microservizi
12. Modello dati concettuale
13. Integrazioni esterne e vincoli
14. Requisiti funzionali e non funzionali
15. Sicurezza, privacy e protezione dei dati
16. UX/UI e principali flussi utente
17. Strategia Web-first ed espansione mobile
18. Strategia di testing e qualità
19. Infrastruttura, deployment e DevOps
20. Strategie di monetizzazione
21. KPI e metriche di successo
22. Rischi, dipendenze e questioni aperte
23. Changelog rispetto alla versione 1.0 e registro delle decisioni

Appendici: A. Glossario — B. Fonti e stato di verifica

---

# 1. Versione, stato e convenzioni del documento

## 1.1 Natura del documento

Questo è un documento di **contesto**, non una specifica di dettaglio e non un prompt. La v1 mescolava contesto di progetto e istruzioni operative rivolte a un modello AI; in v2 le istruzioni sono state rimosse, così che il documento possa essere consegnato tal quale a un collaboratore o a un modello insieme a un incarico separato.

## 1.2 Legenda dello stato delle affermazioni

Ogni scelta rilevante è marcata, perché il documento non deve far passare per approvato ciò che non lo è.

| Marca | Significato |
|---|---|
| **[D]** | Decisione consolidata: espressa come ferma dal titolare del progetto in v1 e confermata dalla revisione. |
| **[P]** | Proposta della revisione v2: raccomandazione motivata, **non ancora approvata**. Fino ad approvazione vale come ipotesi di lavoro. |
| **[H]** | Ipotesi di prodotto o di mercato da validare con utenti, dati o prototipi. |
| **[Q]** | Questione aperta: serve una decisione o una verifica. Tutte sono raccolte in §22.3. |
| **[V]** | Fatto verificato durante questa revisione su una fonte consultabile (dettaglio in Appendice B). |
| **[NV]** | Informazione ritenuta corretta ma **non riverificata** su fonte ufficiale in questa revisione. Va confermata prima di costruirci sopra. |

## 1.3 Limiti di verifica di questa revisione

La revisione è stata condotta senza accesso alle pagine ufficiali di Steam (steamcommunity.com, partner.steamgames.com), IGDB (api-docs.igdb.com), Twitch, OWASP ed EUR-Lex, non raggiungibili dall'ambiente di lavoro. È stato possibile consultare solo repository pubblici su GitHub. Di conseguenza:

- le firme dei metodi della Steam Web API sono verificate su un mirror pubblico dell'elenco delle API, non sulla documentazione Valve;
- limiti di chiamata, condizioni d'uso, comportamento rispetto alla privacy dei profili, condizioni commerciali di IGDB e panorama competitivo sono riportati da conoscenza pregressa e marcati [NV];
- nessuna intervista, test con utenti o misura di mercato è stata eseguita: tutte le affermazioni sulla domanda sono [H].

L'elenco puntuale delle verifiche ancora da fare è in §22.4.

## 1.4 Assunzioni di base

La v1 non dichiarava dimensione del team, budget e orizzonte temporale, che sono i vincoli più importanti per le scelte architetturali. La revisione assume quanto segue; se un'assunzione è falsa, le sezioni indicate vanno riviste.

| ID | Assunzione | Impatto se falsa |
|---|---|---|
| A1 | Team iniziale di 1–3 sviluppatori, senza persona dedicata alle operations. **[Q]** (Q-01) | §10, §11, §19 (numero di servizi sostenibile) |
| A2 | Competenze del team coerenti con lo stack candidato (Java/Spring Boot, Angular, PostgreSQL). | §10.4 |
| A3 | Titolare del trattamento stabilito in Italia/UE; utenti inizialmente europei. | §15 |
| A4 | Nessun finanziamento esterno; budget infrastrutturale contenuto; prodotto gratuito al lancio. **[D]** per la gratuità | §19, §20 |
| A5 | Nessuna scadenza esterna: le fasi avanzano per criteri di uscita, non per date. | §8 |

---

# 2. Sintesi esecutiva

NEXUS è una piattaforma web dedicata ai videogiocatori. Parte dalla libreria personale di giochi (posseduti, giocati, desiderati) e la usa per rispondere a due domande ricorrenti: **«cosa gioco adesso?»** e **«a cosa giochiamo insieme?»**.

**Cosa resta dalla v1.** I tre pilastri Collection, Social e Discovery; l'approccio web-first con API riusabili da client mobile **[D]**; Steam come prima integrazione automatica e inserimento manuale per le altre piattaforme **[D]**; il catalogo multipiattaforma **[D]**; la distinzione tra gioco, piattaforma, accesso e stato personale **[D]**; l'assenza di AI nel primo rilascio **[D]**; i microservizi come architettura di destinazione **[D]**.

**Cosa cambia, in sintesi.**

1. **Posizionamento [P].** La v1 descriveva un aggregatore di funzioni già disponibili altrove (tracker, recensioni, feed). La v2 propone di non competere sul tracking, che è una commodity, e di posizionare NEXUS come **strumento di decisione**: la libreria è il dato di ingresso, il valore è la scelta, individuale e di gruppo.
2. **Ordine dei pilastri [P].** Collection resta la base. Discovery parte dalla libreria dell'utente (scelta dal backlog) e non richiede altri utenti, quindi viene prima del Social. Game Night, che in v1 era alla fase 6, viene anticipato in forma ridotta e limitata a Steam, perché è il candidato più forte a differenziare il prodotto e a portare nuovi utenti.
3. **MVP [P].** L'unico «MVP pubblico» della v1, con sedici funzioni, è sostituito da tre rilasci con obiettivi di validazione distinti: Alpha chiusa (ciclo individuale), Beta privata (ciclo sociale), 1.0 pubblica. Le recensioni testuali pubbliche e il feed escono dai primi due.
4. **Architettura [P].** I microservizi restano la destinazione, ma al lancio i dieci contesti logici vivono in **due servizi sviluppati dal team più un identity provider pronto all'uso**: un core modulare con confini verificati automaticamente e un servizio di integrazione verso i provider esterni. Ogni estrazione successiva avviene al verificarsi di condizioni dichiarate (§11.4). Undici servizi dal primo giorno, per un team di 1–3 persone, sono considerati un rischio di progetto.
5. **Modello dati [P].** Wishlist separata dalla libreria; backlog come intenzione e non come stato; `MASTERED` diventa un attributo del completamento; il voto vive sulla voce di libreria; i dati importati hanno record propri e non sovrascrivono mai quelli curati dall'utente.
6. **Privacy [P].** Visibilità predefinita non pubblica (privacy by default), tre preset al posto di una matrice di impostazioni, età minima, titoli per adulti esclusi dalla condivisione salvo scelta esplicita, obblighi da piattaforma di hosting (DSA) quando arrivano i contenuti pubblici.

**Rischi principali.** Domanda non validata; forte concorrenza sul tracking; dipendenza da Steam (profili non pubblici, quota di chiamate, condizioni revocabili) e da IGDB (accordo commerciale); nessuna fonte strutturata affidabile per il cross-play; nome «NEXUS» difficilmente difendibile nel settore.

---

# 3. Visione, missione e posizionamento

## 3.1 Vision **[D, riformulata]**

Essere lo strumento che i videogiocatori aprono quando devono decidere a cosa giocare, da soli o insieme, indipendentemente dall'ecosistema in cui giocano.

*v1: «piattaforma di riferimento per la gestione personale e sociale dell'esperienza videoludica». La formulazione era corretta ma non distingueva NEXUS da un tracker.*

## 3.2 Mission **[D, riformulata]**

Permettere a ogni giocatore di tenere in un unico posto la propria storia videoludica e di usarla per scegliere meglio: cosa recuperare, cosa iniziare, cosa giocare con gli amici.

## 3.3 Posizionamento **[P]**

> Per chi ha più giochi che tempo, NEXUS è lo strumento che trasforma la libreria in una decisione: cosa giocare adesso e cosa giocare insieme. A differenza dei tracker, che registrano ciò che hai fatto, NEXUS serve a decidere ciò che farai.

Conseguenze pratiche del posizionamento:

- il tracking deve essere **sufficiente e poco faticoso**, non il più ricco del mercato;
- ogni funzione nuova va giudicata con la domanda «aiuta a decidere o a decidere insieme?»;
- recensioni, feed, badge e liste sono strumenti di contorno e arrivano dopo.

Payoff: «Your games. Your people. Your next adventure.» resta candidato **[H]**. Alternativa coerente con il nuovo posizionamento: «Decidi cosa giocare. Da solo o insieme.» **[H]**

## 3.4 Principi di prodotto

Confermati dalla v1 **[D]**:

- Il giocatore è al centro, non il singolo store.
- Il catalogo copre PC, console e mobile.
- La libreria è utilizzabile anche senza integrazioni automatiche.
- Gioco, piattaforma, accesso e stato personale sono concetti distinti.
- L'utente controlla la visibilità dei propri dati; le impostazioni si applicano lato server.
- Le funzioni social sono opt-in.
- Le raccomandazioni sono spiegabili e non inventano disponibilità o compatibilità.
- L'AI non è un requisito del primo rilascio.
- Il prodotto è utile a un utente singolo e migliora con le connessioni.
- Niente meccaniche che trasformino il gioco in un obbligo.

Aggiunti **[P]**:

- **I dati sono dell'utente:** esportazione completa e cancellazione disponibili dal primo rilascio. È anche un argomento di fiducia rispetto ai concorrenti.
- **Privato per impostazione predefinita:** nulla è visibile a tutti senza un'azione esplicita.
- **Dato incerto, etichetta esplicita:** ogni informazione importata o dedotta mostra provenienza e affidabilità.
- **Nessuna integrazione non ufficiale:** non si usano API ricostruite o credenziali dell'utente verso piattaforme terze.

## 3.5 Nome **[Q]** (Q-02)

«NEXUS» è un nome in codice. Oltre ai controlli già previsti in v1 (marchi, dominio, app store), si segnala che nel settore videoludico esiste un marchio molto noto con lo stesso termine (Nexus Mods) **[NV]** e che la parola è usata da numerosi prodotti tecnologici. La probabilità di poterlo usare come marchio distintivo è bassa. Raccomandazione: scegliere il nome definitivo prima di qualunque attività pubblica (landing, lista d'attesa, beta) **[P]**.

---

# 4. Problema che NEXUS intende risolvere

## 4.1 Problemi ipotizzati

La v1 elencava sette problemi di pari peso. La revisione li ordina per frequenza e per quanto sono già risolti da altri. Sono tutti **[H]**.

| # | Problema | Frequenza attesa | Già risolto altrove? | Ruolo in NEXUS |
|---|---|---|---|---|
| 1 | **Decisione individuale:** «ho molti giochi e non so quale iniziare o riprendere» (backlog) | Settimanale | Poco: i tracker elencano, non aiutano a scegliere | **Primario** |
| 2 | **Decisione di gruppo:** «siamo in quattro, a cosa giochiamo stasera?» | Settimanale per chi gioca in gruppo | Parzialmente: strumenti piccoli e solo per Steam; di fatto si decide in chat | **Primario**, leva di acquisizione |
| 3 | Frammentazione della libreria tra ecosistemi | Occasionale (si risolve una volta) | Sì, lato client: aggregatori desktop | Abilitante |
| 4 | Gestione ordinata della collezione | Occasionale | Sì: numerosi tracker | Abilitante, commodity |
| 5 | Discovery di giochi nuovi su misura | Mensile | Sì, in parte: store e siti di catalogo | Secondario (1.0) |
| 6 | Sapere cosa giocano e consigliano gli amici | Variabile | Sì: Steam, Discord, tracker social | Secondario |
| 7 | Continuità della propria storia tra piattaforme | Rara ma sentita | Poco | Argomento di fiducia (export) |

## 4.2 Perché questo ordine

Catalogare la libreria è un'attività che si fa una volta. La v1 stessa indicava tra i rischi «l'assenza di un motivo forte per tornare dopo aver importato la libreria». I problemi 1 e 2 si ripresentano ogni volta che l'utente ha tempo per giocare, quindi offrono un motivo di ritorno che non dipende da notifiche o gamification.

## 4.3 Come validare

Ogni problema primario ha un test in Fase 0 (§8) con criterio di uscita esplicito: interviste nel segmento iniziale, prototipo navigabile del Backlog Picker e di Game Night Lite, misura dell'interesse su una lista d'attesa. Se il problema 2 non trova riscontro, Game Night torna tra gli orizzonti futuri e il posizionamento si restringe al problema 1.

---

# 5. Target e user personas

## 5.1 Mercato complessivo e segmento iniziale

Il mercato di riferimento resta ampio: giocatori PC, console e mobile **[D]**. Il lancio si concentra su un segmento iniziale.

**Segmento iniziale raccomandato [P]:** giocatori PC con libreria Steam ampia (indicativamente oltre cento titoli) che giocano anche in gruppo con amici.

Motivi:

- è l'unico segmento per cui esiste un'importazione automatica ufficiale, quindi il costo di ingresso è minimo;
- le librerie Steam crescono per saldi e bundle, quindi il problema del backlog è concreto;
- all'interno di un'unica piattaforma la compatibilità multiplayer non richiede dati di cross-play, il che rende realizzabile Game Night Lite;
- chi organizza una sessione invita naturalmente altre persone.

Alternative considerate e scartate per il lancio:

| Alternativa | Motivo dello scarto |
|---|---|
| Giocatori console multipiattaforma | Nessuna sincronizzazione ufficiale: tutto manuale, attivazione lenta. Restano serviti dall'inserimento manuale. |
| Collezionisti di copie fisiche e retro | Bisogni diversi (inventario, condizioni, valore): è un altro prodotto. |
| Completionist e cacciatori di achievement | Già ben serviti da siti dedicati; richiedono dati di achievement costosi da ottenere (§13.1). |
| «Tutti i videogiocatori» | Nessun messaggio né canale efficace. |

Mercato geografico e lingua di lancio: **[Q]** (§22.3, Q-08).

## 5.2 Personas

Le personas sono ipotesi di lavoro **[H]** da correggere con le interviste di Fase 0.

**P1 — Il backlogger Steam (primaria).** Centinaia di giochi, molti mai avviati, poche ore libere a settimana.
- *Bisogno:* decidere in fretta cosa giocare senza scorrere la libreria.
- *Barriere:* ha già provato tracker abbandonati dopo l'import; non vuole compilare schede.
- *Funzioni essenziali:* import Steam, triage rapido, Backlog Picker.
- *Motivo di ritorno:* ogni volta che finisce o abbandona un gioco.

**P2 — L'organizzatore del gruppo (primaria per l'acquisizione).** Gioca regolarmente con 3–5 amici e di solito è lui a proporre.
- *Bisogno:* trovare un gioco che tutti hanno e a cui tutti vogliono giocare.
- *Barriere:* gli amici non vogliono creare un altro account; la discussione avviene già in chat.
- *Funzioni essenziali:* sessione via link, giochi in comune, voto.
- *Motivo di ritorno:* ogni serata di gioco.

**P3 — Il multipiattaforma (secondaria).** PC più una o due console.
- *Bisogno:* una vista unica di ciò che possiede e ha giocato.
- *Barriere:* l'inserimento manuale dei giochi console.
- *Funzioni essenziali:* aggiunta rapida, più accessi per gioco, import da file.
- *Motivo di ritorno:* aggiornare lo stato; scegliere dal backlog complessivo.

**P4 — Il completionist (non prioritaria al lancio).** Vuole stati precisi, statistiche e percentuali.
- *Bisogno:* tracciamento dettagliato e achievement.
- *Barriere:* strumenti specializzati lo servono già meglio.
- *Valutazione:* servirlo bene richiede funzioni che NEXUS non avrà presto. Non va inseguito.

**P5 — L'occasionale (secondaria, post-1.0).** Pochi titoli, poca voglia di gestire.
- *Bisogno:* un consiglio su cosa giocare o comprare.
- *Barriere:* una libreria piccola rende deboli i suggerimenti.
- *Funzioni essenziali:* onboarding per gusti, suggerimenti di giochi nuovi.

---

# 6. Value proposition e differenziazione competitiva

## 6.1 Value proposition **[P]**

**NEXUS parte dai giochi che hai già e ti aiuta a decidere cosa giocare, da solo o con i tuoi amici.**

*v1: «riunisce la tua collezione, le persone con cui condividi la passione e le esperienze che potresti voler scoprire». Descriveva tre contenitori, non un beneficio.*

## 6.2 Panorama competitivo **[NV]**

Il panorama è riportato da conoscenza pregressa e va riverificato in Fase 0 (funzioni, prezzi e stato di salute dei prodotti cambiano). Unica voce verificata in questa revisione: il progetto open source Playnite esiste ed è distribuito su GitHub, con ultima versione pubblicata 10.64 **[V]**.

| Categoria | Esempi | Cosa fanno bene | Cosa lasciano scoperto |
|---|---|---|---|
| Tracker social e di recensioni | Backloggd, Grouvee, GG, Glitchwave, Infinite Backlog, Completionator | Stati, voti, recensioni, liste, profili; alcuni importano da Steam | Aiuto alla decisione; decisione di gruppo |
| Tracker centrati sulla durata | HowLongToBeat | Tempi di completamento, backlog | Dimensione sociale e di gruppo |
| Aggregatori di librerie lato client | Playnite, GOG Galaxy 2.0 | Riuniscono più store tramite plugin installati sul PC dell'utente | Web, mobile, condivisione, gruppo |
| Funzioni native delle piattaforme | Steam (amici, recensioni, wishlist, coda di scoperta), app PlayStation e Xbox | Dati completi e automatici nel proprio ecosistema | Vista tra ecosistemi; scelta dal backlog |
| Tracker di achievement | Exophase, PSNProfiles, TrueAchievements, RetroAchievements | Progressi e classifiche | Tutto il resto |
| Cataloghi e critica | IGDB, RAWG, MobyGames, Metacritic, OpenCritic | Metadati, voti aggregati | Personalizzazione sulla libreria |
| Coordinamento di gruppo | Discord e chat; piccoli strumenti «giochi in comune» per Steam | Comunicazione; intersezione semplice | Processo di scelta, memoria del gruppo, più piattaforme |

## 6.3 Cosa è commodity e cosa può differenziare

**Commodity (necessario, non distintivo):** stati di gioco, voti, recensioni, liste, wishlist, profili, import Steam, statistiche di base.

**Possibili differenziatori [H]:**

1. **Backlog Picker:** proposta motivata di cosa giocare ora, con vincoli semplici (tempo, genere, stato) e apprendimento dai rifiuti.
2. **Game Night:** dalla sessione condivisa al gioco scelto, con indicazione onesta di ciò che è verificato e ciò che non lo è.
3. **Postura sui dati:** privato per default, export completo, nessuna integrazione non ufficiale.

**Avvertenze.** Nessuno dei tre è inattaccabile: l'intersezione di librerie Steam esiste già in strumenti minori e un tracker affermato potrebbe aggiungere un picker. Il vantaggio dipende dall'esecuzione e, nel tempo, dai dati accumulati (preferenze, gruppi ricorrenti, compatibilità verificate dagli utenti). Se dalla Fase 0 non emerge interesse per 1 e 2, il progetto va ripensato prima di investire nello sviluppo.

## 6.4 Risposte alle domande strategiche

| Domanda | Risposta della revisione |
|---|---|
| Perché scegliere NEXUS invece di un tracker esistente? | Per il solo tracking non c'è un motivo. Il motivo deve essere la decisione (individuale e di gruppo). |
| Quale funzione porta nuovi utenti? | Game Night Lite: ogni sessione invita da due a cinque persone con un beneficio immediato. In subordine, il riepilogo della libreria dopo l'import **[H]**. |
| Come restare interessanti quando non si gioca? | Triage del backlog, pianificazione del prossimo gioco, wishlist, riepiloghi periodici condivisibili (post-1.0). |
| Cosa fa tornare gli utenti? | Fine o abbandono di un gioco («e adesso?»), serata di gruppo, risincronizzazione che propone aggiornamenti di stato. Nessuna meccanica a punti. |
| Come evitare l'aggregatore di funzioni? | Con il criterio di §3.3 e tenendo fuori dai primi rilasci ciò che non serve alla decisione. |
| Quale evoluzione crea vantaggio? | Compatibilità multiplayer confermate dagli utenti, gruppi ricorrenti con storico, profilo dei gusti: dati che un concorrente non può copiare subito. |

---

# 7. I tre pilastri: Collection, Social, Discovery

I tre pilastri restano **[D]**. Cambia il loro rapporto **[P]**: non sono tre aree affiancate ma una catena in cui ciascuna alimenta la successiva.

```mermaid
flowchart LR
  C["COLLECTION<br/>libreria, accessi, stati, voti"]
  D["DISCOVERY<br/>cosa gioco adesso?"]
  S["SOCIAL<br/>a cosa giochiamo insieme?"]
  N["Nuovi utenti<br/>invitati alle sessioni"]
  C -->|"backlog, gusti, tempo giocato"| D
  C -->|"giochi posseduti per piattaforma"| S
  D -->|"scelte e rifiuti raffinano i gusti"| C
  S -->|"voti e giochi degli amici"| D
  S --> N
  N -->|"importano la propria libreria"| C
```

## 7.1 Collection — la base dati personale

Funzione nel prodotto: raccogliere con il minimo sforzo ciò che serve a decidere. Non è il prodotto.

Funzionalità:

- ricerca nel catalogo e aggiunta manuale;
- importazione della libreria Steam, nei limiti di §13.1;
- registrazione manuale di giochi PlayStation, Xbox, Nintendo, PC non Steam e mobile;
- più accessi (piattaforma e tipo di possesso) per lo stesso gioco;
- stato di gioco, voto, nota privata;
- backlog come coda di intenzione; wishlist separata;
- triage rapido dei giochi importati e non ancora classificati;
- filtri, ordinamento, modifica multipla;
- statistiche di base;
- esportazione.

Rimandate: sessioni di gioco e diario, achievement, import da file di altri tracker (previsto in 1.0).

### Le quattro dimensioni **[D]**

1. **Gioco:** entità del catalogo.
2. **Piattaforma:** dove il gioco è pubblicato e dove l'utente vi accede.
3. **Accesso:** come l'utente può giocarlo (digitale, fisico, abbonamento, free-to-play, condivisione).
4. **Stato personale:** a che punto è l'utente con quel gioco.

### Stati di gioco: revisione **[P]**

La v1 proponeva sette stati in un unico elenco: `WISHLIST`, `BACKLOG`, `PLAYING`, `ON_HOLD`, `COMPLETED`, `MASTERED`, `DROPPED`. Problemi riscontrati:

- `WISHLIST` non è uno stato di gioco ma un interesse per un titolo che non si ha. Messo nello stesso campo contraddice la separazione tra accesso e stato.
- `BACKLOG` era definito «disponibile ma non ancora iniziato»: mescola possesso e intenzione. Dopo un import Steam, centinaia di giochi mai avviati finirebbero in backlog senza che l'utente intenda giocarli, e il backlog perderebbe significato.
- `MASTERED` è un grado di `COMPLETED`, non uno stato alternativo.
- Manca un valore per i giochi importati di cui non si sa nulla, e un modo per mettere da parte i titoli che non interessano.

Modello proposto:

| Concetto | Rappresentazione | Note |
|---|---|---|
| Stato di gioco | `UNPLAYED`, `PLAYING`, `PAUSED`, `COMPLETED`, `DROPPED`, oppure assente («da classificare») | `PAUSED` sostituisce `ON_HOLD`. I giochi senza un finale restano `PLAYING` o `PAUSED`. |
| Completamento totale | Attributo `fullyCompleted` su una voce `COMPLETED` | Sostituisce `MASTERED`. |
| Backlog | Attributo `inBacklog` con priorità opzionale | Intenzione esplicita: «voglio giocarlo». Ammesso con `UNPLAYED`, `PAUSED` e, per chi vuole riprovare, `DROPPED`. |
| Messo da parte | Attributo `shelved` | Esclude il gioco da suggerimenti e viste predefinite senza cancellarlo. |
| Wishlist | Entità separata dalla libreria | Un gioco in wishlist non ha accessi. Quando l'utente aggiunge un accesso, si propone di toglierlo dalla wishlist. |

Regole di importazione: un gioco importato arriva **senza stato**. Il sistema può *proporre* `UNPLAYED` quando il tempo di gioco importato è zero, ma non lo applica da solo. Il triage (§16.4) serve a classificare in blocco.

Scala del voto: **[Q]** (Q-12). Proposta: interi da 1 a 10, visualizzabili come cinque stelle con mezzi punti.

## 7.2 Discovery — decidere cosa giocare

Funzione nel prodotto: è il motivo di ritorno individuale. Si articola in due livelli.

**Livello 1 — Dalla propria libreria (Alpha).** Backlog Picker: propone uno o pochi giochi tra quelli che l'utente ha e non ha finito. Vincoli: stato, genere, piattaforma disponibile, durata indicativa se il dato esiste (§13.2). Ogni proposta mostra il motivo. Risposte possibili: «gioco questo», «non ora», «mai»; i rifiuti riducono le riproposte.

**Livello 2 — Oltre la libreria (1.0).** Suggerimenti di giochi non posseduti, basati su somiglianza di contenuto con i titoli votati bene, sui voti degli amici (se visibili), su raccolte curate e classifiche. Esclusi i giochi già giocati, messi da parte o rifiutati.

In entrambi i livelli il motore è deterministico e spiegabile **[D]**. Dettagli in §14.3.

## 7.3 Social — decidere e confrontarsi con gli amici

Funzione nel prodotto: leva di acquisizione e secondo motivo di ritorno. Non è un social network generalista **[D]**.

Funzionalità, in ordine di introduzione:

1. amicizie reciproche, invito tramite link, blocco (Beta);
2. profilo condivisibile secondo le impostazioni di visibilità (Beta);
3. confronto tra due librerie: in comune, solo mie, solo sue, differenze di voto (Beta);
4. **Game Night Lite:** sessione condivisa, giochi multiplayer posseduti dai partecipanti sulla stessa piattaforma, voto (Beta);
5. recensioni pubbliche, like, segnalazioni e moderazione (1.0);
6. feed delle attività, follow, liste condivise, gruppi ricorrenti (post-1.0, se i dati lo giustificano).

**Amicizia o follow? [P]** La v1 citava sia «seguire altri giocatori» sia «richieste di amicizia» senza scegliere. Proposta: nei primi rilasci esiste solo l'**amicizia reciproca**, perché serve al livello di visibilità «solo amici» e corrisponde alle persone con cui si gioca. Il follow asimmetrico arriva con i contenuti pubblici e i curatori.

**Feed rimandato [P].** Un feed senza una rete densa appare vuoto e peggiora la percezione del prodotto. Finché la rete è piccola, le novità degli amici arrivano con notifiche e riepiloghi.

---

# 8. Roadmap funzionale evolutiva

La roadmap è una sequenza con **criteri di uscita**, non un calendario **[D]**. Le soglie numeriche sono obiettivi iniziali proposti dalla revisione, da calibrare: non sono benchmark di settore.

## 8.1 Cosa cambia rispetto alla v1 **[P]**

| v1 | v2 | Motivo |
|---|---|---|
| Fase 0 senza criteri di uscita | Fase 0 con criteri espliciti e spike tecnici | Senza soglie, la validazione non può fallire e quindi non valida nulla. |
| Foundation come fase a sé | Assorbita nell'Alpha | Una fase senza valore per l'utente non produce apprendimento. |
| Social (3) prima di Discovery (4) | Discovery sulla propria libreria prima del Social | Il picker funziona con un solo utente; il social richiede una rete. |
| Game Night in fase 6 | Versione Lite in Beta, versione completa come orizzonte | È il differenziatore candidato: va testato presto, in forma economica. |
| Recensioni nella Collection MVP | Recensioni pubbliche in 1.0 | Commodity con costo di moderazione e obblighi legali. |
| Fasi 5–9 in sequenza | Orizzonti non sequenziali con condizione di ingresso | L'ordine dipende da ciò che si impara. |

## 8.2 Fasi

### Fase 0 — Discovery e validazione

Attività:

- interviste a giocatori del segmento iniziale, incluse persone che organizzano serate di gruppo;
- analisi aggiornata dei concorrenti (§6.2) con prova diretta dei prodotti;
- prototipo navigabile di import, triage, Backlog Picker e Game Night Lite, con test di usabilità;
- lista d'attesa con messaggio basato sul nuovo posizionamento;
- **spike Steam:** prototipo di collegamento e import su volontari, per misurare quanti profili espongono la libreria e quali campi arrivano davvero;
- **spike catalogo:** mappatura di librerie Steam reali sul catalogo del provider, per misurare la copertura;
- verifiche legali e contrattuali (§22.4);
- scelta del nome definitivo.

Criteri di uscita **[P]**:

| Criterio | Soglia iniziale proposta |
|---|---|
| Interviste completate nel segmento | Almeno 15 |
| Intervistati che descrivono spontaneamente il problema 1 o 2 | Almeno la metà |
| Volontari dello spike che completano l'import senza assistenza | Almeno 7 su 10 |
| Giochi delle librerie campione mappati automaticamente | Almeno il 90% |
| Condizioni d'uso Steam e accordo commerciale IGDB | Lette e chiarite per iscritto |
| Nome | Scelto e verificato |

Se i primi due criteri non sono soddisfatti, si rivede il posizionamento prima di sviluppare.

### Fase 1 — Alpha chiusa: il ciclo individuale

Obiettivo di validazione: *un utente importa la libreria, la classifica e usa il picker più di una volta?*
Pubblico: decine di persone invitate. Tutto è privato; nessuna funzione social.
Perimetro: §9.2.
Criteri di uscita: §21.4.

### Fase 2 — Beta privata: il ciclo sociale

Obiettivo di validazione: *gli utenti invitano amici e concludono sessioni di gruppo?*
Pubblico: su invito, alcune centinaia.
Perimetro: §9.3.

### Fase 3 — Versione 1.0 pubblica

Obiettivo: apertura delle registrazioni con contenuti pubblici, discovery oltre la libreria, requisiti legali e di qualità completi.
Perimetro: §9.4.

### Orizzonti successivi

Non sono impegni **[D]**. Ognuno ha una condizione di ingresso **[P]**.

| Orizzonte | Contenuto | Condizione di ingresso |
|---|---|---|
| Retention e community | Feed, follow, liste condivise, raccolte degli utenti, riepiloghi periodici condivisibili, eventi della community, commenti se richiesti, riconoscimenti non invasivi | Rete media per utente attivo sufficiente a riempire un feed; richiesta emersa dai feedback |
| Game Night completo | Più piattaforme, compatibilità cross-play verificata, disponibilità oraria, preferenze di genere e modalità, filtri per giochi gratuiti o per budget, gruppi ricorrenti (Crew), collegamenti a strumenti di comunicazione | Game Night Lite usato con regolarità; disponibile una fonte affidabile di dati di compatibilità (§13.5) |
| App mobile | Applicazione distribuita sugli store, notifiche push, condivisione nativa, eventuale esperienza di accompagnamento durante il gioco | Quota rilevante di utilizzo da smartphone e limiti dimostrati della PWA (§17) |
| AI Gaming Advisor | Richieste in linguaggio naturale tradotte in filtri, spiegazioni, suggerimenti conversazionali sul backlog, sintesi delle recensioni, aiuto nell'organizzare le sessioni | Motore deterministico maturo; costo per richiesta sostenibile; valutazione privacy completata |
| Altre integrazioni | Sincronizzazioni automatiche con altri ecosistemi, achievement | Esistenza di API ufficiali utilizzabili da terzi (§13.4) |
| Ecosistema | Strumenti per creator e curatori, sfide e tornei, partnership con editori, contenuti sponsorizzati identificati, servizi B2B | Trazione dimostrata e domanda esplicita |

Vincoli che restano validi per gli orizzonti futuri **[D]**: nell'AI Advisor le verifiche critiche (disponibilità, compatibilità, permessi) restano deterministiche e il modello non inventa dati; prima di introdurlo si valutano costo per richiesta, privacy e conservazione dei dati, qualità delle risposte, cache, limiti d'uso e possibilità di cambiare modello; in Game Night la compatibilità non confermata non viene mai presentata come certa.

---

# 9. Perimetro e requisiti dell'MVP

## 9.1 Tre rilasci invece di un MVP **[P]**

La v1 chiedeva di distinguere un MVP minimo da una 1.0 pubblica. La revisione propone tre rilasci, ognuno con una sola domanda di validazione. Gli identificativi dei requisiti rimandano a §14.1.

## 9.2 Alpha chiusa

| Area | Incluso |
|---|---|
| Account | Registrazione con email e password, verifica email, dichiarazione dell'età, reset password, cancellazione account, esportazione dati |
| Profilo | Username, preferenze di piattaforme e generi |
| Catalogo | Ricerca per titolo, scheda gioco essenziale, sincronizzazione dal provider |
| Libreria | Aggiunta e rimozione manuale, accessi multipli, stato, voto, nota privata, backlog, wishlist, messa da parte, filtri, modifica multipla, statistiche di base |
| Steam | Collegamento, import, risincronizzazione manuale, gestione profilo non pubblico, giochi non riconosciuti, scollegamento |
| Triage | Classificazione rapida dei giochi importati |
| Discovery | Backlog Picker con motivazione e feedback |
| Notifiche | Solo email transazionali |

Escluso: ogni visibilità verso altri utenti, amicizie, recensioni, upload di immagini.

## 9.3 Beta privata

Si aggiunge all'Alpha:

| Area | Incluso |
|---|---|
| Profilo | Nome visualizzato, biografia, avatar da un insieme predefinito |
| Privacy | Preset di visibilità, override per area, gioco nascosto singolarmente |
| Social | Invito via link, amicizie, blocco, ricerca per username tra chi si è reso trovabile, visualizzazione di profili e librerie secondo i permessi, confronto tra due librerie |
| Game Night Lite | Sessione via link, candidati calcolati, voto, scelta |
| Steam | Sincronizzazione periodica per gli utenti attivi; proposte di aggiornamento dello stato dopo la sincronizzazione |
| Catalogo | Segnalazione di gioco mancante o errato |
| Sicurezza | Segnalazione di utenti e profili, strumenti minimi di moderazione |
| Notifiche | In-app |

## 9.4 Versione 1.0 pubblica

Si aggiunge alla Beta:

| Area | Incluso |
|---|---|
| Accesso | Registrazione aperta, autenticazione a più fattori opzionale |
| Profilo | Profilo pubblico e indicizzazione, entrambi su scelta esplicita |
| Recensioni | Testo, avviso spoiler, visibilità, like, segnalazione, moderazione con motivazione delle decisioni |
| Discovery | Suggerimenti di giochi non posseduti, segnali dagli amici, raccolte tematiche curate |
| Libreria | Import da file esportati da altri strumenti **[H]** |
| Catalogo | Pagine gioco pubbliche indicizzabili |
| Notifiche | Riepilogo via email su scelta esplicita |
| Qualità | Interfaccia in italiano e inglese, verifica di accessibilità, documenti legali completi, verifica di sicurezza |

## 9.5 Fuori perimetro fino a nuova decisione

Confermati dalla v1 **[D]**: chat e voice chat proprietarie, matchmaking avanzato, missioni tra giochi, sistemi di punti esperienza, chatbot AI, riconoscimento di screenshot, sincronizzazione automatica con le console, app mobile completa prima della validazione web, marketplace e monetizzazione invasiva.

Aggiunti **[P]**: feed delle attività, follow, commenti, upload di avatar e immagini, import di achievement, import della lista amici di Steam, accesso con account Steam come metodo di login, pubblicità.

---

# 10. Architettura software di riferimento

## 10.1 Vincoli di partenza

- Microservizi come **architettura di destinazione [D]**.
- Evitare sia il monolite mascherato sia la frammentazione prematura **[D]**.
- Team piccolo senza operations dedicate (A1).
- Domini con profili di carico molto diversi: lettura del catalogo, scritture sulla libreria, chiamate lente e fallibili verso provider esterni.

## 10.2 Opzioni valutate

| Criterio | A. Servizi della v1 (9–11) dal lancio | B. Core modulare + servizio di integrazione | C. Quattro o cinque servizi di dominio dal lancio |
|---|---|---|---|
| Unità di deploy sviluppate dal team | 9–11 | 2 | 4–5 |
| Infrastruttura obbligatoria al lancio | Gateway, broker, tracing distribuito, un database per servizio | Reverse proxy, un cluster PostgreSQL | Gateway, broker, tracing distribuito |
| Coerenza dei dati | Eventuale quasi ovunque, anche per i permessi di visibilità | Transazionale nel core; eventuale solo verso l'integrazione | Eventuale tra i domini |
| Pagina profilo (profilo, libreria, amicizia, visibilità) | 4–5 chiamate tra servizi o un modello di lettura dedicato | Una query | 2–3 chiamate |
| Costo di una modifica che attraversa i confini | Alto: più contratti, più rilasci coordinati | Basso | Medio |
| Rischio principale | Monolite distribuito: confini sbagliati fissati prima di conoscere il dominio | Erosione dei confini, se non verificati | Confini fissati presto, costi operativi dal primo giorno |
| Esperienza di sistemi distribuiti per il team | Massima, ma a scapito del prodotto | Reale ma contenuta (un confine di rete vero) | Ampia |

## 10.3 Raccomandazione **[P]**

**Opzione B: architettura logica a microservizi, architettura fisica iniziale minima.**

1. Si progettano da subito i **dieci contesti logici** di §11.1, ciascuno con i propri dati e le proprie interfacce.
2. Al lancio i contesti sono distribuiti in **due servizi sviluppati dal team**: `nexus-core` e `nexus-integrations`. L'identità è affidata a un identity provider pronto all'uso, che è a tutti gli effetti un terzo servizio.
3. Dentro `nexus-core` i contesti sono **moduli con confini verificati in automatico** a ogni build. Le regole di §10.5 rendono l'estrazione di un modulo un'operazione meccanica.
4. Ogni estrazione successiva avviene quando si verifica una delle condizioni di §11.4, non per calendario.

Perché questa scelta rispetta la direzione a microservizi: i confini, la proprietà dei dati, i contratti e gli eventi sono quelli dei microservizi dal primo giorno; viene rimandata solo la separazione fisica, che è la parte costosa e la più facile da aggiungere dopo.

Perché `nexus-integrations` è separato subito: è il confine più giustificato dell'intero sistema.

- **Isolamento dei guasti:** le chiamate a Steam e al provider del catalogo sono lente, soggette a limiti e a indisponibilità; non devono consumare le risorse che servono le richieste degli utenti.
- **Isolamento dei segreti:** chiavi e credenziali dei provider esistono in un solo processo.
- **Governo delle quote:** un unico punto applica i limiti di chiamata.
- **Profilo di carico diverso:** lavoro a code, scalabile separatamente.
- **Apprendimento:** obbliga a costruire una volta, su piccola scala, comunicazione tra servizi, test di contratto e tracing, che serviranno a ogni estrazione futura.

**Quando preferire l'opzione C.** Se esercitarsi con un sistema distribuito è un obiettivo esplicito del progetto, o se il team supera le quattro o cinque persone prima della 1.0, si può partire con Catalogo, Player (profilo, libreria, social), Integrazioni e identity provider. Il costo è l'introduzione immediata di gateway, broker e modelli di lettura. **[Q]** (Q-03)

L'opzione A è sconsigliata al lancio.

## 10.4 Stack tecnologico

Lo stack candidato della v1 è confermato come raccomandazione **[P]**: è coerente con le competenze assunte (A2) e adeguato al problema. Le versioni indicate sono le ultime pubblicate alla data del documento **[V]** e servono solo come riferimento.

| Livello | Scelta proposta | Note e alternative |
|---|---|---|
| Frontend web | Angular (serie 22), TypeScript, componenti standalone e signals | Rendering lato client per l'area autenticata; prerender o rendering lato server solo per le pagine pubbliche indicizzabili della 1.0 **[Q]** (Q-21) |
| PWA | Service worker di Angular, manifest | Installabile; cache della shell applicativa |
| Design system | Libreria di componenti interna basata su design token | Una libreria esistente accessibile riduce il lavoro iniziale **[Q]** (Q-15) |
| Backend | Java LTS, Spring Boot (serie 4), Spring Security | Alternative non raccomandate per mancanza di vantaggi rispetto alle competenze del team |
| Modularità | Spring Modulith (serie 2) | Verifica dei confini tra moduli e test per modulo **[V]**; eventi tra moduli con registro di pubblicazione **[NV]** |
| API | REST con contratto OpenAPI 3.1, versione nell'URI (`/api/v1`) | GraphQL non giustificato; gRPC valutabile per chiamate interne quando i servizi aumentano |
| Identità | Keycloak (serie 26), OpenID Connect | Alternative: servizio gestito, Spring Authorization Server (§10.8) |
| Database | PostgreSQL, uno schema per contesto | Ricerca testuale con le funzioni native e l'estensione per la somiglianza tra stringhe |
| Migrazioni | Flyway, un insieme di migrazioni per modulo | — |
| Cache | Cache in memoria e cache HTTP | Redis solo quando servono più istanze del core o limiti di frequenza condivisi |
| Ricerca dedicata | Nessuna al lancio | Motore dedicato (ad esempio Meilisearch) quando la ricerca su PostgreSQL non rispetta i requisiti di §14.2 |
| Messaggistica | Nessun broker al lancio (§10.6) | RabbitMQ alla prima necessità; Kafka solo per riesecuzione degli eventi o flussi analitici |
| Archiviazione file | Nessuna al lancio (nessun upload) | Archiviazione a oggetti con URL firmati quando arrivano gli upload |
| Container | Docker | — |
| Orchestrazione | Docker Compose o piattaforma gestita per container | Kubernetes alle condizioni di §19.5 |
| Osservabilità | OpenTelemetry, log strutturati, metriche Micrometer | Destinazione gestita o stack open source **[Q]** (Q-16) |

## 10.5 Regole che rendono i moduli estraibili **[P]**

1. **Un proprietario per dato.** Ogni tabella appartiene a un solo contesto, che è l'unico a leggerla e scriverla.
2. **Uno schema per contesto,** con ruolo di database dedicato. Nessuna query tra schemi e nessuna chiave esterna tra schemi: i riferimenti sono identificativi opachi.
3. **Interfacce pubblicate.** Un modulo espone un'interfaccia applicativa esplicita; il resto è interno. La verifica automatica fallisce se un modulo usa l'interno di un altro.
4. **Eventi di dominio versionati** per propagare i cambiamenti. Nel core sono consegnati tramite un registro transazionale, equivalente al pattern outbox: l'evento è salvato nella stessa transazione del dato.
5. **Consumatori idempotenti.** Ogni evento ha un identificativo; riceverlo due volte non cambia il risultato.
6. **Nessuna transazione distribuita.** Dove serve coerenza immediata, i dati stanno nello stesso contesto oppure la regola è ripensata.
7. **Migrazioni separate** per modulo.
8. **Contratti prima del codice** per ogni interfaccia che attraversa un processo.

## 10.6 Comunicazione

**Sincrona.** Client verso backend: REST su HTTPS. Tra `nexus-core` e `nexus-integrations`: REST interno, non esposto all'esterno, con timeout, ripetizione con attesa crescente, interruttore automatico e risorse separate per ciascun provider, così che il rallentamento di uno non blocchi gli altri.

**Asincrona.** Le operazioni lunghe (import, sincronizzazione del catalogo) sono comandi asincroni, richiesti dal client o dal core: il servizio di integrazione registra la richiesta e risponde subito, lavora da una coda persistente nel proprio schema, chiede al Catalogo la risoluzione degli identificativi esterni e consegna il risultato al core con chiamate ripetibili, identificate da una chiave di idempotenza. Entrambi i lati usano il pattern outbox per non perdere messaggi.

**Broker [P].** Con due servizi, un broker aggiunge un componente da gestire senza risolvere un problema reale. Va introdotto quando si verifica almeno una condizione:

- tre o più servizi consumano gli stessi eventi;
- serve assorbire picchi che la ripetizione delle chiamate non regge;
- serve disaccoppiare i tempi di rilascio di produttori e consumatori.

Scelta prevista: RabbitMQ, adatto a code di lavoro, instradamento e volumi moderati con un costo operativo contenuto. Kafka è giustificato solo se servono riesecuzione dello storico, ordinamento su grandi volumi o flussi analitici, per esempio per addestrare modelli di raccomandazione.

**Coerenza.** Immediata dentro un contesto e, finché restano nello stesso processo, tra i contesti del core che lo richiedono: visibilità, amicizia e blocco devono avere effetto alla richiesta successiva. Eventuale verso l'integrazione, le notifiche e i modelli di lettura derivati.

**Saga.** Nessuna al lancio. L'unico processo in più passaggi è l'import, gestito come macchina a stati dell'esecuzione di sincronizzazione (§12.5). La cancellazione dell'account è un evento a cui ogni contesto reagisce, con verifica di completamento.

## 10.7 Punto di ingresso, gateway e BFF **[P]**

Al lancio un **reverse proxy** termina TLS, instrada per percorso verso i due servizi e l'identity provider, applica limiti di frequenza di base e serve i file statici. Ogni servizio valida da sé i token.

Un API gateway applicativo diventa utile quando i servizi esposti aumentano o quando si adotta il pattern BFF. Un BFF dedicato per client serve quando web e mobile avranno bisogni di aggregazione diversi: non prima dell'app mobile.

## 10.8 Identità e autorizzazione **[P]**

- **Non sviluppare in proprio la gestione delle credenziali.** Registrazione, verifica email, reset, sessioni, protezione dagli attacchi a forza bruta e autenticazione a più fattori sono delegate a un identity provider.
- **Scelta proposta: Keycloak** ospitato in proprio. Alternative: un servizio gestito, che riduce il lavoro ma di norma ha un prezzo per utente attivo poco adatto a un prodotto gratuito, oppure Spring Authorization Server incorporato, più leggero ma con più codice da mantenere. **[Q]** (Q-04)
- **Flusso per il web:** Authorization Code con PKCE. Per Alpha e Beta l'applicazione Angular è un client pubblico con token di breve durata tenuti in memoria. Prima della 1.0 si decide se passare a un BFF con cookie di sessione non accessibili agli script, soluzione più robusta contro il furto di token. **[Q]** (Q-05)
- **Identità interna:** ogni utente ha un `playerId` stabile generato da NEXUS; i servizi non dipendono dagli identificativi interni dell'identity provider.
- **Tra servizi:** credenziali di servizio emesse dall'identity provider e rete interna non esposta. Cifratura reciproca tra servizi rimandata.
- **Collegamento Steam:** non è un metodo di login. È gestito da `nexus-integrations` (§13.1) perché Steam usa OpenID 2.0, che non è OpenID Connect e non è supportato nativamente da tutti gli identity provider **[NV]**.

**Autorizzazione sui contenuti.** La regola «chi può vedere cosa» è una funzione unica, `canView(osservatore, proprietario, area, elemento)`, che combina impostazioni di visibilità, amicizia, blocco e stato dell'account. Tutte le letture di dati altrui la attraversano. Finché Profilo, Social e Libreria stanno nel core, la funzione legge dati coerenti in tempo reale. All'estrazione di uno di questi contesti si dovrà scegliere tra una libreria condivisa con dati replicati tramite eventi e un servizio di autorizzazione dedicato. **[Q]** (Q-06)

## 10.9 Vista d'insieme al lancio

```mermaid
flowchart TB
  U["Browser: SPA Angular e PWA"]
  RP["Reverse proxy: TLS, instradamento, limiti di frequenza"]
  IDP["Identity provider (Keycloak)"]
  subgraph CORE["nexus-core: moduli con confini verificati"]
    direction LR
    M1["Profilo e Privacy"]
    M2["Catalogo"]
    M3["Libreria"]
    M4["Social"]
    M5["Discovery"]
    M6["Game Night"]
    M7["Recensioni e Moderazione"]
    M8["Notifiche"]
  end
  INT["nexus-integrations: connettori, code, quote"]
  DB[("PostgreSQL: uno schema per contesto")]
  ST["Steam"]
  CAT["Provider del catalogo"]
  MAIL["Servizio email"]
  U --> RP
  RP --> IDP
  RP --> CORE
  RP -->|"API di integrazione e ritorno da Steam"| INT
  CORE <-->|"REST interno, idempotente"| INT
  CORE --> DB
  INT --> DB
  IDP --> DB
  INT --> ST
  INT --> CAT
  CORE --> MAIL
```

---

# 11. Decomposizione in microservizi

## 11.1 Contesti logici di destinazione **[P]**

| # | Contesto | Responsabilità | Dati posseduti | Primo rilascio |
|---|---|---|---|---|
| 1 | **Identità e Accesso** | Credenziali, sessioni, token, metodi di login | Account (nell'identity provider) | Alpha |
| 2 | **Profilo e Privacy** | Username, profilo, preferenze, impostazioni di visibilità, consensi | Player, PlayerPreference, VisibilitySettings, ConsentRecord | Alpha |
| 3 | **Catalogo** | Giochi, piattaforme, relazioni tra giochi, identificativi esterni, riferimenti ai media, qualità del dato | Game, GameRelation, Platform, GameRelease, Genre, Company, ExternalGameRef, GameMedia, MultiplayerCapability, CatalogIssue | Alpha |
| 4 | **Libreria** | Relazione tra utente e gioco, accessi, stati, voti, backlog, wishlist, statistiche, regole di fusione con i dati importati | LibraryEntry, GameAccess, PlaytimeRecord, WishlistItem, LibraryActivity | Alpha |
| 5 | **Integrazioni** | Collegamento degli account di gioco, connettori verso i provider, quote, esecuzioni di sincronizzazione, elementi non riconosciuti | LinkedAccount, SyncRun, UnmatchedItem, ProviderQuota | Alpha |
| 6 | **Discovery** | Backlog Picker, suggerimenti, feedback, profilo dei gusti | SuggestionFeedback, SuggestionImpression, TasteProfile, CuratedList | Alpha |
| 7 | **Social** | Amicizie, blocchi, inviti | Friendship, Block, InviteLink | Beta |
| 8 | **Game Night** | Sessioni, partecipanti, candidati, voti | GameNightSession, SessionParticipant, SessionCandidate, SessionVote | Beta |
| 9 | **Notifiche** | Notifiche in-app ed email, preferenze | Notification, NotificationPreference | Alpha (solo email) |
| 10 | **Recensioni e Moderazione** | Recensioni, reazioni, segnalazioni, decisioni di moderazione | Review, ReviewReaction, Report, ModerationAction | Beta (segnalazioni), 1.0 (recensioni) |

## 11.2 Correzioni ai confini proposti in v1 **[P]**

| v1 | Problema | v2 |
|---|---|---|
| Confronto tra librerie nel servizio Social Graph | Il confronto legge dati della Libreria: Social non ne è proprietario | Il confronto è una lettura del contesto Libreria; Social fornisce la relazione, la funzione `canView` autorizza |
| `ExternalAccount` tra le entità di Identity, ma collegamento esterno anche in Platform Integration | Due proprietari per lo stesso concetto | Distinzione netta: i *metodi di login* stanno nell'identity provider; gli *account di gioco collegati* (`LinkedAccount`) stanno in Integrazioni |
| `LibrarySyncRun` e «importazioni e riconciliazione» in Collection; «sincronizzazione delle librerie» in Platform Integration | Sovrapposizione | Integrazioni recupera e normalizza (`SyncRun`, istantanea della libreria esterna); Libreria applica le regole di fusione, di cui è proprietaria |
| Servizio Review & Rating con entità `Rating`, e «valutazione personale» nella Collection | Voto duplicato | Il voto è un attributo di `LibraryEntry`. Recensioni riceve il voto tramite evento e ne conserva una copia per la visualizzazione |
| User Profile & Privacy come servizio chiamato per ogni autorizzazione | Dipendenza sincrona su ogni lettura | Profilo possiede le impostazioni; la decisione è presa dalla funzione `canView` (§10.8) |
| Activity Feed & Notification in un unico servizio | Due funzioni con requisiti diversi; il feed non è nei primi rilasci | Contesto Notifiche ora; il feed sarà un modello di lettura valutato in seguito |
| Media / Asset Service | Nessun upload nei primi rilasci | Non è un contesto: sarà una capacità infrastrutturale quando servirà |
| Platform Integration separato da Catalog e Collection: da valutare | — | Confermato separato: è l'unico strato che parla con l'esterno, sia per le librerie sia per il catalogo |

## 11.3 Distribuzione fisica al lancio **[P]**

| Unità di deploy | Contesti ospitati | Natura |
|---|---|---|
| Identity provider | 1 | Prodotto pronto all'uso |
| `nexus-core` | 2, 3, 4, 6, 7, 8, 9, 10 | Sviluppato dal team; moduli verificati |
| `nexus-integrations` | 5 | Sviluppato dal team |
| Applicazione web | — | File statici |

`nexus-integrations` è lo **strato anticorruzione** verso l'esterno: traduce i formati dei provider in messaggi normalizzati e non scrive mai negli schemi altrui. La sincronizzazione del catalogo segue lo stesso percorso dell'import delle librerie: l'integrazione recupera i dati, il modulo Catalogo li applica.

## 11.4 Condizioni di estrazione **[P]**

Un modulo diventa un servizio quando si verifica almeno una condizione **misurata**:

1. deve scalare in modo diverso dal resto (carico o memoria);
2. cambia con una frequenza tale che i rilasci del core lo rallentano, o viceversa;
3. un gruppo di persone distinto ne assume la responsabilità;
4. un suo guasto non deve poter fermare il resto;
5. richiede una tecnologia diversa (linguaggio, tipo di archivio);
6. ha requisiti di sicurezza o conformità che conviene isolare.

Ordine atteso, da confermare con i dati:

| Ordine | Contesto | Condizione più probabile |
|---|---|---|
| 1 | Catalogo | Traffico in lettura dalle pagine pubbliche; cache e ricerca dedicate |
| 2 | Discovery | Calcolo pesante; possibile uso di un linguaggio diverso per i modelli |
| 3 | Notifiche (e feed, se introdotto) | Distribuzione a molti destinatari, lavoro asincrono |
| 4 | Game Night | Aggiornamenti in tempo reale, connessioni persistenti |
| 5 | Recensioni e Moderazione | Responsabilità di un gruppo dedicato, requisiti di conformità |
| — | Profilo, Social, Libreria | Restano insieme più a lungo: condividono la regola di visibilità e richiedono coerenza immediata |

Alla prima estrazione dal core si introducono insieme broker, gateway applicativo e tracing distribuito completo.

## 11.5 Interfacce ed eventi principali

Le interfacce sono indicative: il contratto OpenAPI è un prodotto della fase di progettazione di dettaglio.

| Contesto | Risorse esposte ai client | Eventi pubblicati |
|---|---|---|
| Profilo e Privacy | `/players/me`, `/players/{username}`, `/players/me/visibility`, `/players/me/export` | `PlayerRegistered`, `PlayerDeletionRequested`, `VisibilityChanged` |
| Catalogo | `/games?query=`, `/games/{id}`, `/platforms` | `GameUpserted`, `GameMerged` |
| Libreria | `/library/entries`, `/library/entries/{id}`, `/library/wishlist`, `/library/stats`, `/library/compare/{username}` | `LibraryEntryChanged`, `GameAccessChanged` |
| Integrazioni | `/integrations/steam/link`, `/integrations/steam/sync`, `/integrations/sync-runs/{id}`, `/integrations/unmatched` | `LinkedAccountConnected`, `LinkedAccountDisconnected`, `LibrarySnapshotFetched`, `CatalogBatchFetched` |
| Discovery | `/discovery/pick`, `/discovery/suggestions`, `/discovery/feedback` | `SuggestionAccepted` |
| Social | `/friends`, `/friend-requests`, `/blocks`, `/invites` | `FriendshipEstablished`, `FriendshipRemoved`, `PlayerBlocked` |
| Game Night | `/sessions`, `/sessions/{id}/join`, `/sessions/{id}/candidates`, `/sessions/{id}/votes` | `SessionDecided` |
| Notifiche | `/notifications`, `/notifications/preferences` | — |
| Recensioni e Moderazione | `/games/{id}/reviews`, `/reviews/{id}`, `/reports` | `ReviewPublished`, `ReviewRemoved` |

Convenzioni: paginazione a cursore per ogni raccolta; errori nel formato Problem Details; chiave di idempotenza sui comandi ripetibili; risposta 429 con indicazione dei tempi di attesa quando si superano i limiti; nessun identificativo dei provider esposto come identificativo NEXUS.

Due eventi richiedono attenzione particolare:

- `PlayerDeletionRequested`: ogni contesto cancella o rende anonimi i propri dati e conferma; il processo è completo solo quando tutti hanno confermato.
- `GameMerged`: quando due voci di catalogo risultano lo stesso gioco, tutti i contesti che conservano un riferimento lo aggiornano.

L'esportazione dei dati è esposta dal contesto Profilo, che raccoglie il contributo di ogni contesto attraverso le interfacce pubblicate.

## 11.6 Costi operativi

Stime di ordine di grandezza della revisione, da verificare con misure reali.

| Voce | Opzione B | Opzione A |
|---|---|---|
| Processi applicativi | 2, più identity provider | 9–11, più identity provider, gateway, broker |
| Memoria per i soli processi applicativi | Circa 1,5–2,5 GB | Oltre 5–6 GB |
| Pipeline di rilascio | 3 | 11 o più |
| Contratti tra servizi da mantenere e testare | 1 | Decine |
| Competenze richieste dal primo giorno | Container, PostgreSQL, proxy | In più: broker, tracing distribuito, orchestrazione, modelli di lettura |

Il costo maggiore dell'opzione A non è l'infrastruttura ma il tempo di sviluppo sottratto al prodotto in una fase in cui la domanda non è validata.

---

# 12. Modello dati concettuale

Il modello è concettuale: nomi, attributi e cardinalità saranno precisati nel data dictionary di dettaglio. Le entità sono raggruppate per contesto proprietario (§11.1).

## 12.1 Diagramma delle entità principali

Per leggibilità il diagramma omette le entità di supporto (generi, aziende, media, notifiche, feedback). I collegamenti tra contesti diversi sono riferimenti per identificativo, non chiavi esterne (§10.5).

```mermaid
erDiagram
  PLAYER ||--|| VISIBILITY_SETTINGS : configura
  PLAYER ||--o{ LIBRARY_ENTRY : ha
  PLAYER ||--o{ WISHLIST_ITEM : desidera
  PLAYER ||--o{ LINKED_ACCOUNT : collega
  PLAYER ||--o{ FRIENDSHIP : partecipa
  PLAYER ||--o{ REVIEW : scrive
  GAME ||--o{ LIBRARY_ENTRY : riferita
  GAME ||--o{ WISHLIST_ITEM : riferita
  GAME ||--o{ GAME_RELEASE : pubblicata
  PLATFORM ||--o{ GAME_RELEASE : ospita
  GAME ||--o{ EXTERNAL_GAME_REF : mappata
  GAME ||--o{ GAME_RELATION : origine
  GAME ||--o{ REVIEW : riceve
  LIBRARY_ENTRY ||--o{ GAME_ACCESS : include
  LIBRARY_ENTRY ||--o{ PLAYTIME_RECORD : registra
  PLATFORM ||--o{ GAME_ACCESS : usata
  LINKED_ACCOUNT ||--o{ SYNC_RUN : esegue
  SYNC_RUN ||--o{ UNMATCHED_ITEM : produce
  GAME_NIGHT_SESSION ||--o{ SESSION_PARTICIPANT : riunisce
  GAME_NIGHT_SESSION ||--o{ SESSION_CANDIDATE : propone
  SESSION_CANDIDATE ||--o{ SESSION_VOTE : riceve
  PLAYER {
    uuid id
    string username
    string status
  }
  GAME {
    uuid id
    string title
    string gameType
    boolean adultContent
  }
  LIBRARY_ENTRY {
    uuid id
    string playStatus
    int rating
    boolean inBacklog
    boolean shelved
    boolean hidden
  }
  GAME_ACCESS {
    uuid id
    string accessType
    string source
    boolean active
  }
  EXTERNAL_GAME_REF {
    string provider
    string externalId
    string confidence
  }
  LINKED_ACCOUNT {
    string provider
    string externalUserId
    string status
  }
```

## 12.2 Entità per contesto

### Profilo e Privacy

| Entità | Descrizione | Attributi essenziali |
|---|---|---|
| Player | Utente NEXUS | id, username (univoco), nome visualizzato, biografia, avatar predefinito, lingua, fuso orario, stato |
| PlayerPreference | Preferenze dichiarate | piattaforme e generi preferiti |
| VisibilitySettings | Impostazioni di visibilità | preset, livello per area, trovabile nella ricerca, mostra contenuti per adulti, indicizzabile |
| ConsentRecord | Consensi, accettazioni dei documenti e dichiarazione dell'età minima | tipo, versione del testo, data di concessione e di revoca |

### Catalogo

| Entità | Descrizione | Attributi essenziali |
|---|---|---|
| Game | Voce di catalogo | id, titolo canonico, tipo (gioco principale, espansione, DLC, bundle, remake, remaster, porting…), prima data di uscita, descrizione, durata indicativa se disponibile, indicatore contenuto per adulti, stato |
| GameRelation | Legame tra due giochi | tipo: remake di, remaster di, porting di, edizione di, espansione di, contenuto in |
| Platform | Piattaforma di gioco | nome, famiglia (PC, PlayStation, Xbox, Nintendo, mobile, altro) |
| GameRelease | Pubblicazione di un gioco su una piattaforma | data, area geografica facoltativa. Sostituisce `GamePlatform` della v1 |
| Genre, Theme | Classificazioni | — |
| Company | Sviluppatore o editore, con ruolo sul gioco | — |
| ExternalGameRef | Identificativo del gioco presso un provider | provider, identificativo esterno, affidabilità, origine della mappatura (provider, automatica, manuale), data di verifica |
| GameMedia | Riferimento a copertine e immagini | tipo, riferimento presso il provider, attribuzione |
| MultiplayerCapability | Modalità multiplayer per gioco e piattaforma | cooperativa in linea, locale, numero massimo di giocatori, fonte, affidabilità |
| CatalogIssue | Segnalazione di gioco mancante o errato e proposta di mappatura in attesa di revisione | oggetto, tipo, autore, stato |
| CrossPlayFact *(futuro)* | Compatibilità tra piattaforme | piattaforme, modalità, fonte, affidabilità, data di verifica |

Rispetto alla v1: `GameEdition / GameVariant` non è un'entità a sé. Edizioni, remake e porting sono giochi collegati tramite `GameRelation`, come nei principali cataloghi **[P]**.

### Libreria

| Entità | Descrizione | Attributi essenziali |
|---|---|---|
| LibraryEntry | Relazione tra un utente e un gioco che possiede o ha giocato. Una sola per coppia | stato di gioco (facoltativo), completamento totale, voto, nota privata, in backlog e priorità, messo da parte, nascosto, date di inizio e fine, origine di ciascun campo curato |
| GameAccess | Un modo in cui l'utente accede al gioco. Zero o più per voce | piattaforma, tipo (digitale, fisico, abbonamento, free-to-play, condiviso, altro), origine (manuale o provider), riferimento esterno, attivo |
| PlaytimeRecord | Tempo di gioco per origine | origine, minuti totali, ultimo utilizzo, data del rilevamento |
| WishlistItem | Gioco desiderato e non posseduto | priorità, nota |
| LibraryActivity | Storico dei cambiamenti | tipo, valore precedente e nuovo, data. Alimenta statistiche e, in futuro, riepiloghi e feed |

Sostituzioni rispetto alla v1: `UserGame` → `LibraryEntry`; `UserGamePlatform / UserGameAccess` → `GameAccess`; `Rating` → attributo di `LibraryEntry`; `GameProgress` e `PlaySession` rimandati.

### Integrazioni

| Entità | Descrizione | Attributi essenziali |
|---|---|---|
| LinkedAccount | Account di gioco collegato | provider, identificativo esterno, data, stato, esito dell'ultima lettura (leggibile o non pubblico) |
| SyncRun | Esecuzione di una sincronizzazione o di un import da file (in questo caso senza account collegato) | origine (utente, automatica, file), stato, inizio e fine, conteggi (letti, riconosciuti, non riconosciuti, creati, aggiornati) |
| UnmatchedItem | Elemento esterno non riconosciuto | identificativo e nome esterni, stato (in attesa, mappato, ignorato) |
| ProviderQuota | Consumo delle quote dei provider | provider, finestra, chiamate effettuate |

### Social

| Entità | Descrizione |
|---|---|
| Friendship | Relazione reciproca tra due utenti: in attesa o accettata, con richiedente e date |
| Block | Blocco unidirezionale |
| InviteLink | Invito con scadenza e numero massimo di utilizzi |

### Discovery

| Entità | Descrizione |
|---|---|
| SuggestionFeedback | Risposta dell'utente a un suggerimento: accettato, non ora, mai, già giocato |
| SuggestionImpression | Suggerimento mostrato, con contesto e motivo: serve a misurare la qualità |
| TasteProfile | Pesi derivati per genere e tema. Dato derivato, ricalcolabile |
| CuratedList | Raccolta tematica curata |

### Game Night

| Entità | Descrizione |
|---|---|
| GameNightSession | Sessione di gruppo: organizzatore, stato (aperta, in votazione, decisa, scaduta), scadenza, vincoli |
| SessionParticipant | Partecipante e momento di ingresso |
| SessionCandidate | Gioco candidato: numero di possessori, livello di compatibilità, motivo |
| SessionVote | Voto di un partecipante su un candidato |

`CompatibilityRule` e `ScheduledSession` della v1 sono rimandate alla versione completa.

### Notifiche, Recensioni e Moderazione

| Entità | Descrizione |
|---|---|
| Notification, NotificationPreference | Notifica a un destinatario e preferenze per canale |
| Review | Recensione: autore, gioco, testo, avviso spoiler, lingua, visibilità, stato, copia del voto |
| ReviewReaction | Like |
| Report | Segnalazione: autore, oggetto, motivo, stato |
| ModerationAction | Decisione: oggetto, azione, motivazione, autore, data |

## 12.3 Regole concettuali

Confermate dalla v1 **[D]**:

- il gioco nel catalogo è distinto dalla sua presenza nella libreria di un utente;
- un gioco può essere pubblicato su più piattaforme e un utente può averlo su più piattaforme;
- accesso e stato sono dimensioni separate;
- i dati importati conservano la provenienza e non sovrascrivono quelli curati dall'utente;
- le recensioni hanno autore, data, visibilità e gestione degli spoiler;
- gli identificativi esterni sono mappati su un'identità NEXUS;
- i duplicati sono gestiti consapevolmente.

Aggiunte **[P]**:

- una voce di libreria può esistere senza accessi (gioco giocato e non più posseduto, o giocato altrove);
- voto, stato e note appartengono alla voce di libreria, non al singolo accesso;
- un gioco non è contemporaneamente in wishlist e in libreria con un accesso attivo, salvo scelta esplicita dell'utente;
- contenuti aggiuntivi non autonomi (DLC) non generano voci di libreria nei primi rilasci;
- ogni dato derivato deve essere ricalcolabile dalle fonti.

## 12.4 Regole di fusione tra dati importati e manuali **[P]**

| Dato | Proprietario | Comportamento a ogni sincronizzazione |
|---|---|---|
| Accesso con origine provider | Importazione | Creato e aggiornato dall'import |
| Tempo di gioco con origine provider | Importazione | Sostituito con l'ultimo valore |
| Stato, voto, note, backlog, messo da parte, nascosto | Utente | Mai modificati dall'import |
| Proposte derivate (ad esempio «hai giocato sei ore: lo segno in corso?») | Sistema | Mostrate come proposte, applicate solo su conferma |

Regole di sicurezza:

- **Un'istantanea vuota o fallita non è una rimozione.** Se il profilo diventa non pubblico, la lettura restituisce una libreria vuota: nulla viene cancellato e l'account collegato passa allo stato «non leggibile».
- Un gioco assente da un'istantanea valida viene marcato come accesso non più attivo solo dopo due sincronizzazioni consecutive; la voce di libreria e i dati dell'utente restano.
- L'identità di un elemento importato è la terna utente, provider, identificativo esterno: ripetere un import non crea duplicati.

## 12.5 Ciclo di vita di una sincronizzazione

`RICHIESTA` → `IN_CORSO` → `RECUPERATA` → `APPLICATA` → `COMPLETATA`, con uscite `PROFILO_NON_LEGGIBILE`, `FALLITA` (ripetibile) e `PARZIALE` (alcuni elementi non riconosciuti). Ogni passaggio è ripetibile senza effetti doppi.

## 12.6 Granularità del catalogo e deduplicazione **[P]**

- NEXUS adotta la granularità del provider principale: una voce di catalogo per ciascun gioco del provider, con le relazioni tra giochi.
- Uno stesso gioco con più identificativi presso uno store è ricondotto alla stessa voce tramite `ExternalGameRef`.
- Remake e remaster restano voci distinte collegate all'originale; l'interfaccia può segnalare «hai già giocato l'originale».
- I giochi importati e non riconosciuti restano in `UnmatchedItem` con nome e identificativo esterni, visibili all'utente, risolvibili manualmente e ritentati automaticamente quando il catalogo si aggiorna.
- Una mappatura manuale fatta da un utente vale per la sua libreria e alimenta una coda di revisione del Catalogo; diventa valida per tutti solo dopo la revisione. Le mappature riviste prevalgono su quelle automatiche.

## 12.7 Corrispondenza con le entità candidate della v1

| v1 | v2 |
|---|---|
| User, UserProfile | Player (le credenziali stanno nell'identity provider) |
| UserPrivacySettings | VisibilitySettings |
| UserPreference | PlayerPreference |
| ExternalAccount | LinkedAccount |
| Game, Platform, Genre | Invariate |
| GameEdition / GameVariant | GameRelation |
| GamePlatform | GameRelease |
| GameGenre | Associazione implicita tra Game e Genre |
| Developer, Publisher | Company con ruolo |
| GameExternalIdentifier | ExternalGameRef |
| GameMedia | Invariata |
| UserGame | LibraryEntry |
| UserGamePlatform / UserGameAccess | GameAccess |
| LibrarySyncRun | SyncRun |
| PlaySession (sessione di gioco individuale), GameProgress | Rimandate; il tempo importato sta in PlaytimeRecord |
| Review | Invariata |
| Rating | Attributo di LibraryEntry |
| ReviewLike | ReviewReaction |
| ReviewReport | Report |
| Friendship | Invariata |
| UserBlock | Block |
| ActivityEvent, FeedItem | Rimandate con il feed; lo storico è in LibraryActivity |
| Notification | Invariata |
| Recommendation | SuggestionImpression |
| RecommendationFeedback | SuggestionFeedback |
| CollectionSignal / UserInterest | TasteProfile |
| GameRoom | GameNightSession |
| RoomMember | SessionParticipant |
| GameCandidate | SessionCandidate |
| Vote | SessionVote |
| CompatibilityRule, ScheduledSession | Rimandate a Game Night completo |

Nuove in v2: ConsentRecord, GameRelation, MultiplayerCapability, CatalogIssue, PlaytimeRecord, WishlistItem, LibraryActivity, UnmatchedItem, ProviderQuota, InviteLink, CuratedList, ModerationAction, NotificationPreference.

---

# 13. Integrazioni esterne e vincoli

Regola generale **[D]**: non si assume che un'integrazione sia possibile o lecita solo perché esiste un'API. Per ogni affermazione è indicato lo stato di verifica (§1.2).

## 13.1 Steam

### Quadro d'insieme

| Aspetto | Informazione | Stato |
|---|---|---|
| Collegamento dell'account | «Sign in through Steam» si basa su OpenID 2.0 e restituisce l'identificativo Steam dell'utente. Non concede alcun permesso di lettura della libreria e non prevede ambiti di consenso | [NV] |
| Lettura della libreria | Metodo `IPlayerService/GetOwnedGames` (versione 1) con chiave API del sito e identificativo Steam | [V] esistenza e parametri |
| Parametri di `GetOwnedGames` | `include_appinfo`, `include_played_free_games`, `include_free_sub`, `include_extended_appinfo`, `include_family_licenses`, `include_all_free_games`, `appids_filter`, `skip_unvetted_apps`, `language` | [V] |
| Giochi in condivisione familiare | Restituiti solo se richiesto e contrassegnati come tali | [V] descrizione del parametro |
| Campi restituiti | Identificativo dell'applicazione, nome, tempo di gioco totale e recente, ultimo utilizzo | [NV] |
| Visibilità | La libreria è leggibile solo se l'utente ha reso pubblica la voce «Dettagli dei giochi» nelle impostazioni di privacy; esiste un'opzione separata per nascondere il tempo di gioco. Dal 2018 l'impostazione predefinita non è pubblica | [NV] |
| Giochi recenti | `IPlayerService/GetRecentlyPlayedGames` | [V] esistenza |
| Dati del profilo | `ISteamUser/GetPlayerSummaries` (versione 2, fino a 100 identificativi), `ResolveVanityURL` | [V] esistenza |
| Lista amici | `ISteamUser/GetFriendList` | [V] esistenza; non usata (§15.6) |
| Achievement | `ISteamUserStats/GetPlayerAchievements`: una chiamata per coppia utente–gioco | [V] esistenza e parametri |
| Elenco delle applicazioni | `IStoreService/GetAppList`, con chiave, paginato, filtrabile per data di modifica. Nel mirror consultato l'interfaccia `ISteamApps` non espone un metodo di elenco | [V] sul mirror |
| Wishlist | `IWishlistService/GetWishlist` | [V] esistenza; condizioni di visibilità [NV] |
| Limite di chiamate | 100.000 al giorno per chiave | [NV] |
| Condizioni d'uso | Licenza revocabile da Valve; dati forniti senza garanzie; obbligo di informativa privacy; chiave riservata | [NV] |
| Accesso delegato dall'utente | Non disponibile a siti terzi | [NV] |

### Conseguenze di progetto **[P]**

1. **Il collegamento non basta.** Dopo il collegamento serve una lettura di prova; se la libreria non è leggibile, l'utente riceve una guida passo passo e l'alternativa manuale. Questo passaggio è il punto più fragile dell'attivazione e va misurato (§21).
2. **Trasparenza.** Rendere pubblici i dettagli dei giochi su Steam li espone a chiunque, non solo a NEXUS: va detto chiaramente. L'utente può ripristinare la privacy dopo l'import, rinunciando alla sincronizzazione.
3. **Sincronizzazione parsimoniosa.** Una chiamata restituisce l'intera libreria. Sincronizzazione su richiesta sempre disponibile; sincronizzazione automatica solo per utenti attivi di recente e non più di una volta al giorno, avviata quando l'utente torna e i dati sono vecchi. Con il limite indicato, il tetto teorico è nell'ordine di centomila sincronizzazioni al giorno, da cui vanno sottratte tutte le altre chiamate: sincronizzare ogni giorno tutti gli utenti collegati non è una strategia che regge la crescita.
4. **Achievement rimandati.** Una chiamata per gioco rende l'import di una libreria ampia incompatibile con la quota.
5. **Nessuna password o credenziale Steam** viene mai richiesta **[D]**.
6. **Unicità.** Un account Steam può essere collegato a un solo account NEXUS.
7. **Scollegamento.** L'utente sceglie se conservare i giochi importati come inserimenti manuali o eliminarli.
8. **Elementi non riconosciuti** (software, strumenti, titoli assenti dal catalogo) sono mostrati e gestibili, non scartati in silenzio.

## 13.2 Catalogo: IGDB come fonte principale **[P]**

| Aspetto | Informazione | Stato |
|---|---|---|
| Accesso | API versione 4, credenziali Twitch (identificativo del client e token applicativo), linguaggio di interrogazione proprio, risposte JSON o Protocol Buffers | [V] su librerie client pubbliche |
| Limiti | 4 richieste al secondo, fino a 500 risultati per richiesta | [NV] |
| Uso commerciale | Gratuito per uso non commerciale; per uso commerciale è richiesto un accordo di partnership | [NV] |
| Attribuzione | Richiesta nelle interfacce rivolte agli utenti | [NV] |
| Copia locale | Conservazione locale dei dati ammessa e incoraggiata | [NV] |
| Aggiornamenti | Notifiche di creazione, modifica e cancellazione tramite webhook | [NV] |
| Identificativi esterni | Associazioni verso gli identificativi di Steam e di altri store | [NV] |
| Tipologie e relazioni | Tipo di gioco e legami con gioco principale e versioni | [NV] |
| Multiplayer | Modalità cooperative e numero di giocatori per piattaforma; **nessun campo per il cross-play** | [NV] |
| Durata | Dati sui tempi di completamento | [NV] |
| Proprietà | Servizio di Twitch (Amazon) | [NV] |

Conseguenze di progetto **[P]**:

- **Replica locale del catalogo:** ricerca e schede usano dati propri, senza chiamare il provider a ogni richiesta. Aggiornamento incrementale.
- **Nessuna dipendenza strutturale:** gli identificativi NEXUS sono indipendenti; il provider è una delle righe di `ExternalGameRef`. Cambiare fonte deve essere possibile.
- **Accordo commerciale prima di monetizzare** e, per prudenza, prima dell'apertura pubblica.
- **Immagini:** uso delle copertine secondo le regole del provider, da verificare (collegamento diretto o copia). **[Q]** (Q-10)
- **Durata dei giochi:** se disponibile e affidabile, abilita il filtro per tempo nel Backlog Picker. Fino a verifica, il filtro è **[H]**.

### Fonti alternative e complementari **[NV]**

| Fonte | Possibile uso | Limiti da verificare |
|---|---|---|
| RAWG | Alternativa per i metadati | Condizioni commerciali e continuità del servizio |
| MobyGames | Dati storici e crediti | Accesso a pagamento per uso esteso |
| Giant Bomb | Metadati editoriali | Condizioni per uso commerciale e futuro del servizio |
| Wikidata | Incrocio degli identificativi tra fonti; licenza di pubblico dominio | Copertura e qualità variabili |
| Dati dello store Steam | Dettagli dei giochi Steam | Interfacce non documentate ufficialmente: da non usare come base |
| PCGamingWiki | Dati tecnici e multiplayer su PC | Licenza che può limitare l'uso commerciale |
| OpenCritic | Voti della critica | Condizioni di accesso |
| IsThereAnyDeal | Prezzi e offerte, utile per la wishlist | Condizioni di accesso e di uso commerciale |

Confronto completo e scelta definitiva: **[Q]** (Q-09), da chiudere in Fase 0 con lo spike sul catalogo.

## 13.3 Mappatura degli identificativi **[P]**

Strategia per ricondurre un elemento esterno a un gioco NEXUS:

1. corrispondenza esatta tramite gli identificativi esterni forniti dal provider del catalogo;
2. in mancanza, corrispondenza per titolo normalizzato e anno, accettata in automatico solo sopra una soglia di affidabilità;
3. altrimenti l'elemento resta in `UnmatchedItem` e viene proposto all'utente o a una revisione manuale;
4. ogni mappatura registra origine, affidabilità e data.

Giochi omonimi si distinguono per anno e piattaforme; edizioni, remake e DLC per tipo e relazioni (§12.6).

## 13.4 Altre piattaforme

| Piattaforma | Sincronizzazione della libreria da parte di un sito terzo | Stato |
|---|---|---|
| PlayStation | Nessuna API pubblica ufficiale per librerie e trofei | [NV] |
| Xbox | Servizi riservati ai programmi per sviluppatori e ai propri titoli | [NV] |
| Nintendo | Nessuna API pubblica | [NV] |
| Epic Games Store | Servizi per sviluppatori di giochi, non per la lettura delle librerie | [NV] |
| GOG | Nessuna API pubblica ufficiale per le librerie | [NV] |
| Store mobile | Nessun accesso di terzi agli acquisti dell'utente | [NV] |

Decisioni:

- finché non esiste un'integrazione ufficiale verificata, il percorso di riferimento è l'inserimento manuale **[D]**;
- NEXUS non usa API non ufficiali, estensioni che leggono le sessioni dell'utente o credenziali di terzi **[P]**: esporrebbe gli utenti alla violazione delle condizioni delle piattaforme e il progetto a blocchi improvvisi;
- **import da file [H]:** per ridurre la fatica dell'inserimento, la 1.0 prevede l'import di file esportati da altri tracker e da aggregatori desktop. I formati vanno verificati.

## 13.5 Dati di compatibilità multiplayer e cross-play

Non risulta una fonte strutturata, completa e affidabile sul cross-play **[NV]**. La compatibilità dipende da edizione, modalità, account e aggiornamenti **[D]**. Per questo:

- Game Night Lite considera solo giochi posseduti dai partecipanti **sulla stessa piattaforma** e con modalità multiplayer dichiarata nel catalogo;
- ogni candidato mostra il livello di affidabilità («stessa piattaforma», «non verificato»);
- la versione completa richiede una base dati dedicata, costruita con cura editoriale e conferme degli utenti: è un investimento da decidere a parte.

---

# 14. Requisiti funzionali e non funzionali

## 14.1 Requisiti funzionali

Rilascio: **A** = Alpha, **B** = Beta, **1.0** = versione pubblica, **F** = futuro.

**Identità e account**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-ID-01 | Registrazione e accesso con email e password, con verifica dell'email | A |
| FR-ID-02 | Reset della password, uscita, gestione delle sessioni | A |
| FR-ID-03 | Dichiarazione dell'età minima in registrazione | A |
| FR-ID-04 | Cancellazione dell'account in autonomia | A |
| FR-ID-05 | Esportazione dei propri dati in formato aperto | A |
| FR-ID-06 | Autenticazione a più fattori facoltativa | 1.0 |
| FR-ID-07 | Accesso tramite fornitori di identità esterni | F |

**Profilo e privacy**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-PR-01 | Username univoco | A |
| FR-PR-02 | Preferenze di piattaforme e generi | A |
| FR-PR-03 | Nome visualizzato, biografia, avatar predefinito | B |
| FR-PR-04 | Preset di visibilità e override per area | B |
| FR-PR-05 | Gioco nascosto singolarmente | B |
| FR-PR-06 | Profilo pubblico e indicizzazione su scelta esplicita | 1.0 |
| FR-PR-07 | Caricamento di un avatar personale | F |

**Catalogo**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-CA-01 | Ricerca per titolo tollerante agli errori, con filtri per piattaforma e anno | A |
| FR-CA-02 | Scheda gioco con metadati, piattaforme, giochi collegati e attribuzione della fonte | A |
| FR-CA-03 | Aggiornamento incrementale dal provider | A |
| FR-CA-04 | Segnalazione di gioco mancante o errato | B |
| FR-CA-05 | Pagine gioco pubbliche indicizzabili | 1.0 |

**Libreria**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-CO-01 | Aggiunta e rimozione manuale con piattaforma e tipo di accesso | A |
| FR-CO-02 | Più accessi per lo stesso gioco | A |
| FR-CO-03 | Stato di gioco, date facoltative, completamento totale | A |
| FR-CO-04 | Voto e nota privata | A |
| FR-CO-05 | Backlog con priorità | A |
| FR-CO-06 | Wishlist | A |
| FR-CO-07 | Filtri, ordinamento, ricerca, modifica multipla | A |
| FR-CO-08 | Triage rapido dei giochi non classificati | A |
| FR-CO-09 | Statistiche di base | A |
| FR-CO-10 | Messa da parte di un gioco | A |
| FR-CO-11 | Import da file di altri strumenti | 1.0 |
| FR-CO-12 | Diario e sessioni di gioco | F |

**Integrazione Steam**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-ST-01 | Collegamento dell'account Steam | A |
| FR-ST-02 | Import della libreria con avanzamento e riepilogo finale | A |
| FR-ST-03 | Rilevazione della libreria non leggibile, con guida e alternativa manuale | A |
| FR-ST-04 | Risincronizzazione manuale senza duplicati | A |
| FR-ST-05 | Elenco dei giochi non riconosciuti, mappatura manuale, esclusione | A |
| FR-ST-06 | Scollegamento con scelta tra conservare ed eliminare i dati importati | A |
| FR-ST-07 | Sincronizzazione pianificata per utenti attivi | B |
| FR-ST-08 | Proposte di aggiornamento dello stato dopo la sincronizzazione | B |
| FR-ST-09 | Import della wishlist Steam | F |
| FR-ST-10 | Import degli achievement | F |

**Discovery**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-DI-01 | Backlog Picker con filtri e motivazione della proposta | A |
| FR-DI-02 | Feedback sulla proposta: accetto, non ora, mai | A |
| FR-DI-03 | Suggerimenti di giochi non posseduti, con spiegazione | 1.0 |
| FR-DI-04 | Uso dei voti degli amici, nel rispetto della visibilità | 1.0 |
| FR-DI-05 | Raccolte tematiche curate | 1.0 |
| FR-DI-06 | Raccomandazioni collaborative o basate su modelli | F |

**Social**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-SO-01 | Invito tramite link e richiesta di amicizia | B |
| FR-SO-02 | Accettazione, rifiuto, rimozione, blocco | B |
| FR-SO-03 | Ricerca per username tra gli utenti che si sono resi trovabili | B |
| FR-SO-04 | Visualizzazione di profilo e libreria altrui secondo i permessi | B |
| FR-SO-05 | Confronto tra due librerie | B |
| FR-SO-06 | Feed delle attività | F |
| FR-SO-07 | Follow asimmetrico | F |

**Game Night**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-GN-01 | Creazione di una sessione e invito tramite link | B |
| FR-GN-02 | Calcolo dei candidati con livello di affidabilità | B |
| FR-GN-03 | Voto e scelta finale | B |
| FR-GN-04 | Gruppi ricorrenti | F |
| FR-GN-05 | Compatibilità tra piattaforme verificata | F |
| FR-GN-06 | Disponibilità oraria e pianificazione | F |

**Recensioni, moderazione, notifiche**

| ID | Requisito | Rilascio |
|---|---|---|
| FR-RE-01 | Segnalazione di utenti e profili; strumenti minimi di moderazione | B |
| FR-RE-02 | Recensione con testo, avviso spoiler e visibilità | 1.0 |
| FR-RE-03 | Like alle recensioni | 1.0 |
| FR-RE-04 | Segnalazione delle recensioni e decisione motivata comunicata all'autore | 1.0 |
| FR-RE-05 | Commenti | F |
| FR-NO-01 | Email transazionali | A |
| FR-NO-02 | Notifiche in-app | B |
| FR-NO-03 | Riepilogo via email su scelta esplicita | 1.0 |
| FR-NO-04 | Notifiche push | F |

## 14.2 Requisiti non funzionali

Valori proposti **[P]**, da confermare con misure. Dove non indicato, valgono per la 1.0.

| Categoria | Requisito misurabile |
|---|---|
| Prestazioni API | Letture della libreria (fino a 2.000 voci): 95° percentile sotto 300 ms. Ricerca nel catalogo: 95° percentile sotto 500 ms. Scritture: 95° percentile sotto 400 ms |
| Prestazioni frontend | Soglie «buono» dei Core Web Vitals su smartphone di fascia media: LCP entro 2,5 s, INP entro 200 ms, CLS entro 0,1 |
| Import | Libreria di 1.000 giochi visibile entro 60 s nel 95% dei casi, con avanzamento mostrato |
| Disponibilità | Alpha e Beta: nessun impegno formale. 1.0: 99,5% mensile |
| Ripristino | Alpha: perdita massima di dati 24 ore, ripristino entro 8 ore. 1.0: perdita massima 1 ora con ripristino a un istante preciso, ripristino entro 4 ore |
| Scalabilità | 1.0 dimensionata per 10.000 registrati e 1.000 attivi settimanali su un singolo nodo applicativo; crescita a 100.000 registrati senza riprogettazione, con le estrazioni di §11.4. Vincolo esterno: quota Steam |
| Resilienza | L'indisponibilità di un provider esterno non impedisce l'uso di libreria, picker e social. Ogni chiamata uscente ha timeout e ripetizione limitata |
| Sicurezza | OWASP ASVS livello 1 per Alpha, livello 2 per 1.0; nessuna vulnerabilità nota critica o alta al rilascio |
| Privacy | Ogni lettura di dati altrui attraversa la regola di visibilità; copertura completa della matrice dei permessi nei test |
| Accessibilità | WCAG 2.2 livello AA |
| Usabilità | Nei test con utenti, almeno 7 persone su 10 completano senza aiuto l'onboarding con Steam e ottengono la prima proposta del picker |
| Compatibilità | Ultime due versioni dei browser principali; Safari su iOS nelle ultime due versioni maggiori; larghezza minima 360 px |
| Internazionalizzazione | Interfaccia predisposta per più lingue dall'Alpha; italiano e inglese in 1.0; date, numeri e fusi orari secondo le impostazioni dell'utente; titoli del catalogo nella lingua disponibile con ripiego sull'inglese |
| Manutenibilità | Verifica automatica dei confini tra moduli a ogni build; contratti API versionati; nessuna dipendenza circolare tra moduli |
| Osservabilità | Identificativo di correlazione su ogni richiesta; metriche di frequenza, errori e durata per ogni interfaccia; cruscotto degli esiti delle sincronizzazioni |
| Portabilità | Tutto in container; nessuna dipendenza da servizi proprietari di un singolo fornitore cloud non sostituibili |

Lingua di lancio e gestione di prezzi e valute: **[Q]** (Q-08). I prezzi non sono trattati finché non esiste una funzione che li richieda.

## 14.3 Discovery: motore di ordinamento **[P]**

**Backlog Picker (Alpha).** Insieme di partenza: voci con accesso attivo, non completate, non messe da parte. Punteggio trasparente, somma di contributi:

- presenza nel backlog e priorità indicata;
- affinità con generi e temi dei giochi votati bene;
- stato: un gioco in pausa con poche ore mancanti vale più di uno mai avviato, se l'utente chiede «qualcosa da finire»;
- durata indicativa rispetto al tempo dichiarato, se il dato esiste;
- penalità per i «non ora» recenti; esclusione dei «mai»;
- una quota di varietà, per non riproporre sempre gli stessi titoli.

Ogni proposta mostra i due o tre contributi principali («è nel tuo backlog», «simile a un gioco a cui hai dato 9»).

**Suggerimenti oltre la libreria (1.0).** Somiglianza di contenuto con i giochi apprezzati, disponibilità sulle piattaforme dell'utente come vincolo, voti degli amici visibili come contributo, correzione del peso della popolarità. Mai presentare come certo un dato incerto **[D]**.

**Misura della qualità.** Quota di proposte accettate; quota di giochi accettati effettivamente avviati entro due settimane; varietà delle proposte; frequenza dei «mai». Confronto tra varianti solo quando il numero di utenti lo rende significativo.

**Evoluzione.** Raccomandazioni collaborative quando esistono abbastanza voti; modelli e interazione in linguaggio naturale solo dopo.

---

# 15. Sicurezza, privacy e protezione dei dati

Le indicazioni giuridiche di questa sezione sono valutazioni tecniche della revisione e **vanno validate da un consulente legale** prima dell'apertura al pubblico.

## 15.1 Ruoli e basi giuridiche **[P]**

- NEXUS è titolare del trattamento per i dati degli utenti; i fornitori di hosting, email e monitoraggio sono responsabili del trattamento, con accordi dedicati e, di preferenza, sede nell'Unione Europea.
- Base giuridica principale: esecuzione del servizio richiesto dall'utente. Consenso per ciò che è facoltativo: comunicazioni promozionali, riepiloghi via email, strumenti di analisi non strettamente necessari. Interesse legittimo per sicurezza e prevenzione degli abusi.
- I dati importati da Steam (identificativo, libreria, tempo di gioco) sono dati personali.
- Informativa privacy, condizioni d'uso e informativa sui cookie sono pubblicate prima di raccogliere dati di utenti reali: in forma essenziale per l'Alpha, complete per la 1.0.

## 15.2 Minimizzazione e dati trattati

Dati raccolti: email, username, dichiarazione di età minima (non la data di nascita), preferenze, libreria e attività correlate, relazioni di amicizia, contenuti pubblicati, identificativo dell'account di gioco collegato, dati tecnici di sicurezza.

Dati **non** raccolti nei primi rilasci: nome reale, indirizzo, dati di pagamento, lista degli amici di Steam, immagini caricate, posizione.

## 15.3 Privacy by default e modello di visibilità **[P]**

Il regolamento europeo richiede che, per impostazione predefinita, i dati personali non siano resi accessibili a un numero indefinito di persone senza un intervento dell'interessato. La v1 non indicava il valore predefinito della visibilità.

Livelli **[D]**: `PUBLIC`, `FRIENDS_ONLY`, `PRIVATE`.

La v1 ipotizzava impostazioni indipendenti per profilo, libreria, recensioni, attività, amici e tempo di gioco: sei aree per tre livelli producono centinaia di combinazioni, difficili da capire e da testare. Proposta:

| Elemento | Proposta |
|---|---|
| Preset | **Privato**, **Amici** (predefinito dalla Beta), **Pubblico** (solo dalla 1.0 e solo su scelta esplicita) |
| Override per area | Tre aree: profilo, libreria, dettagli di gioco (stato, voto, tempo di gioco). Un'area non può essere più visibile del profilo |
| Singolo gioco | Indicatore «nascosto» sulla voce di libreria: il gioco non compare a nessun altro, in nessun contesto |
| Contenuti per adulti | Esclusi da profili condivisi, confronti e sessioni, salvo scelta esplicita dell'utente |
| Recensioni | Visibilità scelta alla pubblicazione, non più ampia di quella consentita dal profilo |
| Trovabilità | Comparire nella ricerca utenti è una scelta separata, disattivata in partenza |
| Indicizzazione | I profili pubblici non sono indicizzabili dai motori di ricerca salvo scelta esplicita |
| Anteprima | L'utente può vedere il proprio profilo «come lo vede un amico» e «come lo vede chiunque» |

Applicazione sempre lato server **[D]**, tramite la regola unica di §10.8. Il blocco prevale su ogni altra impostazione e non rivela la propria esistenza a chi è bloccato.

## 15.4 Minori **[P]**

La v1 non trattava l'età degli utenti. L'età per il consenso digitale varia tra gli Stati membri, tra 13 e 16 anni; in Italia è 14 **[NV]**. Proposta: età minima 16 anni al lancio, che copre tutta l'Unione senza gestire il consenso dei genitori. **[Q]** (Q-07)

## 15.5 Diritti degli interessati

- **Accesso e portabilità:** esportazione completa in formato aperto, dall'Alpha.
- **Rettifica:** ogni dato curato è modificabile dall'utente.
- **Cancellazione:** in autonomia, propagata a tutti i contesti tramite `PlayerDeletionRequested`, con verifica di completamento e rimozione dai backup secondo la politica di conservazione. Le recensioni pubblicate vengono eliminate o rese anonime secondo la scelta dell'utente.
- **Conservazione:** tempi definiti per account inattivi, istantanee di importazione, log e segnalazioni. **[Q]** (Q-13)

## 15.6 Dati di terzi

- Non si importa la lista degli amici di Steam: riguarda persone che non hanno scelto NEXUS.
- Trovare amici già iscritti è possibile solo tra utenti che si sono resi trovabili.
- Partecipanti a una sessione senza account: **[Q]** (Q-11). Proposta: in Beta è richiesto un account con registrazione breve dal link di invito; la partecipazione come ospite va valutata dopo un'analisi dedicata, perché comporta il trattamento di dati di non iscritti.

## 15.7 Contenuti degli utenti e moderazione

Con l'ospitalità di contenuti pubblici NEXUS diventa un servizio di hosting ai sensi del Digital Services Act. Obblighi attesi, da confermare **[NV]**: punto di contatto, condizioni d'uso chiare sulle regole di moderazione, meccanismo di segnalazione dei contenuti illegali, motivazione delle decisioni comunicata all'autore. Le imprese piccole e micro sono esentate da una parte degli obblighi ulteriori previsti per le piattaforme.

Misure:

- segnalazione e blocco dalla Beta; recensioni pubbliche solo quando gli strumenti di moderazione esistono (1.0);
- limiti di frequenza su pubblicazioni, richieste di amicizia e inviti;
- una sola recensione per utente e gioco; segnali contro le recensioni coordinate;
- nessun upload di immagini nei primi rilasci: elimina un'intera classe di rischi (contenuti illeciti, file malevoli). Quando verrà introdotto: controllo di tipo e dimensione, rielaborazione dell'immagine, analisi dei contenuti.

## 15.8 Sicurezza applicativa

Riferimenti: OWASP ASVS e OWASP API Security Top 10 **[D]**.

| Area | Misure |
|---|---|
| Autenticazione | Delegata all'identity provider; politica delle password secondo le raccomandazioni correnti; protezione dai tentativi ripetuti; più fattori facoltativi in 1.0 |
| Autorizzazione a livello di oggetto | Ogni accesso a una risorsa verifica proprietà o regola di visibilità; identificativi non prevedibili; test sistematici sugli accessi incrociati |
| Collegamento Steam | Verifica lato server dell'asserzione presso Steam; controllo dell'indirizzo di ritorno; legame con la sessione che ha avviato il collegamento; protezione dal riuso; unicità dell'account collegato |
| Segreti | Chiavi dei provider solo in `nexus-integrations`, in un gestore di segreti; mai nel codice, nei log o nel client; rotazione prevista |
| Abuso e scraping | Limiti di frequenza per utente e per indirizzo; ricerca utenti limitata; pagine pubbliche con cache e limiti |
| Protezione del browser | Politica di sicurezza dei contenuti restrittiva; protezione dalle richieste contraffatte dove si usano cookie; codifica dell'output |
| Dati | Cifratura in transito ovunque; cifratura dei dischi e dei backup; accesso al database per ruoli separati per schema |
| Log | Nessun dato personale non necessario, nessun token o segreto; conservazione limitata |
| Catena di fornitura | Analisi delle dipendenze e delle immagini a ogni build; aggiornamenti regolari |
| Tra servizi | Credenziali di servizio; interfacce interne non raggiungibili dall'esterno |
| Risposta agli incidenti | Procedura per le violazioni di dati con i tempi di notifica previsti dal regolamento |

## 15.9 Valutazioni d'impatto

Una valutazione d'impatto sulla protezione dei dati non appare obbligatoria per i primi rilasci, ma va riconsiderata **[Q]** (Q-14) prima di: profili pubblici su larga scala, raccomandazioni basate sul comportamento di altri utenti, funzioni AI che inviano dati a fornitori esterni, eventuale uso di dati aggregati a fini commerciali.

---

# 16. UX/UI e principali flussi utente

## 16.1 Principi

- La priorità è gestire senza fatica una libreria ampia **[D]**: elenchi densi, caricamento progressivo, modifica multipla, scorciatoie da tastiera su desktop.
- Direzione visiva moderna e legata al gaming, ma leggibile e accessibile; nessuna dipendenza da elementi decorativi **[D]**.
- Ogni schermata principale porta a una decisione o a un'azione, non a un archivio.
- Provenienza e affidabilità dei dati sempre visibili (importato, manuale, non verificato).
- Loghi e marchi delle piattaforme usati solo secondo le rispettive linee guida; in mancanza, etichette testuali **[P]**.

## 16.2 Architettura informativa **[P]**

| Area | Contenuto | Rilascio |
|---|---|---|
| **Oggi** (home) | Proposta del picker, giochi in corso, giochi da classificare, sessioni aperte | A |
| **Libreria** | Elenco con filtri, wishlist, statistiche, triage | A |
| **Insieme** | Amici, inviti, confronto, sessioni Game Night | B |
| **Scopri** | Suggerimenti oltre la libreria, raccolte | 1.0 |
| **Profilo** | Profilo proprio e altrui, recensioni | B, 1.0 |
| **Impostazioni** | Account, privacy, integrazioni, dati (export, cancellazione), notifiche | A |
| **Scheda gioco** | Raggiungibile da ogni area: metadati, azioni sulla libreria, amici che lo possiedono, recensioni | A, poi estesa |

Navigazione: barra inferiore con quattro o cinque voci su smartphone; barra laterale su desktop; ricerca nel catalogo sempre raggiungibile.

Rispetto alla v1: «Home / Dashboard» diventa «Oggi» e ha uno scopo preciso; «Social / Friends» diventa «Insieme»; «Reviews» non è un'area di primo livello; «Integrations / Steam» sta nelle impostazioni e nell'onboarding.

## 16.3 Onboarding e momento di attivazione

**Momento di attivazione [H]:** l'utente riceve la prima proposta del picker su una libreria con almeno venti giochi classificati, nella prima sessione.

Percorso con Steam:

1. registrazione, età, username;
2. scelta: collega Steam oppure aggiungi a mano;
3. collegamento e lettura di prova;
4. se la libreria non è leggibile: guida illustrata alle impostazioni di Steam, pulsante «riprova», alternativa manuale sempre visibile;
5. import con avanzamento e riepilogo: giochi importati, non riconosciuti, mai avviati;
6. triage breve: «classifica i tuoi venti giochi più giocati»;
7. prima proposta del picker.

Percorso senza Steam: griglia di giochi popolari per le piattaforme indicate, con selezione rapida di quelli giocati e posseduti; ricerca per aggiungerne altri; poi triage e picker.

```mermaid
sequenceDiagram
  actor U as Utente
  participant W as Applicazione web
  participant C as nexus-core
  participant I as nexus-integrations
  participant S as Steam
  U->>W: Collega Steam
  W->>I: Avvio del collegamento
  I-->>U: Reindirizzamento a Steam
  U->>S: Accesso e conferma
  S-->>I: Ritorno con asserzione di identità
  I->>S: Verifica dell'asserzione
  I->>S: Lettura di prova della libreria
  alt Libreria leggibile
    I->>C: Account collegato
    W->>I: Richiesta di import
    I->>S: Lettura della libreria
    I->>C: Risoluzione degli identificativi presso il Catalogo
    I->>C: Istantanea normalizzata alla Libreria
    C->>C: Fusione con i dati esistenti
    C-->>I: Conferma di applicazione
    I-->>W: Avanzamento e riepilogo
    W-->>U: Libreria importata e triage
  else Libreria non leggibile
    I->>C: Account collegato, non leggibile
    W-->>U: Guida alle impostazioni e alternativa manuale
  end
```

## 16.4 Flussi principali

| Flusso | Descrizione | Rilascio |
|---|---|---|
| J1 Onboarding con Steam | Come sopra | A |
| J2 Onboarding manuale | Come sopra | A |
| J3 Triage | Una scheda alla volta o selezione multipla: «mai giocato», «in corso», «in pausa», «finito», «abbandonato», «metti da parte»; aggiunta al backlog con un gesto; interrompibile e riprendibile | A |
| J4 Cosa gioco? | Filtri facoltativi, una proposta con motivazione, risposte «gioco questo», «non ora», «mai»; l'accettazione porta lo stato a «in corso» | A |
| J5 Aggiornamento dopo la sincronizzazione | «Hai giocato a tre giochi dall'ultima volta: aggiorno gli stati?» con conferma voce per voce | B |
| J6 Invito e confronto | Link di invito, accettazione, confronto delle librerie con le sole voci visibili | B |
| J7 Game Night Lite | Crea sessione, condividi link, i partecipanti entrano, elenco dei candidati con affidabilità, voto, scelta, promemoria | B |
| J8 Privacy | Scelta del preset in onboarding dalla Beta, anteprima «come mi vedono», nascondi un gioco | B |
| J9 Recensione | Scrittura con avviso spoiler e visibilità, modifica, eliminazione | 1.0 |
| J10 Dati | Esportazione, scollegamento di Steam, cancellazione dell'account con conferma | A |

## 16.5 Stati vuoti, errori e avanzamento

- **Stati vuoti utili:** libreria vuota con le due strade di ingresso; area Insieme vuota con invito e spiegazione del beneficio; picker senza candidati con suggerimento di allargare i filtri.
- **Errori dei provider:** messaggio chiaro, nessuna perdita di dati, possibilità di riprovare; il resto dell'applicazione continua a funzionare.
- **Import e sincronizzazione:** avanzamento visibile, navigazione libera durante l'operazione, riepilogo finale con ciò che non è stato importato **[D]**.

## 16.6 Accessibilità e usabilità: punti critici

- Lo stato di un gioco non deve essere comunicato solo dal colore.
- Contrasto adeguato anche nel tema scuro, tipico delle interfacce gaming.
- Gesti del triage sempre affiancati da pulsanti e tastiera.
- Griglie di copertine con testo alternativo e modalità elenco.
- Rispetto della preferenza di movimento ridotto.
- Area di tocco adeguata nella barra inferiore.
- Rischio di usabilità principale: il passaggio delle impostazioni di privacy di Steam, che avviene fuori da NEXUS.

## 16.7 Design system

Design token (colore, tipografia, spaziatura, raggio, elevazione), componenti di base accessibili, componenti di dominio (scheda gioco, riga di libreria, selettore di stato, indicatore di provenienza, indicatore di affidabilità). Costruzione interna o adozione di una libreria: **[Q]** (Q-15).

---

# 17. Strategia Web-first ed espansione mobile

## 17.1 Web

Applicazione web responsive **[D]**, progettata a partire dallo smartphone per i flussi che avvengono lontano dalla scrivania (picker, voto in una sessione, aggiornamento di stato), e ottimizzata su desktop per la gestione della libreria.

PWA dall'Alpha **[P]**: installabile, con cache della shell. Le funzioni non dipendono dalla PWA.

Nota sulle notifiche: sui dispositivi Apple le notifiche web sono disponibili solo per le applicazioni web aggiunte alla schermata Home **[NV]**. I promemoria di Game Night non possono quindi dipendere dalle notifiche push web; email e link condivisi in chat sono il canale di riferimento.

## 17.2 Vincoli per non rendere costosa l'app futura **[D]**

- API indipendenti dal client, versionate, documentate con contratto.
- Nessuna logica di dominio nel frontend.
- Autenticazione con un flusso standard utilizzabile anche da un'app.
- Collegamenti diretti alle risorse (sessione, profilo, gioco) con indirizzi stabili.

## 17.3 Opzioni per l'app

| Opzione | Riuso del codice web | Esperienza | Costo | Quando |
|---|---|---|---|---|
| PWA | Totale | Buona; limiti su notifiche e presenza negli store | Minimo | Subito |
| Applicazione Angular incapsulata con Capacitor | Molto alto | Vicina al nativo per interfacce a schede ed elenchi; accesso a notifiche e collegamenti diretti | Basso | Primo passo verso gli store |
| Flutter | Nessuno (nuovo linguaggio) | Ottima e uniforme | Alto: secondo codice da mantenere | Solo se servono prestazioni o interazioni che l'opzione precedente non regge |
| React Native | Nessuno (altro framework) | Ottima | Alto, e fuori dalle competenze assunte | Sconsigliata per questo team |
| Nativo iOS e Android | Nessuno | Massima | Molto alto: due codici | Solo con team dedicati |

La v1 non considerava l'incapsulamento dell'applicazione Angular, che per un team Angular è la strada con il miglior rapporto tra costo e risultato.

**Percorso raccomandato [P]:** PWA; misura dell'uso da smartphone; se servono store e notifiche, applicazione incapsulata; un secondo codice solo davanti a limiti dimostrati. La decisione va presa con i dati della 1.0.

---

# 18. Strategia di testing e qualità

## 18.1 Livelli

| Livello | Oggetto | Strumenti indicativi |
|---|---|---|
| Unitari | Regole di dominio: fusione, visibilità, punteggio del picker, calcolo dei candidati | JUnit; test del frontend |
| Di modulo | Ogni modulo del core in isolamento, con i propri eventi | Supporto di Spring Modulith |
| Di integrazione | Persistenza e identity provider reali in container | Testcontainers |
| Di contratto | Interfaccia tra `nexus-core` e `nexus-integrations`; contratto pubblico verso il frontend | Contratti guidati dal consumatore; validazione OpenAPI |
| Verso i provider | Connettori contro risposte registrate di Steam e del catalogo; verifica periodica contro i servizi reali | Server simulati |
| End-to-end | Pochi flussi critici | Playwright |
| Sicurezza | Analisi statica, dipendenze, segreti; scansione dinamica prima della 1.0; verifica esterna **[Q]** (Q-19) | Strumenti di pipeline |
| Accessibilità | Controlli automatici a ogni build, verifica manuale prima della 1.0 | axe |
| Prestazioni | Verifica dei requisiti di §14.2 prima della 1.0 | k6 o Gatling |
| Migrazioni | Ogni migrazione provata su una copia realistica dei dati | Flyway |

Dalla v1 restano tutti i tipi di test elencati **[D]**; i test di contratto tra microservizi si riducono oggi a un solo confine e crescono con le estrazioni.

## 18.2 Test che non possono mancare **[P]**

1. **Matrice della visibilità:** per ogni combinazione di relazione tra osservatore e proprietario (sé stesso, amico, estraneo, bloccato, non autenticato), preset, area e voce nascosta, il risultato atteso è dichiarato in tabella e verificato su ogni interfaccia che espone dati altrui.
2. **Idempotenza dell'import:** due esecuzioni consecutive producono lo stesso stato.
3. **Fusione:** nessuna sincronizzazione modifica un campo curato dall'utente.
4. **Istantanea vuota:** un profilo divenuto non pubblico non cancella nulla.
5. **Cancellazione:** dopo la cancellazione di un account non resta alcun dato personale in nessun contesto.
6. **Guasto dei provider:** con Steam e catalogo non raggiungibili, libreria e picker funzionano.

## 18.3 Flussi critici e criteri di accettazione

| # | Flusso | Criterio di accettazione | Rilascio |
|---|---|---|---|
| 1 | Registrazione | Un utente con email verificata ed età dichiarata accede; sotto l'età minima la registrazione è rifiutata | A |
| 2 | Ricerca e aggiunta manuale | Cercando un titolo con un errore di battitura il gioco compare tra i primi risultati; aggiunto con piattaforma e accesso, compare in libreria una sola volta | A |
| 3 | Collegamento Steam, libreria leggibile | Dopo il collegamento l'import parte e termina con un riepilogo che riporta giochi importati e non riconosciuti | A |
| 4 | Collegamento Steam, libreria non leggibile | L'utente vede la guida e può riprovare o proseguire a mano; nessun errore generico | A |
| 5 | Sincronizzazione ripetuta | La seconda sincronizzazione non crea duplicati e aggiorna solo tempo di gioco e accessi | A |
| 6 | Modifica dopo l'import | Stato e voto impostati dall'utente restano invariati dopo una nuova sincronizzazione | A |
| 7 | Picker | La proposta rispetta i filtri, esclude i giochi «mai» e messi da parte, e mostra almeno un motivo | A |
| 8 | Esportazione e cancellazione | L'esportazione contiene tutti i dati dell'utente; dopo la cancellazione l'account non è più accessibile e i dati risultano rimossi in ogni contesto | A |
| 9 | Amicizia | Richiesta, accettazione e rimozione hanno effetto immediato sulla visibilità | B |
| 10 | Accesso a profilo e libreria | Per ogni riga della matrice di visibilità il risultato corrisponde all'atteso; i giochi nascosti non compaiono mai | B |
| 11 | Confronto | Il confronto mostra solo giochi che entrambi possono vedere; un utente bloccato non può avviarlo | B |
| 12 | Game Night Lite | I candidati sono giochi multiplayer posseduti dai partecipanti sulla stessa piattaforma; ogni candidato mostra il livello di affidabilità; il voto produce una scelta | B |
| 13 | Recensione | Pubblicazione, modifica ed eliminazione rispettano la visibilità; l'avviso spoiler nasconde il testo | 1.0 |
| 14 | Segnalazione | Una segnalazione arriva alla moderazione; la decisione è registrata con motivazione e comunicata | 1.0 |
| 15 | Suggerimenti | I suggerimenti escludono giochi posseduti, giocati o rifiutati e rispettano le piattaforme dell'utente | 1.0 |

## 18.4 Definizione di «fatto»

Una funzione è completa quando: i test del livello pertinente passano; i confini tra moduli sono verificati; il contratto è aggiornato; i criteri di accessibilità automatici passano; log e metriche sono presenti; l'eventuale impatto sulla visibilità è coperto dalla matrice.

---

# 19. Infrastruttura, deployment e DevOps

## 19.1 Ambienti

| Ambiente | Scopo | Note |
|---|---|---|
| Locale | Sviluppo | Tutto in container; provider esterni simulati |
| Staging | Verifica prima del rilascio | Stessa configurazione della produzione, dati sintetici |
| Produzione | Utenti reali | Regione nell'Unione Europea |

## 19.2 Topologia iniziale **[P]**

Un nodo applicativo (o una piattaforma gestita per container) con reverse proxy, `nexus-core`, `nexus-integrations` e identity provider; PostgreSQL come servizio gestito con backup e ripristino a un istante preciso; servizio esterno per l'invio delle email; rete di distribuzione per i file statici. Fornitore e forma del servizio: **[Q]** (Q-17).

Con questa topologia la disponibilità dipende da un solo nodo: è accettabile per Alpha e Beta. Per la 1.0 si valutano due istanze del core dietro il proxy, che richiedono una cache condivisa per sessioni e limiti di frequenza.

## 19.3 Integrazione e rilascio continui

- Repository unico con applicazione web, core, integrazioni e contratti **[P]**.
- A ogni modifica: compilazione, test, verifica dei confini tra moduli, test di contratto, analisi di dipendenze e segreti, creazione delle immagini.
- Rilascio automatico in staging; rilascio in produzione con approvazione.
- Migrazioni del database compatibili con la versione precedente del codice (prima si estende, poi si rimuove), così da rilasciare senza interruzioni.
- Funzioni attivabili per configurazione, per rilasciare gradualmente.
- Configurazione esterna al codice e distinta per ambiente; segreti in un gestore dedicato.
- Infrastruttura descritta come codice, anche in forma minima.

## 19.4 Osservabilità e operatività

- Log strutturati con identificativo di correlazione, senza dati personali non necessari.
- Metriche per interfaccia e per sincronizzazione: esiti, durate, consumo delle quote dei provider.
- Tracce tra core e integrazioni dal primo giorno, con OpenTelemetry.
- Avvisi su: tasso di errori, tempi di risposta, fallimenti delle sincronizzazioni, quota Steam oltre una soglia, spazio e connessioni del database, scadenza dei certificati.
- Raccolta degli errori del frontend.
- Destinazione di log, metriche e tracce (servizio gestito o stack proprio): **[Q]** (Q-16).

## 19.5 Quando introdurre l'orchestrazione

Kubernetes, o un servizio gestito equivalente, è giustificato quando si verifica almeno una condizione: quattro o cinque servizi con rilasci indipendenti; necessità di scalare automaticamente; più persone che rilasciano in parallelo; requisiti di disponibilità che un nodo singolo non soddisfa. Prima di allora il costo di gestione supera il beneficio.

## 19.6 Backup e ripristino

Backup automatici del database con ripristino a un istante preciso; prova di ripristino periodica; configurazione dell'identity provider esportata e versionata; segreti conservati separatamente; procedura scritta per il ripristino completo.

## 19.7 Voci di costo

| Voce | Alpha e Beta | Crescita |
|---|---|---|
| Calcolo | Un nodo di taglia media | Cresce a gradini con le estrazioni |
| Database | Istanza gestita di taglia piccola | Dimensione del catalogo e delle librerie |
| Email | Volume minimo | Riepiloghi periodici |
| Catalogo | Gratuito in fase non commerciale **[NV]** | Dipende dall'accordo commerciale |
| Osservabilità | Piani gratuiti o stack proprio | Volume dei log |
| Dominio, certificati, distribuzione | Trascurabile | Traffico delle pagine pubbliche |
| Moderazione e supporto | Tempo del team | Cresce con i contenuti pubblici: è il costo meno prevedibile |
| AI (futuro) | Assente | Costo per richiesta: da riservare a funzioni a pagamento o con limiti d'uso |

Ordine di grandezza atteso fino alla Beta: alcune decine di euro al mese, stima della revisione da verificare con i listini del fornitore scelto.

---

# 20. Strategie di monetizzazione

## 20.1 Principi

- Prima fase gratuita **[D]**.
- Nessuna monetizzazione prima di aver dimostrato retention **[D]**.
- Nessun vantaggio competitivo acquistabile, nessuna pubblicità invasiva **[D]**.
- Mai a pagamento: tracciamento di base, esportazione, cancellazione, impostazioni di privacy **[P]**.
- Nessuna vendita di dati personali **[P]**.

## 20.2 Vincoli preliminari **[P]**

Qualsiasi ricavo rende il progetto commerciale. Prima servono: accordo commerciale con il provider del catalogo; verifica che le condizioni d'uso di Steam non limitino l'uso previsto; definizione del soggetto giuridico titolare (Q-20).

## 20.3 Ipotesi, in ordine di priorità **[H]**

| Ipotesi | Descrizione | Punti a favore | Punti critici |
|---|---|---|---|
| **1. Piano sostenitore o Premium** | Statistiche avanzate, riepiloghi estesi, sincronizzazione più frequente, personalizzazione del profilo, storico e gruppi più ampi in Game Night, funzioni AI future | Coerente con il prodotto; nessun conflitto con la privacy | Nei prodotti consumer gratuiti la quota di paganti è di norma di pochi punti percentuali: richiede costi molto bassi o grandi numeri |
| **2. Affiliazione su wishlist e suggerimenti** | Link agli store con commissione, sempre dichiarati | Coerente con Discovery; l'utente ne trae un beneficio (prezzi) | Steam non ha un programma di affiliazione **[NV]**; serve una fonte di prezzi; rischio di compromettere la neutralità dei suggerimenti: l'ordinamento non deve dipendere dalla commissione |
| **3. Contenuti sponsorizzati identificati** | Raccolte o eventi con editori | Ricavi senza barriere per gli utenti | Richiede scala; obblighi di trasparenza sulla pubblicità |
| **4. Servizi per editori e sviluppatori** | Analisi aggregate e anonime | Potenziale elevato | Richiede grandi numeri; rischio per la fiducia; possibili limiti dalle condizioni dei provider; valutazione d'impatto necessaria |

Scartate: pubblicità display generica, meccaniche a pagamento che alterano il gioco, vendita di dati.

Prima ipotesi da testare: **[Q]** (Q-18). Raccomandazione: la 1, con un sondaggio sulla disponibilità a pagare durante la Beta.

## 20.4 Sostenibilità

L'architettura proposta tiene bassi i costi fissi: è la condizione perché un piano a pagamento con pochi abbonati possa coprire le spese. I costi che crescono più in fretta dei ricavi sono moderazione e supporto: un motivo in più per introdurre i contenuti pubblici con gradualità.

---

# 21. KPI e metriche di successo

Le soglie sono obiettivi iniziali **[P]**, non riferimenti di mercato.

## 21.1 Metrica guida

**Utenti che decidono, per settimana [P]:** numero di utenti che in una settimana compiono almeno una decisione di gioco con NEXUS, cioè accettano una proposta del picker, concludono una sessione Game Night con un gioco scelto oppure, dalla 1.0, aggiungono alla wishlist un gioco suggerito.

Misura il beneficio promesso e non il tempo trascorso nell'applicazione, come richiesto dalla v1.

## 21.2 Imbuto di attivazione

| Passo | Metrica |
|---|---|
| Registrazione | Registrazioni completate su visite alla pagina di ingresso |
| Collegamento | Utenti che tentano il collegamento Steam |
| Leggibilità | Collegamenti con libreria leggibile al primo tentativo; recuperati dopo la guida |
| Import | Import completati; quota di giochi riconosciuti |
| Triage | Utenti con almeno venti giochi classificati nella prima sessione |
| **Attivazione** | Utenti che ricevono e valutano la prima proposta del picker |

## 21.3 Retention, social e qualità

| Area | Metriche |
|---|---|
| Retention | Ritorno a 1, 7 e 30 giorni; ritorno settimanale a quattro e otto settimane; utenti attivi settimanali |
| Libreria | Giochi per libreria; quota classificata; aggiornamenti di stato per utente attivo |
| Picker | Proposte accettate; giochi accettati e poi avviati; frequenza d'uso |
| Social | Inviti inviati e accettati; utenti con almeno un amico; confronti avviati |
| Game Night | Sessioni create; partecipanti per sessione; sessioni concluse con una scelta; nuovi utenti arrivati da una sessione; organizzatori che ripetono |
| Contenuti (1.0) | Utenti che pubblicano una recensione; segnalazioni per contenuto; tempi di moderazione |
| Qualità | Esito delle sincronizzazioni; errori; tempi di risposta; richieste di supporto |
| Fiducia | Esportazioni; cancellazioni e motivi dichiarati |

## 21.4 Criteri di uscita dai rilasci **[P]**

| Rilascio | Criterio | Soglia iniziale |
|---|---|---|
| Alpha | Attivazione tra gli utenti con Steam leggibile | Almeno il 50% |
| Alpha | Utenti attivati che usano di nuovo il picker entro quattro settimane | Almeno il 30% |
| Alpha | Giochi importati riconosciuti | Almeno il 90% |
| Alpha | Difetti che causano perdita di dati | Nessuno |
| Beta | Utenti che invitano almeno una persona | Almeno il 25% |
| Beta | Sessioni Game Night concluse con una scelta | Almeno il 50% delle sessioni con due o più partecipanti |
| Beta | Organizzatori che creano una seconda sessione entro quattro settimane | Almeno il 30% |
| Beta | Accessi non autorizzati a dati altrui | Nessuno |
| 1.0 | Ritorno settimanale a otto settimane | Almeno il 20% |
| 1.0 | Requisiti non funzionali di §14.2 | Rispettati |

Se una soglia non è raggiunta, si indaga la causa con interviste prima di proseguire; non si passa al rilascio successivo per inerzia.

---

# 22. Rischi, dipendenze e questioni aperte

## 22.1 Registro dei rischi

Probabilità e impatto: A alta, M media, B bassa. Sono valutazioni della revisione.

| ID | Rischio | P | I | Mitigazione | Responsabile | Quando |
|---|---|---|---|---|---|---|
| R-01 | Domanda assente per i problemi primari | M | A | Fase 0 con criteri di uscita; disponibilità a cambiare posizionamento | Prodotto | Fase 0 |
| R-02 | Differenziazione insufficiente rispetto ai tracker | A | A | Posizionamento sulla decisione; nessun investimento su funzioni commodity oltre il necessario | Prodotto | Continuo |
| R-03 | Molti profili Steam non leggibili | A | A | Lettura di prova, guida, alternativa manuale; misura in Fase 0 | Prodotto, Integrazioni | Fase 0, Alpha |
| R-04 | Modifica o revoca delle condizioni o delle API Steam | M | A | Strato di integrazione isolato; libreria utilizzabile senza Steam; nessuna funzione essenziale dipende dalla sola sincronizzazione | Architettura | Continuo |
| R-05 | Quota Steam insufficiente con la crescita | M | M | Sincronizzazione su richiesta e solo per utenti attivi; monitoraggio del consumo | Integrazioni | Beta |
| R-06 | Accordo commerciale IGDB non ottenuto o oneroso | M | A | Verifica in Fase 0; modello indipendente dal provider; alternative valutate | Prodotto, Legale | Fase 0 |
| R-07 | Mappatura incompleta tra Steam e catalogo | M | M | Spike in Fase 0; elementi non riconosciuti gestiti; correzioni manuali | Catalogo | Fase 0, Alpha |
| R-08 | Diritti su copertine e metadati | M | M | Uso secondo le regole del provider; attribuzione; verifica legale | Legale | Fase 0 |
| R-09 | Nessuna fonte affidabile per il cross-play | A | M | Game Night Lite limitato alla stessa piattaforma; etichette di affidabilità | Prodotto | Beta |
| R-10 | Complessità architetturale eccessiva per il team | M | A | Opzione B; estrazioni solo a condizioni verificate | Architettura | Continuo |
| R-11 | Erosione dei confini tra moduli | M | M | Verifica automatica a ogni build; schemi e ruoli separati | Architettura | Continuo |
| R-12 | Esposizione di dati per errore nelle regole di visibilità | M | A | Regola unica lato server; matrice di test; valore predefinito non pubblico | Sicurezza | Beta |
| R-13 | Avvio a freddo della rete sociale | A | M | Valore individuale prima; Game Night come motivo di invito; feed rimandato | Prodotto | Beta |
| R-14 | Spam, recensioni false, abusi | M | M | Limiti di frequenza, segnalazioni, moderazione prima dei contenuti pubblici | Moderazione | 1.0 |
| R-15 | Obblighi legali sottovalutati (protezione dei dati, minori, hosting di contenuti) | M | A | Consulenza legale prima della Beta; età minima; documenti completi per la 1.0 | Legale | Beta, 1.0 |
| R-16 | Nome non utilizzabile | A | M | Scelta del nome in Fase 0 | Prodotto | Fase 0 |
| R-17 | Nessun motivo di ritorno dopo l'import | M | A | Picker e Game Night; proposte dopo la sincronizzazione; misura del ritorno in Alpha | Prodotto | Alpha |
| R-18 | Inserimento manuale troppo faticoso per chi gioca su console | A | M | Aggiunta rapida, selezione a griglia, import da file | Prodotto | Alpha, 1.0 |
| R-19 | Modello economico non sostenibile | M | M | Costi fissi bassi; test della disponibilità a pagare in Beta | Prodotto | Beta |
| R-20 | Dipendenza da una o poche persone | A | A | Documentazione, automazione dei rilasci, perimetro ridotto | Tutti | Continuo |
| R-21 | Limiti della PWA sui dispositivi Apple | M | B | Canali alternativi per i promemoria; applicazione incapsulata se necessario | Frontend | 1.0 |
| R-22 | Costi e qualità delle funzioni AI future | M | M | Introduzione solo dopo la validazione del motore deterministico; limiti d'uso | Prodotto | Futuro |

## 22.2 Dipendenze esterne

| Dipendenza | Natura | Alternativa |
|---|---|---|
| Steam Web API | Import automatico; condizioni revocabili | Inserimento manuale, import da file |
| Provider del catalogo | Metadati e immagini; accordo commerciale | Altra fonte grazie al modello indipendente |
| Identity provider | Autenticazione | Sostituibile: gli utenti hanno un identificativo interno |
| Fornitore di hosting e database | Disponibilità | Tutto in container; backup esportabili |
| Servizio email | Verifiche e notifiche | Sostituibile |
| Consulenza legale | Documenti e conformità | — |

## 22.3 Questioni aperte

Per ciascuna: raccomandazione della revisione e momento entro cui decidere.

| ID | Questione | Raccomandazione | Entro |
|---|---|---|---|
| Q-01 | Dimensione del team, budget, tempo disponibile | Dichiararli: determinano architettura e perimetro | Subito |
| Q-02 | Nome definitivo | Sceglierne uno nuovo e verificarlo | Fase 0 |
| Q-03 | Architettura fisica al lancio | Opzione B; opzione C solo se esercitarsi con un sistema distribuito è un obiettivo dichiarato | Prima dell'Alpha |
| Q-04 | Identity provider | Keycloak ospitato in proprio | Prima dell'Alpha |
| Q-05 | Gestione dei token nel browser | Client pubblico con PKCE fino alla Beta; valutare il BFF per la 1.0 | Prima della 1.0 |
| Q-06 | Autorizzazione dopo l'estrazione di Profilo, Social o Libreria | Rimandare: questi contesti sono gli ultimi candidati all'estrazione | Alla prima estrazione che li riguarda |
| Q-07 | Età minima | 16 anni | Prima dell'Alpha |
| Q-08 | Mercato geografico e lingua di lancio | Interfaccia predisposta per più lingue; Alpha nella lingua della rete di contatti del team; italiano e inglese per la 1.0 | Fase 0 |
| Q-09 | Fonte del catalogo e accordo commerciale | IGDB, previa conferma delle condizioni | Fase 0 |
| Q-10 | Uso delle immagini del provider | Seguire le regole del provider, da verificare | Fase 0 |
| Q-11 | Partecipanti ospiti in Game Night | Account richiesto in Beta; ospiti da valutare dopo analisi privacy | Prima della Beta |
| Q-12 | Scala del voto | Interi da 1 a 10 | Prima dell'Alpha |
| Q-13 | Tempi di conservazione | Definirli per account inattivi, istantanee, log, segnalazioni | Prima della Beta |
| Q-14 | Valutazione d'impatto sulla protezione dei dati | Riconsiderare ai momenti indicati in §15.9 | Prima della 1.0 |
| Q-15 | Design system interno o libreria esistente | Libreria esistente accessibile, personalizzata con i token | Prima dell'Alpha |
| Q-16 | Destinazione dell'osservabilità | Servizio gestito con piano gratuito fino alla Beta | Prima dell'Alpha |
| Q-17 | Fornitore di hosting e forma del servizio | Regione nell'Unione Europea; database gestito | Prima dell'Alpha |
| Q-18 | Prima ipotesi di monetizzazione da testare | Piano sostenitore | Beta |
| Q-19 | Verifica di sicurezza esterna | Prevederla prima dell'apertura pubblica | Prima della 1.0 |
| Q-20 | Soggetto giuridico titolare del servizio | Definirlo prima di raccogliere dati di utenti reali | Prima dell'Alpha |
| Q-21 | Rendering delle pagine pubbliche | Prerender per le pagine gioco, rendering lato client per il resto | Prima della 1.0 |

Le tredici questioni aperte della v1 sono coperte così: 1 → §5.1 e Q-08; 2 → §9; 3 → §13.1 e §22.4; 4 → Q-09; 5 e 6 → §11; 7 → Q-04; 8 → §10.8 e Q-06; 9 → §17; 10 → §4.2 e §21; 11 → §6; 12 → Q-02; 13 → §20 e Q-18.

## 22.4 Verifiche esterne necessarie prima dello sviluppo

1. **Steam, documentazione ufficiale:** flusso di collegamento; campi restituiti dalla lettura della libreria; comportamento con profili non pubblici e con tempo di gioco nascosto; limite giornaliero; regole d'uso del marchio e del pulsante di accesso.
2. **Steam, condizioni d'uso della Web API:** lettura integrale, con attenzione a uso commerciale, conservazione dei dati e revoca.
3. **IGDB:** limiti; condizioni di uso commerciale e modalità dell'accordo; attribuzione; regole su copia locale e immagini; campi per identificativi esterni, relazioni tra giochi, multiplayer e durata.
4. **Fonti alternative del catalogo:** condizioni aggiornate di quelle elencate in §13.2.
5. **Altre piattaforme:** conferma dell'assenza di API ufficiali per le librerie, con le fonti ufficiali di PlayStation, Xbox, Nintendo, Epic, GOG, Apple e Google.
6. **Formati di esportazione** di altri tracker e degli aggregatori desktop.
7. **Concorrenti:** prova diretta e aggiornamento della tabella di §6.2.
8. **Aspetti legali:** età minima; obblighi da servizio di hosting; applicabilità delle norme europee sull'accessibilità; informativa, condizioni d'uso, cookie; marchio.
9. **Notifiche web** sulle versioni correnti dei sistemi Apple.
10. **Listini** dei fornitori di hosting, database, email e osservabilità.

---

# 23. Changelog rispetto alla versione 1.0 e registro delle decisioni

## 23.1 Changelog sintetico

**Struttura del documento**
- Rimosse le istruzioni rivolte al modello (premessa e sezione 20 della v1): il documento è ora solo contesto.
- Introdotta la legenda [D], [P], [H], [Q], [V], [NV] e le assunzioni di base.
- Aggiunti: glossario, fonti con stato di verifica, registro delle decisioni.

**Prodotto**
- Posizionamento: da piattaforma che riunisce collezione, social e discovery a strumento per decidere cosa giocare, da soli e in gruppo.
- Problemi ordinati per frequenza; due problemi primari.
- Segmento iniziale proposto e alternative scartate; cinque personas, con l'organizzatore del gruppo come nuova persona primaria e il completionist dichiarato non prioritario.
- Analisi competitiva per categorie; distinzione tra commodity e differenziatori.
- Nome: segnalato un conflitto probabile nel settore.

**Funzioni e roadmap**
- Un MVP pubblico sostituito da Alpha, Beta e 1.0, con criteri di uscita.
- Discovery sulla propria libreria (Backlog Picker) anticipata all'Alpha.
- Game Night anticipato in forma Lite, sulla stessa piattaforma, in Beta.
- Recensioni testuali pubbliche spostate alla 1.0; feed, follow e commenti rimandati.
- Amicizia reciproca come unico legame iniziale.
- Aggiunti triage, messa da parte, gioco nascosto, esportazione dall'Alpha, import da file in 1.0.
- Rimandati upload di immagini, achievement, lista amici Steam, accesso tramite Steam.
- Fasi 5–9 trasformate in orizzonti con condizioni di ingresso.

**Modello dati**
- Stati rivisti: wishlist separata, backlog come intenzione, `MASTERED` come attributo, stato facoltativo per i giochi importati.
- `UserGame` → `LibraryEntry`; `UserGamePlatform` → `GameAccess`; `Rating` assorbito nella voce di libreria; `GamePlatform` → `GameRelease`; `GameEdition` → `GameRelation`.
- Tempo di gioco e accessi importati in record propri; regole di fusione esplicite; istantanea vuota non distruttiva.
- `ExternalAccount` → `LinkedAccount`, nel contesto Integrazioni.
- `User` e `UserProfile` → `Player`; tabella completa delle corrispondenze in §12.7.
- Aggiunte entità per elementi non riconosciuti, quote, consensi, moderazione, sessioni.

**Architettura**
- Da undici servizi candidati a dieci contesti logici distribuiti al lancio in due servizi propri più l'identity provider.
- Confini corretti: confronto librerie, voto, account collegati, riconciliazione, notifiche e feed, media.
- Regole di estraibilità e condizioni di estrazione con ordine atteso.
- Nessun broker al lancio; condizioni per introdurlo; RabbitMQ come scelta prevista.
- Reverse proxy al posto del gateway applicativo al lancio; BFF rimandato.
- Identity provider pronto all'uso; regola di visibilità unica.
- Orchestrazione rimandata con condizioni.
- Aggiunta l'opzione dell'applicazione Angular incapsulata per il mobile.

**Integrazioni**
- Steam: metodi e parametri verificati su mirror pubblico; evidenziati il vincolo dei profili non pubblici, la quota e il costo degli achievement.
- IGDB: accesso verificato su librerie client; condizioni commerciali da confermare; assenza di dati di cross-play.
- Altre piattaforme: nessuna integrazione non ufficiale; import da file come ponte.

**Sicurezza e privacy**
- Visibilità predefinita non pubblica; tre preset al posto della matrice di impostazioni.
- Età minima; contenuti per adulti; dati di terzi; obblighi da hosting di contenuti.
- Cancellazione propagata a tutti i contesti.

**Qualità, operatività, economia**
- Requisiti non funzionali con valori misurabili.
- Criteri di accettazione per quindici flussi; sei test obbligatori.
- Metrica guida e criteri di uscita per rilascio.
- Registro di ventidue rischi con responsabile e fase.
- Ipotesi di monetizzazione ordinate, con vincoli contrattuali preliminari.

## 23.2 Registro delle decisioni

| ID | Tema | Esito | Stato |
|---|---|---|---|
| DL-01 | Tre pilastri Collection, Social, Discovery | Confermati; ridefinito il loro rapporto | [D] |
| DL-02 | Web-first con API riusabili | Confermato | [D] |
| DL-03 | Steam prima integrazione automatica; manuale per il resto | Confermato | [D] |
| DL-04 | Quattro dimensioni: gioco, piattaforma, accesso, stato | Confermate | [D] |
| DL-05 | AI fuori dal primo rilascio; verifiche critiche deterministiche | Confermato | [D] |
| DL-06 | Microservizi come architettura di destinazione | Confermati come destinazione | [D] |
| DL-07 | Visibilità applicata lato server; tre livelli | Confermata | [D] |
| DL-08 | Prima fase gratuita; niente monetizzazione invasiva | Confermata | [D] |
| DL-09 | Posizionamento come strumento di decisione | Nuova proposta | [P] |
| DL-10 | Segmento iniziale: PC e Steam con libreria ampia e gioco in gruppo | Ipotesi della v1 confermata e precisata | [P] |
| DL-11 | Alpha, Beta, 1.0 | Modifica il perimetro dell'MVP della v1 | [P] |
| DL-12 | Discovery individuale prima del Social | Modifica l'ordine delle fasi | [P] |
| DL-13 | Game Night Lite in Beta | Modifica: anticipato e ridotto | [P] |
| DL-14 | Recensioni pubbliche in 1.0 | Modifica: posticipate | [P] |
| DL-15 | Amicizia reciproca; follow rimandato | Risolve un'ambiguità della v1 | [P] |
| DL-16 | Modello degli stati rivisto | Modifica | [P] |
| DL-17 | Voto come attributo della voce di libreria | Modifica | [P] |
| DL-18 | Undici servizi dal lancio | **Respinta** per il lancio | [P] |
| DL-19 | Due servizi propri più identity provider al lancio (opzione B) | Nuova proposta | [P] |
| DL-20 | Integrazioni come servizio separato | Confermato e motivato | [P] |
| DL-21 | Servizio Media dedicato | **Respinto** per ora | [P] |
| DL-22 | Broker di messaggistica dal lancio | **Respinto** per il lancio; condizioni definite | [P] |
| DL-23 | Gestione delle credenziali sviluppata in proprio | **Respinta**; identity provider pronto all'uso | [P] |
| DL-24 | Stack Angular, Spring Boot, PostgreSQL | Confermato | [P] |
| DL-25 | Impostazioni di visibilità indipendenti per sei aree | **Respinta**; preset e tre aree | [P] |
| DL-26 | Visibilità predefinita non pubblica | Nuova proposta | [P] |
| DL-27 | Nessuna integrazione non ufficiale | Nuova proposta | [P] |
| DL-28 | Percorso mobile: PWA, poi applicazione incapsulata | Nuova proposta | [P] |
| DL-29 | Metrica guida: utenti che decidono per settimana | Nuova proposta | [P] |
| DL-30 | Nome NEXUS come solo nome in codice | Nuova proposta | [P] |

## 23.3 Corrispondenza tra le sezioni della v1 e della v2

| v1 | v2 |
|---|---|
| Istruzioni per il modello; §20 Prompt operativo | Rimosse (§1.1); le richieste di analisi sono soddisfatte nelle sezioni di merito |
| §1 Executive Summary | §2 |
| §2 Idea di progetto e visione | §3, §4, §6.1 |
| §3 Target e mercato | §5 |
| §4 Tre pilastri | §7 |
| §5 Roadmap | §8 |
| §6 Perimetro dell'MVP | §9 |
| §7 Architettura | §10, §11 |
| §8 Web-first e mobile | §17 |
| §9 Modello dei dati | §12 |
| §10 Integrazioni | §13 |
| §11 Privacy, sicurezza, aspetti legali | §15 |
| §12 Requisiti non funzionali | §14.2 |
| §13 UX/UI | §16 |
| §14 Discovery e raccomandazione | §7.2, §14.3 |
| §15 Growth, community, sostenibilità | §6.4, §21 |
| §16 Modello di business | §20 |
| §17 Test e criteri di accettazione | §18 |
| §18 Rischi e questioni aperte | §22 |
| §19 Fonti | Appendice B |

Elementi richiesti dalla v1 e non ancora prodotti, da realizzare nelle fasi successive: data dictionary di dettaglio, specifica OpenAPI, wireframe, backlog articolato in epic, funzioni e user story, confronto completo delle fonti del catalogo.

---

# Appendice A — Glossario

| Termine | Significato |
|---|---|
| Collection | Il pilastro che riguarda la libreria personale |
| Libreria | L'insieme delle voci di libreria di un utente |
| Voce di libreria (`LibraryEntry`) | Relazione tra un utente e un gioco che possiede o ha giocato |
| Accesso (`GameAccess`) | Un modo in cui l'utente può giocare un titolo: piattaforma più tipo di possesso |
| Stato di gioco | Avanzamento dell'utente: mai giocato, in corso, in pausa, completato, abbandonato |
| Backlog | Giochi che l'utente ha dichiarato di voler giocare |
| Messo da parte | Gioco escluso da suggerimenti e viste predefinite |
| Nascosto | Gioco non visibile ad altri utenti |
| Wishlist | Giochi desiderati e non posseduti |
| Triage | Classificazione rapida dei giochi importati |
| Backlog Picker | Funzione «Cosa gioco?»: proposta motivata dalla propria libreria |
| Game Night Lite | Sessione di scelta di gruppo limitata a una piattaforma |
| Game Night | Versione completa, con più piattaforme e pianificazione |
| Amicizia | Relazione reciproca tra due utenti |
| Follow | Relazione asimmetrica, non prevista nei primi rilasci |
| Contesto | Area del dominio con dati e regole proprie (bounded context) |
| Modulo | Realizzazione di un contesto dentro `nexus-core` |
| Estrazione | Trasformazione di un modulo in servizio autonomo |
| Account collegato (`LinkedAccount`) | Account di una piattaforma di gioco associato a un utente NEXUS |
| Provider | Servizio esterno da cui NEXUS ottiene dati |
| Alpha, Beta, 1.0 | I tre rilasci definiti in §9 |

---

# Appendice B — Fonti e stato di verifica

Data di consultazione: 11 novembre 2026.

## Consultate in questa revisione **[V]**

| Fonte | Cosa è stato verificato | Avvertenza |
|---|---|---|
| Repository pubblico `SteamTracking/SteamTracking`, cartella `API` | Esistenza, versione e parametri dei metodi delle interfacce `IPlayerService`, `ISteamUser`, `ISteamUserStats`, `IStoreService`, `IWishlistService` | Mirror non ufficiale dell'elenco delle API Steam; il file di `IPlayerService` risulta aggiornato al 21 ottobre 2026. Non contiene campi di risposta, limiti né condizioni d'uso |
| Repository pubblici `twitchtv/igdb-api-node` e `husnjak/IGDB-API-JVM` | Accesso a IGDB versione 4 con credenziali Twitch; linguaggio di interrogazione; formati di risposta | Librerie client, non documentazione ufficiale. Non coprono limiti e condizioni |
| Repository `spring-projects/spring-modulith` | Verifica della struttura a moduli, test per modulo, osservabilità, documentazione generata | — |
| Pagine dei rilasci su GitHub | Ultime versioni pubblicate: Angular 22.2.5, Spring Boot 4.1.2, Spring Modulith 2.1.2, Keycloak 26.8.2, RabbitMQ 4.4.0, Capacitor 7.6.10, Meilisearch 1.56.2, Playnite 10.64 | Solo numero di versione |

## Fonti ufficiali da consultare (non raggiungibili in questa revisione)

- Steam Web API: https://steamcommunity.com/dev
- Condizioni d'uso della Steam Web API: https://steamcommunity.com/dev/apiterms
- Steamworks, documentazione Web API e autenticazione: https://partner.steamgames.com/doc/webapi_overview — https://partner.steamgames.com/doc/features/auth
- IGDB API: https://api-docs.igdb.com/
- Twitch Developer: https://dev.twitch.tv/docs/
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- OWASP API Security Top 10: https://owasp.org/www-project-api-security/
- Regolamento (UE) 2016/679 (GDPR): https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Regolamento (UE) 2022/2065 (Digital Services Act): https://eur-lex.europa.eu/eli/reg/2022/2065/oj
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Documentazione di Angular, Spring Boot, Spring Modulith, Keycloak, PostgreSQL, OpenTelemetry
- Documentazione per sviluppatori di PlayStation, Xbox, Nintendo, Epic, GOG, Apple e Google, per confermare §13.4

Tutte le affermazioni marcate [NV] nel documento dipendono da queste fonti o da conoscenza pregressa del revisore e vanno confermate secondo §22.4.
