![Inscryption card hand](https://www.slantmagazine.com/wp-content/uploads/2021/10/inscryption.jpg)
![Inscryption card hand choose card](https://lh3.googleusercontent.com/-s1xsMi41CJs/YVGTLgPLNVI/AAAAAAAAfU0/9VyS_YAjEyUl5ZsQ6zCKdp6cu2KS3ljrwCLcBGAsYHQ/w1200-h630-p-k-no-nu/inscryption-770x433.jpg)
![Monster Train Card Hand](https://cdn.cloudflare.steamstatic.com/steam/apps/1102190/ss_e8c89175e27943e0b55b6e6155e23bdb7d2e1247.1920x1080.jpg?t=1634239500)
![Iris and the giant gif](https://cdn.akamai.steamstatic.com/steam/apps/1127610/extras/IRIS_Apercu.gif?t=1630059111)
![Slay the Spire Card Hand](https://cdn.geekwire.com/wp-content/uploads/2018/02/SlayTheSpire-2018-01-26-15-03-54-16-1260x709.jpg)
![Slay the Spire Selected Card](https://cdn.cloudflare.steamstatic.com/steam/apps/646570/ss_01aa3e7759e457bfbf2422f31c325d7b3ba8a6eb.1920x1080.jpg?t=1592339399)
![Calm the Clutter Cards](https://img.itch.zone/aW1hZ2UvNzM4NjE2LzQxMTk1NjIucG5n/original/85rp5r.png)

## Card Bar

Visually it would be nice to have cards that fan out, but initially it's probably best to have the cards show like Iris and the Giant. This means there will only be space for a limited number of cards, or perhaps they could be in a scroll view allowing you to swipe to view more cards if there were too many. Hopefully this will be the fastest and easiest to implement so we can get started on other things.

When you select a card it could raise to the centre of the screen (see second slay the spire image). In this mode you can thoroughly inspect the card, flip it and choose to play it. When the card is hovered over (not selected) you should be able to flip it with a specific button press, but not see any details. On keyboard and mouse, clicking a card would give you the detailed view, hovering would give you the simple view, and clicking and dragging would allow you to play it without going through the detailed view.

## Card Data

There needs to be a card database that can be queried top get any card in the game. Can be used to get every card, can be used to get a card by its ID, used to get all player cards (not the player's hand, all cards that the player could potentially have in their hand), all enemy cards, perhaps be able to get spells and units in sperate lists. This whole file will probably be a bunch of linq statements.


