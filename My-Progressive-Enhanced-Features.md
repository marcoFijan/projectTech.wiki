## Styling
Voor mijn styling heb ik een paar kleine features toegevoegd. Als eerste maak ik gebruik van root variablen. Hierdoor kun je als developer makkelijk en snel de stijlkleuren aanpassen. Maar, niet elke browser ondersteund deze variablen. Internet Explorer ondersteund deze namelijk niet. Vandaar dat ik eerst de kleurcode handmatig neer zet, en daaronder de kleur eventueel overschrijf met de variablen.
```css
:root {
	/* COLORS */
	--mainColor: #634193; /*MAIN PURPLE COLOR*/
	--accentColor: #e7313d; /*ACCENT RED COLOR*/
	--accentColor2: #dd0a28; /*ACCENT BLUE COLOR*/
	--accentColor3: #f09a3c; /*ACCENT ORANGE COLOR - CALL TO ACTION COLOR*/
	--bgColor: #e6e4ed; /*PURPLE-GRAY BACKGROUND COLOR*/
	--contentBgColor: white;
	--fontColor: black;
	--h1Color: white;

	/* NUMBERS */
	--wrapper: 75em;
	--asideMinWidth: 19em;
}

```
