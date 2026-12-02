---
tags: [command, linux, file-directory]
aliases: []
date: 2026-12-02
---

# 🐧 file

## 📖 Descrizione

Determina e mostra il tipo di un file (es. testo, binario, dati), utile prima di aprire un file sconosciuto.

## 💻 Sintassi Base

```bash
file <percorso_file>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Verificare il tipo del file di log binario `/var/log/wtmp`:**
  ```bash
  file /var/log/wtmp
  ```

## ⚠️ Note e Particolarità

Un output come `data` indica un file binario non leggibile direttamente come testo.

## 🔗 Argomenti Correlati

- [[last]] · [[lastb]] · [[file-di-log-e-rotazione]]
