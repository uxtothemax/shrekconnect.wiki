# Week 1

## Opzet vak

- dating app maken
- html/css/js
- frontend leeft in je backend project
- met die code wordt de statische feature naar de client (iemand die op de url klinkt) gestuurd
- theorie van JS wordt in wiki gezet en dit bespreken in mondeling
- frontend feature door progressive enhancement
- forntend feature in je backend static/public folder
- nderzoek technische standaarden in de wiki zetten  Engels is aangeraden, omdat het public is

## Documentatie

APA volgens Scribbr

## Frontend refresher

script tag definiëren vóór html: js wordt dan ingeladen vóór de DOM-tree

- gooi script tag aan het einde van de html
- óf script in de meta info zetten en het attribuut &#39;defer&#39; meegeven

## Chrome hulpprogramma&#39;s voor ontwikkelaars

voor html, css, js

### console

= js interpreter

hier kan live js in geschreven worden om te interacteren met de webpagina

window: info over de opbouw en code van de website

### sources

alle bestanden die geserveerd worden door de website

bundles: overbodige ruimte wordt weggehaald en code wordt achter elkaar gezet (code hoeft niet meer gelezen te worden door een mens)

### network

alle requests

statuscodes te zien; ook foutcodes (zie Mozilla MDN voor meer info over bepaalde codes)

### performance

= momentopname maken om performance te testen

een lage performance kan veroorzaakt worden door de plek waarop je je script zet in je html

### audits

onderdelen van de pagina worden getest: SEO, best practices, performance, progressive web app, accessibility

## progressive enhancement

de website werkt ook als er alleen maar html wordt ingeladen: content first

## API&#39;s

binnen een browser kun je gebruik maken van API&#39;s

bijv. Fetch API

- resources/data/records te fetchen van externe bronnen binnen het netwerk
- deze data kun je vervolgens loggen
- staat standaard in je browser en kun je dus aanroepen in je console

## Huiswerk

Volgende week: statische versie feature voor feedback opleveren

- hoeft niet af te zijn, maar wel voor een groot deel
- static: niet dynamisch. de content zit in een static/public folder en deze content verandert niet.

### verder hw voor morgen

- desk research naar progressive enhancement
- onderzoek documenteren in wiki (maak structuur en labels aan: frontend, backend, project tech)
- creëren folder setup om tijdens de les aan de slag te gaan hiermee

### Huiswerkopdracht voor volgende week

Lees eerst de bronnen (h13 en 14) en maak daarna de opdracht

\&lt;h1\&gt;Heading with a \&lt;span\&gt;span\&lt;/span\&gt; element.\&lt;/h1\&gt;

\&lt;p\&gt;A paragraph with \&lt;span\&gt;one\&lt;/span\&gt;, \&lt;span\&gt;two\&lt;/span\&gt;

spans.\&lt;/p\&gt;

\&lt;script\&gt;

function byTagName(node, tagName) {

node = document.getElementsByTagName;

tagName = node.toLowerCase;

return byTagName;

}

console.log(byTagName(document.body, &quot;h1&quot;).length);

// → 1

console.log(byTagName(document.body, &quot;span&quot;).length);

// → 3

let para = document.querySelector(&quot;p&quot;);

console.log(byTagName(para, &quot;span&quot;).length);

// → 2

\&lt;/script\&gt;

# Week 2

## Node type

= is het een element of is het een tekst node?

soort type = nodeType(1)

tekst inhoud = nodeType(3)

**recursion**

= functie roept zichzelf aan in de functie

let erop dat je wel een return erin zet, zodat het niet een infinite loop wordt

mits conditie waar is, benoemt de function zichzelf, als de conditie niet waar is, stopt deze

## Progressive enhancement

= begint met kale html (een goede basis) daarna css en js

(bij een js carousel kun je css variabelen gebruiken om bijv. margins aan te geven)

## Progressive disclosure

= feature verbergen, zodat de gebruiker minder op zijn brod krjigt in eerste instantie en de volgende stap pas laten zien als deze van toepassing is

## Opdracht: elements by tag name

function byTagName(node, tagName) {

 if (node.nodeType == Node.ELEMENT\_NODE) {
 let tagFilter = node.querySelectorAll(tagName);
 let = tagFilterContent = tagFilter.length

 return tagFilterContent;
 }

 }

