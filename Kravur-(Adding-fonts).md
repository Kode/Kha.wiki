Kravur is used to add fonts to your game. You can find it in Kha/Tools/Kravur.
In order to use it you need to use the terminal or CMD.

`
./kravur-osx myfont.ttf 12 myfont12.kravur
`

And that will create a file you will need to place it in the Assets folder and then add it to project.kha in the assets part like:

	{
		"type": "blob",
		"file": "myfont12.kravur",
		"name": "myfont12.kravur"
	}

For using into the game you just need to do something like this:
`
font = Loader.the.loadFont("myfont", new FontStyle(false, false, false), 12);
`
