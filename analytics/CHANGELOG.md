# Changelog

## 0.6.0

- **Maak na deze update één back-up terwijl de app draait.** Een back-up zonder kopie terugzetten wist de huidige metingen en snoozes.
- De app stopt niet meer tijdens een back-up. Vooraf maakt hij een nagekeken kopie van de database; alleen die gaat mee.
- Na terugzetten pakt de app die kopie vanzelf op. Een database die er al is, wordt nooit overschreven.
- Een beschadigde database wordt herkend en gemeld. De app verandert er dan niets meer aan.
- Home Assistant kan met een sleutel lezen of alles goed gaat: laatste meting, back-up, verdichten en opruimen. Zonder sleutel staat dit uit. Zie de documentatie.
- Een mislukte back-up staat ook op de pagina.

## 0.5.0

- Snooze: zet een aandachtspunt stil met de knop naast het apparaat of op de detailpagina. 48 uur, 1 week of permanent.
- Een snooze geldt per apparaat en per reden. Komt er een andere reden bij, dan vraagt het apparaat gewoon weer aandacht.
- Nieuw filter "Snooze": wat is stil, tot wanneer, en ongedaan maken. Ook voor apparaten die niet meer in de lijst staan.
- Na afloop komt een aandachtspunt vanzelf terug als het nog speelt.
- De app verandert nog steeds niets in Home Assistant; een snooze staat alleen in de eigen opslag.
- De database wordt bij de eerste start omgezet. Terug naar een oudere versie kan alleen met de back-up van vóór deze update.

## 0.4.0

- Nieuwe pagina: één regel per apparaat, met batterij, signaal, laatst gezien en je eigen metingen bij elkaar.
- Wat aandacht vraagt staat bovenaan, met de reden erbij. Zoeken, filteren op ruimte en anders sorteren kan ook.
- Tik op een apparaat voor grafieken van 24 uur tot alles. Tijd zonder gegevens blijft zichtbaar leeg.
- Apparaten zonder naam in Home Assistant staan apart onderaan.
- De cijfers over het verzamelen staan nu onderaan, onder Status.
- De database wordt bij de eerste start omgezet. Terug naar een oudere versie kan alleen met de back-up van vóór deze update.

## 0.3.0

- Vult aan met wat Home Assistant nog weet: elke wijziging uit de historie (standaard ongeveer een week), en daarvoor uurstatistiek, zo ver als die teruggaat.
- Stond de app stil, dan haalt hij de gemiste wijzigingen alsnog op. Wat Home Assistant niet weet, blijft onbekend.
- Dit loopt rustig op de achtergrond. De statuspagina toont de voortgang, en per reeks de oudste datum.
- De database wordt bij de eerste start omgezet. Terug naar 0.2.0 kan alleen met de back-up van vóór deze update.

## 0.2.0

- Verzamelt batterij, linkkwaliteit en "laatst gezien", en alles met het label `analytics`.
- Bewaart elke wijziging 30 dagen, uurwaarden 2 jaar en dagwaarden altijd.
- Statuspagina met doorzoekbare lijst van de gekozen reeksen. Vervangt de testpagina.
- Vraagt nu toegang tot Home Assistant. De app leest alleen.
- Stopt kort tijdens een back-up, zodat de gegevens heel worden meegenomen.

## 0.1.0

- Eerste versie: toegangstest zonder data.
