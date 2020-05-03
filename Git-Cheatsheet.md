# Git Cheatsheet
Hier vindt u alle Git commands die ik tegen ben gekomen tijdens mijn onderzoek

## NAVIGATION
| Command                | Betekenis                         |
| ---------------------- |-----------------------------------|
| Cd (change directory)  | Navigatie naar mappen en bestanden|
| Cd ..	                 | Ga omhoog in de navigatie         |
| Ls (list)	         | Overzicht van alle mappen en bestanden op deze locatie |
| Touch	file	 | Maak een bestand aan|
| Rm (remove) file	  | Verwijder bestand|

## COMMITS
| Command                | Betekenis                         |
| ---------------------- |-----------------------------------|
| Git init 	 |Maak een repository |
| Git branch [branch name]    | Maak een nieuwe branch        |
| Git checkout [branch name]	    | Switch naar een andere branch  |
| Git merge [branch]	 | Combineert de gegeven branch met de huidige branch.|
| Git branch -d [branch-name]	|Verwijderd de geselecteerde branch|
|Git add			|	voeg een file toe aan de cache (staging area)|
|Git add .			|voegt alles toe aan de cache (staging area)|
|Git rm –cached			|verwijder een file in de cache|
|Git status			|zie welke files er in de cache staan|
|Git commit -m “message”	|voeg bestanden toe aan repository met een message |
|Git diff [branch1]…[branch2]	|Laat de verschillen zien tussen deze 2 branches|
|Git log 			|	Laat versiegeschiedenis zien|
|Git log –follow [file]		|Laat versiegeschiedenis zien van 1 file met de hernoemingen|

## MAKE THE CHANGES
| Command                | Betekenis                         |
| ---------------------- |-----------------------------------|
|Git remote add nickname URL	|Maak nieuwe remote aan met een nickname |
|Git remote 			|Overzicht van de remotes|
|Git push -u nickname master	|push je bestanden naar de server|
|Git fetch			|download files van github server|
