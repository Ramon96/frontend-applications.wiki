## Het opstarten
De afgelopen 2 weken waren een Rollercoaster. Persoonlijk vond ik de eerste dag het minst interessant. De hele dag braaf stil zitten op een stoel zitten en aandachtig naar een bom van informatie luisteren is niet me sterkste eigenschap (Met alle respect natuurlijk). Ik ben eigenlijk de afgelopen 2 weken nooit tevreden geweest met elk concept wat ik mogelijk kon bedenken. Toen ik DoodleItYourself had bedacht was ik zelf behoorlijk enthousiast, maar toen ik mijn idee aan Cindy pitchte merkte ik al gouw dat ze niet erg bewogen was van mijn idee. Dit heeft uiteindelijk wel een duik geslagen in het vertrouwen van mijn idee. 

## Hoe was mijn ervaring met de technieken
React vond ik wel tof om mee te werken. Ik begon een dag voor de oplevering eindelijk een beetje te begrijpen wat ik allemaal aan het doen was, dus het heeft me wel even gekost. Wat de klas allemaal met Sparql aan het doen was, was voor mij best wel hocus pocus ( En moet ik eerlijk toegeven dat ik het ook niet erg interessant vind ). 
Al met al, wat vind ik er zelf van?

Ik ben niet tevreden met het eindresultaat, ik denk dat ik er normaal gesproken meer uit zou kunnen halen, Maar ben ik wel tevreden met wat ik geleerd heb. Ik heb wel ontzettend veel nieuwe dingen geleerd en dat kan ik voor altijd in m'n zak steken. 

Ben ik ontevreden met wat ik heb gedaan?
Nee dat zou ik niet zeggen, Ik heb een hoop geleerd over Frameworks en React. En heb samen met me Team een leuke een leerzame 2 weken gehad.


## Concepten binnen React die uitdagend voor mij waren. 
### Props
Props was voor mij in het begin moeilijk om te begrijpen. Nu snap ik dat, je dat kan gebruiken om iets aan je child mee te kunnen geven. De verheldering kwam voor mij door naar voorbeelden te bekijken van andere mensen.

### Components
Waar ik ook moeite mee had is wanneer je een component moet onderverdelen in kleinere components. Danny heeft mij de tip gegeven om alles gewoon in het groot te maken, en dan later alles weer in kleinere components te verdelen als dat handig is. Er zijn op het momenteel nog geen concrete afspraken over wat nou de ideale uitwerking is. Wat voor mij hielp om components beter te begrijpen is door het als losse logica te zien.

### Lifecycles
Wat ik nog niet begreep aan Lifecycles is hoe je variabelen kan gebruiken die al in een lifecycle staan. 

stel je hebt 
```
ComponentDidMount(){
 var hallo = "Ik ben een variabel";
}
```
Ik wil hallo veranderen naar `hallo = "Hey hoe gaat het "`
Hier liep ik op vast, ik probeerde namelijk de variabel vanuit een functie aan te passen. Maar de functie die zegt: "Die 'hallo' waar je het over hebt, die ken ik helemaal niet."

De oplossing was eigenlijk makkelijk dan ik had gedacht. 
Ik kan namelijk een andere lifecycle aanroepen. bijvoorbeeld `ComponentDidUpdate()` Die snapt de context van Hallo wel.

## Strategie
Ik werkte aan dit project in doelen. Mijn strategie is dan ook om van doel naar doel te werken. Zo wist ik altijd waar mijn prioriteit was.
Dit zijn doelen als:
- [x] Sparql Query kunnen outputten in een console.log
- [x] Spaql Query kunnen outputten in de Html
- [x] React Router Opzetten
- [x] Een werkende Canvas board
- [ ] Een goeie beschrijving uit Spaql halen
- [ ] Uitgewerkte Homepagina
- [ ] Elke pagina mooi gestyled
- [ ] Een galerij
- [ ] De mogelijkheid om je tekening op te kunnen slaan

