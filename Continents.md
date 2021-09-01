# Introduction

Continents shapes the world you've created, they can have nations and nations can have creatures/characters.

# Continent class

It's basically a nation container.

| Field   | Type    | Description                             |
|---------|---------|-----------------------------------------|
| name    | string  | The continent's name                    |
| size    | integer | Size in kilometers                      |
| nations | array   | A list of nations set in this continent |

New the Continent class has 2 new methods:

`riseNation()` => Creates a new Nation from the [Nation Class](https://github.com/matjsilva/worldcreator/wiki/Nations).<br>
`fallNation(time)` => Not really important, since you can use `nations[nation-name].fall()`, which is better and faster.

You can search the field value by typing this at your console:

`continents[continent-name].field`

# See more

[Go back to the Content Table](https://github.com/matjsilva/worldcreator/wiki)