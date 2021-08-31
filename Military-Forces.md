# Introduction

Military Forces shapes the world's political relations, the wars and the alliances, it also has a warchief, an important figure to the world's history.

# militaryForce class

This class is pretty simple, it doesn't have a direct impact right now, but it'll have soon.

| Field    | Type   | Description                                                                                                        |
|----------|--------|--------------------------------------------------------------------------------------------------------------------|
| name     | string | Military Force's name.                                                                                             |
| nation   | string | The nation this Military Force fights for.                                                                         |
| allies   | array  | The allies/alliances from this Military Force's nation. This belongs from the field "nations[nation-name].allies". |
| enemies  | array  | The enemies from this Military Force's nation. This belongs from the field "nations[nation-name].enemies".         |
| warchief | string | The Military Force's Warchief identifier in the "characters" object.                                               |

You can search the field value by typing this at your console:

`militaryForces[militaryForce-name].field`

# See more

[Go back to the Content Table](https://github.com/matjsilva/worldcreator/wiki)