---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 alias

## 📖 Descrizione

Visualizza l'elenco degli alias attivi o definisce una nuova scorciatoia testuale abbreviata per eseguire comandi complessi o sequenze di opzioni ricorrenti.

## 💻 Sintassi Base

```bash
alias [nome="comando"]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Visualizzare tutti gli alias precaricati e attivi nella sessione corrente:**
  ```bash
  alias
  ```
- **Definire una scorciatoia personalizzata per eseguire un comando con argomenti:**
  ```bash
  alias mycal="cal 2019"
  ```

## ⚠️ Note e Particolarità

Gli alias definiti interattivamente da riga di comando sono effimeri: rimangono validi solo per la durata della sessione corrente e non vengono condivisi con altre finestre o terminali aperti. Per renderli permanenti devono essere inseriti nei file di inizializzazione della shell.

## 🔗 Argomenti Correlati

- [[type]] · [[tipologie-di-comandi]] · [[cal]]

