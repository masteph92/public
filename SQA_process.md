### Strategische Planung
```mermaid
flowchart LR
    subgraph Planung ["Strategische Planung"]
        A["Ziele definieren"] --> B["Stakeholder-Input sammeln"]
        B --> C["Roadmap erstellen"]
        C --> D{"Freigabe?"}
        D -->|Ja| E["Projektauftrag freigeben"]
        D -->|Nein| C
    end
    E --> F["Ende: Nächstes Quartal"]
```

### Marketing und Vertrieb
```mermaid
flowchart LR
    subgraph Marketing ["Marketing und Vertrieb"]
        A["Kampagnen planen"] --> B["Feedback sammeln"]
        B --> C{"Metriken OK?"}
        C -->|Ja| D["Downloads messen"]
        C -->|Nein| E["Anpassungen"]
        E --> D
    end
    D --> F["Ende: Optimieren"]
```

### Produktentwicklung und Design
```mermaid
flowchart LR
    subgraph Entwicklung ["Produktentwicklung und Design"]
        A["User Stories"] --> B["Mockups validieren"]
        B --> C["Review <2s"]
        C --> D{"Sprint done?"}
        D -->|Ja| E["Code pushen"]
        D -->|Nein| B
    end
    E --> F["Ende: Nächster Sprint"]
```

### Deployment
```mermaid
flowchart LR
    subgraph Deployment ["Deployment"]
        A["Commit Git"] --> B["Tests & Build"]
        B --> C{"Quality Gates?"}
        C -->|Ja| D["Canary-Release"]
        C -->|Nein| E["Rollback"]
        E --> B
        D --> F["Produktion"]
    end
    F --> G["Ende: Release"]
```

### Monitoring und Support
```mermaid
flowchart LR
    subgraph Monitoring ["Monitoring und Support"]
        A["Metriken tracken"] --> B["Incidents melden"]
        B --> C{"Priorisieren?"}
        C -->|Ja| D["Fix in Sprint"]
        C -->|Nein| E["Berichte"]
        E --> D
    end
    D --> F["Ende: Stabilität"]
```

### Kundenzufriedenheit und Feedback
```mermaid
flowchart LR
    subgraph Feedback ["Kundenzufriedenheit und Feedback"]
        A["Umfrage NPS"] --> B["Analysieren ≥90%"]
        B --> C{"Anpassungen?"}
        C -->|Ja| D["Backlog priorisieren"]
        C -->|Nein| E["Feature testen"]
        E --> D
    end
    D --> F["Ende: Nutzerbindung"]
```

### Sonstige Prozesse aus dem Softwarehaus
```mermaid
flowchart LR
    subgraph Sonstiges ["Sonstige Prozesse"]
        A["Compliance-Checks"] --> B["DSGVO-Prüfung"]
        A --> C["Audit"]
        A --> D["Incident-Response"]
        B --> E["APIs integrieren"]
        C --> E
        D --> E
    end
    E --> F["Ende: Sicherer Betrieb"]
```
