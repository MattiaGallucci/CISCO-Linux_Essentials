---
tags: [concept, linux, testo-pipe]
date: 2026-11-08
---

# 📚 Espressioni Regolari

## 📖 Spiegazione

Le espressioni regolari (*regular expressions* o *regex*) sono sequenze di caratteri alfanumerici e metacaratteri speciali impiegate per identificare pattern testuali all'interno di file o flussi di dati. I caratteri normali corrispondono letteralmente a se stessi, mentre i caratteri speciali assumono funzioni di ricerca avanzata. In Linux si distinguono le **Espressioni Regolari di Base** (BRE) e le **Espressioni Regolari Estese** (ERE).

> **Best Practice:** È raccomandato racchiudere sempre i pattern tra apici singoli (`' '`) per impedire che la shell interpreti metacaratteri o esegua espansioni prima di passarli al comando.

## 🧩 Dettagli

### Espressioni Regolari di Base (BRE)

Supportate nativamente da comandi come `grep`, `less` e `more`:

| Metacarattere | Significato / Funzione di Corrispondenza | Esempio |
| :---: | :--- | :--- |
| `.` | Sostituisce un **qualsiasi singolo carattere** (tranne newline). | `'r..f'` trova `reef`, `roof` |
| `[ ]` | Seleziona un singolo carattere appartenente a una lista o a un intervallo (range ASCII). | `'[0-9]'` trova qualsiasi cifra numerica |
| `[^ ]` | **Negazione:** qualsiasi singolo carattere **non** compreso nella lista o nell'intervallo. | `'[^0-9]'` trova righe con caratteri non numerici |
| `*` | Trova **zero o più occorrenze** del carattere o pattern immediatamente precedente (*greedy*). | `'re*d'` trova `rd`, `red`, `reeed` |
| `^` | **Ancoraggio all'inizio della riga:** impone che la riga inizi con il pattern indicato. | `'^root'` trova righe che iniziano con `root` |
| `$` | **Ancoraggio alla fine della riga:** impone che la riga termini con il pattern indicato. | `'sync$'` trova righe che terminano con `sync` |
| `\` | **Carattere di escape:** disabilita il significato speciale del metacarattere forzando la lettura letterale. | `'re\*'` cerca la stringa testuale con l'asterisco |

### Espressioni Regolari Estese (ERE)

Attivate tramite l'opzione `-E` di `grep` oppure mediante il comando `egrep`:

| Metacarattere | Significato (Modalità Estesa) | Esempio |
| :---: | :--- | :--- |
| `?` | Quantificatore: **zero o una occorrenza** del carattere precedente (lo rende opzionale). | `'colou?r'` trova sia `color` sia `colour` |
| `+` | Quantificatore: **una o più occorrenze** del carattere precedente (esclude lo zero). | `'e+'` impone la presenza di almeno una "e" |
| `\|` | Operatore logico **OR (alternanza):** trova il primo pattern oppure il secondo. | `'gray\|grey'` trova `gray` o `grey` |
| `( )` | **Raggruppamento:** delimita lo scope dell'operatore di alternanza all'interno di una parola. | `'no(b\|n)'` trova `nob` oppure `non` |
| `{n}` | Quantificatore numerico: impone **esattamente n ripetizioni consecutive** del carattere o gruppo. | `'[0-9]{3}'` trova tre cifre consecutive |

## 🔗 Comandi Correlati

- [[grep]]
- [[egrep]]
- [[less]]
- [[more]]

