# Documentazione del Progetto: Gestione Biblioteca Scolastica

> **Come compilare questo template:** inserisci solo `{{DA COMPILARE: Nome e Cognome}}` e `{{DA COMPILARE: Classe}}`. Il resto del documento è già impostato come base per le prossime esercitazioni.

**Autore:** `{{DA COMPILARE: Alessandro Riillo}}`
**Classe:** `{{DA COMPILARE: 4e}}`
**Stato avanzamento:** Lezione 2 — Diagramma dei casi d'uso

---

## 1. Descrizione del Dominio e Obiettivi

Il sistema supporta la gestione di base di una biblioteca scolastica: consultazione del catalogo, gestione degli utenti (studenti e docenti) e registrazione di prestiti e restituzioni.

- **Contesto:** Gestione del catalogo, degli utenti e dei prestiti nella biblioteca scolastica.
- **Obiettivo principale:** Permettere la ricerca delle risorse e la registrazione/restituzione dei prestiti.

---

## 2. Requisiti del Sistema

### 2.1 Requisiti Funzionali (RF)

| ID | Requisito | Priorità |
| :--- | :--- | :--- |
| RF-01 | Ricercare una risorsa per titolo, autore o codice | Alta |
| RF-02 | Registrare un prestito verificando la disponibilità | Alta |
| RF-03 | Registrare la restituzione e aggiornare la disponibilità | Media |

### 2.2 Requisiti Non Funzionali (RNF)

| ID | Categoria | Requisito |
| :--- | :--- | :--- |
| RNF-01 | Usabilità | Interfaccia semplice e rapida da consultare |
| RNF-02 | Affidabilità | Coerenza dei dati sui prestiti attivi e sulle copie disponibili |

---

## 3. Diagramma dei Casi d'Uso
mermaid
flowchart LR
    Studente(["🎓 Studente"])
    Docente(["👩‍🏫 Docente"])
    Biblio(["👩‍🏫 Biblio"])
    
    subgraph SistemaBiblioteca ["Sistema Gestione Biblioteca Scolastica"]
        UC1(["Consultare catalogo e cercare risorse"])
        UC2(["Richiedere prestito"])
        UC3(["Registrare prestito"])
        UC4(["verifica conto"])
        UC5(["stabilisci rata"])
        UC6(["stabilisci durata"])
       
    end

    Studente --> UC1
    Studente --> UC2
    Docente --> UC1
    Docente --> UC2
    {{DA COMPLETARE: collega Biblio a UC1, UC3 e UC4}}

    UC2 -.->|"&lt;&lt;include&gt;&gt;"| UC5
    {{DA COMPLETARE: aggiungi <<include>> di UC3 verso UC5 e <<extend>> di UC6 verso UC4}}

    classDef actor fill:#1e3a8a,stroke:#3b82f6,color:#fff,stroke-width:2px;
    classDef usecase fill:#2563eb,stroke:#1d4ed8,color:#fff,stroke-width:2px;

    class Studente,Docente actor;
    class UC1,UC2,UC3 usecase;

---

## 4. Diagramma delle Classi
*(Da completare nella Lezione 3 con Mermaid)*

---

## 5. Diagramma di Sequenza
*(Da completare nella Lezione 4 con Mermaid)*

---

## 6. Diagrammi di Componente e Deployment
*(Da completare nella Lezione 5 con Mermaid)*