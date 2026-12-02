---
tags: [concept, linux, altro]
date: 2026-10-28
---

# 📚 Licenze Open Source

## 📖 Spiegazione

Inquadramento legale per la distribuzione e l'uso del software basato su tre pilastri: proprietà intellettuale (Ownership), modello di trasferimento economico (Money Transfer) e termini di licenza (Licensing). La struttura della licenza stabilisce i diritti d'uso, l'accesso al codice sorgente e gli obblighi di ridistribuzione.

## 🧩 Dettagli

### Modelli di Licenza Fondamentali
- **Licenze Proprietarie (Closed Source):**
  - Proprietà intellettuale trattenuta dall'azienda produttrice.
  - L'utente sottoscrive un contratto **EULA** (*End User License Agreement*).
  - Distribuzione limitata ai soli file binari eseguibili; accesso al sorgente precluso e divieto esplicito di *reverse engineering*.
- **Licenze Open Source:**
  - Il codice sorgente deve essere pubblicamente accessibile e liberamente modificabile.
  - Modello adottato dal kernel Linux (proprietà intellettuale di Linus Torvalds, rilasciato sotto licenza **GPLv2**).
  - La distribuzione del sorgente non consente profitto diretto sulla mera copia (salvo rimborso dei costi fisici di trasferimento).
  - Le modifiche distribuite devono mantenere la medesima licenza originaria.

### The Free Software Foundation (FSF)
- Fondata nel 1985 da Richard Stallman per promuovere il software libero.
- Il termine *free* indica libertà incondizionata (condividere, studiare, modificare il sorgente), non gratuità economica.
- **Copyleft:** principio legale che impone a chiunque modifichi o estenda un programma libero di rilasciare l'opera derivata con le medesime libertà e sotto la stessa licenza.
- Opposizione attiva ai brevetti software e alle tecnologie **DRM** (*Digital Rights Management*) negli standard aperti.
- Licenze principali: **GPLv2**, **GPLv3**, **LGPLv2**, **LGPLv3**.
- **Controversia Tivoization:** l'azienda TiVo impiegava Linux rilasciando il sorgente (come imposto da GPLv2), ma implementava blocchi hardware per impedire l'avvio di binari modificati da terzi. La FSF ha introdotto clausole restrittive anti-tivoization nella GPLv3; Linus Torvalds, non condividendo questa impostazione, ha mantenuto il kernel Linux sotto GPLv2.

### The Open Source Initiative (OSI)
- Fondata nel 1998 da Bruce Perens ed Eric Raymond per promuovere modelli di licenza meno restrittivi e rimuovere gli obblighi legati al copyleft.
- Non redige licenze proprie, ma certifica quelle conformi ai propri standard.
- **Licenze Permissive:**
  - Principali esempi: **BSD** (*Berkeley Software Distribution*) e **MIT**.
  - Consentono la ridistribuzione sia del sorgente sia dei binari, permettendo persino l'inclusione del codice in prodotti proprietari closed source.
  - Vincoli minimi: mantenimento delle note di copyright originali e divieto di implicare l'approvazione del creatore originale.

### Licenze Creative Commons (CC)
Progettate per opere dell'ingegno non eseguibili (documentazione, manuali, grafica), a differenza del Pubblico Dominio in cui l'autore rinuncia a qualsiasi diritto. Si basano sulla combinazione di quattro condizioni modulari:
- **BY (Attribution):** obbligo di accreditare il creatore originale.
- **SA (ShareAlike):** le opere derivate devono essere condivise con la stessa licenza (analogo al copyleft).
- **NC (NonCommercial):** divieto assoluto di utilizzo a scopo di lucro.
- **ND (NoDerivatives):** divieto di distribuire versioni alterate o modificate dell'opera.

#### Le Sei Licenze Principali e CC0
| Licenza | Caratteristiche |
| :--- | :--- |
| **CC BY** (Attribution) | Qualsiasi utilizzo consentito previo obbligo di attribuzione del titolare (analoga a BSD/MIT). |
| **CC BY-SA** (Attribution ShareAlike) | Variante copyleft; impone la condivisione delle opere derivate con la stessa licenza. |
| **CC BY-ND** (Attribution NoDerivs) | Ridistribuzione permessa, ma vieta modifiche o alterazioni dell'opera originale. |
| **CC BY-NC** (Attribution-NonCommercial) | Attribuzione obbligatoria; vieta qualsiasi utilizzo a fini commerciali. |
| **CC BY-NC-SA** (Attribution-NonCommercial-ShareAlike) | Uso non commerciale con vincolo di copyleft sulle opere derivate. |
| **CC BY-NC-ND** (Attribution-NonCommercial-NoDerivs) | Condivisione consentita solo per scopi non commerciali con divieto di modifiche. |
| **CC0** (No Rights Reserved) | Versione Creative Commons del Pubblico Dominio: rinuncia totale e incondizionata a ogni diritto d'autore. |

## 🔗 Comandi Correlati

N/D

