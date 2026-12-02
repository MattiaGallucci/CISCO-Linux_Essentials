---
tags: [concept, linux, processi]
date: 2026-12-02
---

# 📚 Pseudo-filesystem /proc e /sys

## 📖 Spiegazione

Gli **pseudo file system** appaiono all'utente come normali alberature di file e cartelle su disco, ma in realtà **esistono esclusivamente nella memoria RAM**. Il kernel li utilizza per esporre in tempo reale informazioni sui processi attivi (`/proc`) e sull'hardware di sistema (`/sys`).

## 🧩 Dettagli

### La Directory `/proc`
- **Directory numerate (PID):** Ogni numero corrisponde al **PID** di un processo attualmente in esecuzione. Al loro interno risiedono file con i dettagli sull'uso della memoria e sulla configurazione del processo (es. `cmdline`, che mostra il comando originario usato per lanciarlo).
- **File informativi del kernel:**
  - `/proc/cmdline`: parametri e istruzioni passate al kernel durante la fase di avvio.
  - `/proc/meminfo`: dettagli approfonditi sull'uso della memoria.
  - `/proc/modules`: elenco dei moduli (driver) attualmente caricati nel kernel.
  - `/proc/loadavg`: valori grezzi del Load Average di sistema.
  - `/proc/cpuinfo` e `/proc/devices`: informazioni su CPU e dispositivi.

### Modifica a caldo tramite `/proc/sys`
- La maggior parte dei file in `/proc` è a sola lettura, ma i file in `/proc/sys` possono essere modificati da `root` per alterare in tempo reale il comportamento del kernel (es. `/proc/sys/kernel/pid_max` o `/proc/sys/net/ipv4/icmp_echo_ignore_all`).
- **Non bisogna mai usare un editor di testo** per aprirli o modificarli: si usano `cat` per leggere, `echo` (reindirizzato) o `sysctl` per modificare.
- Le modifiche manuali sono temporanee; per renderle permanenti al riavvio si configura il file `/etc/sysctl.conf`.

## 🔗 Comandi Correlati

- [[ps]] · [[top]] · [[free]] · [[sysctl]] · [[cat]] · [[echo]] · [[ls]]
