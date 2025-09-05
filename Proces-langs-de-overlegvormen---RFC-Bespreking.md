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