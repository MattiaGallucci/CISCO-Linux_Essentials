---
tags: [command, linux, file-directory]
aliases: []
date: 2026-11-03
---

# 🐧 rmdir

## 📖 Descrizione

Rimuove una o più directory dal file system esclusivamente se completamente vuote, fornendo una modalità di cancellazione sicura e non distruttiva.

## 💻 Sintassi Base

```bash
rmdir [opzioni] <directory>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Tentare l'eliminazione di una directory (fallisce se non vuota):**
  ```bash
  rmdir Documents
  ```

## ⚠️ Note e Particolarità

Il comando funziona esclusivamente se la directory bersaglio non contiene alcun file o sottocartella; in caso contrario l'operazione fallisce generando l'errore `Directory not empty`. Per eliminare directory con contenuti occorre ricorrere all'opzione ricorsiva di `rm` (`rm -r`).

## 🔗 Argomenti Correlati

- [[rm]] · [[mkdir]] · [[operazioni-su-file-e-directory]]

