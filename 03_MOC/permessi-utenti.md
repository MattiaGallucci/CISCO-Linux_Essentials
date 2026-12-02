---
tags: [moc, linux, permessi-utenti]
date: 2026-10-28
---

# 🗺️ MOC - Permessi e Utenti

## 🐧 Comandi
- [[w]] - Mostra gli utenti attualmente connessi al sistema, l'uptime e i processi attivi.
- [[whoami]] - Visualizza il nome dell'utente correntemente autenticato ed operativo.
- [[chmod]] - Modifica i permessi di lettura, scrittura ed esecuzione di file e directory.
- [[last]] - Decodifica e visualizza lo storico degli accessi riusciti da `/var/log/wtmp`.
- [[lastb]] - Decodifica e visualizza i tentativi di login falliti da `/var/log/btmp`.
- [[su]] - Cambia utente nella sessione corrente, tipicamente per elevare i privilegi a `root`.
- [[sudo]] - Esegue un singolo comando con privilegi amministrativi usando la propria password.
- [[id]] - Mostra UID, GID primario e gruppi secondari di un utente.
- [[getent]] - Interroga database di sistema locali e di rete (`passwd`, `group`).
- [[who]] - Elenca gli utenti attualmente autenticati sul sistema.
- [[groupadd]] - Crea un nuovo gruppo locale nel sistema.
- [[groupmod]] - Modifica nome o GID di un gruppo esistente.
- [[groupdel]] - Elimina definitivamente un gruppo esistente.
- [[useradd]] - Crea un nuovo account utente o gestisce i valori predefiniti.
- [[passwd]] - Imposta o modifica la password di un account utente.
- [[chage]] - Visualizza o modifica le scadenze della password in `/etc/shadow`.
- [[usermod]] - Modifica le proprietà di un account utente esistente.
- [[userdel]] - Elimina un account utente dai database di sistema.
- [[groups]] - Elenca i gruppi di cui fa parte l'utente corrente.
- [[newgrp]] - Cambia temporaneamente il gruppo primario avviando una sub-shell.
- [[chgrp]] - Trasferisce la proprietà di gruppo di file o directory.
- [[chown]] - Modifica l'utente e/o il gruppo proprietario di file o directory.
- [[umask]] - Visualizza o imposta la maschera dei permessi predefiniti.

## 📚 Concetti
- [[sicurezza-e-privacy]] - Gestione degli accessi, hardening dell'account root, politiche password, firewalling e tracciamento web.
- [[account-utenti-e-gruppi]] - Tipologie di account, `/etc/passwd`, `/etc/shadow`, `/etc/group`, `su`/`sudo` e monitoraggio accessi.
- [[gestione-utenti-e-gruppi]] - UPG, `/etc/default/useradd`, `/etc/login.defs`, file orfani e ciclo di vita degli account.
- [[permessi-e-proprieta-file]] - Proprietà UID/GID, matrice `rwx` su file e directory, priorità, metodo simbolico/ottale e `umask`.

