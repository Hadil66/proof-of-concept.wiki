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
