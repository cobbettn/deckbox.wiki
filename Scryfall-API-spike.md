using the scryfall API:

we can use this page to form query strings:

https://scryfall.com/docs/syntax

here are some examples that might be helpful (based off of the deck editor mockup)

**searching for a card:**
https://api.scryfall.com/cards/search/?q=[CARDNAME]

**searching for a set**
https://api.scryfall.com/cards/search/?q=s%3A[SET]

**searching for a color:**
https://api.scryfall.com/cards/search/?q=c%3A[COLOR]

**searching for a card type:**
https://api.scryfall.com/cards/search/?q=type%3A[CARDTYPE]

these can be chained together with "+"

**for example: a search for red enchantments:**
https://api.scryfall.com/cards/search/?q=type%3Aenchantment+c%3Ared

**Rate-Limiting:**
Scryfall asks  that users keep 50 – 100 milliseconds between each request. Just something to keep in mind. When retrieving data for a users deck for example, we should make sure to limit our request instead of battering their api with a request per card. There is a collection endpoint that we can use be kind to scryfall. This endpoint enforces a 75 card maximum which fits the 60 main / 15 sideboard. If Deckbop evolves to allow commander or cubes, we can split our requests into 75 card chunks.

Another interesting option: https://scryfall.com/docs/api/bulk-data