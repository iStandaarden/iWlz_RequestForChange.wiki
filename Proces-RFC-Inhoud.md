# Proces over de inhoud: RFC Inhoud

Dit proces volgt de stadia van de inhoud van het wijzigingsverzoek. Van Backlog tot uiteindelijk implementatie in de volgende release of afwijzing.

```mermaid
---
config:
  theme: neutral
  look: classic
  layout: dagre
---
stateDiagram
  direction LR
    [*] --> Backlog
  Backlog --> Kandidaat
  state ProcesStatus {
    direction TB
    state candidate <<choice>>
    Kandidaat --> candidate
    candidate --> Uitwerken
    Uitwerken --> Bespreken
    state readiness <<choice>>
    Bespreken --> readiness
    readiness --> Uitwerken
    readiness --> Gereed
    readiness --> Vervallen
    candidate
    Kandidaat
    Uitwerken
    Bespreken
    readiness
    Gereed
  }
  readiness --> Backlog
  candidate --> Backlog
  Gereed --> Verwerkt
  Verwerkt --> Geimplementeerd
  Geimplementeerd --> [*]
  Vervallen --> [*]
  ProcesStatus: RFC Bespreking in overlegvormen
  style Kandidaat fill:#E1BEE7
  style Uitwerken fill:#FFD600
  style Bespreken fill:#BBDEFB,color:none
  style Gereed fill:#00C853
  style Vervallen fill:#D50000,color:#FFFFFF
  style Verwerkt fill:#AA00FF,color:#FFFFFF
  style Geimplementeerd fill:#2962FF,color:#FFFFFF
```

Op de **Backlog** komen de nieuw binnengekomen bevindingen en wijzigingsverzoeken en de kandidaat wijzigingsverzoeken die na ingebracht in één van de drie overlegvormen als ‘nog niet in aanmerking voor opname in de eerstvolgende release’ zijn beoordeeld. Hierdoor komen ze weer terug op de Backlog.

Telkens wanneer er een release is geweest worden backlog items weer **Kandidaat** gesteld voor opname in de volgende release. Een Kandidaat wijzigingsverzoek kan of weer teruggeplaatst worden naar de Backlog indien niet relevant of opgenomen worden voor verdere uitwerking. 

Status **Uitwerken** geeft aan dat het wijzigingsverzoek onderhevig is aan wijzigingen door de het onderhanden is voor verdere analyse en uitwerking. Het wijzigingsverzoek is wel inzichtelijk, maar review heeft in die status weinig zin doordat de inhoud kan wijzigen. 

Wanneer het wijzigingsverzoek de status **Bespreken** heeft, staat het ter bespreking op de agenda van het eerstvolgende overleg moment van de overlegvorm waar het wijzigingsverzoek onder valt (zie hiervoor paragraaf 3.3).  De inhoud is dan ‘bevroren’ omdat er of aanvullende vragen zijn of omdat de inhoud volledig is en ter toetsing is. Moeten er nog aanpassingen plaatsvinden in de oplossing dan gaat het wijzigingsverzoek weer terug naar **Uitwerken**. 

Is de inhoud van het wijzigingsverzoek volledig en wordt er een oplossingsrichting gekozen en de release (**Milestone**: zie paragraaf 4.3) is vastgesteld dan krijgt het wijzigingsverzoek verzoek de status **Gereed**. 

Het kan ook zijn dat er geen relevantie meer is voor het wijzigingsverzoek. Dan krijgt het wijzigingsverzoek de status Vervallen.

Afhankelijk van welke release (zie milestones) het wijzigingsverzoek met status Gereed valt, krijgt het wijzigingsverzoek de status **Verwerkt** wanneer de inhoud is verwerkt in de producten van het informatiemodel en vervolgens de status **Geïmplementeerd** wanneer de release uiteindelijk in gebruik is genomen. 


