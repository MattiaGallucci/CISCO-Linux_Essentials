---
tags: [moc, linux, pacchetti-sistema]
date: 2026-10-28
---

# 🗺️ MOC - Pacchetti e Sistema

## 🐧 Comandi
- [[apt-get]] - Front-end CLI per distribuzioni Debian/Ubuntu per installare pacchetti e risolvere dipendenze.
- [[dpkg]] - Back-end a basso livello per la gestione diretta dei pacchetti `.deb` in Debian e derivate.
- [[rpm]] - Back-end per installare, aggiornare, interrogare e rimuovere pacchetti `.rpm`.
- [[yum]] - Front-end CLI per distribuzioni RPM (Red Hat, CentOS, Fedora) per gestire software e dipendenze.
- [[zypper]] - Gestore da riga di comando del sistema ZYpp in openSUSE e SUSE con supporto a direttive sintattiche abbreviate.
- [[uname]] - Stampa le informazioni relative al kernel del sistema operativo e all'hostname di rete.
- [[arch]] - Stampa l'architettura della CPU del sistema in uso.
- [[lscpu]] - Mostra informazioni dettagliate sulle caratteristiche fisiche e logiche della CPU.
- [[free]] - Visualizza la quantità totale, usata e disponibile di RAM e spazio di swap.
- [[lspci]] - Elenca i dispositivi collegati al bus PCI della scheda madre e i relativi driver.
- [[lsusb]] - Mostra l'elenco dei dispositivi e degli hub USB collegati al sistema.
- [[lsmod]] - Elenca tutti i moduli del kernel Linux attualmente caricati e le relative dipendenze.
- [[journalctl]] - Consulta i log di sistema gestiti da `systemd-journald`.
- [[dmesg]] - Visualizza i messaggi del kernel e dell'hardware dal ring buffer.
- [[sysctl]] - Legge e modifica in tempo reale i parametri del kernel esposti in `/proc/sys`.
- [[service]] - Gestisce avvio, arresto e riavvio dei servizi di sistema.

## 📚 Concetti
- [[kernel-e-gnu-linux]] - Architettura del sistema operativo GNU/Linux, ruolo del kernel e origini UNIX.
- [[distribuzioni-linux]] - Composizione delle distribuzioni (distro), ceppi storici e package manager.
- [[ciclo-di-vita-e-stabilita]] - Fasi di rilascio del software (Beta vs Stable), compatibilità retroattiva e modelli di supporto a lungo termine (LTS).
- [[gestione-dei-pacchetti]] - Architettura dei pacchetti software, divisione tra back-end e front-end, formati .deb/.rpm e privilegi richiesti.
- [[hardware-e-architetture-cpu]] - Componenti hardware fondamentali, architetture CPU (x86/x86_64), RAM/Swap, bus PCI/USB, driver e alimentazione.
- [[gestione-memoria-e-swap]] - Indirizzamento virtuale, Kernel/User space, buffers/cache, swap e OOM Killer.
- [[file-di-log-e-rotazione]] - Demoni di logging, directory `/var/log`, rotazione dei log e log binari.

