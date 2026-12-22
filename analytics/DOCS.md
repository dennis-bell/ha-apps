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

## Aanvullen uit Home Assistant

De app begint niet leeg. Voor elke nieuwe reeks haalt hij op de achtergrond op wat Home Assistant nog heeft:

1. **Historie:** elke wijziging van de laatste dagen.
2. **Uurstatistiek** van vóór die tijd: minimum, gemiddelde en maximum. Ouder dan 2 jaar blijven alleen dagwaarden over.

Ook na stilstand van de app worden de gemiste wijzigingen opgehaald. De eerste keer duurt het ongeveer een kwartier tot een half uur. Fouten hierbij maken de status niet "Let op". De app probeert het later opnieuw, en na acht fouten zonder vooruitgang pas een dag later. De statuspagina toont dat; de app herstarten probeert het meteen.

**Goed om te weten**

- **Geen eindstand:** uurstatistiek zegt niet wat de waarde aan het eind van het uur was. Die staat dus als onbekend. Gebruik daar minimum, gemiddelde of maximum. Bij een meterstand is het andersom: dan is er alleen een eindstand.
- **Uur zonder statistiek:** onbekend.
- **Eerste uur met losse wijzigingen:** telt pas vanaf de eerste wijziging.
- **Home Assistant stond zelf stil:** in zijn eigen historie is dat niet te zien; daar loopt de laatste waarde door. Merkte de app zelf een gat op waarin Home Assistant herstartte, dan blijft de tijd vanaf de laatste bewezen wijziging tot die herstart onbekend. Bij een sensor die zelden verandert kan dat lang zijn. Alleen de laatste herstart in zo'n gat is te herkennen.
- **"Laatst gezien"** heeft geen statistiek, dus alleen de historie van de laatste dagen.
- **Andere eenheid:** historie in een andere eenheid dan nu wordt niet overgenomen.

## Rechten

De app krijgt toegang tot Home Assistant met beheerdersrechten; minder kan niet. De code kan alleen leesberichten sturen. Er gaat niets naar buiten.

## Opslag en back-up

- Alles staat in de eigen opslag van de app en gaat mee in back-ups van Home Assistant.
- Tijdens een back-up staat de app kort stil. Wijzigingen in die tijd haalt hij daarna op bij Home Assistant.
- **Alles wissen:** verwijder de app. Oude back-ups houden hun kopie.

## Als er "Let op" staat

De app probeert het zelf opnieuw. De laatste fout staat bovenaan de pagina. Is de schijf bijna vol (minder dan 500 MB vrij), dan stopt alleen het wegschrijven. Wijzigingen wachten in het geheugen, tot 100.000 stuks. Wat daar niet bij past, wordt onbekend.