let item = document.getEelementsByTagName (&#39;body&#39;);

console.log(item);

let para = document.querySelector(&#39;p&#39;)

console.log(para);

\&lt;p\&gt;\&lt;/p\&gt;

geen queryselector schrijven, maar met getEelementsByTagName loopen door al die child nodes

## Nodes

we hebben elementen en textuele properties en alles hiervan zijn nodes

niet allemaal html-elementen, maar een DOM-node

bij het aanmaken van een DOM node kun je tekst schrijven of een html element schrijven

## Huiswerk

- code plan
  - schets met pen en papier eerst de html-structuur
  - dan de css schetsen
  - dan met js schetsen
- PE/PD research
- finish elementsByTagname

# Week 3

## methods

get, post, delete, put, request

## http vs https

s = secure socket layer on top of http

## Elements by tag name demo

### Victor

function byTagName(node, tagName) {

var amount = [];

tagName = tagName.toUpperCase();

function findNode(node) {

for (var i = 0; i \&lt; node.childNodes.length; i++) {

var child = node.childNodes[i];

if (child.nodeType == document.ELEMENT\_NODE) {

if (child.nodeName == tagName)

amount.push(child);

findNode(child);

}

}

}

findNode(node);

return amount;

}

console.log(byTagName(document.body, &quot;h1&quot;).length);

// → 1

console.log(byTagName(document.body, &quot;span&quot;).length);

// → 3

let para = document.querySelector(&quot;p&quot;);

console.log(byTagName(para, &quot;span&quot;).length);

// → 2

### Sjors

function byTagName(node, tagName) {

let nodeList = []

function findTagName(node, tagName) {

if (node.nodeName === tagName.toUpperCase()) {

nodeList.push(node)

}

for (child of node.children) {

findTagName(child, tagName)

}

}

findTagName(node, tagName);

return nodeList;

}

console.log(byTagName(document.body, &quot;h1&quot;).length);

// → 1

console.log(byTagName(document.body, &quot;span&quot;).length);

// → 3

let para = document.querySelector(&quot;p&quot;);

console.log(byTagName(para, &quot;span&quot;).length);

// → 2

### Janno

console:

i = getElementsByTagName(body)

i

body  childNodes

- h1 en text
- zie nodeName en NodeType

script.js:

function byTageName(node, tagName) {

let found = [];

tagName = tagName.toUpperCase();

function validate(node) {

for (let i = 0, i \&lt; node.childNodes.length; i++) {

let child = node.childNodes[i];

if (child.nodeType == document.ELEMENT\_NODE) {

if (child.nodeName == tagName) {

found.push(child);

}

validate(child)

}

}

}

validate(node);

return found;

}

console.log(byTagName(document.body, &#39;p&#39;));

console.log(byTagName(document.body, &#39;span&#39;));

- in hoofdletters, want in de DOM staan ze in hoofdletters
- loopen over childNodes
- p pushen en childNodes van p checken
- tweede validate function met child om te checken of p nog children heeft
- je kunt ook loopen over children ipv nodeTypes
- eerste stappen definiëren/flow uitdenken en dan pas code schrijven: dit is de grootste klus
- is niet erg als ik hier nu niet zelf op ben gekomen, janno heeft hier meerdere iteratieslagen overheen gegooid

## h18: forms

belangrijk om feature te laten werken zonder js  progressive enhancement

niet beoordeeld op samenvattingen van eloquent js

zie av1 en av2 voor beoordeling  gooi dat in wiki

## Huiswerk

- HOF research
- loopen research, alleen: math, filter, reduce
- document findings
- work on static feature
- wiki indelen onder frontend, backend

# Week 4

## Huiswerk

### filter

maakt nieuwe array met alleen elementen die voldoen aan de conditie(s) die je hebt opgesteld

### map

maakt nieuwe array

array lengte blijft hetzelfde, maar past de elementen in de array aan; values worden getransformed

### reduce

heeft extra parameter: start value (accumulator)

## Higher order functions

functie meegeven aan andere functie als argument, of returns een functie

functies zijn values; kunnen ook opgeslagen worden in variabelen

- design pattern hoe je je code schrijft

### voordelen

- minder bugs (makkelijker om te beredeneren)
- minder tijd (herbruikbare code)
- meer structuur

### Waarom?

compositie

- compose small functions into big functions

### for loop

zo lang de i kleiner is dan (…), dan voert het de code tussen de { } uit

### filter ![](RackMultipart20200621-4-uhmm1n_html_4ab677202bda2a90.png)

![](RackMultipart20200621-4-uhmm1n_html_cc843750510a7991.png)

### HOF vs for loop

hang van de use case af welke je gebruikt

reduce is bijv. heel zwaar

## Looping

map, filter, reduce

- pdrachten op DLO maken in deze les:

![](RackMultipart20200621-4-uhmm1n_html_fee70bb26a283fb2.png)

## Deadline

A1 &amp; A2 (Wiki en code): 21-6

## Opleveringen

### A1 (zondag 21-6: wiki)

niet via een call

- documentatie over begrippen
  - scope
  - context
  - closure
  - hoisting
- progressive enhancement uitleggen en een frontend component volgens dit principe maken
- verwijzing naar bronnen (APA)

### A2 (dinsdag 23-6: code)

via een call

#### code opleveren

statisch: github-pages

niet statisch: heroku, now, zeit.co of digital ocean gebruiken

# Week 5

## prototypes

… in js is a property on a function that points to an Object

in console:

Array.prototype

- geeft alle methods that live on the Arrays prototype

functionaliteiten van een prototype toevoegen

ipv Onbject.create:

const snoop = new Animal(&#39;Snoop, &#39;Dog&#39;, 10);

![](RackMultipart20200621-4-owvc2m_html_ea96fbc8fbc507ec.png)

bij &#39;new&#39; gebeuren er in js een aantal dingen onder water (zie comments)

hiermee maak je eigenlijk classes aan, voor efficientere code

![](RackMultipart20200621-4-owvc2m_html_9451e76e6d1e387c.png)

## Hoisting

= variabele en function declarations are physically moved to the top of your code

alle declaraties van variabelen en functies worden gehoist: memory allocated

functies worden direct in het geheugen geplaatst

variabalen krijgen undefined als value

execution context

- global
- function

normaal gesproken zitten we in global

wann er een function is gecalled, ontstaat er een function execution context

- creation fase
- execution fase

## Closures

bijv. in een outer function staan wat variabelen gedeclareerd en een inner function: de inner function heeft door closures toegang tot de variabelen van de outer function

de inner function maakt een closure over de outher function heen

bijv. met map, filter, reduce ga je aan de slag met prototype

## Huiswerk

document findings of:

- hoisting
- closures
- prototypes in JS (is extra)

continue working on FE feature, zorg dat js werkt

# Week 6

# History of async requests JS

## Callbacks

fetching data needs time

we kunnen een referentie naar een functie maken en deze opslaan in een variabele

de variabele kunnen we daarna benoemen met de parameters van de functie

bij het aanroepen van een andere functie kun je ook de variabele als

![](RackMultipart20200621-4-hsvm5_html_5b3bde887fd2c12.png)

![](RackMultipart20200621-4-hsvm5_html_6815a17262b980ae.png)

de callback is de functie die je meestuurt als argument, dus add = callback

![](RackMultipart20200621-4-hsvm5_html_3d9f593ec809cd82.png)

![](RackMultipart20200621-4-hsvm5_html_7617543360d1106b.png)

## Promises

om de complexiteit van asynchronous requests manageable maken

drie states:

- pending (default)
- fulfilled (when your promise is ready)
- rejected (when someth goes wrong)

### creating

const promise = new Promise((resolve, reject) =\&gt; {

//write logic

});

![](RackMultipart20200621-4-hsvm5_html_685941bf5452df40.png)

### listening

![](RackMultipart20200621-4-hsvm5_html_8dbd167657ecb0d8.png)

![](RackMultipart20200621-4-hsvm5_html_90af5a8008a579c0.png)

![](RackMultipart20200621-4-hsvm5_html_15013a4f17255ce4.png)

dit is overzichtelijker dan die eerste callback functies van eerst

![](RackMultipart20200621-4-hsvm5_html_3e7c9d2e15e9c2f2.png)

een .then zal weer een promise uitvoeren, dus dan kun je meerdere .thens chainen

## Async-await

![](RackMultipart20200621-4-hsvm5_html_8b70c9f20f48ce8.png)

zie fun fun functions

async functions always return us a promise

![](RackMultipart20200621-4-hsvm5_html_aca6fb0a7f6348f8.png)

vroeger waren er alleen callbacks, daarna zijn promises geïntroduceerd

JS event loop video checken

## wiki

sub page voor alle a1 dingen (alles in 1 pagina)

___

Converted from Word to Markdown with Word to Markdown Converter, https://word2md.com/