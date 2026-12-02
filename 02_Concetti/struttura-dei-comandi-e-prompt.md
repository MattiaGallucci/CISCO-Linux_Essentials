---
tags: [concept, linux, shell-scripting]
date: 2026-10-28
---

# 📚 Struttura dei Comandi e del Prompt

## 📖 Spiegazione

L'interazione con il sistema operativo mediante l'interfaccia a riga di comando (CLI) è mediata dal prompt, che segnala la disponibilità del terminale a ricevere istruzioni, e dalla corretta formulazione sintattica dei comandi, rigidamente posizionale e sensibile alle maiuscole (*case-sensitive*).

## 🧩 Dettagli

### Anatomia del Prompt Standard
Una tipica stringa di prompt, come `sysadmin@localhost:~$`, comunica immediatamente tre metadati essenziali:
- **Utente:** l'identità dell'utente correntemente operativo nella sessione (`sysadmin`).
- **Nome Host:** il nome di rete assegnato alla macchina (`localhost`).
- **Directory Corrente:** la posizione attuale nel file system (`~`, scorciatoia convenzionale per indicare la cartella Home dell'utente, allocata di norma in `/home/nome-utente`).

### Sintassi Posizionale dei Comandi
L'invocazione di qualsiasi applicativo o direttiva segue il modello:
```bash
comando [opzioni] [argomenti]
```
I singoli elementi devono essere separati da spazi:
- **Comando:** la direttiva che invoca il programma di sistema da eseguire.
- **Opzioni:** parametri che alterano il comportamento predefinito del programma. Possono essere espresse in:
  - *Formato breve (UNIX):* singolo trattino seguito da una lettera mnemonica (es. `-l`, `-r`). Sono liberamente combinabili in qualunque ordine (es. `-lr` equivale a `-l -r`).
  - *Formato esteso (Linux/GNU):* doppio trattino seguito da una parola per esteso (es. `--human-readable`, `--nodename`).
- **Argomenti:** target dell'operazione (es. file, cartelle, stringhe o numeri). Possono essere passati argomenti multipli separandoli con spazi.

### Sensibilità alle Maiuscole (Case-Sensitivity)
L'architettura Linux distingue rigorosamente le lettere maiuscole da quelle minuscole. La digitazione di comandi, percorsi, nomi di file, flag e variabili d'ambiente deve rispettare fedelmente la corretta capitalizzazione, pena il fallimento dell'operazione o errori di comando non trovato.

## 🔗 Comandi Correlati

- [[ls]]
- [[pwd]]
- [[uname]]
- [[whoami]]

