---
tags: [moc, linux, shell-scripting]
date: 2026-10-28
---

# 🗺️ MOC - Shell Scripting

## 🐧 Comandi
- [[history]] - Mostra la cronologia numerata dei comandi e supporta il richiamo rapido.
- [[env]] - Visualizza l'elenco delle variabili d'ambiente esportate nella sessione.
- [[export]] - Promuove una variabile locale a globale o dichiara una variabile d'ambiente.
- [[unset]] - Rimuove una variabile dalla sessione della shell o dall'ambiente.
- [[type]] - Identifica la natura di un comando (builtin, binario esterno, alias o funzione).
- [[which]] - Localizza il percorso assoluto dell'eseguibile di un comando esterno interrogando il PATH.
- [[alias]] - Visualizza gli alias attivi o assegna una scorciatoia a un comando con opzioni.
- [[true]] - Termina invariabilmente con codice di successo (0) per costrutti logici.
- [[false]] - Termina invariabilmente con codice di fallimento per logiche condizionali.
- [[read]] - Sospende l'esecuzione dello script e acquisisce l'input dell'utente salvandolo in una variabile.
- [[test]] - Valuta condizioni logiche, confronti numerici o di stringhe e verifiche su file (anche con sintassi `[`).
- [[seq]] - Genera sequenze numeriche intere utilizzate per alimentare cicli iterativi.
- [[bash]] - Interprete Bourne Again Shell per eseguire script o gestire sessioni da terminale.
- [[sh]] - Interprete di comandi standard conforme POSIX per eseguire script di shell.
- [[exit]] - Termina la sessione della shell o interrompe lo script restituendo un codice di uscita specificato.
- [[sleep]] - Mette in pausa l'esecuzione per un determinato numero di secondi.

## 📚 Concetti
- [[cli-vs-gui]] - Confronto operativo tra interfaccia a riga di comando (CLI) e interfaccia grafica (GUI).
- [[ambienti-shell-ed-editor]] - Famiglie di shell (Bourne, C Shell, Bash), costrutti per l'automazione ed editor di testo da console (Vi, Nano).
- [[struttura-dei-comandi-e-prompt]] - Componenti del prompt standard, sintassi posizionale, opzioni brevi/estese e case-sensitivity.
- [[tipologie-di-comandi]] - Origine e classificazione dei comandi (built-in, eseguibili binari esterni, alias e funzioni).
- [[variabili-di-shell-e-ambiente]] - Variabili locali e globali, parametri HISTSIZE e PATH, gestione tramite export/unset.
- [[quoting-ed-escape]] - Meccanismi di protezione tramite doppi apici, singoli apici, escape backslash e command substitution.
- [[operatori-di-controllo]] - Operatori di concatenazione sequenziale (;) e logica condizionale su successo (&&) o fallimento (||).
- [[wildcard-e-globbing]] - Meccanismi di espansione di pattern di caratteri jolly (*, ?, []) da parte della shell Bash.
- [[scripting-di-shell]] - Creazione di file eseguibili, modalità di avvio diretto o tramite interprete, shebang (#!) e gestione del PATH.
- [[costrutti-condizionali-e-cicli]] - Strutture decisionali (if, elif, case) e cicli iterativi (for, while) per il controllo del flusso.

