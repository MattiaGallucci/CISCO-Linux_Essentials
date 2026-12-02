---
tags: [command, linux, file-directory]
aliases: []
date: 2026-10-28
---

# 🐧 ls

## 📖 Descrizione

Elenca i file e le directory contenuti nella cartella di lavoro corrente o nel percorso specificato, permettendo di ispezionarne gli attributi.

## 💻 Sintassi Base

```bash
ls [opzioni] [argomenti]
```

## 🚩 Opzioni Principali

- `-l` → formato lungo (*long format*); mostra dettagli estesi tra cui permessi, proprietari, dimensioni e data di modifica.
- `-r` → inverte l'ordine alfabetico dell'output (*reverse*).
- `-h` → visualizza le dimensioni dei file in formato leggibile (*human-readable*, es. K, M) se combinato con `-l`.
- `--human-readable` → forma estesa di `-h`; mostra le dimensioni dei file in formato leggibile.
- `-a` → include tutti i file nell'elenco, forzando la visualizzazione dei file nascosti (che iniziano con `.`) e delle voci speciali `.` e `..`.
- `-d` → elenca le directory come elementi ordinari senza espanderne ed esaminarne il contenuto interno; indispensabile con i pattern globbing.
- `-R` → elenca ricorsivamente il contenuto della directory e di tutte le sottodirectory nidificate.
- `-S` → ordina i risultati in base alla dimensione in ordine decrescente (dal più grande al più piccolo).
- `-t` → ordina i risultati in base alla data e ora dell'ultima modifica (dal più recente al più vecchio).
- `--full-time` → visualizza la data e l'ora di modifica complete e ad alta precisione (applica implicitamente `-l`).
- `--color=auto` → attiva l'evidenziazione cromatica dell'output in base al tipo di file.

## 🚀 Utilizzi Pratici

- **Elencare i contenuti della directory di lavoro corrente:**
  ```bash
  ls
  ```
- **Elencare i contenuti di una directory specificata come argomento:**
  ```bash
  ls /etc/ppp
  ```
- **Elencare i contenuti di directory multiple separate da spazio:**
  ```bash
  ls /etc/ppp /etc/ssh
  ```
- **Visualizzare le informazioni dettagliate dei file in formato lungo:**
  ```bash
  ls -l
  ```
- **Ordinare l'elenco in ordine alfabetico inverso:**
  ```bash
  ls -r
  ```
- **Combinare le opzioni brevi per listing esteso e inverso:**
  ```bash
  ls -lr
  ```
- **Visualizzare i dettagli e le dimensioni in byte di un file specifico:**
  ```bash
  ls -l /usr/bin/perl
  ```
- **Visualizzare le dimensioni dei file in formato leggibile per l'uomo:**
  ```bash
  ls -lh /usr/bin/perl
  ```
- **Utilizzare la sintassi con opzione estesa equivalente per formato leggibile:**
  ```bash
  ls -l --human-readable /usr/bin/perl
  ```
- **Ispezionare i dettagli del contenuto di una cartella specifica:**
  ```bash
  ls -l /home
  ```
- **Ispezionare la directory di documentazione estesa dei pacchetti di sistema:**
  ```bash
  ls /usr/share/doc
  ```
- **Eludere l'alias predefinito per forzare l'output puramente testuale senza colorazione:**
  ```bash
  \ls
  ```
- **Visualizzare tutti i file della directory inclusi i file nascosti:**
  ```bash
  ls -a
  ```
- **Visualizzare il riferimento alla sola directory corrente senza esaminarne il contenuto:**
  ```bash
  ls -d
  ```
- **Visualizzare i metadati e i dettagli della directory corrente stessa tramite formato lungo:**
  ```bash
  ls -ld
  ```
- **Esplorare ricorsivamente il contenuto di una directory e di tutte le relative sottodirectory:**
  ```bash
  ls -R /etc/ppp
  ```
- **Ordinare i file per dimensione in modo decrescente:**
  ```bash
  ls -S /etc/ssh
  ```
- **Visualizzare i dettagli estesi dei file ordinandoli per dimensione decrescente:**
  ```bash
  ls -lS /etc/ssh
  ```
- **Ordinare i file per dimensione con formattazione human-readable delle dimensioni:**
  ```bash
  ls -lSh /etc/ssh
  ```
- **Ordinare i file per data di modifica in formato esteso dal più recente al più vecchio:**
  ```bash
  ls -tl /etc/ssh
  ```
- **Visualizzare i file ordinati per data con timestamp assoluto ad alta precisione:**
  ```bash
  ls -t --full-time /etc/ssh
  ```
- **Ordinare i file per dimensione in ordine inverso crescente (dal più piccolo al più grande):**
  ```bash
  ls -lrS /etc/ssh
  ```
- **Ordinare i file per data di modifica in ordine inverso (dal più vecchio al più recente):**
  ```bash
  ls -lrt /etc/ssh
  ```
- **Filtrare i file tramite wildcard asterisco impedendo l'espansione del contenuto delle directory:**
  ```bash
  ls -d /etc/s*
  ```
- **Filtrare elementi il cui nome è composto da esattamente 4 caratteri tramite punti interrogativi:**
  ```bash
  ls -d /etc/????
  ```
- **Filtrare elementi che iniziano per una lettera specifica compresa tra le parentesi quadre:**
  ```bash
  ls -d /etc/[abcd]*
  ```
- **Elencare il solo nome del file regolare passato esplicitamente come argomento:**
  ```bash
  ls /etc/adduser.conf
  ```
- **Osservare l'espansione mista di file e contenuti interni di directory prodotta dal globbing:**
  ```bash
  ls /etc/ap*
  ```
- **Esplorare ricorsivamente con formato dettagliato i contenuti di una directory clonata:**
  ```bash
  ls -lR Myetc
  ```
- **Ispezionare simultaneamente in formato lungo i metadati di più file passati come argomenti:**
  ```bash
  ls -l hosts newname
  ```
- **Elencare i device file dei dischi e delle partizioni SATA/SCSI/USB:**
  ```bash
  ls /dev/sd*
  ```

## ⚠️ Note e Particolarità

In Linux le directory sono trattate come un tipo particolare di file. Le opzioni brevi possono essere combinate liberamente in qualsiasi ordine (es. `-lr` equivale a `-l -r`). Per impostazione predefinita, `-l` visualizza le dimensioni in byte grezzi.

## 🔗 Argomenti Correlati

- [[pwd]] · [[cd]] · [[struttura-dei-comandi-e-prompt]] · [[whereis]] · [[documentazione-di-sistema]] · [[gerarchia-del-filesystem]] · [[percorsi-assoluti-e-relativi]] · [[wildcard-e-globbing]] · [[cp]] · [[mv]] · [[rm]] · [[touch]] · [[mkdir]] · [[operazioni-su-file-e-directory]] · [[fdisk]] · [[dischi-partizioni-e-nomenclatura-dev]]

