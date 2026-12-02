---
tags: [command, linux, archivi]
aliases: []
date: 2026-11-03
---

# 🐧 tar

## 📖 Descrizione

Strumento standard UNIX e Linux per aggregare molteplici file e directory in un unico file contenitore (archivio tar/tarball), con supporto nativo ad algoritmi di compressione esterni.

## 💻 Sintassi Base

```bash
tar [opzioni] <archivio> [file/directory...]
```

## 🚩 Opzioni Principali

- `-c` → genera un nuovo file di archivio (*create*).
- `-x` → estrae i file e le directory contenuti all'interno dell'archivio (*extract*).
- `-t` → elenca e visualizza il contenuto dell'archivio senza estrarlo su disco (*list*).
- `-f` → specifica il nome del file di archivio su cui operare; deve essere immediatamente seguito dal nome del file.
- `-v` → modalità verbosa (*verbose*); stampa a video i percorsi dei file man mano che vengono processati.
- `-z` → invoca la compressione/decompressione tramite algoritmo `gzip` (estensioni `.tar.gz` o `.tgz`).
- `-j` → invoca la compressione/decompressione tramite algoritmo `bzip2` (estensioni `.tar.bz2`, `.tbz` o `.tbz2`).
- `-r` → aggiunge (*append*) nuovi file in coda a un archivio tar esistente non compresso.

## 🚀 Utilizzi Pratici

- **Creare un archivio tar non compresso a partire da un pattern glob:**
  ```bash
  tar -cf alpha_files.tar alpha*
  ```
- **Creare un archivio compresso tramite gzip (-czf):**
  ```bash
  tar -czf alpha_files.tar.gz alpha*
  ```
- **Creare un archivio compresso tramite bzip2 (-cjf):**
  ```bash
  tar -cjf folders.tbz School
  ```
- **Visualizzare il contenuto di un archivio compresso con bzip2:**
  ```bash
  tar -tjf folders.tbz
  ```
- **Visualizzare il contenuto leggendo da standard input tramite pipeline:**
  ```bash
  bunzip2 -c folders.tbz | tar -t
  ```
- **Estrarre il contenuto di un archivio compresso con bzip2:**
  ```bash
  tar -xjf folders.tbz
  ```
- **Estrarre un archivio compresso in modalità verbosa:**
  ```bash
  tar -xjvf folders.tbz
  ```
- **Estrarre selettivamente un singolo file specificando il percorso interno esatto:**
  ```bash
  tar -xjvf folders.tbz School/Art/linux.txt
  ```
- **Creare un archivio tar non compresso di una directory di sistema con output verboso:**
  ```bash
  tar -cvf mybackups/udev.tar /etc/udev
  ```
- **Leggere i file contenuti nell'archivio in modalità verbosa:**
  ```bash
  tar -tvf mybackups/udev.tar
  ```
- **Estrarre in modo sicuro il contenuto dell'archivio nella directory corrente:**
  ```bash
  tar -xvf udev.tar.gz
  ```
- **Aggiungere un file a un archivio tar preesistente senza ricrearlo:**
  ```bash
  tar -rvf udev.tar /etc/hosts
  ```
- **Creare un archivio compresso tramite gzip in modalità verbosa:**
  ```bash
  tar -zcvf mybackups/udev.tar.gz /etc/udev
  ```

## ⚠️ Note e Particolarità

Di default `tar` non effettua alcuna compressione (l'archivio puro risultante è leggermente più grande della somma dei file a causa dei metadati interni), a meno di specificare opzioni dedicate come `-z` o `-j`.

Preserva la struttura gerarchica delle directory. Quando archivia file specificati con percorsi assoluti, rimuove automaticamente lo slash iniziale `/` (`tar: Removing leading '/' from member names`) memorizzandoli come percorsi relativi: questo evita che durante l'estrazione vengano sovrascritti accidentalmente i file di sistema originali.

L'opzione `-f` richiede tassativamente come argomento successivo immediato il nome dell'archivio. Invertire l'ordine finale (es. `-xjfv` anziché `-xjvf`) provoca un errore critico in quanto il sistema interpreta la lettera `v` come nome del file. Se `-f` viene omesso, `tar` interagisce con lo standard input/output.

## 🔗 Argomenti Correlati

- [[gzip]] · [[gunzip]] · [[bzip2]] · [[bunzip2]] · [[xz]] · [[archiviazione-e-compressione]]

