Backend development | WG – week 1 | Romy Wiedijk | klas 202 | 500783772 | Danny de Vries | 7/5/2020

# WG – week 1

## Node

JS is een programmeertaal die in veel gevallen **een browser nodig heeft** om de code te vertalen naar binaire taal.

Het vertalen kan ook met Node.js, Apache CouchDB en Adobe Acrobat. Hierin zitten de JS machines die uit de webbrowser worden gehaald. Een browser is hierbij dus niet nodig.

JS is snel, want het is **event-based** en **non-blocked**.

Tijdens deze lessen gaan we **server-side scripting** doen.

**V8** is de engine achter het JS machinetje.

Het resultaat van je code zie je normaal gesproken in je browser console.

Bij Node.js is de output van je code te zien in je **terminal**.

- grootste verschil: DOM vs file system. De DOM bestaat niet in Node.js

## browser vs server

browser = client-side

node.js = server-side

beide is JS

## Modules

meerdere js bestanden die naar elkaar verwijzen, ipv 1 gigantisch bestand

\&lt;script src=index.js\&gt;\&lt;script\&gt;

\&lt;script src=sum.js\&gt;\&lt;script\&gt;

deze volgorde krijgt een reference error, want in index.js staat een functie die pas in sum wordt gedeclareerd

**sum.js:**

module.exports = sum

**index.js:**

var sum = require(&#39;./modules/sum&#39;)

## npm

= node package management

folder/node\_modules/camel-case

node\_modules wordt aangemaakt bij het installeren van npm modules en hierin worden die pakketten gezet (lokale kopie)

npm = kvk van js pakketjes, hier staan veel modules op

**installeren:**

$ npm install express

+ stukje install code (zie site)

**package.json**

zeer belangrijk om te hebben!

hierin staan alle npm pakketjes die je gebruikt en heb je nodig om te installeren

$ npm install repeat-string

hiermee kun je altijd je pakketjes opniew installeren als je ze hebt verwijderd

je kan ook later pas packages toevoegen als je nog niet precies weet wat je job story is