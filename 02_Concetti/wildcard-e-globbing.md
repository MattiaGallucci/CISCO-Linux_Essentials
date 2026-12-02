---
tags: [concept, linux, shell-scripting]
date: 2026-11-01
---

# 📚 Wildcard e Globbing

## 📖 Spiegazione

Il meccanismo delle wildcard (caratteri jolly o *globbing*) permette all'interprete di comandi (Bash) di cercare, filtrare e selezionare file e directory i cui nomi corrispondono a determinati pattern o schemi di testo. L'espansione dei metacaratteri viene gestita dalla shell prima del passaggio degli argomenti al comando finale.

## 🧩 Dettagli

### Metacaratteri Principali

| Carattere Jolly | Denominazione | Comportamento e Significato | Esempio Pratico |
| :--- | :--- | :--- | :--- |
| `*` | Asterisco | Rappresenta **zero o più caratteri qualsiasi**. | `ls -d /etc/s*` (trova qualsiasi file/directory che inizia con "s") |
| `?` | Punto interrogativo | Rappresenta **esattamente un singolo carattere qualsiasi**. | `ls -d /etc/????` (trova file/directory con nomi composti esattamente da 4 caratteri) |
| `[...]` | Parentesi quadre | Rappresenta **un singolo carattere specifico** scelto all'interno del gruppo indicato tra le parentesi. | `ls -d /etc/[abcd]*` (trova file/directory che iniziano per 'a', 'b', 'c' o 'd') |

### Classi di Caratteri, Intervalli ASCII e Negazione
- **Liste Discrete:** `[DP]*` corrisponde a elementi il cui nome inizia con la lettera 'D' o 'P'.
- **Intervalli Alfabetici e Numerici (Range):** Tramite il trattino `-`, si definisce un intervallo continuo ordinato in base alla tabella ASCII, ad esempio `[a-d]*` o `*[0-9]*`. Se si imposta un intervallo con ordine errato (es. `*[9-0]*`), il pattern risulta invalido e la shell non produce espansioni corrette.
- **Negazione (`!`):** Inserendo il punto esclamativo come primo carattere all'interno delle parentesi quadre, si inverte la selezione: `[!a-t]*` esclude tutti i file la cui iniziale è compresa tra 'a' e 't', mentre `[!DP]*` esclude quelli che iniziano per 'D' o 'P'.
- **Combinazioni Multiple:** I caratteri jolly possono essere combinati liberamente in posizioni arbitrarie:
  - Asterisco prefisso, suffisso o mediano: `*s` (termina per s), `D*n*s` (inizia per D, contiene n, finisce per s).
  - Punti interrogativi ripetuti per lunghezza esatta: `??????` (esattamente 6 caratteri), `D????????` (inizia per D con altri 8 caratteri, totale 9).
  - Pattern composti: `?????*s` (almeno 6 caratteri terminanti per s), `*.???` (estensioni di esattamente 3 caratteri).

### Espansione Preventiva della Shell e Dinamiche con `ls`
- **Espansione Preventiva:** La shell espande i caratteri glob prima ancora che il comando venga eseguito, sostituendo il pattern con l'elenco letterale dei file corrispondenti. `echo` è spesso usato per verificare visivamente l'espansione (`echo *`).
- **Differenza tra File e Directory:** Se `ls` riceve come argomento un file regolare, ne stampa il nome e i metadati. Se riceve una directory, ne sviscera ed elenca il *contenuto interno*.
- **Comportamento Misto:** Se un pattern glob restituisce contemporaneamente file regolari e directory (es. `ls /etc/ap*`), l'output mescola nomi di file e contenuti interni delle cartelle, risultando disorientante. Se il glob corrisponde a una sola directory (es. `ls /etc/x*`), `ls` mostra solo i file al suo interno, omettendo il nome della directory cercata.
- **Risoluzione tramite `-d`:** L'opzione `-d` (`ls -d pattern`) è fondamentale per inibire l'apertura ricorsiva del contenuto delle directory, trattandole come semplici elementi testuali.

## 🔗 Comandi Correlati

- [[ls]]
- [[echo]]
- [[quoting-ed-escape]]
- [[cp]]
- [[mv]]
- [[rm]]

