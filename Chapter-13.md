## [Chapter 13: JavaScript And The Browser](https://eloquentjavascript.net/13_browser.html)

### Networks and the Internet

A **network protocol** describes a style of communication over a network. There are protocols for sending email, for fetching email, for sharing files, and even for controlling computers that happen to be infected by malicious software. For example, the **Hypertext Transfer Protocol** **(HTTP)** is a protocol for retrieving named resources (chunks of information, such as web pages or pictures)

A TCP connection works as follows: one computer must be waiting, or listening, for other computers to start talking to it. To be able to listen for different kinds of communication at the same time on a single machine, each listener has a number (called a port) associated with it. Most protocols specify which port should be used by default. For example, when we want to send an email using the SMTP protocol, the machine through which we send it is expected to be listening on port 25.

Another computer can then establish a connection by connecting to the target machine using the correct port number. If the target machine can be reached and is listening on that port, the connection is successfully created. The listening computer is called the server, and the connecting computer is called the client.

### HTML and JavaScript

Some attributes can also contain a JavaScript program. The \&lt;button\&gt; tag shown next (which shows up as a button) has an onclick attribute. The attribute&#39;s value will be run whenever the button is clicked.

\&lt;button onclick=&quot;alert(&#39;Boom!&#39;);&quot;\&gt;DO NOT PRESS\&lt;/button\&gt;

### sandbox

Yet the attraction of the Web is that you can browse it without necessarily trusting all the pages you visit. This is why browsers severely limit the things a JavaScript program may do: it can&#39;t look at the files on your computer or modify anything not related to the web page it was embedded in.

Isolating a programming environment in this way is called sandboxing, the idea being that the program is harmlessly playing in a sandbox.