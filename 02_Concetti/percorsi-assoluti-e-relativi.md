---
tags: [concept, linux, file-directory]
date: 2026-11-01
---

# 📚 Percorsi Assoluti e Relativi

## 📖 Spiegazione

Un percorso (*path*) costituisce la rotta di navigazione fornita al sistema operativo per raggiungere un file o una directory all'interno della gerarchia, tramite una lista di nomi separati dal carattere forward slash `/`. A seconda del punto di partenza della risoluzione, si distinguono percorsi assoluti e percorsi relativi.

## 🧩 Dettagli

### Percorsi Assoluti
- **Punto di partenza fisso:** Forniscono la coordinata univoca ed esatta della destinazione partendo sempre dalla directory radice (`/`).
- **Sintassi obbligatoria:** Iniziano **sempre** con il carattere slash `/` (es. `/home/sysadmin/Documents/School/Art`, `/etc/hosts`, `/usr/share/doc`).
- **Indipendenza dal contesto:** Possono essere eseguiti da qualunque cartella ci si trovi, producendo sempre il medesimo risultato.

### Percorsi Relativi
- **Punto di partenza dinamico:** Calcolano il tragitto basandosi unicamente sulla directory di lavoro attuale (*working directory*).
- **Sintassi obbligatoria:** **Non iniziano mai** con il carattere slash `/` (es. `School/Art`, `bash`, `../dict`).
- **Discesa e Risalita rapida:** Evitano la digitazione di stringhe prolungate quando la destinazione è vicina alla posizione corrente.

### Scorciatoie e Voci di Sistema
- **Doppio Punto (`..`):** Rappresenta univocamente la directory genitrice o padre (il livello gerarchico immediatamente superiore rispetto alla cartella attuale). Può essere concatenato in sequenze relative complesse (es. `../../Downloads`) per risalire rami gerarchici e discendere contemporaneamente in rami paralleli.
- **Punto Singolo (`.`):** Rappresenta la directory corrente di lavoro. Viene impiegato frequentemente per l'esecuzione di script locali collocati nella cartella attuale (es. `./script.sh`).
- **Tilde (`~`):** Rappresenta la Home directory dell'utente corrente (`cd ~`). Se seguita direttamente da un nome utente (`~nomeutente`, es. `~root`, `~bob`), punta alla home directory dello specifico account indicato.

### File Nascosti (Dot Files)
- I file il cui nome inizia convenzionalmente con il carattere punto (`.`) sono considerati file nascosti (spesso file di configurazione utente come `.bashrc`, `.profile` o `.cache`).
- Vengono omessi dall'elenco standard del comando `ls` e possono essere visualizzati esplicitamente solo con l'opzione `-a`.
- All'interno di ciascuna directory sono sempre presenti almeno due file nascosti speciali gestiti dal file system: `.` (la directory stessa) e `..` (la directory padre).

## 🔗 Comandi Correlati

- [[cd]]
- [[pwd]]
- [[ls]]
- [[echo]]

