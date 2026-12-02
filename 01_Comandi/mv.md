---
tags: [command, linux, file-directory]
aliases: []
date: 2026-11-03
---

# 🐧 mv

## 📖 Descrizione

Sposta o rinomina file e directory da un percorso di origine a una nuova destinazione nel file system.

## 💻 Sintassi Base

```bash
mv [opzioni] sorgente destinazione
```

## 🚩 Opzioni Principali

- `-i` → modalità interattiva (*interactive*); richiede esplicita conferma all'utente prima di sovrascrivere un file esistente.
- `-n` → modalità no clobber; nega automaticamente le sovrascritture di file preesistenti.
- `-v` → modalità verbosa (*verbose*); mostra a video i dettagli dell'azione compiuta.

## 🚀 Utilizzi Pratici

- **Spostare un file dalla directory corrente a una sottodirectory:**
  ```bash
  mv hosts Videos
  ```
- **Spostare un file in una sottodirectory rinominandolo contestualmente:**
  ```bash
  mv example.txt Videos/newexample.txt
  ```
- **Rinominare un file mantenendolo all'interno della medesima directory:**
  ```bash
  mv newexample.txt myfile.txt
  ```
- **Rinominare un file modificandone il nome nella cartella corrente:**
  ```bash
  mv premove postmove
  ```

## ⚠️ Note e Particolarità

In Linux non esiste un comando dedicato per rinominare i file: `mv` gestisce sia il trasferimento che la ridenominazione. Se la destinazione è una directory esistente, il file viene spostato al suo interno mantenendo il nome originale; se la destinazione indica un nuovo nome, il file viene rinominato. L'operazione richiede permessi di scrittura sulla directory di origine; in assenza di tali permessi, il sistema restituisce l'errore `Permission denied`. Il comando `mv` non possiede l'opzione ricorsiva `-r` in quanto sposta nativamente anche le directory.

## 🔗 Argomenti Correlati

- [[cp]] · [[rm]] · [[touch]] · [[ls]] · [[operazioni-su-file-e-directory]] · [[percorsi-assoluti-e-relativi]]

