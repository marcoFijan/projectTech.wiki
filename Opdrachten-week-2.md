# Opdrachten Week 2

## Samenvattingen
### Javascript and the Browser
Een _Network protocol_ beschrijft een stijl of communicatie over een netwerk. Er zijn protocolen voor het versturen van email, ontvangen van email, delen van bestanden etc. 
Een _Hypertext Transfer Protocol (HTTP)_ is een protocol voor het ophalen van resources. Voor het ophalen beschijf je de naam van de resource en de versie van de protocol die hij probeert op te halen:
```javascript 
GET /index.html HTTP/1.1
```
De _Transmission Control Protocol (TCP)_ is een protocol die ervoor zorgt dat de computer wait, of listen. Elke listener heeft een nummer (port). 
De listening computer heet de server en de connecting computer heet de client.

Een _URL (Uniform Resource Locator)_ is zo opgebouwd:
HTTP protocol, Server, path

Met een domain name kun je makkelijk in normale taal IP-adress van computers opzoeken.

Omdat niet iedereen te vertrouwen is op het web, is er besloten dat je met javascript gelimiteerd wordt met wat je op de computer kan doen. Zo kun je bijvoorbeeld niet iemands bestanden inzien vanaf een andere computer met javascript. Het isoleren van een programming environment heet _sandboxing_

## The Document Object Model
In elke HTML tag kunnen we nagaan waar deze tag voor staat. Dit heet de _Document Object Model_, of DOM in het kort.
Data sctructuur noemen we een 'tree' wanneer het een vertakkeling heeft en geen cycles en heeft daarnaast een alleenstaande root. In DOM, document,documentElement is de root. 

Nodes is de route naar 

## Exercise
Ik snapte hier niet precies wat ik moest doen. Ik heb hier wat gedaan wat ik denk dat goed is maar ik denk dat het fout is. Ik vond het iets te vaag uitgelegd wat nu precies de opdracht was. 
```javascript
<h1>Heading with a <span>span</span> element.</h1>
<p>A paragraph with <span>one</span>, <span>two</span>
  spans.</p>

<script>
  function byTagName(node, tagName) {
    // Your code here.
    var desArray = desArray + node.getElementByTagName(tagName);.toLowerCase;
    return desArray;
  }

  console.log(byTagName(document.body, "h1").length);
  // → 1
  console.log(byTagName(document.body, "span").length);
  // → 3
  let para = document.querySelector("p");
  console.log(byTagName(para, "span").length);
  // → 2
</script>
```