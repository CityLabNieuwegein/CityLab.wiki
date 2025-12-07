# Pagina 1 Versie 2.1
## Section 1.1
## Bekijk A4 PDF: [hier](https://github.com/CityLabNieuwegein/CityLab/blob/main/WorkShops/Introductieworkshop%20lasersnijden/Laser%20Snijder%20A4.pdf)
## Diverse MarkDown Styling opties:
**Bold**<br>
*Italic*<br>
***Bold and Italic***<br>
>Quoted Text
## Geordende lijst
1. Eerste item
1. Tweede item
## Ongeordende lijst
- Eerste item
- Tweede item
## Images tonen.
Images eerst opslaan in de Repository en dan relatief linken<br>

## of
![TUX plaatje](./Images/tux.png)

## Clickable Image, ga naar Home Page

[![TUX plaatje](./Images/tux.png)](https://github.com/CityLabNieuwegein/CityLab/wiki)

[![TUX plaatje](./Images/tux.png)](./Home)

## Mermaid diagrams in Markdown
Versie van Mermaid in GitHub:
```mermaid
info
```
``` mermaid
  graph TB;
      A-->B
      A-->C;
      B-->D;
      C-->D;
      click C "https://github.com/CityLabNieuwegein/CityLab/wiki"
      click D "https://github.com/CityLabNieuwegein/CityLab/wiki/Vinyl-Snijden"
      click B "https://github.com/CityLabNieuwegein/CityLab/wiki/3D-Printen"
```
``` mermaid
---
config:
  theme: redux
  layout: fixed
  look: neo
---
flowchart LR
    A(["Welkom in het CityLab"]) --> B{"Welke machine?"}
    B --> C["Laser Snijder"] & D["Vinyl Snijder"] & E["3D Printer"]
    C --> C1["Inkscape"]
    C1 ----> C2["LightBurn"]
    D --> D1["Inkscape"]
    D1 --> D2["CutCreator"]
    E --> E1["Tinkercad"]
    E1 --> |microSD kaartje|E2["Cura"]

    
    style A stroke:#FFF9C4,fill:#FFFFFF,color:#00C853
    style B color:#D50000,fill:#FFCDD2
    style C color:#D50000,fill:#FFD600
    style C1 color:#D50000,fill:#FFD600
    style C2 color:#D50000,fill:#FFD600
    style D fill:#2962FF,color:#FFFFFF
    style D1 fill:#2962FF,color:#FFFFFF
    style D2 fill:#2962FF,color:#FFFFFF
    style E fill:#E1BEE7,color:#2962FF
    style E1 fill:#E1BEE7,color:#2962FF
    style E2 fill:#E1BEE7,color:#2962FF

    click E "https://github.com/CityLabNieuwegein/CityLab/wiki/3D-Printen"

    
    
```

## Terug naar [[start|Home]]

# Pagina 2
## Section 2.1
```mermaid
graph LR;
    A-->B;
    click A "./##section 3.1"
```
## Section 2.2
## Section 2.3
## Section 2.4

## Terug naar [[start|Home]]

# Pagina 3
## Section 3.1
```mermaid
graph TB;
    A-->B;
    click A "./##section 2.1"
```

## Section 3.2
## Section 3.3
## Section 3.4

## Terug naar [[start|Home]]

# Pagina 4
## Section 4.1
## Section 4.2
## Section 4.3
## Section 4.4

