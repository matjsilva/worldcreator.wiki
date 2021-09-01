# Introduction

Bloodlines contains the family tree of a character, the generations it took to be where it is.

# Bloodline class (V1.1 Alpha)

The Bloodline class has information about past generations from the world, it holds data about dead characters and living characters. Its structure is basically an array with arrays that represents couples and its childs.

| Field      | Type   | Description                                                                             |
|------------|--------|-----------------------------------------------------------------------------------------|
| name       | string | Bloodline's name                                                                        |
| tree       | array  | Contains the data about the past generations from this family tree and the actual ones. |
| tree[n]    | array  | Contains data about a couple from this family tree.                                     |
| tree[n][i] | string | Contains data about a character from the couple.                                        |

You can search the field value by typing this at your console:

`bloodlines[bloodline-name].field`<br>
`bloodlines[bloodline-name].tree[couple-n]`<br>
`bloodlines[bloodline-name].tree[couple-n][char-id]`

Also, now the Bloodline class has 2 new methods:

`marriage(who, withWho)` => Can marry two characters, allowing the birth of a child<br>
`child(who, fromWho)` => Can generate a character linking bloodlines, culture and religion from another character. 

# Bloodline class (V1.0)

The Bloodline class is the library's most complex class, it has information about past generations from the world, it holds data about dead characters and living characters.

| Field                                  | Type    | Description                                                   |
|----------------------------------------|---------|---------------------------------------------------------------|
| tree                                   | object  | Contains the family tree information                          |
| tree.name                              | string  | The family tree name.                                         |
| tree.size                              | integer | The family tree size.                                         |
| tree.Generation                        | object  | Contains data about certain generation from this family tree. |
| tree.Generation.Array                  | array   | Contains data about the couple from this generation           |
| tree.Generation.Array.Object           | object  | Contains data about the character from the couple.            |
| tree.Generation.Array.Object.name      | string  | Character's name.                                             |
| tree.Generation.Array.Object.relatives | object  | Contains data about the couple that generated this character. |

You can search the field value by typing this at your console:

`bloodlines[bloodline-name].field`<br>
`bloodlines[bloodline-name].tree.field`<br>
`bloodlines[bloodline-name].tree["Generation n"][couple-n][character-n].field`

# See more

[Go back to the Content Table](https://github.com/matjsilva/worldcreator/wiki)