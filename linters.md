# Linters
Linters helpen je bij het vinden en oplossen van syntaxfouten, bugs en andere problemen in je code. In plaats van urenlang te zoeken naar wat er mis is met je code, zorgt de linter ervoor dat je tijd en stress bespaart. Het analyseert je code en geeft aan waar het probleem plaats vind. Hierdoor kan je een stuk efficiënter werken en sneller de fouten.oplossingen vinden. Met behulp van een linter kun je dus effectiever coderen en je codekwaliteit verbeteren.

### ESlint
ESLint is een tool die je helpt bij het vinden en oplossen van problemen in JavaScript. Het maakt gebruik van een verzameling van rules die allemaal een andere functionaliteit bieden en aangepast kunnen worden. Door deze regels zorgt ESLint ervoor dat de kwaliteit van de code verbeterd en dat er consistent wordt gecodeerd. Het helpt je om fouten te vinden en die te corrigeren. Ook zorgt het als je binnen een team werkt voor een vaste coderingsstijl.

### Ander
Hoe werkt het

### Voordelen en nadelen
Opsomming per linter


### Gekozen Linters
aangezien ESLint wordt aangeraden en het mij ook een fijn programma lijkt ga ik deze gebruiken. Alleen ik heb het geïnstalleerd en het proberen te snappen maar er is niet echt iets uitgekomen. Dus momenteel gebruik ik geen Linter. Maar ik gebruik wel Github Codepilot voor mijn code ook al is het geen Linter.


<br><br>

# Formatters
Een Formatter zorgt ervoor dat de code er netjes uit gaat zien. Hierdoor zorg je ervoor dat je code er netjes en leesbaar uitziet. Zowel voor jezelf als voor andere mensen waarmee je samen werkt.

### Prettier
[Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode&ssr=false#overview) zorgt ervoor dat je via een consistente manier je code schrijft. Dat doet Prettier door middel van regels die je eventueel ook zelf kan toevoegen. Je kan ervoor kiezen om een keyboard short cut te gebruiken of het in te stellen dat als je de code saved dat het dan automatisch gaat. Het geld niet alleen voor de HTML maar voor veel soorten bestanden. Namelijk ook de JavaScript, JSON, CSS, SCSS en Markdown. En nog een aantal andere maar die gebruik ik dit project niet of ken ik niet. 

<img width="1912" alt="prettier" src="https://github.com/Serenoiia/projectTech/assets/118215949/956740de-a517-4eb1-914b-4fa0bfc5cc7a">

### Beautify
Net zoals Prettier maak [Beautify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify) je code netjes. Alleen hier kan je niet je eigen regels aan toevoegen. 
Daarnaast kan je alleen de javascript, JSON, CSS, Sass, en HTML formaten en geen andere code talen. Om de Formatter te laten werken moet je de keyboard short cut `cmd+b` gebruiken.

<img width="1912" alt="beautify" src="https://github.com/Serenoiia/projectTech/assets/118215949/80725f4e-d63f-4645-8d62-af9566d39116">

### Voordelen
* Beide Formatters zijn gratis
* Prettier kan je Formatter regels aanpassen.
* Prettier heeft 15 code langgages
* Prettier heeft plug-ins

### Nadelen
* Beautify kan je geen regels aanpassen
* Beautify werkt bij een paar code langgages maar.

### Gekozen Formatter
Tijdens mijn Assessment ga ik werken met Prettier. Waarom ik hiervoor heb gekozen is heel simpel. Het wordt automatisch aangepast elke keer als je op save klikt. Dus je hoeft niet steeds een short cut in te typen. Daarnaast ondersteund het meer code talen en kan je eigen regels maken wat voornamelijk handig is binnen een team project. Ook werkt het in de les aangeraden.

<br><br>

# Clean Code JavaScript concepts

 ```js
const yyyymmdstr = moment().format("YYYY/MM/DD");
 ``` 
1. Use meaningful and pronounceable variable names <br>
2. Don't add unneeded context <br>
3. Function names should say what they do<br>
4. Don't use flags as function parameters<br>
5. Error Handling
6. Use consistent capitalization
7. Comments

Bron: https://github.com/ryanmcdermott/clean-code-javascript
<hr>

# Linters

Write about how you implemented linters and how you researched them.

* What linters did you research and why did you chose a specific linter to install into your project?
* What formatters did you research and why did you chose a specific linter to install into your project?
* How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?
* How did you configure the linters and what rules are you using?
