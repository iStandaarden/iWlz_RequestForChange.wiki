De volgende issue typen worden onderkend

## Bevinding

```mermaid
stateDiagram
  Bevinding
  style Bevinding fill:#D50000,color:#FFFFFF
```

Een **Bevinding** is een vaststelling op een situatie in de publicatie van het Informatiemodel (in ontwikkeling of lopend) of op de lopende implementatie daarvan die niet juist is en direct correctie behoeft om misverstanden te voorkomen. 

Bevindingen zijn te herkennen doordat ze worden voorafgegaan met een ‘B’ gevolgd door een uniek nummer en een korte omschrijving; _B#: <korte omschrijving>_. Daarnaast zijn ze van het **type Bevinding** en gemarkeerd met het **label Bevinding**. Het nummer is direct afgeleid van het issue-nummer.
 
Deze correctie kan inhouden een beschrijving van de juiste situatie of aanvullende afspraken op een situatie. 

**Belangrijk is dat een bevinding direct van toepassing is en in dat geval leidend is op de beschrijving in het Informatiemodel of op de implementatie.**
 
Een Bevinding krijgt de ‘**Milestone**’ van de Release waarop de bevinding van toepassing is. 

## Wijzigingsverzoek
```mermaid
stateDiagram
  Wijzigingsverzoek
```

Een **Wijzigingsverzoek** (ook wel Request for Change of kortweg RFC) is een gedocumenteerd voorstel voor een wijziging in de iWlz dat beoordeeld, goedgekeurd, gepland en geïmplementeerd moet worden volgens een gestructureerd proces.

Wijzigingsverzoeken zijn te herkennen aan ‘RFC’ in de titel gevolgd door een uniek nummer en een korte omschrijving waar het wijzigingsverzoek over gaat; _RFC#: <korte omschrijving>_. Daarnaast zijn ze van het **type Wijzigingsverzoek** en gemarkeerd met het **label Verbetering**. Het nummer is afgeleid van het jaar van indiening + het issue-nummer.

**Een wijzigingsverzoek is pas van kracht nadat de inhoud is goedgekeurd en gepubliceerd waarna het geïmplementeerd kan worden.**

Een wijzigingsverzoek krijgt de ‘**Milestone**’ van de release waarin deze geïmplementeerd zal worden. 

## Request for Comment
```mermaid
stateDiagram
  RFC: Request for Comment (RFC)
  style Bevinding fill:#FFFF00,color:#000000
```
Er zijn ook _Request for Comments_ (ook met RFC afgekort). _Request for Comments_ staan in een andere repository en zijn bedoeld voor het bespreken en introduceren van nieuwe infrastructurele ontwikkelingen of toepassingen in het iWlz Netwerkmodel.
 
Het proces van _Request for Comments_ verloopt anders en maakt verder geen onderdeel uit van deze handleiding. 

De _Request for Comments_ zijn ook te vinden in een GitHub project: https://github.com/orgs/iStandaarden/projects/5 

Een Request for Comment krijgt de ‘Milestone’ van de release waarin deze geïmplementeerd zal worden. 