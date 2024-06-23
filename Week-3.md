# Maandag 17 juni
## Bouwen 
Ik ben begonnen met mijn code refactoren en issues te sluiten.

* [Refactoring](https://github.com/Hadil24A/proof-of-concept/commit/e2920f18e84bf8fcbf887e52a6f5eb8e54488a6f)
* [Gesloten issue](https://github.com/Hadil24A/proof-of-concept/commit/f3c543487f6d2465f42af98850634dcdf99f802b)

Om de site ook te laten werken zonder JavaScript heb ik ``a href`` gemaakt van de button's. Dat is de eerste laag van PE.
```
<foreignObject x="190" y="10" width="50" height="50">
  <a href="#moreInf-5" class="openPopup" data-popup-id="moreInf-5">+
</foreignObject>
```

## Integreren
[Commit 8](https://github.com/Hadil24A/proof-of-concept/commit/6a105d1e56865075166eed3de83a5ca75330fe6e)

#### [Live URL](https://proof-of-concept-jb4m.onrender.com/)

# Dinsdag 18 juni 
## Bouwen
Als JavaScript is uitgeschakeld, heb ik een andere styling dan wanneer het is ingeschakeld. Ik heb opgezocht hoe je JavaScript-detectie in CSS kunt doen. (zie bron) 
```
@media (scripting: enabled)  
```
**Bronnen**:
* https://ryanmulligan.dev/blog/detect-js-support-in-css/

## Schetsen
Ik wilde de andere SVG's ook op de site plaatsen en heb bedacht om `display: grid;` te gbruiken. Daarnaast heb ik een schets gemaakt om dit te verduidelijken.

<img src="https://github.com/Hadil66/proof-of-concept/assets/144008714/bf58f04d-8670-484b-b77a-4e2fa9dd4273" width="500px">  

# Woensdag 19 juni
## Testen
Ik heb een toegankelijkheidstest uitgevoerd en kreeg een score van 100 🎉
<img src="https://i.imgur.com/NwubxFJ.png" width="500px">

Vervolgens heb ik ook de performance getest en daar uit kwam een score van 98.
<img src="https://i.imgur.com/pmoT5EO.png" width="500px">

## Analyseren
Ook heb ik onderzoek gedaan naar [same-document view transitions](https://developer.chrome.com/docs/web-platform/view-transitions/same-document?hl=nl#:~:text=When%20a%20view%20transition%20runs,Chrome%20as%20of%20Chrome%20111). Mijn plan was om dit in mijn site te implementeren, maar helaas ben ik er niet aan toegekomen.


## Bouwen 
Als laatst heb ik een paar kleine dingen aangepast zoals de svg height, margin en overflow.

# Donderdag 20 juni
## Sprint review met de opdrachtgever
* Leuke animaties in de SVG
* Het plusje is niet gecentreerd
* Interessant hoe iedereen een andere methode heeft gebruikt voor gevallen waarin JavaScript niet beschikbaar is (trouwens ook iets dat ze niet doen)


# Zondag 23 juni 
## Bouwen
Ik heb view transitions toegevoegd.
```
if (document.startViewTransition) {
  document.startViewTransition(function () {
    popupElement.classList.toggle('active')
})

} else {
  popupElement.classList.toggle('active')      
}
```
## Integreren
[Commit](https://github.com/Hadil66/proof-of-concept/commit/20ff593869b25c12855155c7daa7c8ae57dc7a90)

De buttons scrollen nu niet meer naar de pop-ups.