```mermaid
---
config:
    theme: default
    look: neo
---
stateDiagram
direction LR
    [*] --> backlog:01

    state "Backlog" as backlog
    state grpchoice <<choice>>
    note left of grpchoice : Bevinding of ander type?

    bevinding: Bevindingen worden direct opgelost

    backlog --> grpchoice : 02
    grpchoice --> bevinding : 03b - Bevinding
    grpchoice --> backlog: 03c - geen prio

    state "Advies: Referentiegroep / Werkgroep / TAO" as adviesgrp {
        state "Kandidaat" as kandidaat
        state "Bespreken" as bespreken
        state "Uitwerken" as uitwerken
        state "Gereed" as gereed
        state "Vervallen" as vervallen
        
        state refgrp <<choice>>
        note left of refgrp : Bespreking in adviesgroep

        kandidaat --> refgrp 
        uitwerken --> bespreken
        bespreken --> refgrp

        refgrp --> gereed : 04a
        refgrp --> uitwerken : 04b
        refgrp --> vervallen : 04c

        vervallen --> [*] : afgesloten
    }

    state besluit <<choice>> 
    note left of besluit : Besluit of issue in voorgestelde Publicatie (Milestone) kan worden opgenomen
        grpchoice --> kandidaat : 03a - RFC
        refgrp --> backlog : 04d
        gereed --> besluit
        besluit --> backlog : 05b

    state "Akkoord" as akkoord
    state "☑️ Gepubliceerd   ." as gepubliceerd
    state "Besluit: Stuurgroep / Koplopersoverleg" as besluitgrp {
        besluit --> akkoord : 05a
        akkoord --> inplannen : 06b

        inplannen: Inplannen
        inplannen: - Implementatiemoment
        inplannen: - Implementatiedatum
    }

    bevinding --> gepubliceerd
    akkoord --> gepubliceerd : 06a
    gepubliceerd --> [*] : afgesloten
    
    %% kleuren
    classDef dash_lightgreen stroke-width:4px,stroke-dasharray:5,fill:#C8E6C9,stroke:#00C853;
    classDef grey fill:#D3D3D3,stroke:#333
    classDef red fill:#FF4500,stroke:#333
    classDef green fill:#3CB371,stroke:#333
    classDef purple fill:#E1BEE7,stroke:#333
    classDef blue fill:#BBDEFB,stroke:#333
    
    class bevinding dash_lightgreen
    class backlog grey
    class kandidaat grey
    class uitwerken grey
    class bespreken grey
    class vervallen red
    class gereed blue
    class akkoord green
    class gepubliceerd purple
    class inplannen grey   
```
```mermaid

```mermaid
---
config:
  theme: neutral
  look: classic
  layout: dagre
---
stateDiagram
  direction LR
  state issue_type <<choice>>
  state RFCInhoud {
    direction TB
    state rfc_type <<choice>>
    rfc_type --> Referentiegroep
    rfc_type --> Werkgroep
    rfc_type --> TEG
    state rfc_decision <<choice>>
    Referentiegroep --> rfc_decision
    Werkgroep --> rfc_decision
    TEG --> rfc_decision
    rfc_decision --> Doorvoeren
    rfc_decision --> Vervallen
    rfc_type
    Referentiegroep
    Werkgroep
    TEG
    rfc_decision
    Doorvoeren
  }
  [*] --> Backlog
  Backlog --> issue_type
  issue_type --> Wijzigingsverzoek
  issue_type --> Bevinding
  Wijzigingsverzoek --> rfc_type
  Bevinding --> rfc_decision
  
  Doorvoeren --> [*]
  Vervallen --> [*]
  Doorvoeren:Doorvoeren iWlz
  RFCInhoud:Status verloop RFC Inhoud
  style Referentiegroep fill:#2962FF
  style Werkgroep fill:#FFD600
  style TEG fill:#FF6D00
  style Doorvoeren fill:#FFCDD2
  style Wijzigingsverzoek fill:#00C853
  style Bevinding,Vervallen fill:#D50000,color:#FFFFFF
```