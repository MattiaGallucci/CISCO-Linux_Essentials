---
tags: [command, linux, file-directory]
aliases: []
date: 2026-11-03
---

# 🐧 cp

## 📖 Descrizione

Copia file e directory generando duplicati nella destinazione specificata (mantenendo il nome originale o rinominandoli contestualmente).

## 💻 Sintassi Base

```bash
cp [opzioni] sorgente destinazione
```

## 🚩 Opzioni Principali

- `-v` → modalità verbosa (*verbose*); visualizza a video il dettaglio dei percorsi durante l'operazione (`origine -> destinazione`).
- `--verbose` → forma estesa di `-v`; attiva l'output dettagliato delle operazioni di copia.
- `-i` → modalità interattiva (*interactive*); richiede conferma esplicita all'utente (`y`/`n`) prima di sovrascrivere un file preesistente.
- `-n` → modalità no clobber; impedisce la sovrascrittura di file già esistenti, saltandoli senza richiedere conferma.
- `-r` → copia ricorsiva (*recursive*); copia un'intera gerarchia di directory includendo file e sottocartelle.
- `-R` → copia ricorsiva equivalente a `-r` per duplicare directory e sottoalberi.
- `-p` → preserva (*preserve*) attributi originali del file (permessi, proprietari e timestamp).

## 🚀 Utilizzi Pratici

- **Copiare un file di sistema nella home dell'utente:**
  ```bash
  cp /etc/hosts ~
  ```
- **Copiare un file mostrando l'output descrittivo dell'operazione:**
  ```bash
  cp -v /etc/hosts ~
  ```
- **Copiare un file rinominandolo contestualmente nella destinazione:**
  ```bash
  cp /etc/hosts ~/hosts.copy
  ```
- **Creare una copia di prova nella directory corrente:**
  ```bash
  cp /etc/hostname example.txt
  ```
- **Richiedere conferma prima di sovrascrivere un file esistente:**
  ```bash
  cp -i /etc/hosts example.txt
  ```
- **Saltare automaticamente la sovrascrittura per tutti i file esistenti senza chiedere conferma:**
  ```bash
  cp -n /etc/skel/.* ~
  ```
- **Copiare un file nella directory corrente mantenendo lo stesso nome:**
  ```bash
  cp /etc/hosts hosts
  ```
- **Copiare un file nella cartella corrente indicando il punto (.) come destinazione:**
  ```bash
  cp -v /etc/hosts .
  ```
- **Copiare un file preservando permessi, proprietari e timestamp esatti:**
  ```bash
  cp -p hosts /home/sysadmin
  ```
- **Copiare un file nella home directory preservandone i timestamp originali:**
  ```bash
  cp -p /etc/hosts ~
  ```
- **Copiare un file nella cartella corrente assegnando un nuovo nome (creando un nuovo timestamp):**
  ```bash
  cp hosts newname
  ```
- **Copiare ricorsivamente un'intera directory e tutto il suo contenuto in una cartella di destinazione:**
  ```bash
  cp -R /etc/udev Myetc
  ```

## ⚠️ Note e Particolarità

Di default, `cp` è un comando potenzialmente distruttivo: se il file di destinazione esiste già, ne sovrascrive il contenuto senza alcun preavviso. In caso di esecuzione corretta, non produce output a terminale a meno di non specificare l'opzione `-v`. Senza l'opzione ricorsiva `-r` o `-R`, `cp` omette le directory restituendo un errore. Senza l'opzione `-p`, il file copiato riceve come timestamp l'orario esatto in cui è stata eseguita l'operazione.

## 🔗 Argomenti Correlati

- [[mv]] · [[rm]] · [[mkdir]] · [[ls]] · [[operazioni-su-file-e-directory]] · [[percorsi-assoluti-e-relativi]]

