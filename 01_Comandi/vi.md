---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-10-28
---

# 🐧 vi

## 📖 Descrizione

Editor di testo da console standard dell'ambiente UNIX/Linux, preinstallato su quasi tutte le distribuzioni e strumento essenziale per l'amministrazione e la configurazione del sistema.

## 💻 Sintassi Base

```bash
vi [opzioni] [file]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Aprire o creare un file di testo con l'editor vi:**
  ```bash
  vi myfile
  ```
- **Creare o modificare uno script di shell con vi:**
  ```bash
  vi sample.sh
  ```

## ⚠️ Note e Particolarità

Presenta una ripida curva di apprendimento rispetto a editor basilari (quali Nano o Pico), offrendo funzionalità avanzate (la cui iterazione moderna potenziata è Vim). Risulta spesso l'unico editor disponibile operando nella modalità di recupero (recovery mode) di un sistema danneggiato.

### Modalità Operative di vi
- **Command Mode (Modalità Comando):** la modalità predefinita all'avvio. I tasti inviano istruzioni per navigazione, manipolazione del testo, salvataggio e uscita.
- **Insert Mode (Modalità Inserimento):** consente la digitazione e l'aggiunta di testo; si esce premendo `Esc`.

### Comandi Principali di vi in Modalità Comando
- **Ingresso in Insert Mode:**
  - `i` → inserimento prima del cursore.
  - `I` → inserimento a inizio riga.
  - `a` → inserimento (append) subito dopo il cursore.
  - `A` → inserimento a fine riga.
  - `o` → apre una nuova riga vuota sotto la riga corrente ed entra in inserimento.
  - `O` → apre una nuova riga vuota sopra la riga corrente ed entra in inserimento.
  - `cw` → elimina la parola dal cursore e passa in inserimento per cambiarla (*change word*).
- **Navigazione:**
  - `h`, `j`, `k`, `l` → sinistra, giù, su, destra.
  - `w` → inizio della parola successiva; `e` → fine della parola corrente; `b` → inizio della parola precedente.
  - `0` → inizio riga corrente; `$` → fine riga corrente.
  - `1G` → prima riga del file; `Shift+G` (o `G`) → ultima riga; `nG` (es. `3G`) → riga numero *n*.
- **Cancellazione e Modifica:**
  - `x` → elimina il carattere sotto il cursore (moltiplicabile: `4x`, `14x`).
  - `X` → elimina il carattere a sinistra del cursore (moltiplicabile: `5X`).
  - `dw` → cancella una parola (*delete word*, moltiplicabile: `2dw`).
  - `dd` → taglia l'intera riga corrente (moltiplicabile: `2dd`).
  - `D` (o `d$`) → elimina dal cursore fino a fine riga.
  - `~` → inverte maiuscolo/minuscolo del carattere sotto il cursore.
  - `J` → unisce la riga corrente con quella sottostante (moltiplicabile: `3J`).
- **Copia, Incolla e Annullamento:**
  - `yw` → copia la parola corrente in memoria (*yank word*).
  - `p` → incolla il testo tagliato/copiato sotto la riga corrente o dopo il cursore.
  - `P` → incolla prima del cursore.
  - `u` → annulla l'ultima operazione (*undo*, moltiplicabile: `2u`, `4u`).
- **Ricerca e Sostituzione:**
  - `/pattern` → cerca in avanti; `?pattern` → cerca all'indietro.
  - `n` → corrispondenza successiva; `N` → corrispondenza precedente.
  - `:%s/vecchio/nuovo/g` → sostituzione globale su tutto il file (*substitute*).
- **Salvataggio e Uscita (Comandi `:`):**
  - `:w` → salva senza uscire (*write*).
  - `:wq` oppure `:x` oppure `ZZ` → salva ed esce.
  - `:q!` → esce forzatamente scartando tutte le modifiche non salvate.
  - `:wq!` → forza salvataggio ed esce su file con permessi limitati.
  - `:w!` → forza il salvataggio su file di sola lettura.
  - `:e!` → scarta le modifiche e ricarica l'ultima versione del file da disco.

## 🔗 Argomenti Correlati

- [[ambienti-shell-ed-editor]] · [[nano]] · [[scripting-di-shell]]

