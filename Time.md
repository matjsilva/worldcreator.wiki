# Introduction

Time is a linear (yet) unity of WC's structure, it helps the algorithm to understand where are we and how do the world reacts to changes.

# How it works

Well, time needs to run, it could run by itself, but as you should already have thought, it would just... explode your computer. So, i've decided to put it on the World class as a property, so it could run in each world as it really was a planet.

If you want to pass **N** years to the future and see how your folks will be, you can type this at your console:

`worlds[world-name].passTime(N)`

But **BEWARE!!!** (yes, it's extremely important)<br>
This version of the algorithm is in its "Alpha" stage, it means that it's not so powerful as it could be, my tip is to run just 5000 years to the future at each time you call passTime() function, or you could lose your world. 

# What happens to your world

When you pass N years to the future in your world, some procedural events happen, such as marriages between realms and nations, which can result in childs, which can replace their parents in their ruler roles (yes, a kid born from a couple can be a ruler one day), or it could generate a whole new continent from a geological phenomenon and folks now die from age and other reasons (which is under development yet). 

In the next updates i'll cover diplomacy events (alliances, wars and more) which can be a very interesting addition to your world.

# See more

[Go back to the Content Table](https://github.com/matjsilva/worldcreator/wiki)