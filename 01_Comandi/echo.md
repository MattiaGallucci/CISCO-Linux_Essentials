---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-10-28
---

# 🐧 echo

## 📖 Descrizione

Stampa a video stringhe di testo letterale o i valori espansi dalla shell (variabili d'ambiente o locali, caratteri jolly/glob e sostituzioni di comandi).

## 💻 Sintassi Base

```bash
echo [stringa/variabile]
```

## 🚩 Opzioni Principali

- `-n` → sopprime l'emissione del carattere di nuova riga finale (newline).

## 🚀 Utilizzi Pratici

- **Stampare a video un testo letterale semplice:**
  ```bash
  echo Hello Student
  ```
- **Stampare una stringa sintetica:**
  ```bash
  echo Hi
  ```
- **Visualizzare il valore di una variabile d'ambiente:**
  ```bash
  echo $HISTSIZE
  ```
- **Visualizzare i percorsi archiviati nella variabile di sistema PATH:**
  ```bash
  echo $PATH
  ```
- **Visualizzare il valore di una variabile locale precedentemente allocata:**
  ```bash
  echo $variable1
  ```
- **Inibire l'espansione dei metacaratteri glob (*, ?, []) tramite doppi apici:**
  ```bash
  echo "The glob characters are *, ? and [ ]"
  ```
- **Consentire l'espansione di una variabile all'interno di doppi apici:**
  ```bash
  echo "The path is $PATH"
  ```
- **Trattare l'intero input come testo letterale bloccando qualsiasi espansione con apici singoli:**
  ```bash
  echo 'The car costs $100'
  ```
- **Bloccare l'espansione di un singolo carattere tramite backslash consentendo quella di altre variabili:**
  ```bash
  echo The service costs \$1 and the path is $PATH
  ```
- **Iniettare l'output di un comando tramite sostituzione con backtick:**
  ```bash
  echo Today is `date`
  ```
- **Iniettare l'output di un comando tramite la sintassi moderna $(...):**
  ```bash
  echo Today is $(date)
  ```
- **Bloccare l'esecuzione della sostituzione di comandi racchiudendola tra apici singoli:**
  ```bash
  echo This is the command '`date`'
  ```
- **Eseguire l'escape dei backtick tramite backslash:**
  ```bash
  echo This is the command \`date\`
  ```
- **Eseguire la sostituzione di comandi all'interno di una stringa con doppi apici:**
  ```bash
  echo This is the command "`date`"
  ```
- **Confrontare l'espansione di pattern glob rispetto alla protezione con doppi apici:**
  ```bash
  echo D*
  echo "D*"
  ```
- **Visualizzare il percorso della home directory salvato nella variabile d'ambiente $HOME:**
  ```bash
  echo $HOME
  ```
- **Mostrare l'espansione della tilde per la home directory corrente e per utenti specifici:**
  ```bash
  echo ~ ~sysadmin ~root ~mail ~nobody
  ```
- **Testare l'espansione dei caratteri jolly visualizzando tutti gli elementi della cartella corrente:**
  ```bash
  echo *
  ```
- **Filtrare elementi che iniziano per un prefisso specifico e terminano con estensione:**
  ```bash
  echo /etc/r*.conf
  ```
- **Filtrare percorsi per estensione specifica tramite wildcard asterisco:**
  ```bash
  echo /etc/*.d
  ```
- **Filtrare file con lunghezza esatta specificando singoli caratteri con il punto interrogativo:**
  ```bash
  echo /etc/t???????
  ```
- **Combinare asterisco e punti interrogativi per cercare file con estensioni di esattamente tre caratteri:**
  ```bash
  echo /etc/*.???
  ```
- **Cercare file il cui nome inizia con uno specifico set di caratteri tra parentesi quadre:**
  ```bash
  echo /etc/[gu]*
  ```
- **Cercare file tramite intervallo alfabetico continuo tra parentesi quadre:**
  ```bash
  echo /etc/[a-d]*
  ```
- **Filtrare file che contengono almeno una cifra numerica nel nome:**
  ```bash
  echo /etc/*[0-9]*
  ```
- **Invertire e negare la selezione dei caratteri tra parentesi quadre tramite punto esclamativo:**
  ```bash
  echo /etc/[!a-t]*
  ```
- **Cercare elementi che terminano con una determinata lettera:**
  ```bash
  echo *s
  ```
- **Combinare punti interrogativi e asterisco per definire criteri di lunghezza minima e terminazione:**
  ```bash
  echo ?????*s
  ```
- **Filtrare elementi per intervallo alfabetico maiuscolo o negato:**
  ```bash
  echo [D-P]*
  echo [!D-P]*
  ```
- **Sopprimere l'avanzamento di riga finale per visualizzare un prompt interattivo:**
  ```bash
  echo -n "What is your name? "
  ```
- **Sopprimere il newline per accodare l'output di un comando successivo sulla stessa riga:**
  ```bash
  echo -n "the time is "
  ```

## ⚠️ Note e Particolarità

`echo` esiste tipicamente sia come comando integrato della shell (*shell builtin*) sia come binario autonomo `/bin/echo`. La modalità con cui gli argomenti vengono trattati (espansione variabili, globbing o sostituzione) dipende dalla tipologia di virgolette (*quoting*) o escape applicati.

## 🔗 Argomenti Correlati

- [[quoting-ed-escape]] · [[variabili-di-shell-e-ambiente]] · [[tipologie-di-comandi]] · [[gerarchia-del-filesystem]] · [[percorsi-assoluti-e-relativi]] · [[wildcard-e-globbing]] · [[cat]] · [[read]] · [[scripting-di-shell]]

