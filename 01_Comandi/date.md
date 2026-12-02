---
tags: [command, linux, altro]
aliases: []
date: 2026-10-28
---

# 🐧 date

## 📖 Descrizione

Visualizza la data e l'ora correnti di sistema con indicazione del fuso orario di riferimento.

## 💻 Sintassi Base

```bash
date
```

## 🚩 Opzioni Principali

- `--help` → visualizza direttamente a video un riepilogo sintetico della sintassi e delle opzioni disponibili ed esce.
- `+%A` → specifica il formato di output per visualizzare il nome completo del giorno della settimana corrente (es. `Tuesday`).

## 🚀 Utilizzi Pratici

- **Visualizzare data e ora complete correnti del sistema:**
  ```bash
  date
  ```
- **Iniettare la data corrente come stringa tramite backtick (command substitution):**
  ```bash
  echo Today is `date`
  ```
- **Iniettare la data corrente tramite la sintassi moderna di sostituzione $(...):**
  ```bash
  echo Today is $(date)
  ```
- **Visualizzare il riepilogo rapido della sintassi e delle opzioni:**
  ```bash
  date --help
  ```
- **Stampare il giorno della settimana corrente all'interno di uno script tramite backtick:**
  ```bash
  echo "Today is" `date +%A`
  ```

## ⚠️ Note e Particolarità

Viene frequentemente impiegato all'interno di costrutti di *command substitution* (`` `date` `` o `$(date)`) per catturare il timestamp corrente e passarlo dinamicamente come argomento ad altri programmi o script.

## 🔗 Argomenti Correlati

- [[cal]] · [[echo]] · [[quoting-ed-escape]] · [[man]] · [[info]] · [[documentazione-di-sistema]] · [[scripting-di-shell]]

