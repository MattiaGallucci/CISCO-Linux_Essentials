---
tags: [concept, linux, altro]
date: 2026-11-01
---

# 📚 Documentazione di Sistema

## 📖 Spiegazione

Linux integra molteplici livelli di documentazione interna per consentire all'amministratore e all'utente di consultare la sintassi, le opzioni e il funzionamento del sistema senza dipendere da fonti esterne. I pilastri principali sono le **Man Pages** (documentazione ufficiale tecnica UNIX), le **Info Pages** (documentazione ipertestuale strutturata a nodi GNU), l'opzione rapida `--help` (riepilogo sintetico integrato nei comandi) e la documentazione estesa dei pacchetti conservata nel file system locale in `/usr/share/doc`.

## 🧩 Dettagli

### Pagine di Manuale (Man Pages)
Ereditate da UNIX, costituiscono il riferimento ufficiale per comandi, formati di file e chiamate di sistema.
- **Struttura standardizzata delle sezioni interne:**
  - `NAME`: nome del comando e sintetica spiegazione funzionale.
  - `SYNOPSIS`: schema formale di invocazione sintattica.
    - Parentesi quadre `[ ]`: elementi e parametri facoltativi.
    - Ellissi `...`: parametri che possono essere ripetuti.
    - Barra verticale `|`: scelta mutualmente esclusiva tra alternative (*OR logico*).
  - `DESCRIPTION`: disamina dettagliata del comportamento del programma.
  - `OPTIONS`: elenco esaustivo di flag e argomenti supportati.
  - `FILES`: file di configurazione associati o utilizzati.
  - `AUTHOR`, `REPORTING BUGS`, `COPYRIGHT`, `SEE ALSO`: riferimenti di sviluppo, licenza e collegamenti ad altre pagine correlate.
- **Le 9 Sezioni numerate del manuale:**
  1. Comandi Utente (*General Commands*)
  2. Chiamate di Sistema (*System Calls*)
  3. Chiamate di Libreria (*Library Calls*)
  4. File Speciali (*Special Files*)
  5. Formati dei File e Convenzioni (*File Formats and Conventions*, es. `/etc/passwd`)
  6. Giochi (*Games*)
  7. Miscellanea (*Miscellaneous*)
  8. Comandi di Amministrazione di Sistema (*System Administration Commands*)
  9. Routine del Kernel (*Kernel Routines*)
- **Risoluzione delle ambiguità:** Se esistono pagine con lo stesso nome in sezioni diverse, `man` restituisce la prima in ordine progressivo. Per accedere a una sezione specifica è necessario anteporre il numero della sezione al nome (es. `man 5 passwd`).
- **Navigazione con Pager (`less`):**
  - Scorrimento con frecce direzionali o barra spaziatrice.
  - `/termine` + `Enter`: ricerca testuale in avanti.
  - `n` / `Shift+N`: salto alla corrispondenza successiva o precedente.
  - `h`: visualizzazione della guida ai comandi di navigazione.
  - `q`: uscita dal visualizzatore.

### Documentazione Info (GNU Texinfo)
A differenza delle man pages (isolate e concepite come schede di riferimento), la documentazione Info è concepita come una guida strutturata simile a un libro interattivo.
- I contenuti sono organizzati ad albero in **nodi** interconnessi tramite collegamenti ipertestuali (*hyperlink*).
- La prima riga indica la posizione corrente (`Node`, `Next`, `Prev`, `Up`).
- Eseguito senza argomenti (`info`), apre il nodo principale (*Directory Node*) che funge da indice generale del sistema.
- Navigazione: tasto `Tab` per scorrere i link, `Enter` per accedere, `u` per salire di livello, `l` per tornare all'ultimo nodo, `n`/`p` per spostarsi allo stesso livello, `q` per uscire.

### Opzione --help
Quasi tutti i comandi da riga di comando implementano l'opzione `--help`. Stampa direttamente sullo standard output un riassunto immediato della sintassi d'uso (equivalente alla sezione SYNOPSIS) e dei flag principali, evitando l'apertura di un pager separato.

### Documentazione Estesa dei Pacchetti (/usr/share/doc)
Documenti di approfondimento, file `README`, changelog, note di rilascio e licenze forniti dai manutentori delle distribuzioni o dagli sviluppatori software risiedono nei percorsi `/usr/share/doc` (e storicamente `/usr/doc`).

## 🔗 Comandi Correlati

- [[man]]
- [[whatis]]
- [[apropos]]
- [[info]]
- [[whereis]]
- [[ls]]
- [[date]]

