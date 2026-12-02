---
tags: [command, linux, processi]
aliases: []
date: 2026-12-02
---

# 🐧 ps

## 📖 Descrizione

Fornisce un'istantanea statica dei processi attualmente in esecuzione sul sistema.

## 💻 Sintassi Base

```bash
ps [opzioni]
```

## 🚩 Opzioni Principali

- `--forest` → riproduce visivamente la gerarchia padre-figlio dei processi.
- `aux` → mostra la lista completa di tutti i processi in esecuzione sul sistema (formato BSD).
- `-ef` → mostra la lista completa di tutti i processi in esecuzione sul sistema (formato UNIX standard).
- `-e` → seleziona tutti i processi attivi sull'intero sistema.
- `-u <utente>` → visualizza esclusivamente i processi appartenenti allo specifico utente indicato.
- `-p <pid>` → visualizza le informazioni relative allo specifico PID indicato.
- `-o <colonne>` → personalizza le colonne dell'output, separate da virgole e senza spazi (es. `pid,tty,time,%cpu,cmd`).
- `--sort <colonna>` → ordina dinamicamente l'output in base ai valori della colonna specificata (anteponendo `-` per ordine decrescente, es. `--sort -%mem`).

## 🚀 Utilizzi Pratici

- **Mostrare i processi avviati nella shell corrente:**
  ```bash
  ps
  ```
- **Visualizzare la gerarchia padre-figlio dei processi:**
  ```bash
  ps --forest
  ```
- **Visualizzare tutti i processi del sistema (formato BSD) filtrando le prime righe:**
  ```bash
  ps aux | head
  ```
- **Visualizzare tutti i processi del sistema (formato UNIX) filtrando le prime righe:**
  ```bash
  ps -ef | head
  ```
- **Cercare un processo specifico filtrando l'output con grep:**
  ```bash
  ps -ef | grep firefox
  ```
- **Visualizzare i processi appartenenti all'utente root:**
  ```bash
  ps -u root
  ```
- **Verificare i dettagli di un processo specifico tramite PID:**
  ```bash
  ps -p 1
  ```
- **Mostrare tutti i processi attivi sul sistema:**
  ```bash
  ps -e
  ```
- **Personalizzare le colonne visualizzate:**
  ```bash
  ps -o pid,tty,time,%cpu,cmd
  ```
- **Personalizzare le colonne e ordinare per consumo di memoria:**
  ```bash
  ps -o pid,tty,time,%mem,cmd --sort %mem
  ```

## ⚠️ Note e Particolarità

Di default, eseguito senza opzioni, `ps` mostra unicamente i processi avviati all'interno della shell corrente. Legge le informazioni sui processi dalle directory numerate presenti in `/proc`.

## 🔗 Argomenti Correlati

- [[pstree]] · [[top]] · [[kill]] · [[grep]] · [[head]] · [[processi-e-multitasking]] · [[pseudo-filesystem-proc-e-sys]]
