# Analytics

Bewaart gekozen metingen langer dan Home Assistant zelf. De pagina is er alleen voor beheerders.

## De pagina

Elke regel is een apparaat met al zijn metingen. Een entiteit zonder apparaat, zoals een helper, heeft een eigen regel. Tik op een regel voor de grafieken.

**Wat aandacht vraagt**

| Reden | Wanneer |
|---|---|
| Batterij laag | 15 % of minder |
| Batterij bijna leeg | 5 % of minder |
| Niet gezien | Langer dan 25 uur geen bericht. Sommige sensoren melden zich maar eens per dag; Zigbee2MQTT gebruikt voor batterijapparaten dezelfde grens. |
| Zwak signaal | Lager dan 40, op een schaal tot 255 |
| Geen waarde of niet bereikbaar | Langer dan een uur. Korter heet "Wacht op een waarde", want na een herstart van Home Assistant is dat normaal. |

- "Niet gezien" werkt alleen als de entiteit "Last seen" aanstaat. Zigbee2MQTT zet die bij veel apparaten standaard uit. Zet hem aan in Home Assistant, dan volgt de app hem vanzelf.
- Is de app zelf niet verbonden, of kan hij niets opslaan, dan telt de tijd tot het moment waarop dat nog wel lukte. Zo lijkt niet elk apparaat ineens stil.
- Heeft een apparaat meer batterijen, dan staat de laagste in de kolom en telt die bij het sorteren. De andere staan erbij onder hun eigen naam. Voor signaal en laatst gezien geldt hetzelfde.
- Geeft een bijna lege batterij geen waarde meer, dan blijft de laatste stand in de reden staan.

**Snoozen**

Tik op de knop met zZ naast een apparaat, of op "Snooze" op de detailpagina. Wat nu speelt staat al aangevinkt. Een tik op 48 uur, 1 week of Permanent slaat meteen op.

- Een snooze geldt voor één apparaat en de gekozen redenen: batterij, zwak signaal, niet gezien of geen waarde. "Niet bereikbaar" valt onder geen waarde. Heeft een apparaat meer batterijen, dan geldt hij voor allemaal.
- Speelt er nog een andere reden, dan blijft het apparaat bij "Aandacht" staan, met alleen die reden.
- Een snooze blijft stil tot hij afloopt, ook als het erger wordt. Een lage batterij die bijna leeg raakt, zie je dan dus niet bij "Aandacht".
- Na afloop komt het aandachtspunt terug als het nog speelt.
- 48 uur is altijd 48 uur, en 1 week 7 × 24 uur, ook als de klok wordt verzet.
- **Het filter "Snooze"** toont elk apparaat met een snooze, met "Ongedaan maken" erbij. Een apparaat met nog een andere reden staat ook bij "Aandacht". "Nu in orde" betekent dat het probleem weg is, dus misschien kan de snooze weg. "Nu niet bekend" betekent dat er geen waarde is om dat aan te zien.
- Kies je opnieuw een duur voor dezelfde reden, dan vervangt die de oude. "Ongedaan maken" haalt de snooze daarna helemaal weg; de oude komt niet terug.
- Hernoemen of een andere ruimte verandert niets aan een snooze. Krijgt een apparaat na opnieuw koppelen een nieuw id in Home Assistant, dan geldt de snooze niet meer.

**Apparaten zonder naam**

Heet een apparaat alleen `0x…`, dan heeft het nog geen naam. Het staat dan onderaan, met merk en type. Een naam geven: Instellingen → Apparaten en diensten → Apparaten → kies het apparaat → potlood. Kies daar ook een ruimte; dan kun je erop filteren. De pagina neemt het binnen een minuut over.

**Grafieken**

- De lijn is de waarde of het gemiddelde. Het vlak eromheen loopt van laagste tot hoogste.
- Gearceerd is onbekend: niet beschikbaar, of de app keek niet mee of kon niets opslaan. De grafiek loopt altijd door tot nu.
- Een lichte lijn betekent dat van die tijd maar een deel bekend is.
- Bij "Laatst gezien" zie je hoeveel uur het stil was. Een hoge punt is een lange stilte. Van oudere tijd bewaart de app per uur of dag alleen het eerste en laatste bericht. "Langste stilte" kan dan te laag zijn; dat staat erbij.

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

Ook na stilstand van de app worden de gemiste wijzigingen opgehaald. De eerste keer duurt het ongeveer een kwartier tot een half uur. Fouten hierbij maken de status niet "Let op". De app probeert het later opnieuw, en na acht fouten zonder vooruitgang pas een dag later. Dat staat onder Status; de app herstarten probeert het meteen.

**Goed om te weten**

- **Geen eindstand:** uurstatistiek zegt niet wat de waarde aan het eind van het uur was. Die staat dus als onbekend. Gebruik daar minimum, gemiddelde of maximum. Bij een meterstand is het andersom: dan is er alleen een eindstand.
- **Uur zonder statistiek:** onbekend.
- **Eerste uur met losse wijzigingen:** telt pas vanaf de eerste wijziging.
- **Home Assistant stond zelf stil:** in zijn eigen historie is dat niet te zien; daar loopt de laatste waarde door. Merkte de app zelf een gat op waarin Home Assistant herstartte, dan blijft de tijd vanaf de laatste bewezen wijziging tot die herstart onbekend. Bij een sensor die zelden verandert kan dat lang zijn. Alleen de laatste herstart in zo'n gat is te herkennen.
- **"Laatst gezien"** heeft geen statistiek, dus alleen de historie van de laatste dagen.
- **Andere eenheid:** historie in een andere eenheid dan nu wordt niet overgenomen.

## Rechten

De app krijgt toegang tot Home Assistant met beheerdersrechten; minder kan niet. De code kan alleen leesberichten sturen. Een snooze staat alleen in de eigen opslag van de app; Home Assistant merkt er niets van. Er gaat niets naar buiten.

## Opslag en back-up

- Alles staat in de eigen opslag van de app en gaat mee in back-ups van Home Assistant.
- Tijdens een back-up staat de app kort stil. Wijzigingen in die tijd haalt hij daarna op bij Home Assistant.
- **Alles wissen:** verwijder de app. Oude back-ups houden hun kopie.

## Als er "Let op" staat

De app probeert het zelf opnieuw. De laatste fout staat dan bovenaan de pagina. Is de schijf bijna vol (minder dan 500 MB vrij), dan stopt alleen het wegschrijven. Wijzigingen wachten in het geheugen, tot 100.000 stuks. Wat daar niet bij past, wordt onbekend.
