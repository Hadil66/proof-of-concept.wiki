# Maandag 10 juni
## Analyseren 
Ik ben er achter gekomen dat de popover op de mobiele versie niet onder de infographic komt te staan, maar er op. Ik ga het daarom alleen gebruiken bij de desktop versie.

## Bouwen
Ik heb de popover veranderd naar een div die je met javascript toggled.
> EJS
```
<% tno.forEach(item => { %>
    <% item.chapters.forEach(chapter => { %>
        <button class="openPopup" data-popup-id="moreInf-<%= chapter.id %>">+</button>
        <article>
            <div class="mobilePopup" id="moreInf-<%= chapter.id %>">
                <button class="closePopupButton"> <img src="/images/closeButton.svg" alt="close popup">
                </button>
                <img class= "popupImage"/images/<%= chapter.id %>.<%= chapter.title %>.svg" alt="<%= chapter.title %>">
                <p class="title"><%= chapter.id %> <%= chapter.title %></p>
                <p class="content"><%- chapter.content %></p>
                <!-- <a href="#"> Bekijk de video <img src="/images/arrow.svg"></a> -->
            </div>
        </article>
    <% }); %>
```

> CSS
```
.mobilePopup {
  width: 326px;
  border: none;
  background: var(--tno-grey);
  padding: 2em;
  margin: 2em;
  height: max-content;  
  display: none;
  position: relative;
}

.closedPopup {
  display: none;
}

.mobilePopup.active {
display: block;
}
```
> JavaScript
```
document.addEventListener('DOMContentLoaded', () => {


    // Open popup
    document.querySelectorAll('.openPopup').forEach(button => {
        button.addEventListener('click', () => {
            let popupId = button.getAttribute('data-popup-id');
            document.getElementById(popupId).classList.add('active');
        });
    });


    // Close popup
    document.querySelectorAll('.closePopupButton').forEach(button => {
        button.addEventListener('click', () => {
            button.closest('.mobilePopup').classList.remove('active');
        });
    });
});
```

Vervolgens heb ik de images  progressive enhanced  door ze een nieuwe format te geven, namelijk avif en webp.

```
<picture>
  <source type="image/avif" srcset="/images/closeButton.avif">
  <source type="image/webp" srcset="/images/closeButton.webp">
  <img class="popupImage" src="/images/closeButton.svg" alt="close popup">
</picture> 
```
## Integreren 
[Commit 4](https://github.com/Hadil24A/proof-of-concept/commit/9337c2f278890c1d88548862595e9181a05376dd)

## Bouwen
Ook heb ik lazy loading toegevoegd aan de images in de pop-up.
```
<img class="popupImage" src="/images/closeButton.svg" alt="close popup" loading="lazy">
```

## Integreren
[Commit 5](https://github.com/Hadil24A/proof-of-concept/commit/5847605d3cd513b14195076c4b352301d8540abc)

# Woensdag 12 juni
## Bouwen

- infographic met button (mobile version)

**To do:**
* images niet zichtbaar (avif en webp)
* button die naar beneden scrollt als je op de button klikt
* 

# Donderdag 13 juni
## Bouwen
Het is toch niet zo handig dat de buttons en infographic geen 1 geheel zijn. Het is namelijk niet responsive aangezien ik position absolute moet gebruiken. Ook kan ik de infographic niet animeren. Ik ben daarom opnieuw begonnen met coderen. 

De bedoeling is dat de openPopup-knoppen op de infographic SVG worden geplaatst. De infographic is responsief en schaalt dus mee met het scherm. Ik heb de buttons nu met `foreignobject` in de svg geplaatst.
```
<foreignObject x="25" y="100" width="50" height="50">
    <button class="openPopup" data-popup-id="moreInf-1">+</button>
</foreignObject>
```
## Integreren 
[Commit 6](https://github.com/Hadil24A/proof-of-concept/commit/e43f0103fd6f6d76df103dd08fef8ead6fda6f76)

# Vrijdag 14 juni
## Testen; User test
### Taak: 
De gebruiker wil meer informatie over fijnstof.

### Scenario 
Je hebt laatst in de krant gelezen dat blootstelling aan fijnstof kan leiden tot ernstig menselijk leed en hoge kosten voor de samenleving. Je begint je zorgen te maken en wilt meer te weten komen over waar fijnstof vrijkomt.

#### Gebruiker 1; Anna-kyra: 
Anna-Kyra las als eerste de introtekst. Daarna zag ze knoppen op de infographic en klikte erop. Ze kon niet zien dat er een pop-up werd geopend omdat deze onder in de pagina verscheen. Ik vroeg hoe het duidelijker kon en ze stelde voor om een link toe te voegen die naar de pop-up scrollt.

#### Gebruiker 2; Lisa:
Lisa scant als eerst de introtekst en gaat direct verder naar de infographic. Ze ziet dat de infographic wordt afgesneden. Daarna merkt ze de bewegende plusjes op. Ze klikt er op en ziet  een pop-up linksonder verschijnen. Lisa sluit de pop-up. Ook klikt  weer op het plusje om de pop-up  dicht te klappen.

Ik heb doorgevraagd en Lisa geeft aan dat ze op de desktop versie veel witruimte ziet. 
Dat klopt ook omdat ik nog een aantal SVG’s moet plaatsen op de desktop versie. 

Ik vroeg ook of ze het beter zou vinden als je door opnieuw op de plusjes te klikken de pop-up weer kunt sluiten, en dat vond ze een goed idee. Daarnaast vindt ze dat de site ankers mist, wat voor meer overzicht zou zorgen.
