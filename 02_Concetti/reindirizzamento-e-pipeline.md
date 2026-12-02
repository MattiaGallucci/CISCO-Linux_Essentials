---
tags: [concept, linux, testo-pipe]
date: 2026-11-08
---

# 📚 Reindirizzamento e Pipeline

## 📖 Spiegazione

Nei sistemi Linux, l'esecuzione di qualsiasi comando nel terminale fa riferimento a tre canali (stream) di comunicazione standard identificati da specifici numeri interi detti descrittori di file (*File Descriptors*). Il reindirizzamento di Input/Output (I/O) permette di deviare questi flussi verso file o sorgenti arbitrarie, mentre la pipeline (`|`) consente di collegare direttamente l'output di un programma come input del successivo, permettendo la concatenazione modulare degli strumenti da riga di comando.

## 🧩 Dettagli

### I Tre Stream Standard

| Nome Flusso | Canale / Descrittore | Sorgente / Destinazione Predefinita | Descrizione |
| :--- | :---: | :--- | :--- |
| **STDIN** (*Standard Input*) | `0` | Tastiera | Flusso di dati in ingresso al comando |
| **STDOUT** (*Standard Output*) | `1` | Schermo / Terminale | Output normale e corretto generato dal comando |
| **STDERR** (*Standard Error*) | `2` | Schermo / Terminale | Messaggi di errore generati durante l'esecuzione |

### Operatori di Reindirizzamento dell'Output

- `> file`: Reindirizza lo **STDOUT** (Canale 1) all'interno di un file. **Attenzione (Sovrascrittura/Clobbering):** Se il file esiste già, il suo contenuto precedente viene completamente cancellato e rimpiazzato dal nuovo output.
- `>> file`: Accoda (**append**) lo **STDOUT** alla fine del file, preservando intatto il contenuto preesistente.
- `2> file`: Reindirizza specificamente lo **STDERR** (Canale 2) verso un file, lasciando lo STDOUT a schermo.
- `&> file`: Reindirizza **sia STDOUT che STDERR** verso lo stesso identico file (gli errori vengono posizionati in cima seguiti dai dati corretti).
- `> file 2>&1`: Forma equivalente a `&>` (reindirizza il Canale 2 verso la stessa destinazione già associata al Canale 1).
- `> out.txt 2> err.txt`: Separa simultaneamente lo STDOUT e lo STDERR instradandoli su due file differenti nella medesima riga di comando.

### Reindirizzamento dello Standard Input

- `< file`: Istruisce la shell a leggere i dati dal file indicato e a iniettarli come **STDIN** del comando anziché attendere l'input digitato da tastiera. È indispensabile per strumenti come `tr` che non accettano percorsi di file come argomenti diretti.
- `cat > file`: Permette di catturare il testo digitato direttamente da tastiera sullo STDIN e scriverlo all'interno di un file fino all'interruzione del flusso (`Ctrl+D` o `Ctrl+C`).

### Pipeline a Riga di Comando (`|`)

- Il carattere pipe `|` preleva lo **STDOUT** del comando alla sua sinistra e lo immette come **STDIN** del comando alla sua destra.
- Permette di creare catene di elaborazione arbitrarie (es. `cat /etc/passwd | cut -d: -f1 | sort | more`).
- **Ordine sequenziale:** Ogni stadio della pipeline riceve esclusivamente l'output elaborato dallo stadio immediatamente precedente; invertire la posizione dei comandi (es. `nl | tail` rispetto a `tail | nl`) produce risultati logici differenti.

## 🔗 Comandi Correlati

- [[cat]]
- [[echo]]
- [[tr]]
- [[head]]
- [[tail]]
- [[nl]]
- [[sort]]
- [[wc]]
- [[cut]]
- [[more]]
- [[less]]
- [[find]]
- [[grep]]

