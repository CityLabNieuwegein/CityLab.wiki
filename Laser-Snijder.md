# Pagina 1 Versie 2.1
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
```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```
```mermaid
---
config:
  theme: redux
  layout: fixed
  look: neo
---
flowchart LR
    A(["Welkom in het CityLab"]) --> B{"Welke machine?"}
    B --> C["Laser Snijder"] & D["Vinyl Snijder"] & n1["3D Printer"]
    n15[" "] --> n3["Inkscape"]
    n16[" "] --> n4["Tinkercad"]
    n17[" "] --> n5["CutCreator"]
    n18[" "] --> n7["Cura"]
    n20[" "] --> n19["Inkscape"]
    n21[" "] --> n6["LightBurn"]
    n8[" "]
    n11[" "]
    n12[" "]
    n13[" "]
    n14[" "]

    n15@{ shape: anchor}
    n3@{ shape: proc}
    n16@{ shape: anchor}
    n4@{ shape: proc}
    n17@{ shape: anchor}
    n5@{ shape: proc}
    n18@{ shape: anchor}
    n7@{ shape: proc}
    n20@{ shape: anchor}
    n19@{ shape: proc}
    n21@{ shape: anchor}
    n6@{ shape: proc}
    n8@{ shape: anchor}
    n11@{ shape: anchor}
    n12@{ shape: anchor}
    n13@{ shape: anchor}
    n14@{ shape: anchor}
    style A stroke:#FFF9C4,fill:#FFFFFF,color:#00C853
    style B color:#D50000,fill:#FFCDD2
    style C color:#D50000,fill:#FFD600
    style D fill:#2962FF,color:#FFFFFF
    style n1 fill:#E1BEE7,color:#2962FF
    style n3 fill:#2962FF,color:#FFFFFF
    style n4 fill:#E1BEE7,color:#2962FF
    style n5 fill:#2962FF,color:#FFFFFF
    style n7 fill:#E1BEE7,color:#2962FF
    style n19 fill:#FFD600,color:#D50000
    style n6 fill:#FFD600,color:#D50000
```

## Terug naar [[start|Home]]