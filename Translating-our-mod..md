Overview
========

In this guide, I will tell you how to translate the mod.

Step 1
======
Obtain a copy of the mod's source code, by cloning it from GitHub.

Step 2
======
Find the en_US.lang file in src/main/resources/lang

Step 3
======
Read it,
CREATE A COPY OF IT named something other then en_US.lang
Add a comment at the top saying the language name in english, like

    ## Language: French

then translate the stuff after the equal sings:

    tile.pizza.name=Pizza

becomes

    tile.pizza.name=(insert pizza in your language here)

Step 4
======

Make a pull request with your new lang file

