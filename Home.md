Proces Wijzigingsverzoek en Bevinding iWlz

Beschrijving van het proces van **Wijzigingsverzoeken (RFC)** en **Bevindingen (B)** voor de **iStandaard iWlz**.

# De definitie van een release:

> [!NOTE]
> **Een RELEASE is: 'Een nieuwe versie van een informatiestandaard die wordt uitgebracht en geïmplementeerd in het betreffende domein<sup>1</sup>.**

Het releaseproces is het proces dat tot leidt tot een release. Onderdeel daarvan is het proces voor afhandelen van wijzigingsverzoeken en bevindingen.
In dit hoofdstuk de beschrijving van dat proces.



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



---
<sup>1</sup> Bron: https://www.istandaarden.nl/over-istandaarden/releasebeheer-istandaarden/releaseproces