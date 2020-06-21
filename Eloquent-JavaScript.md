## [Chapter 13: JavaScript And The Browser](https://eloquentjavascript.net/13_browser.html)

### Networks and the Internet

> A **network protocol** describes a style of communication over a network. There are protocols for sending email, for fetching email, for sharing files, and even for controlling computers that happen to be infected by malicious software. For example, the **Hypertext Transfer Protocol** **(HTTP)** is a protocol for retrieving named resources (chunks of information, such as web pages or pictures)

> A TCP connection works as follows: one computer must be waiting, or listening, for other computers to start talking to it. To be able to listen for different kinds of communication at the same time on a single machine, each listener has a number (called a port) associated with it. Most protocols specify which port should be used by default. For example, when we want to send an email using the SMTP protocol, the machine through which we send it is expected to be listening on port 25.

> Another computer can then establish a connection by connecting to the target machine using the correct port number. If the target machine can be reached and is listening on that port, the connection is successfully created. The listening computer is called the server, and the connecting computer is called the client.

### HTML and JavaScript

> Some attributes can also contain a JavaScript program. The \&lt;button\&gt; tag shown next (which shows up as a button) has an onclick attribute. The attribute&#39;s value will be run whenever the button is clicked.

`<button onclick="alert('Boom!');">DO NOT PRESS</button>`

### Sandbox

> Yet the attraction of the Web is that you can browse it without necessarily trusting all the pages you visit. This is why browsers severely limit the things a JavaScript program may do: it can&#39;t look at the files on your computer or modify anything not related to the web page it was embedded in.

> Isolating a programming environment in this way is called sandboxing, the idea being that the program is harmlessly playing in a sandbox.

## [Chapter 14: The Document Object Model](https://eloquentjavascript.net/14_dom.html)

> The browser builds up a model of the document&#39;s structure and uses this model to draw the page on the screen.

### Trees

> We call a data structure a _tree_ when it has a branching structure, has no cycles (a node may not contain itself, directly or indirectly), and has a single, well-defined _root_. In the case of the DOM, document.documentElement serves as the root.

> The same goes for the DOM. Nodes for elements, which represent HTML tags, determine the structure of the document. These can have child nodes. An example of such a node is document.body. Some of these children can be leaf nodes, such as pieces of text or comment nodes.

> Each DOM node object has a nodeType property, which contains a code (number) that identifies the type of node. Elements have code 1, which is also defined as the constant property Node.ELEMENT\_NODE. Text nodes, representing a section of text in the document, get code 3 (Node.TEXT\_NODE). Comments have code 8 (Node.COMMENT\_NODE).

