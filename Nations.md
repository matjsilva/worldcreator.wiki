# Introduction

Nations have some interesting fields that you can play with, also, nations are the place where the lore starts, it can have unique religions, rulers, races and more.

# Nation class

This is where people starts to exist. Check it out.

| Field         | Type    | Description                                                                             |
|---------------|---------|-----------------------------------------------------------------------------------------|
| name          | string  | Nation's name, important for the people.                                                |
| realms        | array   | An array containing the realms identifiers from this nation, each realm has fields too. |
| population    | integer | Number of folks that lives in this nation.                                              |
| culture       | string  | Identifies the predominant race in this nation.                                         |
| allies        | array   | List of allies from this nation.                                                        |
| enemies       | array   | List of enemies from this nation.                                                       |
| religion      | string  | Predominant religion in this nation.                                                    |
| ruler         | string  | Ruler's name, it can be a King or a Queen.                                              |
| militaryForce | string  | Military Force that fights for this nation.                                             |

Now, the Nation class has a new method:

`fall(time)` => Turns this nation into a "Fallen Nation" and logging it into the WorldLogs, marking a historical moment in world's history.

You can search the field value by typing this at your console:

`nations[nation-name].field`

# See more

[Go back to the Content Table](https://github.com/matjsilva/worldcreator/wiki)