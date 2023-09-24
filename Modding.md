Pyncraft is focused around modding, so a quick explanation on how to well, mod it.
There is an example mod at src/mods. The reason the first function exists, is because in python if you set a variable to a variable, the 2nd variable
pretty much becomes a pointer to the 1st variable.
This allows for a function to be used to "import" assets from the main script into the mod.
Pyncraft mods are like python modules because they kinda are. Importing mods is done using importlib, so that is the reason.