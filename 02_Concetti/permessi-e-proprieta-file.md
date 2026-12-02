---
tags: [concept, linux, permessi-utenti]
date: 2026-12-02
---

# 📚 Permessi e Proprietà dei File

## 📖 Spiegazione

Ogni file e directory in Linux appartiene a un **utente proprietario** (`UID`) e a un **gruppo proprietario** (`GID`), e dispone di una matrice di permessi che regola chi può leggere, scrivere o eseguire la risorsa.

## 🧩 Dettagli

### Matrice dei Permessi (`ls -l`)
I primi 10 caratteri indicano il tipo di file (1° carattere: `-`, `d`, `l`, `b`, `c`, `p`, `s`) seguito da 3 blocchi da 3 caratteri: **User** (`u`), **Group** (`g`), **Others** (`o`).

| Permesso | Sui File | Sulle Directory |
| :--- | :--- | :--- |
| **`r` (4)** | Visualizzare/copiare il contenuto. | Elencare i nomi dei file (`ls`). |
| **`w` (2)** | Modificare il contenuto. | Creare, cancellare o rinominare file (richiede sempre `x`). |
| **`x` (1)** | Eseguire come programma o script. | Attraversare la directory (`cd`) per accedervi. |

### Regole Fondamentali e Priorità
- **Directory padre:** I permessi delle directory padre (in particolare `x`) devono sempre essere soddisfatti prima di poter accedere ai file interni.
- **Ordine di priorità:** Il sistema controlla nell'ordine *User* → *Group* → *Others* e si ferma al primo blocco corrispondente (es. se il proprietario ha `---`, l'accesso gli è negato anche se `g` o `o` hanno `rwx`).
- **Umask:** Valore sottratto dai permessi massimi di base (`666` per i file, `777` per le directory) alla creazione (es. `umask 027` produce `640` sui file e `750` sulle directory).

## 🔗 Comandi Correlati

- [[chmod]] · [[chown]] · [[chgrp]] · [[umask]] · [[newgrp]] · [[groups]] · [[stat]] · [[ls]]
