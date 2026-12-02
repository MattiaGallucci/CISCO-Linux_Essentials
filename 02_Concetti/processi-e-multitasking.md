---
tags: [concept, linux, processi]
date: 2026-10-28
---

# 📚 Processi e Multitasking

## 📖 Spiegazione

In ambiente Linux, il Kernel opera come supervisore centrale delle risorse di sistema (CPU, memoria RAM e storage), astraendo ciascun programma in esecuzione sotto forma di processo e gestendone l'esecuzione concorrente tramite logiche di multitasking.

## 🧩 Dettagli

### Ruolo del Kernel e Gestione delle Risorse
- **Allocazione Risorse:** il Kernel assegna memoria, gestisce l'avvio e l'arresto dei programmi e smista l'output video o testuale.
- **Priorità e Stabilità:** stabilisce la priorità tra richieste concorrenti e può terminare forzatamente un'applicazione critica per preservare l'integrità del sistema operativo.
- **Strato di Astrazione (API):** isola l'hardware dalle applicazioni. I programmi comunicano tramite le API del Kernel, ignorando i dettagli fisici del supporto di memorizzazione (SSD, disco meccanico, filesystem di rete).
- **Gestione Memoria e Swapping:** astrae la memoria come blocco contiguo per ciascuna applicazione, occupandosi di rimappare i blocchi, condividere segmenti e trasferire su disco (*swapping*) i blocchi temporaneamente inattivi.

### Multitasking e Definizione di Processo
- **Multitasking:** rapida alternanza dei task sui processori. Quando un task consuma la quota di tempo CPU preassegnata, il Kernel lo mette in pausa consentendo l'avanzamento di un altro task, creando l'effetto di elaborazione simultanea.
- **Processo:** singola unità di lavoro tracciata e gestita dal Kernel. Il sistema non fa distinzioni gerarchiche interne tra software applicativo, servizi di rete o task di manutenzione: tutti operano come processi. Applicazioni complesse possono generare molteplici processi coordinati.

### Categorie di Software in Linux
- **Applicazioni Server:** software privo di interazione video diretta locale, dedicato all'elaborazione e fornitura di servizi a macchine client collegate in rete.
- **Applicazioni Desktop:** software a interazione diretta con l'utente (browser, editor, client email, suite d'ufficio).
- **Strumenti (Tools):** utilità di gestione, tool di configurazione hardware, interfacce a riga di comando e compilatori.

### Gerarchia dei Processi (PID, PPID e PID 1)
- Ogni processo attivo riceve un identificativo univoco (**PID**). Il processo capostipite avviato dal kernel al boot ha sempre **PID 1** (`/sbin/init` o `/lib/systemd/systemd`).
- Quando un processo ne avvia un altro, il creatore è il **Processo Padre** (*PPID*) e il processo creato è il **Processo Figlio**.
- Il limite massimo dei PID è consultabile in `/proc/sys/kernel/pid_max`.

### Load Average
- Indica il carico medio del sistema nell'ultimo minuto, negli ultimi 5 minuti e negli ultimi 15 minuti (visibile in `top` e `/proc/loadavg`).
- Va interpretato in base al numero di core della CPU (su single-core `1.0` indica carico al 100%; su quad-core `1.0` indica il 25%).

### Foreground, Background, Segnali e Priorità
- **Foreground vs Background:** Un comando avviato normalmente occupa il terminale in *foreground* (`Ctrl+C` lo termina, `Ctrl+Z` lo sospende). Aggiungendo `&` a fine comando lo si avvia in *background*, ottenendo un **Job ID** locale e un **PID** globale.
- **Segnali principali:** Il segnale `15` (**SIGTERM**, default di `kill` e `top`) richiede una chiusura pulita; il segnale `9` (**SIGKILL**) impone una terminazione forzata e immediata a livello di kernel.
- **Priorità (Niceness):** Varia da `-20` (priorità massima, modificabile solo da `root`) a `19` (priorità minima).

## 🔗 Comandi Correlati

- [[w]] · [[ps]] · [[pstree]] · [[top]] · [[jobs]] · [[fg]] · [[bg]] · [[kill]] · [[killall]] · [[pkill]] · [[pseudo-filesystem-proc-e-sys]]

