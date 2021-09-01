# Creating you first World

If you were at [Introduction](https://github.com/matjsilva/worldcreator/wiki/Introduction), you already saw how to do this, just simply do:

`new World()`

And your world is here!<br>
But... that's not all. If you really wanna see what your new world have to tell you, you'll need to understand webWC.js classes.

# Getting some data

WC's data is separated into sections, each one having objects inside of it. See:

`
worlds{
  world-name: World{}
},
nations{
  nation-name: Nation{}
},
...
` 

If you wanna see your world's name, then open your browser console and type this

`worlds`, It should return: `{Agludrefia: World}`<br>

If you wanna see the world's data, then go and search it!<br>

`worlds['Agludrefia']`, It should return: `World {name: "Agludrefia", continents: Array(1), size: 3312}`<br>

Now that you've learned how to get basic information about your world, try to do something more interesting! There's many more possibilities in WC, this is one of them.

# Next Steps

[Understandind the World class](https://github.com/matjsilva/worldcreator/wiki/Worlds)