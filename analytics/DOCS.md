# Analytics

Bewaart gekozen metingen langer dan Home Assistant zelf. De pagina is er alleen voor beheerders.

## Wat wordt bewaard

- **Altijd:** batterijpercentages, en van Zigbee2MQTT de linkkwaliteit en "laatst gezien".
- **Naar keuze:** geef een entiteit of apparaat het label `analytics`. Alleen getallen worden bewaard.
- **Nooit vanzelf:** de Companion-app, personen, locaties en camera's. Alleen met het label.

Een label toevoegen of weghalen werkt binnen een minuut. Na weghalen stopt het verzamelen; wat er al was, blijft staan.

## Hoe lang

| Soort | Bewaartermijn |
|---|---|
| Elke wijziging | 30 dagen |
| Per uur: minimum, gemiddelde, maximum, laatste | 2 jaar |
| Per dag: hetzelfde | Altijd |

Was een waarde niet beschikbaar of stond de app stil, dan wordt dat als onbekend bewaard, ook in de uur- en dagwaarden. Een uur of dag zonder regel is gelijk aan het einde van de regel ervoor: dezelfde waarde, of nog steeds onbekend.

Van "laatst gezien" wordt geen gemiddelde bewaard.

## Rechten

De app krijgt toegang tot Home Assistant met beheerdersrechten; minder kan niet. De code kan alleen leesberichten sturen. Er gaat niets naar buiten.

## Opslag en back-up

- Alles staat in de eigen opslag van de app en gaat mee in back-ups van Home Assistant.
- Tijdens een back-up staat de app kort stil. Wijzigingen in die tijd worden gemist en als gat gemarkeerd.
- **Alles wissen:** verwijder de app. Oude back-ups houden hun kopie.

## Als er "Let op" staat

De app probeert het zelf opnieuw. De laatste fout staat bovenaan de pagina. Is de schijf bijna vol (minder dan 500 MB vrij), dan stopt alleen het wegschrijven. Wijzigingen wachten in het geheugen, tot 100.000 stuks. Wat daar niet bij past, wordt onbekend.
