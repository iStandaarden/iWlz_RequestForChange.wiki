# Proces langs de overlegvormen: RFC Bespreking
Het RFC Bespreking proces geeft aan hoe een wijzigingsverzoek langs de drie overlegvormen, Referentiegroep, Werkgroep en Technisch Afstemmingsoverleg, gaat voor toetsing, uitwerking, bespreking en advies om uiteindelijk doorgevoerd te worden in een release of te laten vervallen.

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

nieuw
```mermaid
---
config:
    theme: default
    look: neo

---
stateDiagram-v2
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

Alle nieuw binnengekomen bevindingen en wijzigingsverzoeken en de kandidaat wijzigingsverzoeken die na ingebracht in één van de drie overlegvormen als ‘nog niet in aanmerking voor opname in de eerstvolgende release’ zijn beoordeeld komen op de **Backlog**. 

Een **wijzigingsverzoek** kan op één van drie overlegvormen worden besproken. In de reguliere **Referentiegroep**, de **Werkgroep (Bezorg)** of het **Technisch Afstemmingsoverleg (TEG)**.  

Het toedelen van een wijzigingsverzoek naar een overlegvorm gaat op basis van het onderwerp en de volgende criteria:

|     Implementatie: is het   onderwerp van de RFC geïmplementeerd?    |     Inhoud is:     |          |     Overlegvorm waar het in   behandeling komt    |
|---|---|---|---|
|     Ja    |     Functioneel en technisch    |     →    |     Referentiegroep    |
|     Ja    |     Alleen technisch    |     →    |     TEG    |
|     Nee    |     Functioneel en technisch    |     →    |     Werkgroep    |

Binnen elk van de drie overlegvormen wordt vervolgens hetzelfde RFC-proces gevolgd. Zie hiervoor de volgende paragraaf. Nadat een wijzigingsverzoek akkoord is bevonden voor een volgende release krijgt het de status “Doorvoeren iWlz”. 
Een Bevinding gaat in de basis niet langs één van de overlegvormen omdat een directe correctie is op de specificaties of implementatie. Hiervoor worden de direct betrokkenen van een bevinding door het Beheerteam geconsulteerd en gaat het naar “Doorvoeren iWlz”