PackMenu lets users define additional menu buttons using a JSON format.  
Buttons are loaded as objects from a resource pack.
Each button must be defined in it's own file.

Each button may have the following keys.  Some keys are optional, but some are required.  In the section below, every possible key will be defined, as well as what type that key represents, and if that key is required or not.

The format of this specification is `"key name": [Required / Optional] (Data Type) Description`
 
```
"x": [Required] (Integer) X offset from the center of the screen.
"y": [Required] (Integer) Y offset from the center of the screen.
"width": [Required] (Integer) Width of this button.
"height": [Required] (Integer) Height of this button.
"langKey": [Optional] (String) Language key of the text to draw on this button.
"action": [Required] (String) What happens when this button is clicked.  See "Button Actions" below.
"data": [Optional] (Variable Type) Additional data depending on the value of "action".  See "Button Actions" below.
"u": [Optional] (Integer) The texture X coordinate of where the button will begin drawing from.
"v": [Optional] (Integer) The texture Y coordinate of where the button will begin drawing from.
"hoverU": [Semi-Optional] (Integer) The texture X coordinate of where the button will draw from when hovered.
"hoverV": [Semi-Optional] (Integer) The texture Y coordinate of where the button will draw from when hovered.
"texWidth": [Semi-Optional] (Integer) The width of the texture file that this button is sourced to.
"texHeight": [Semi-Optional] (Integer) The height of the texture file that this button is sourced to.
"texture": [Semi-Optional] (String) The texture that this button will draw from.  Defaults to vanilla's widgets.png
"fontColor": [Optional] (Integer) The color of the text on this button.  Must be a converted hex color integer.
"hoverFontColor": [Optional] (Integer) The color of the text when hovered.  Must be a converted hex integer.
```

Button Actions:


Examples are provided in the generated resource pack for all vanilla buttons.
The following example is the Akliz Hosting button from the ATM 5 Menu.
```
{
	"x": 75,
	"y": -40,
	"width": 120,
	"height": 30,
	"langKey": "packmenu.atm.akliz",
	"action": "OPEN_URL",
	"data": "https://akliz.net/allthemods",
	"u": 0,
	"v": 0,
	"hoverU": 0,
	"hoverV": 30,
	"texWidth": 120,
	"texHeight": 60,
	"texture": "atm:textures/akliz.png",
	"fontColor": 0,
	"hoverFontColor": 1140326
}
```