# Lab 1

img

img

check video&#39;s in slides na de les

goed onderzoek doen naar dating apps, de gevaren hiervan en de business strategies

werken met wiki ipv readme

**github**

git = version control system for code

JS bootcamp is aparte repo van dating site

- code
- issues (bugs en vragen inschieten)
- pull requests (voorstel doen: wil jij deze code gebruiken)

master branch is de live code en hier werk je niet direct in

- actions
- wiki

online zetten kan gratis met github pages (de frontend feature)

CLI = command line interface (terminal)

github begint lokaal op je eigen pc

guides.github.com

- elk kopje onder hw moet in de wiki komen (bijv. understandig githun flow)

mark down (zie readme.md)

assignments

- learn git
- markup

homework

- dating ideas (voordat je onderzoek gaat doen)
- reflect on connection between people
- what job story (feature)
- benchmark creation
- style guide

Bootcamp eerst en dan pas het project hw

# Lab 2

## HW week 1

hw octocat hw is belangrijk om te doen

node en job stories hebben prio op run

job stories uiterlijk dinsdag af  janno slacken om feedback hierop te vragen

Beter geen BEM schrijven (en SASS mag sowieso niet)

## Static prototype

semantische html  volledig!

beetje css erin gooien voor vormgeving

## Command line

interacteren met een computer programma door commando&#39;s/regels tekst typen om opdrachten uit te voeren, dus niet GUI, maar CLI

**shell**

programma voor deze interface (het ding waar je tegen praat)

bijv. bash, cmder, powershell

**command**

[~]$ rm -f foo.txt

**soorten commands**

- navigate
- files
- apps
- rights

ls -a

verborgen bestanden

cmd+shift+.

use lower dash names voor file names

## Demo command line

clear

of ctrl+k

clean terminal

sudo

(super user do)

heel gevaarlijk, want je kunt dingen uitvoeren die buiten je rechten staan

echo

print iets, bijv:

echo &#39;Hello World!&#39;

pwd

huidige directory laten zien

ls -l

access rights

mkdir

make directory

cd

change directory

code .

code editor wordt geopend

less index.html

content zien van html bestand

touch index2.html

aanmaken file

cp index.html index2.html

kopieren van inhoud 1 naar 2

curl [https://www.nu.nl](https://www.nu.nl/)

alle content zien van nu.nl

curl -I [https://www.nu.nl](https://www.nu.nl/)

alleen header ophalen

rm index.html index2.html

verwijderen van voorgaande files

rm -r doc

directory verwijderen

ls

list items onder huidige map checken

echo &#39;Alpha&#39; \&gt; foo.txt

voeg de tekst &#39;Alpha&#39; toe in het tekstbestand foo.txt

cat

concatenate/aaneenschakelen van bestand en output

mv file1 file2

verander bestandsnaam 1 naar bestandsnaam 2

unix intro: tutorial

## GitHub pages

feature van github om statisch en gratis websites te hosten, bijv. infopagina of de frontend feature

## machine (niet verplicht)

terminal pimpen

changing config file, bijv. .bash\_profile, .profile, bashrc

ls -a

code .bash\_profile

dotfiles  thema&#39;s voor terminal downloaden

linken met github

mogelijke code editor: visual studio code

## Job stories

fundering van frontend feature

When [situation], I want to [motivation], so I can [expected outcome].

context, causality, motivation

wat maakt het eng om op een dating app te zitten?

when i&#39;m looking for my prince(ss) charming…

ik wil een persoon vinden voor mijn avontuur

compagnion voor avontuur

## Static site

- creëer eventueel een sitemap
- maak een wireflow (responsive: mobile first, daarna desktop)
- html breakdown: vertalen van wireflow naar html evenementen
- schrijf html code
- schrijf mbv de style guide de css

# Lab 3

## A1

ook onderzoek naar templates engines

## Wiki

- deze week gaat janno repo&#39;s checken op volledigheid
- trek conclusies uit onderzoeken
- linters: laat verschil zien tussen daadwerkelijke error en stylistic error
- linters: geef aan welke stylistic keuzes je maakt in je code

## Coding standards

 code quality, ook voor het samenwerken

- breek functies op en dus niet alle functionaliteiten in één functie gooien
- eerst code zo snel mogelijk werkend krijgen en daarna pas editten

slechte code:

img

## linters

= tool for programming errors, bugs, stylistic errors en suspicious constructs

enforced een bepaalde coding style

bijv. warnings en errors bij inconsistent enkele en dubbele haakjes

## eslint

kun je installeren en zelf schrijven/aanpassen

bijv. code downloaden van de vrijgegeven airbnb

[https://github.com/airbnb/lottie](https://github.com/airbnb/lottie)

twee manieren van installeren, kan ook combineren:

- extensie in code editor
- als npm script in package.json (net als nodemon bekijkt &#39;t je code)

prettier werkt als beautify; werkt goed met eslint

### .eslintrc file

hierin regels aan- en uitzetten

## linters &amp; configs demo

--

## extensions

features die in je aan je code editor kan toevoegen

- code snippets voor
- powermode met kleurtjes en explosies

## research: requirements list

volgens MoSCoW

w = won&#39;t haves

## huiswerk

- onderzoek naar linters (45 min)
- onderzoek naar extensions
- update wiki
- zaterdag config deadline

# Lab 4

## Beoordeling A1

### frontend en project

- alleen kijken naar wiki
- documenteer opdrachten met code snippets in wiki
- readme is niet nodig voor deze vakken

### project

- wiki up to date
- goed overzicht van bijv. backend, frontend en project
- repo url in dlo oplevering gooien
- deadline donderdagavond
- telt 60%
- begrijpen hoe github werkt, hoef je niet te documenteren, want dat doe je vanzelf al
- project tech kan je halen zonder backend te halen

## GitHub

in een team werken: met branches

- dev branch in master maken
- hamburger branch in dev maken (staat dus alleen gelinkt met dev en niet met master)
- vervolgens hamburger mergen met dev
- hamburger staat dus in dev
- hamburger verwijderen

Check flow artikelen en oefeningen bij week 5

___

Converted from Word to Markdown with Word to Markdown Converter, https://word2md.com/