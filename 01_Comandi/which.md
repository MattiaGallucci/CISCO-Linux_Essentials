---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 which

## 📖 Descrizione

Restituisce il percorso assoluto dell'eseguibile di un comando esterno interrogando e scansionando le directory indicate nella variabile d'ambiente `PATH`.

## 💻 Sintassi Base

```bash
which <comando>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Localizzare il percorso assoluto dell'eseguibile di un comando esterno:**
  ```bash
  which ls
  ```
- **Individuare la posizione del file binario del comando cal:**
  ```bash
  which cal
  ```
- **Localizzare la posizione del binario esterno di echo:**
  ```bash
  which echo
  ```
- **Localizzare l'eseguibile del comando date:**
  ```bash
  which date
  ```
- **Verificare il percorso del file binario di cp nel file system:**
  ```bash
  which cp
  ```

## ⚠️ Note e Particolarità

Interroga esclusivamente le directory elencate in `PATH`. Non riconosce la natura integrata dei comandi interni alla shell (built-in) come `cd`, né visualizza le definizioni di alias o funzioni, per le quali è opportuno usare `type`.

## 🔗 Argomenti Correlati

- [[type]] · [[variabili-di-shell-e-ambiente]] · [[tipologie-di-comandi]]

