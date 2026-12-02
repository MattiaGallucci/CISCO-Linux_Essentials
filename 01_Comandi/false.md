---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 false

## 📖 Descrizione

Comando di sistema che non esegue alcuna azione ed esce invariabilmente con codice di fallimento o errore (diverso da zero).

## 💻 Sintassi Base

```bash
false
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Verificare l'esecuzione sequenziale incondizionata dopo un fallimento tramite punto e virgola:**
  ```bash
  false; echo Not; echo Conditional
  ```
- **Bloccare l'avanzamento di una catena logica AND (&&):**
  ```bash
  echo Success && false && echo Bye
  ```
- **Attivare il comando alternativo di fallback tramite operatore logico OR (||):**
  ```bash
  false || echo Fail Or
  ```

## ⚠️ Note e Particolarità

Poiché fallisce sempre, in una catena `&&` provoca l'interruzione immediata delle istruzioni successive, mentre in una catena `||` attiva l'esecuzione dell'istruzione di fallback posta alla sua destra.

## 🔗 Argomenti Correlati

- [[true]] · [[operatori-di-controllo]]

