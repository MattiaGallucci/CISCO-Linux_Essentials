---
tags: [concept, linux, file-directory]
date: 2026-11-01
---

# 📚 Gerarchia del Filesystem

## 📖 Spiegazione

In Linux ogni elemento del sistema è rappresentato come un file. L'architettura adotta una singola struttura ad albero unificata (a differenza dei sistemi basati su lettere di unità come `C:`), il cui vertice assoluto è la **Directory Radice** (*root directory*), rappresentata dal carattere slash `/`. Tutti i dispositivi fisici, partizioni e memorie di massa vengono montati come sottodirectory diramate dalla radice.

## 🧩 Dettagli

### Struttura ad Albero e Directory come File Speciali
- **Tutto è un file:** Anche le directory sono file speciali che contengono una lista di nomi di file associati ai rispettivi numeri di **inode** (gli identificatori unici che puntano ai blocchi in cui risiedono fisicamente i dati sul disco).
- **Directory Radice (`/`):** È il punto di origine da cui discendono tutti i percorsi del sistema operativo.
- **Montaggio delle Risorse:** Le partizioni e le periferiche non possiedono unità logiche separate, ma vengono rese accessibili innestandole all'interno dell'albero gerarchico.

### Home Directory
- Collocata di norma in `/home/<nomeutente>` (es. `/home/sysadmin`).
- Rappresenta l'ambiente di lavoro iniziale (*working directory*) assegnato all'utente al momento del login.
- È un'area privata e isolata: l'utente vi possiede diritti completi (creazione, modifica, eliminazione), mentre agli altri utenti non privilegiati è precluso l'accesso. Solo l'amministratore `root` può superare tali restrizioni.
- Viene indicata dalla scorciatoia tilde `~` (mentre `~utente` punta alla home dello specifico utente) ed è registrata nella variabile d'ambiente `$HOME`.

### Case-Sensitivity e Codifica dei Nomi
I nomi di file e cartelle in Linux sono rigorosamente *case-sensitive* (distinguono lettere maiuscole e minuscole): due o più entità denominate ad esempio `hello.txt`, `HELLO.txt` e `Hello.txt` sono considerate file completamente distinti e indipendenti nello stesso percorso. Lo standard di codifica dei caratteri utilizzato è **UTF-8**, storicamente basato sulla tabella ASCII.

### Tipologie di File
Il formato esteso di `ls -l` individua il tipo di entità tramite il primo carattere della riga:
- `-` → File regolare (file di testo, binari o dati).
- `d` → Directory (cartella speciale contenente elenchi di file).
- `l` → Link simbolico (collegamento ad un altro percorso, evidenziato con la freccia `->`).
- `s` → Socket di comunicazione di rete/interprocesso.
- `p` → Pipe con nome (named pipe / FIFO).
- `b` → Dispositivo a blocchi (*block device*, es. dischi e partizioni).
- `c` → Dispositivo a caratteri (*character device*, es. terminali e porte seriali).

### Convenzione Cromatica dell'Output
Quando la shell applica la colorazione automatica (`--color=auto`), i file vengono distinti visivamente:
- **Nero o Bianco:** File regolare.
- **Blu:** Directory.
- **Ciano:** Link simbolico.
- **Verde:** File eseguibile (programma).

### Filesystem Hierarchy Standard (FHS)
Lo standard FHS classifica le directory in base a due criteri incrociati:
- **Condivisibile (Shareable) vs Non Condivisibile (Not Shareable):** se la directory può essere montata in rete ed essere utilizzata da più macchine contemporaneamente.
- **Statica (Static) vs Variabile (Variable):** se il contenuto è destinato a rimanere invariato (es. eseguibili) o a cambiare frequentemente (es. log, caselle di posta).

Principali directory sotto la radice `/`:
- `/bin` e `/sbin`: binari essenziali per tutti gli utenti (`/bin`) e binari di sistema per `root` (`/sbin`).
- `/boot`: file indispensabili per l'avvio (kernel Linux e configurazioni del bootloader).
- `/dev`: file speciali che rappresentano l'hardware e i dispositivi fisici.
- `/etc`: file di configurazione globali di sistema.
- `/lib` e `/lib64`: librerie condivise (`.so`) essenziali per i binari di `/bin` e `/sbin`.
- `/media` e `/mnt`: punti di montaggio per supporti rimovibili (`/media`) e montaggi temporanei manuali (`/mnt`).
- `/opt`: percorso opzionale per software di terze parti.
- `/proc` e `/sys`: pseudo-filesystem virtuali gestiti dal kernel per processi e hardware.
- `/root`: home directory dell'utente `root`.
- `/srv`: dati per servizi specifici erogati dal sistema.
- `/tmp`: file temporanei (generalmente svuotata ad ogni riavvio).
- `/usr` e `/usr/local`: applicazioni e file multi-utente non essenziali per il boot (`/usr`) e software locale non gestito dal package manager (`/usr/local`).
- `/var`: dati variabili (log in `/var/log`, email in `/var/mail`, code di stampa in `/var/spool/cups`). Se `/var` satura lo spazio su disco senza essere su una partizione separata, può bloccare l'intero sistema.

## 🔗 Comandi Correlati

- [[cd]]
- [[pwd]]
- [[ls]]
- [[echo]]
- [[cp]]
- [[mv]]
- [[rm]]
- [[mkdir]]
- [[rmdir]]
- [[touch]]
- [[operazioni-su-file-e-directory]]

