---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 true

## 📖 Descrizione

Comando di sistema che non esegue alcuna operazione e termina invariabilmente con successo, restituendo un codice di uscita pari a zero (`0`).

## 💻 Sintassi Base

```bash
true
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Testare il comportamento di un operatore logico OR (||):**
  ```bash
  true || echo Nothing to see here
  ```

## ⚠️ Note e Particolarità

Poiché il suo codice di ritorno attesta sempre il successo dell'operazione, all'interno di una catena logica condizionale governata da `||` l'istruzione successiva posta alla destra dell'operatore viene sistematicamente ignorata.

## 🔗 Argomenti Correlati

- [[false]] · [[operatori-di-controllo]]

