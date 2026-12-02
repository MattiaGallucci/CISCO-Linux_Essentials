---
tags: [concept, linux, shell-scripting]
date: 2026-10-28
---

# 📚 Variabili di Shell e d'Ambiente

## 📖 Spiegazione

Le variabili sono spazi allocati in memoria utilizzati dalla shell Bash, dai programmi applicativi e dagli utenti per archiviare parametri di sistema, configurazioni di sessione e dati operativi. Si distinguono in variabili locali e variabili d'ambiente globali.

## 🧩 Dettagli

### Variabili Locali
- Valide esclusivamente all'interno della specifica istanza di shell in cui vengono create.
- Non vengono ereditate dai processi o dalle subshell figlie e vengono distrutte alla chiusura del terminale.
- Assegnazione rigorosa senza spazi attorno al segno uguale: `variabile=valore`.
- Risoluzione ed espansione tramite il prefisso `$`: `echo $variabile`.

### Variabili d'Ambiente (Globali)
- Visibili a livello di intero sistema e trasmesse a tutti i processi figli avviati dalla shell.
- Ricreate a ogni avvio di sessione sulla base dei file di configurazione del sistema e del profilo utente.
- Tra i parametri critici gestiti come variabili globali:
  - `HISTSIZE`: imposta la capienza massima dello storico dei comandi registrati nella cronologia.
  - `HOME`: definisce il percorso assoluto della cartella personale dell'utente.
  - `PATH`: definisce i percorsi del file system in cui ricercare gli eseguibili.

### Strumenti per la Gestione delle Variabili
| Comando | Scopo Operativo |
| :--- | :--- |
| `env` | Stampa a video l'elenco di tutte le variabili d'ambiente esportate correnti. |
| `export` | Converte una variabile locale in variabile globale d'ambiente o la dichiara direttamente (`export VAR='valore'`). |
| `unset` | Rimuove definitivamente una variabile (locale o globale) dalla memoria della sessione. |

### La Variabile PATH e la Ricerca degli Eseguibili
- Contiene una sequenza di percorsi assoluti separati dal carattere due punti `:`.
- Quando l'utente digita un comando esterno, la shell scansiona progressivamente tali directory in ordine rigoroso (da sinistra verso destra) fino a individuare il file binario corrispondente.
- Se il comando non è presente in nessuna delle directory elencate, la shell restituisce l'errore `command not found`.
- **Aggiornamento sicuro del PATH:** per aggiungere nuove directory personalizzate senza perdere l'accesso ai comandi di sistema, è indispensabile richiamare ed espandere il valore preesistente:
  ```bash
  PATH=/nuovo/percorso:$PATH
  ```

### Variabili Speciali di Sistema e Scripting
Negli script di shell e nelle sessioni terminale, Bash popola automaticamente alcune variabili speciali:
- `$1`, `$2`, `$3`...: contengono i parametri posizionali passati come argomenti allo script all'avvio (es. `./script.sh arg1 arg2`).
- `$0`: contiene il nome dello script stesso o della shell in esecuzione.
- `$?`: contiene il codice di uscita (*exit code* o *exit status*) dell'ultimo comando eseguito. Un valore pari a `0` indica successo, mentre un valore compreso tra 1 e 255 segnala un codice di errore specifico.
- Il comando `exit n` consente di interrompere l'esecuzione dello script restituendo un codice di uscita personalizzato verificabile tramite `$?`.

### Assegnazione Dinamica e Input Utente
- **Sostituzione di comando (*Command Substitution*):** è possibile assegnare a una variabile l'output dinamico restituito da un comando racchiudendolo tra accenti gravi (backtick `` `comando` ``) o nella sintassi moderna `$(comando)` (es. `CURRENT_DIRECTORY=`pwd``).
- **Assegnazione interattiva tramite read:** il comando `read <variabile>` sospende l'esecuzione dello script in attesa di una riga immessa da tastiera dallo standard input, salvando l'input dell'utente direttamente nella variabile.

## 🔗 Comandi Correlati

- [[env]]
- [[export]]
- [[unset]]
- [[echo]]
- [[history]]
- [[which]]
- [[read]]
- [[exit]]
- [[scripting-di-shell]]
- [[costrutti-condizionali-e-cicli]]

