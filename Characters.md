# Introduction

Characters are the essence of the world, they shape the history and the nations they rule, they have bloodlines with a great story. Basically, characters are complex, and that's good.

# Character class

The Character class is one of the most complex (and the Bloodline class) of the library, you can use it any want you want, be creative!

| Field        | Type    | Description                                                                              |
|--------------|---------|------------------------------------------------------------------------------------------|
| name         | string  | Character's name.                                                                        |
| gender       | string  | Character's gender.                                                                      |
| state        | string  | Determines if the character is alive or dead.                                            |
| age          | integer | Character's age.                                                                         |
| race         | string  | Character's race.                                                                        |
| isMarried    | boolean | Detemines if the character is married or not.                                            |
| childs       | array   | Character's childs.                                                                      |
| bloodline    | string  | Character's bloodline identifier, can be used to see this character's family tree.       |
| title        | string  | Character's importance to the world.                                                     |
| nation       | string  | Character's home nation.                                                                 |
| religion     | string  | Character's religion.                                                                    |
| worships     | string  | Which god this character worships                                                        |
| divineSource | string  | Just gods have this field, it determines the god's power.                                |
| knownAs      | string  | Just important characters have this field, it works like a folklore about the character. |

You can search the field value by typing this at your console:

`characters[character-name].field`

# See more

[Go back to the Content Table](https://github.com/matjsilva/worldcreator/wiki)