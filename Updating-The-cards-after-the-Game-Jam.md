First off, what if cards and pieces were not intrinsically linked. So In theory we could have one card spawn multiple pieces?

This means that piece data, would include anything a piece on the board would need to know, movement shape and speed, damage, etc, and a card would know what happens immediately when placed, spawn piece, cause damage, heal etc.

### Card base data
Any card data should be written as if the light side is up.

| Data | type | Description |
|------|------|-------------|
| Abilities | List<Ability> | a list of all the special abilities on this card, the ability itself will house any specific data |
| CardId | int | unique identifier for card |
| CardSprite | Sprite | Sprite for the card |

### Ability data data

| Data | Type | Description |
|------|------|-------------|
| AbilityNameLight | string | What the light side ability is called |
| AbilityNameDark | string | What the dark side ability is called |
| AbilityLightDesc | String | Description for the abilities light side |
| AbilityDarkDesc | String | Description for the abilities dark side |
| AbilitySprite | Sprite | Sprite used to show the ability on the card |

Base ability data should possibly contain a struct which it will use twice, once for light and once for dark.

### Ability data
| Data | Type | Description |
|------|------|-------------|
| AbilityType | AbilityData | The constant data of the ability |
| LightModifier | int | value that will be used for light side ability (e.g how much damage is applied, how much heal, how many stacks of thorns etc)|
| DarkModifier | int | value that will be used for dark side ability (e.g how much damage is applied, how much heal, how many stacks of thorns etc)|
| SpawnPiecesDark | SpawnGroup | Group of pieces that will be spawned if dark side used |
| SpawnPiecesLight | SpawnGroup | Group of pieces that will be spawned if light side used |

All the dark and light specific stuff can be moved out into a struct and then there can be a lightside and a darkside variable that can be accessed.

## What is a Spawn Group?

A spawn group will be a class that holds the data for pieces to be spawned by a card. Most cards will only have one piece in their spawn group, but this will allow for more if we want. 

### Spwan Group data
| Data | Type | Description |
|------|------|-------------|
| Pieces | List<Piece> | A list of all the pieces to be spawned by the card|
| SpawnPositions | List<List<Vector2>> | A constant list of expected spawn position layouts up to 10 pieces|


### Piece Data
| Data | Type | Description |
|------|------|-------------|
| Damage | int | will be updated with the correct sides ability mod|
| Health | int | will be updated with the correct sides ability mod|
| Abilities | List<Ability> | List of abilities that are attached to the piece (things that activate passively or on death) |

