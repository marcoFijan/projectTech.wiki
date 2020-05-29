# Linters
Om je code vast te houden aan een vast aantal regels, zijn er verschillende linters die je kunt gebruiken om je code netter te schrijven. Zo kun je bijvoorbeeld bepalen hoeveel en wat voor ruimte je wilt na elke inner function. Ik zelf vind het fijn om hier 2 spaces / 1 tab te hebben. 
Er zijn een paar linters die ik heb onderzocht.
Als eerste vond ik ESLint

## ESlint
Met ESlint kun je regels zetten die standaard waarschuwingen of errors geven. Je kunt ook instellen om deze standaarden automatisch te laten forceren via ESlint. Ikzelf vond dat in eerste instantie iets te risky en koos ervoor om alleen waarschuwingen en errors te geven.
In de configfile van ESlint, staan er standaard geen rules aan. Maar met 
```
"extends": "eslint:recommended"
```
kun je snel alle aanbevolen en veelgebruikte rules aanzetten. Daaronder, kun je nog apart met "rules": bepaalde rules overschrijven. Je kunt dan aangeven of je liever een warning of error ontvangt. Of je kunt de rule uitzetten. Daarnaast is het ook mogelijk om andere rules aan te zetten die standaard niet aan staan. 

### EslintIgnore
ESLint pakt standaard zoveel mogelijk bestanden die hij kan bereiken om daar waarschuwingen of errors te geven. Maar voor bepaalde folders en bestanden is het niet handig als ESLint hier overheen gaat scannen. Daar kun je een .eslintignore bestand voor aanmaken. Hierin geef je, net zoals bij .gitIgnore, aan welke folders en bestanden niet gescand moeten worden.

## Editorconfig
Linters en de editorconfig werken hand in hand met elkaar. Met editorconfig kun je ook rules zetten zoals bij ESLint. ESLint, neemt die rules dan ook over voor in zijn instelling. Het voordeel van editorconfig is dat je hier eventueel speciale rules kunt zetten voor speciale bestanden. Zo kun je aangeven dat .MD (markdown) bestanden een andere indent-space hebben dan javascript bestanden.

## Prettier
Uit verschillende bronnen kreeg ik te horen dat prettier beter en veiligere manier is om je code netter te formatten en de regels van ESLint te forceren. Ik heb de Prettier package geprobeerd, maar dit verliep niet soepel in combinatie met Atom. Ik heb er dus ook voor gekozen om ESLint en Editorconfig te gebruiken om regels te zetten. En de atom-package prettier te gebruiken om de rules te formatteren in mijn editor. 
Ik heb Prettier uiteindelijk dus niet meer als dependecy in mijn express-server. 

# Editors
Er zijn veel verschillende Editors te gebruiken. Ik gebruik nu al minstens een jaar Atom

## Atom
Atom is een hele basic editor. Het voordeel van Atom is dat hij veel support heeft voor community packages. Met al die packages kun je je editor zo uitgebreid maken zoals je wilt. Inmiddels heb ik al aardig wat packages toegevoegd aan mijn Atom waardoor ik veel meer functionaliteiten heb. 

## VS Code
Een andere populaire editor is VS Code. Eigenlijk zie je bij professionele webdevelopers altijd alleen maar Atom of VS Code. VS Code heeft het voordeel dat hij uit zichzelf al erg uitgebreidt is. 

# Atom packages

# Template Engines