![frontend-hw-week-2-1](https://user-images.githubusercontent.com/64483507/82734843-cac8ef80-9d1d-11ea-87e7-d984c453fe71.jpg)

> The leaves are text nodes, and the arrows indicate parent-child relationships between nodes.

### Moving through the tree

> The firstChild and lastChild properties point to the first and last child elements or have the value null for nodes without children. Similarly, previousSibling and nextSibling point to adjacent nodes.

> There's also the children property, which is like childNodes but contains only element (type 1) children, not other types of child nodes. This can be useful when you aren't interested in text nodes.

```function talksAbout(node, string) {
  if (node.nodeType == Node.ELEMENT_NODE) {
    for (let i = 0; i < node.childNodes.length; i++) {
      if (talksAbout(node.childNodes[i], string)) {
        return true;
      }
    }
    return false;
  } else if (node.nodeType == Node.TEXT_NODE) {
    return node.nodeValue.indexOf(string) > -1;
  }
}

console.log(talksAbout(document.body, "book"));
// → true
```


> Because childNodes is not a real array, we cannot loop over it with for/of and have to run over the index range using a regular for loop or use Array.from.

> The nodeValue property of a text node holds the string of text that it represents.

### Finding elements

> But if we want to find a specific node in the document, reaching it by starting at document.body and following a fixed path of properties is a bad idea. Doing so bakes assumptions into our program about the precise structure of the document—a structure you might want to change later.

> Another complicating factor is that text nodes are created even for the whitespace between nodes. The example document’s <body> tag does not have just three children (h1 and two p elements) but actually has seven: those three, plus the spaces before, after, and between them.

### Changing the document

> The replaceChild method is used to replace a child node with another one. It takes as arguments two nodes: a new node and the node to be replaced. The replaced node must be a child of the element the method is called on. Note that both replaceChild and insertBefore expect the _new_ node as their first argument.

### Creating nodes

```<p>The <img src="img/cat.png" alt="Cat"> in the
  <img src="img/hat.png" alt="Hat">.</p>

<p><button onclick="replaceImages()">Replace</button></p>

<script>
  function replaceImages() {
    let images = document.body.getElementsByTagName("img");
    for (let i = images.length - 1; i >= 0; i--) {
      let image = images[i];
      if (image.alt) {
        let text = document.createTextNode(image.alt);
        image.parentNode.replaceChild(text, image);
      }
    }
  }
</script>
```

> The loop that goes over the images starts at the end of the list. This is necessary because the node list returned by a method like getElementsByTagName (or a property like childNodes) is _live_. That is, it is updated as the document changes. If we started from the front, removing the first image would cause the list to lose its first element so that the second time the loop repeats, where i is 1, it would stop because the length of the collection is now also 1.

## Attributes

```<p data-classified="secret">The launch code is 00000000.</p>
<p data-classified="unclassified">I have two feet.</p>

<script>
  let paras = document.body.getElementsByTagName("p");
  for (let para of Array.from(paras)) {
    if (para.getAttribute("data-classified") == "secret") {
      para.remove();
    }
  }
</script>
```

### Styling

> The property names in the style object for such properties have their hyphens removed and the letters after them capitalized (style.fontFamily).

## [Chapter 15: Handling Events](https://eloquentjavascript.net/15_event.html)

### Propagation

> But if both the paragraph and the button have a handler, the more specific handler—the one on the button—gets to go first. The event is said to propagate outward, from the node where it happened to that node&#39;s parent node and on to the root of the document. Finally, after all handlers registered on a specific node have had their turn, handlers registered on the whole window get a chance to respond to the event.

> At any point, an event handler can call the stopPropagation method on the event object to prevent handlers further up from receiving the event. This can be useful when, for example, you have a button inside another clickable element and you don&#39;t want clicks on the button to activate the outer element&#39;s click behavior.

> It is also possible to use the target property to cast a wide net for a specific type of event. For example, if you have a node containing a long list of buttons, it may be more convenient to register a single click handler on the outer node and have it use the target property to figure out whether a button was clicked, rather than register individual handlers on all of the buttons.

```
<button>A</button>
<button>B</button>
<button>C</button>
<script>
  document.body.addEventListener("click", event => {
    if (event.target.nodeName == "BUTTON") {
      console.log("Clicked", event.target.textContent);
    }
  });
</script>
```

### Scroll events

Drawing a progress bar above the document and update it to fill up as you scroll down with the following code:

```
<style>
  #progress {
    border-bottom: 2px solid blue;
    width: 0;
    position: fixed;
    top: 0; left: 0;
  }
</style>
<div id="progress"></div>
<script>
  // Create some content
  document.body.appendChild(document.createTextNode(
    "supercalifragilisticexpialidocious ".repeat(1000)));

  let bar = document.querySelector("#progress");
  window.addEventListener("scroll", () => {
    let max = document.body.scrollHeight - innerHeight;
    bar.style.width = `${(pageYOffset / max) * 100}%`;
  });
</script>
```

### Focus events

An element can gain focus, the browser fires a `focus` event on it. It's called a `blur` event when the element loses focus.

```
<script>
  let help = document.querySelector("#help");
  let fields = document.querySelectorAll("input");
  for (let field of Array.from(fields)) {
    field.addEventListener("focus", event => {
      let text = event.target.getAttribute("data-help");
      help.textContent = text;
    });
    field.addEventListener("blur", event => {
      help.textContent = "";
    });
  }
</script>
```