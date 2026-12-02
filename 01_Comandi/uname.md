---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-10-28
---

# 🐧 uname

## 📖 Descrizione

Stampa a video le informazioni di sistema relative al kernel del sistema operativo e all'identità hardware/di rete della macchina.

## 💻 Sintassi Base

```bash
uname [opzioni]
```

## 🚩 Opzioni Principali

- `-n` → visualizza il nome host di rete (*nodename*) della macchina.
- `--nodename` → forma estesa di `-n`; stampa a schermo il nome host di rete.

## 🚀 Utilizzi Pratici

- **Visualizzare il nome del kernel di base:**
  ```bash
  uname
  ```
- **Visualizzare l'hostname di rete tramite opzione breve UNIX:**
  ```bash
  uname -n
  ```
- **Visualizzare l'hostname di rete tramite opzione estesa Linux:**
  ```bash
  uname --nodename
  ```

## ⚠️ Note e Particolarità

Invocato senza opzioni, restituisce unicamente il nome del kernel in esecuzione (`Linux`). Mostra l'equivalenza strutturale tra le opzioni classiche a singolo trattino e le forme estese a doppio trattino.

## 🔗 Argomenti Correlati

- [[kernel-e-gnu-linux]] · [[struttura-dei-comandi-e-prompt]]

