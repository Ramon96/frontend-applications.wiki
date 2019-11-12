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
Dat kan zeker maar het mooie van Sass is dat ik Css veel leesbaarder en korter kan schrijven. Ik kan in een script een huis-style definiëren en in al mijn andere Sass bestanden includen. je kan gemakkelijk Sass inladen in een andere script en het word uit eindelijk in geheel Css script gecompiled.

## De core
De [App.js](https://github.com/Ramon96/frontend-applications/blob/master/src/App.js) is het core script. Dit is waar alleen een beetje samen komt. Hier importeer ik dan ook alle grote componenten. Het importeren van de componenten doe ik het liefs boven in me script zodat ik gemakkelijk kan zien wat ik kan importeren. 
