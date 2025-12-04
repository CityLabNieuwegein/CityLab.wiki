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
''''mermaid
stateDiagram-v2
    [*] --> select_date
    select_date --> select_time
    select_time --> current_status
    current_status --> cancel: status_available
    current_status --> [*]: status_over
    cancel --> [*]

## Terug naar [[start|Home]]