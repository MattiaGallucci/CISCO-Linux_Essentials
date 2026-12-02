---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-11-08
---

# 🐧 chmod

## 📖 Descrizione

Modifica i permessi di accesso (lettura, scrittura, esecuzione) di file e directory per le diverse classi di utenti del sistema.

## 💻 Sintassi Base

```bash
chmod [opzioni] <permessi> <file>
```

## 🚩 Opzioni Principali

- `+x` → aggiunge il permesso di esecuzione al file.
- `a+x` → aggiunge il permesso di esecuzione a tutte le categorie di utenti (all: proprietario, gruppo e altri).

## 🚀 Utilizzi Pratici

- **Rendere eseguibile uno script per consentirne l'avvio diretto:**
  ```bash
  chmod +x ./test.sh
  ```
- **Assegnare il permesso di esecuzione globale a uno script di shell:**
  ```bash
  chmod a+x sample.sh
  ```
- **Rendere eseguibile uno script interattivo condizionale:**
  ```bash
  chmod a+x drive.sh
  ```

## ⚠️ Note e Particolarità

Se si tenta di eseguire uno script direttamente (es. `./test.sh`) senza aver prima assegnato il permesso di esecuzione, il sistema restituirà l'errore `Permission denied`. L'assegnazione dei permessi di esecuzione è un requisito indispensabile affinché la shell possa invocare lo script direttamente interpretandone la riga di shebang.

## 🔗 Argomenti Correlati

- [[ls]] · [[scripting-di-shell]]

