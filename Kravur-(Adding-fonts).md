#Kravur (Adding fonts) - *outdated information*

## Generate the font file
Kravur is used to add fonts to your application. You can find it in Kha/Tools/Kravur.
In order to use it you need to use the terminal or CMD.

`
./kravur-osx myfont.ttf 12 myfont12.kravur
`

Kravur file have the following naming convention: fontname#Bold#ItalicSize.kravur
But inside the code you just need to use *fontname*, also #Bold and #Italic parts are optional.


## Adding the font to the project
You will need to place the previous file it in the Assets folder and then add it to project.kha in the assets part like:

	{
		"type": "blob",
		"file": "myfont12.kravur",
		"name": "myfont12.kravur"
	}


## Using the font inside the Kha
For using in Kha you just need to do something like this:

	font = Loader.the.loadFont("myfont", new FontStyle(false, false, false), 12);
