# Introduction

Worlds are created from the World class, they have a name and more properties/fields.

# World class

The World class is extremely important to WC, since it creates the entire data you'll interact with. This is the structure of the class

| Field      | Type    | Description                                                                 |
|------------|---------|-----------------------------------------------------------------------------|
| name       | string  | World's name, just a string.                                                |
| continents | array   | An array containing the continents identifier, so you can search them here. |
| size       | integer | Size of the World in kilometers.                                            |

Now the World Class has a new method:

`passTime(years)` => See more about this new feature in [Time](https://github.com/matjsilva/worldcreator/wiki/Time)

You can search the field value by typing this at your console:

`worlds[world-name].field`

# See more

[Go back to the Content Table](https://github.com/matjsilva/worldcreator/wiki)