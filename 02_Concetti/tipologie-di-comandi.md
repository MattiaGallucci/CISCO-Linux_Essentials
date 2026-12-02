---
tags: [concept, linux, shell-scripting]
date: 2026-10-28
---

# 📚 Tipologie di Comandi

## 📖 Spiegazione

In un ambiente Linux, i comandi impartiti alla riga di comando provengono da quattro categorie architetturali differenti: comandi interni (built-in), eseguibili binari esterni, alias e funzioni. Conoscerne l'origine consente di comprenderne le modalità di esecuzione e la precedenza di risoluzione della shell.

## 🧩 Dettagli

### 1. Comandi Interni (Shell Built-in)
- Integrati direttamente nel codice binario dell'interprete di shell (es. `cd`).
- Vengono eseguiti istantaneamente dalla shell nello stesso contesto di processo, senza richiedere la creazione di processi figli o l'accesso a file su disco.

### 2. Comandi Esterni
- Programmi binari o script archiviati come file eseguibili all'interno delle directory del file system (es. `ls`, `cal`, `date`, `cp`).
- Per eseguirli, la shell deve cercarne l'ubicazione esplorando in sequenza ordinata le directory specificate nella variabile d'ambiente `PATH`.
- Possono essere invocati direttamente indicandone il percorso assoluto completo (es. `/bin/ls`).

### 3. Alias
- Scorciatoie testuali create per sostituire sequenze di comandi complesse o corredate da opzioni ricorrenti (es. `ll` per `ls -alF`).
- La shell sostituisce la parola chiave con il comando esteso prima di elaborarlo.
- Creati tramite la sintassi `alias nome="comando"`; se dichiarati da riga di comando sono effimeri e svaniscono alla chiusura della sessione.

### 4. Funzioni di Shell
- Costrutti logici composti da blocchi di istruzioni multiple raggruppate tra parentesi graffe:
  ```bash
  nome_funzione () {
      comando1
      comando2
  }
  ```
- Consentono di modularizzare ed eseguire sequenze complesse all'interno di script o della sessione interattiva, potendo sovrascrivere alias e comandi built-in.

### Strumenti di Ispezione
- **`type`:** analizza ed espone l'esatta natura di un comando (indicando se è un builtin, un alias, una funzione o un binario con percorso). Tramite il flag `-a` mostra tutte le occorrenze simultanee.
- **`which`:** interroga esclusivamente la variabile `PATH` per localizzare la cartella del file eseguibile di un comando esterno (non rileva comandi interni o alias).

## 🔗 Comandi Correlati

- [[type]]
- [[which]]
- [[alias]]
- [[cd]]

