---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 env

## 📖 Descrizione

Stampa a video l'elenco completo di tutte le variabili d'ambiente (globali) correntemente esportate e attive nel sistema per la sessione in corso.

## 💻 Sintassi Base

```bash
env
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Ispezionare le variabili d'ambiente filtrandole con grep:**
  ```bash
  env | grep variable1
  ```
- **Verificare l'avvenuta esportazione di una nuova variabile di sistema:**
  ```bash
  env | grep variable2
  ```

## ⚠️ Note e Particolarità

Mostra esclusivamente le variabili d'ambiente globali esportate; le variabili locali definite nella shell corrente non compaiono nell'output di `env` finché non vengono esportate con `export`.

## 🔗 Argomenti Correlati

- [[export]] · [[unset]] · [[grep]] · [[variabili-di-shell-e-ambiente]]

