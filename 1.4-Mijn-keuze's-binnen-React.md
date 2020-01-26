Omdat React component based is en ik dus code vanuit andere scipts kan inladen heb ik er over na gedacht hoe mijn Folder structuur eruit zou moeten zien.

## Folder structuur
```
docs (build versie die live staat)
src (development folder, in deze folder vind je de main scripts zoals App.js wat de core van de applicatie bevat)
 |
  - components (Hier zitten mijn componenten in)
   |
    - helpers ( Hier zitten scripts in die functie's helpen bij het verkijgen van nodige data bv: runQuery )
    - layout ( Hier zitten componenten in die verantwoordelijk zijn voor de layout bv een menu )
    - page ( Hier zitten de pagina's in ) 
  - img (Afbeeldingen die door de applicatie gebruikt word
  - static ( hier zitten mijn sass files in )
   | 
    - helpers ( hier zitten sass files in die functie's bevatten en het huilstyle heeft zodat ik die vanuit andere sass bestanden kan aanroepen )
```
# Waarom Sass
React kan vanuit zich zelf al bepaalde style's hanteren. Waarom kies ik ervan dan voor om Sass te gebruiken?
Ik vind het fijn om code en styling gescheiden te houden. Als een developer de kleur van een knop wilt veranderen wil ik niet dat die persoon door alle componenten moet zoeken om een kleur te veranderen. Ook is het zo dat als een developer geen React kan hij nog wel de styling kan aanpassen. Ik zou dus iemand kunnen aanwijzen om de styling te verzorgen. Ik houdt het werk gescheiden. 

Tof, maar dan kan je ook gewoon css gebruiken toch? 
Dat kan zeker maar het mooie van Sass is dat ik Css veel leesbaarder en korter kan schrijven. Ik kan in een script een huis-style definiëren en in al mijn andere Sass bestanden includen. je kan gemakkelijk Sass inladen in een andere script en het word uit eindelijk in geheel Css script gecompiled. Kortom ik kan sass een gewenste logica meegeven waardoor ik me niet al teveel druk hoef te maken om de huisstyle

## De Core
De [App.js](https://github.com/Ramon96/frontend-applications/blob/master/src/App.js) is het core script. Dit is waar alleen een beetje samen komt. Hier importeer ik dan ook alle grote componenten. Het importeren van de componenten doe ik het liefs boven in me script zodat ik gemakkelijk kan zien wat ik kan importeren (Ik vind het dan ook fijn om de functie's en klassen dan onderin me script te exporten.) 

Dat ziet er dan zo uit.
```
import React, { Component } from 'react';
import { BrowserRouter as Router, Route } from 'react-router-dom';
import Header from './components/layout/Header';
import Home from './components/page/home';
import Doodle from './components/page/doodle';
import './static/App.css';
```
In het voorbeeld hierboven laad ik React in, de nodige componenten, Css en een module genaamd [react-router](https://www.npmjs.com/package/react-router). 

### Routes
In App.js zet ik dan ook mijn Routes op. 
Dat bekend dat als ik bijvoorbeeld het pad naar `/Doodle` meegeef dat hij dan de juiste component inlaadt. 
Dat betekend dus dat als je naar home gaat dat je route moet zetten op `/`.
Klinkt allemaal heel simpel ( En dat is het in principe ook ).
Toch liep ik tegen een probleem aan, en dat is dat ik hij in elke route de home pagina inlaadt. 

#### Waarom gebeurt dit? 
De route kijkt wanneer jou gegeven route voorkomt in de url. Dat betekend dat als jij een route maakt naar `/Doodle` Dat hij ook zou werken op `/Doodleskadfhasjdf` zolang het stukje `/Doodle` maar overeen komt. 
Om dit op te lossen kan je **exact** gebruiken in route. Dit betekend dat het precies moet overeen komen met je definitie. Dat ziet er dan zo uit. 
```
      <Router basename={this.url}>
        <Header />
        <Route exact path='/' component = { Home }></Route>
        <Route path='/doodle' component={ Doodle }></Route>
      </Router>
```

## Het binnen halen van informatie. 
Ik heb een component genaamd [ObjectDescription](https://github.com/Ramon96/frontend-applications/blob/master/src/components/ObjectDescription.js) Dit component is verantwoordelijk van het binnen halen van de data. Hier staat een query in die ervoor zorgt dat ik de data kan binnen halen. en dat ik hem vervolgens kan renderen waar dan ook dat ik dat zou willen. Dat is niet heel zo interessant. Maar om de data op te kunnen halen en om te gebruiken moet de data eerst binnen gehaald worden en in een formaat omgezet worden die ik kan gebruiken. Dit doe ik doormiddel van mijn [runQuery](https://github.com/Ramon96/frontend-applications/blob/master/src/components/helpers/runQuery.js) Dit scriptje haalt de data op en zet hem om naar json. Het doet misschien niet veel, maar ik kan dit script wel hergebruiken waar ik dat dan ook nodig zou hebben. Dit is een krachtig onderdeel van het werken met components. Wat als ik nou iets anders wil binnen halen dan een beschrijving? dan kan ik altijd runQuery importeren en gebruik maken van zijn functionaleit. 

**Met dank aan Tomas Stolp bij het helpen van het opzetten van de runQuery**