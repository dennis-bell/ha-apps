# ha-apps

Index van eigen apps voor Home Assistant. Home Assistant leest hier welke apps en versies er zijn.

- **Wel:** naam, versie, instellingen, documentatie en changelog per app.
- **Niet:** de code en de images. Die zijn privé, dus zonder inloggegevens kun je deze apps niet installeren.
- Er staat hier niets over het huis waar ze draaien.

| App | Wat het is |
|---|---|
| Analytics | Bewaart gekozen metingen langer dan Home Assistant zelf |

## Toevoegen in Home Assistant

1. Voeg bij **Settings → Apps → Install app → menu → Registry credentials** de registry `ghcr.io` toe, met een GitHub-token dat alleen `read:packages` mag.
2. [Voeg deze repository toe](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fdennis-bell%2Fha-apps), of plak bij **Repositories** precies deze URL:

   `https://github.com/dennis-bell/ha-apps`

Zonder `/` of `.git` erachter: Home Assistant [leidt de app-ID af van de URL](https://contributors.home-assistant.io/apps/guides/repository/#the-repository-id). Een andere schrijfwijze of een nieuwe naam voor deze repo geeft een andere app met lege opslag. Hernoem deze repo dus niet.

## Een release

De versie hier mag pas omhoog als het image bestaat. Anders biedt Home Assistant een update aan die niet te downloaden is.

1. Merge de nieuwe versie in de privérepo en wacht tot het image gepubliceerd is.
2. Open hier een PR met dezelfde `config.yaml`, `DOCS.md` en `CHANGELOG.md`, letterlijk gekopieerd uit `analytics/` in de privérepo.
3. Draai in de privérepo de workflow **Index** op de branch van die PR. Die controleert of het image bestaat en of die drie bestanden gelijk zijn.
4. Merge na akkoord van de eigenaar.

Wijzigingen gaan altijd via een PR. Zet hier nooit tokens, adressen of gegevens van het huis neer.
