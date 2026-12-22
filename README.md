# Quiz App — Interactive Quiz Platform

Una web app interattiva e moderna per esercitarsi con domande a risposta multipla su vari ambiti (Economia Politica, Basi di Dati, Interazione Uomo-Macchina, Marketing, Sicurezza Informatica e Strategia d'Impresa). 

Il design mantiene l'estetica pulita, minimale e focalizzata sul contenuto ispirata a **Google Forms**, arricchita con ombre morbide, transizioni fluide e controlli moderni.

---

## 🚀 Caratteristiche Principali

*   **Estetica Google Forms Modernizzata**: Struttura a schede (card) bianche con bordi arrotondati, ombreggiature delicate e tipografia `Inter` + `Montserrat` su sfondo lavanda chiaro.
*   **Selezione Dataset Interattiva**: Griglia di tessere informative che indicano materia, sezione e numero di domande.
*   **Sezioni Dedicate & Ricerca**: Filtri rapidi per categoria (`Studio per Capitolo`, `Simulazione & Test Generali` e sezione dedicata `Strategia d'Impresa` con `Simulazione` e `Quiz Completo` da 173 crocette più `Risposte Dirette (Ripasso)` da 16 schede click-to-reveal) con barra di ricerca in tempo reale.
*   **Impostazioni Salvate in Locale**: Opzioni per mischiare domande, mischiare risposte e attivare la correzione istantanea, memorizzate tramite `localStorage`.
*   **Ottimizzazioni Frontend (Lazy Loading & Cache)**: I dataset JSON vengono scaricati in modo asincrono solo al momento del bisogno e messi in cache per percorso file per evitare richieste duplicate.
*   **Rendering LaTeX (MathJax)**: Supporto nativo integrato per formule matematiche complesse (es. relazioni in Basi di Dati).
*   **Feedback Visivo & Divertente**: Indicatore di avanzamento in tempo reale, valutazione chiara delle risposte (verde per le esatte, rosso per le errate) con badge stato e GIF di reazione in base al punteggio.

---

## 📁 Struttura del Progetto

```text
Quiz/
├── index.html                  # L'applicazione Web a pagina singola (HTML5/CSS3/JavaScript)
├── dataset/                    # Cartella contenente i dataset JSON per il quiz
└── src/                        # Risorse statiche dell'applicazione (GIF animate di reazione)
```

---

## 🛠️ Come Avviare l'Applicazione

A causa delle restrizioni di sicurezza dei browser moderni (CORS), non è possibile effettuare richieste `fetch()` asincrone per i file JSON locali se il file HTML viene aperto direttamente tramite doppio click (`file://`).

Per utilizzare l'applicazione localmente sul tuo computer:

1.  Apri una finestra del terminale all'interno della cartella principale del progetto.
2.  Avvia un server HTTP locale utilizzando Python (già preinstallato sulla maggior parte dei sistemi):
    ```bash
    python3 -m http.server 8000
    ```
3.  Apri il tuo browser web preferito e naviga all'indirizzo:
    ```text
    http://localhost:8000
    ```

---

## 📄 Licenza

Questo progetto è distribuito sotto la licenza MIT. Per maggiori dettagli, consulta il file [LICENSE](LICENSE).
