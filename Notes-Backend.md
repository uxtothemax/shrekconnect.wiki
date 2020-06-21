# Week 1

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

# Week 2: lesson 1

## Node

**boilerplate**

= blauwdruk voor je node applicaties; bestandjes die nodig zijn voor je project, zoals een package.json en readme.md

Voor een website zijn je html-, css- en js-bestanden je boilerplate

**semver**

&quot;version&quot;: &quot;a.b.c&quot;

1. major
2. minor
3. patches

bijv. &quot;version&quot;: &quot;2.5.1&quot;

## server

1. client: webbrowser doet request voor bestanden op internet en gaat op zoek naar server
2. server: server serveert via het internet de bestanden nodig voor de html pagina door het internet weer terug naar de browser

client voor het opvragen van webpagina&#39;s is 99% van de keren een browser, maar dat hoeft niet per se, zoals terminal, arduino, raspeberry pie

**server aanzetten**

$ node index.js

**in index.js:**

var http = require(&#39;http&#39;)

if (req.url === &#39;/about&#39;) {

}

else {

}

## express

= framework dat het makkelijker maakt op je server te schrijven (stukje magie)

### routes

**index.js:**

const express = require (&#39;express&#39;)

(ipv http)

**wildcards**

app.get(&#39;/:id&#39;, callback)

voor een detailpagina path

**static files**

statische bestanden waarvan je wilt dat de server serveert, bijv. html, css, afbeeldingen

app.use(&#39;/static&#39;, express.static(&#39;public&#39;))

static zet je bovenaan je code

**localhost**

werkt op dezelfde wifi, dus ook op mobiel, zo lang je de hostcomputer aan hebt staan

npm install

blauwdruk  opnieuw alle pakketjes in package.json installeren

npm run scripts

starten je server, bijv.

$ npm start

of

$ npm dev

Na het starten van je server kun je niets meer doen in je terminal of je code aanpassen. Open dan een nieuw window in je terminal of stop de server. Om dit tijdens elkaar te doen, kun je nodemon gebruiken.

:wq

of

ctrl + q

dan stopt je server, zodat je verder kunt

**package-lock.json**

zet versienummers van pakketjes vast, zodat als anderen jouw project willen draaien zij dezelfde versies hebben als jij

app.listen() hoeft maar 1 keer gebruikt te worden

**expressjs.com**

getting started: hello world en basic routing zijn het belangrijkst om te doen

voor donderdag:

templating

## HTTP

= de taal/protocol die html, css, js verstuurt

**url:**

server

protocol

://subdomain

.domain

:port

routes

/path

?query

browser

#fragment

url heb je nodig om als client een request aan te vragen

**request**

- path
- headers

**response**

- status code &amp; status message
- body

= html/css/img die wordt teruggestuurd en wat de pagina laat zien

hier zit een content/mime type aan

**status codes**

- information 1..
- succes 2..
- redirect 3..
- client error 4..
- server error 5..

express stelt de status codes automatisch voor je in

# Week 2: lesson 2

## serveren

eerst middleware: .set en .use

dan routes: .post en .get

## templating

- dynamische data inladen, bijv. profielfoto en likes

Hello {{ Danny }}!

### template engine

- zet jouw templates om naar html-bestanden, want de browser snapt alleen html

bijv. handlebars, ejs (lijken erg op html)

**handlebars**

{{body}}

**ejs**

\&lt;h1\&gt;\&lt;%= user.name %\&gt;\&lt;/h1\&gt;

=-teken ertussen om data te includen

npm install ejs

![](RackMultipart20200621-4-14niz3s_html_527814c6333b21f1.png)

![](RackMultipart20200621-4-14niz3s_html_907714141f611e31.png)

![](RackMultipart20200621-4-14niz3s_html_7fd83f135c006a5b.png)

### partials

\&lt;% ... %\&gt;

zo gooi je ejs-bestanden in elkaar als een matrushka pop

![](RackMultipart20200621-4-14niz3s_html_7c7cbe7f9a2d8a86.png)

beter om originele handlebars gebruiken ipv die van express, want originele packages worden vaak beter onderhouden

templating taal instellen in index.js:

![](RackMultipart20200621-4-14niz3s_html_bf1587e5af92badf.png)

.render gebruiken om te injecteren: detail.ejs wordt gecombineerd met data en resultaat wordt teruggestuurd (omzetten naar html)

- wordt nog gedaan op de server

de browser ontvangt altijd de gerenderde html en niet het ejs-bestand

### data

deze week staat de data als nep-object nog in index.js (op de server)

volgende week gaan we dit in een database zetten

res.render(&#39;list.ejs&#39;, {data: data})

data = naam van de variabele die je ophaalt

# Week 3

## Feedback

- gebruik query parameters?
- commit vaak naar GitHub
- k variabele namen in het engels
- node modules met gitignore excluden bij pushen naar github
- code bewaren?  commit, zodat je het later weer terug kan lezen
- github soms opruimen; in repo alleen code die je daadwerkelijk in dating app gebruikt
- readme is voor developers overzicht wat je met je project kunt doen en hoe je t kunt installeren

## Data (render)

eerst data vast in js:

![](RackMultipart20200621-4-1wh81b2_html_c6f175f751b85a1f.png)

loopen over data en renderen:

![](RackMultipart20200621-4-1wh81b2_html_38cde80f87d9b372.png)

html wordt vervangen door de data:

![](RackMultipart20200621-4-1wh81b2_html_3da5546347f192c8.png)

### live demo

zie github voor code

ejs, handlebars, pub werken qua server allemaal hetzelfde, maar is een andere manier van templaten in html

# Week 4: lesson 1

## Feedback week 2/3

veel voorbeelden staan in ES5, bijv. een for loop; gebruik ES6 om mooiere code te schrijven

## Database

server communiceert met database

## SQL &amp; NoSQL

### SQL

![](RackMultipart20200621-4-1sd6fqg_html_536842a3a6a768e5.png)

![](RackMultipart20200621-4-1sd6fqg_html_f814da13714bd7e9.png)

relaties maken  duurt langer om te updaten

### noSQL

in noSQL: geen kolommen, maar één lijst, gaat dus sneller

## MongoDB

= populairste database program noSQL

- lijkt op js objecten
- kan daarom ook bijv. higher order funtions, map, filter, reduce gebruiken

### Documentatie

veel kleine stapjes, volg deze goed

### Hosten

server is nu local

- database meteen hosten in cloud = dbaas (doe dit met mongodb atlas)

npm install mongodb

heel belangrijk, maak .env aan en zet deze in .gitignore:

![](RackMultipart20200621-4-1sd6fqg_html_9d5780bc1b63be9.png)

![](RackMultipart20200621-4-1sd6fqg_html_997abdf0348097af.png)

### linken

![](RackMultipart20200621-4-1sd6fqg_html_27a35a9f9ada5e51.png)

- komt in github te staan, maar de .env variabelen staan niet op github
- in een cluster kun je meerdere databases aanmaken (zie onderste regel)
- URL = URI you get from mongodb atlas
- whitelist je local IP (router/network), anders krijg je geen data terug:
  - staat in de guide van atlas
  - ik mag alleen van dit IP adres de database updaten, stukje security
  - gebruikers van applicatie kunnen nog steeds data invullen (clients)

### toevoegen in database

![](RackMultipart20200621-4-1sd6fqg_html_92df2d2746b90ae7.png)

data dat hier terugkomt als parameter is nu data dat uit de database komt, ipv statisch object zoals eerst

vinden van

![](RackMultipart20200621-4-1sd6fqg_html_92f02ea889f89646.png)

- belangrijk voor beoordeling

### updaten van database

![](RackMultipart20200621-4-1sd6fqg_html_81b73a8479ec0abb.png)

- belangrijk voor beoordeling

![](RackMultipart20200621-4-1sd6fqg_html_99b209d205c100ec.png)

## mongo db compass

graphical interface voor database, ipv steeds terminal gebruiken om te checken of database wordt gewijzigd

### Clusters, databases, connections

atlas clusters aanmaken: 1 per applicatie

- hierin meerdere databases maken
- en hierin meerdere connecties maken

## Mondeling

doe het minimale op het beoordelingsformulier, dus iig find en update

## Sessions (komt miss pas in team onderdeel)

= tijdelijk data opslaan in de browser om personen te kunnen identificeren

kleine toevoeging (weinig code) voor veel resultaat (profiel aanmaken)

npm install express-session

…zie code in slides

f12  networks  headers  cookies

### gebruiker opslaan

![](RackMultipart20200621-4-1sd6fqg_html_8187a48b2f4bbb5d.png)

maak dropdown met 5 gebruikers en selecteer hier een gebruiker uit je gemaakte database

### Huiswerk

donderdag duo&#39;s en elkaar beoordelen met het beoordelingsformulier

# Week 4: lesson 2

## A1: mondeling

### readme (quality)

= belangrijker dan wiki

- screenshot van applicatie en job story
- hoe project te installeren
- screenshot zetten van de database/dataflow van mongo atlas
- belangrijkste bronnen buiten de resources van het vak van stukjes code (of in de code zelf als comment als het over specifieke dingen gaat)

## Peer review

### tips van Nathan

- templating mee beginnen
- ejs gebruiken, met inputs: zie includes map
- zie examples op repo van backend

___

Converted from Word to Markdown with Word to Markdown Converter, https://word2md.com/