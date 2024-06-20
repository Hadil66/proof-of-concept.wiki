# Maandag 3 juni
## Analyseren
**Vragen briefing:**

<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/cb09c966-a8cc-48bf-8f85-b1540c1bbfd7" width="400px"> 

**Aantekeningen tijdens de briefing**

<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/190444ed-412f-482e-ba3f-24a48e5a4401" width="400px"> 

#### Debriefing
<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/ab5ea8d0-bcbc-49c6-9441-eb6b2318f1fa" width="400px"> 

**Antwoord debriefing**

<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/9ae4ea50-6ddf-4a6d-928d-12f532792036" width="400px">

[Figma bestand](https://www.figma.com/design/q5XRoiFZq9mxwyUWTVFjsQ/Infographic-Exposense?node-id=1-9&t=92O4rV3aK7Ra1jBb-0)

#### User story
De opdrachtgever wil een tool die  gebruikers in staat moet stellen om door de verschillende onderdelen van de afbeelding te navigeren. 

# Dinsdag 4 juni
## Ontwerpen
#### Breakdownschets
<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/c976d637-415d-43ca-88c6-db90e416a0da" width="600px">

## Bouwen
Ik ben als eerst begonnen met het project opzetten met Node, Express en EJS. 

<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/558f5467-a2c4-43ff-b0fd-ee464cd5dd7b" width="600px">

Ook ben ik begonnen met de data in Directus in te voeren.

<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/23f892ea-fc55-4dbc-a294-2690f0e59825" width="600px">

Als laatste heb ik de kleuren en andere elementen toegevoegd aan de `:root`.
```
:root {
    /* BORDER RADIUS (TOT 959PX) */

    --extra-small-mobile: 8px;
    --small-mobile: 8px;
    --medium-mobile: 24px;
    --large-mobile: 32px;
    --extra-large-mobile: 32px;

    /* BORDER RADIUS VANAF 960PX */

    --small-desktop: 16px;
    --extra-large-desktop: 40px;

    /* NEUTRAL COLOURS */

    --black: #000000;
    --white: #ffffff;
    --grey-5: #f6f6f6;
    --grey-10: #eeeeee;
    --grey-20: #e2e2e2;
    --grey-30: #cbcbcb;
    --grey-40: #afafaf;
    --grey-50: #757575;
    --grey-60: #545454;
    --grey-70: #333333;
    --grey-80: #1f1f1f;

    /* PRIMARY COLOURS */

    --blue-70: #426ddb;
    --blue-80: #2c5ddb;
    --blue-90: #164ddb;
    --blue-100: #003ddb;
    --blue-110: #0036c2;
    --blue-120: #002fa8;
    --blue-130: #00288f;

    /* SECONDARY COLOURS */
    
    --red-70: #db4242;
    --red-80: #db2c2c;
    --red-90: #db1616;
    --red-100: #db0000;
    --red-110: #c20000;
    --red-120: #a80000;
    --red-130: #8f0000;
    
    /* TERTIARY COLOURS */
    
    --green-70: #39be46;
    --green-80: #2bd93d;
    --green-90: #00d916;
    --green-100: #00be13;
    --green-110: #00a611;
    --green-120: #008c0e;
    --green-130: #00730b;

    /* SYSTEM COLOURS */

    --succes-150: #00662d;
    --succes-100: #009944;
    --succes-50: #00cc5b;

    --error-150: #9c000b;
    --error-100: #cf000f;
    --error-50: #ff0012;

    --warning-150: #bd4218;
    --warning-100: #f0541E;
    --warning-50: #ff794a;

    --info-150: #4c93ab;
    --info-100: #63c0df;
    --info-50: #71dcff;

    /* BOX SHADOW */

    --large-box-shadow: 0px 5px 10px 0px #00000040;
    --medium-box-shadow: 0px 5px 10px 0px #00000026;
    --small-box-shadow: 0px 5px 10px 0px #0000001A;

    /* GRID WIDTH */
    --xl-grid: 1440px;
    --md-grid: 765px;
    --xs-grid: 375px;

    /* HEADINGS */

    --heading-1-desktop: 80px;
    --heading-1-mobile: 36px;

    --heading-2-desktop: 56px;
    --heading-2-mobile: 32px;

    --heading-3-desktop: 56px;
    --heading-3-mobile: 24px;

    --heading-4-desktop: 40px;
    --heading-4-mobile: 24px;

    --heading-5-desktop: 32px;
    --heading-5-mobile: 20px;

    --heading-6-desktop: 24px;
    --heading-6-mobile: 20px;
    
    --paragraph: 16px;
}
```

## Integreren 

[Commit 1](https://github.com/Hadil24A/proof-of-concept/commit/9a3c337df1adf8f9c0defb39b6948694583e5a10)

# Woensdag 5 juni
## Analyseren
Samen met mijn groepje heb ik de core functionaliteit en de vraag van de opdrachtgever onderzocht.

<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/0aff7f71-042f-4f90-82fa-a3836075b553" width= "400px">

## Ontwerpen 
### Sitemap/ UML diagram 
IK heb nog een schets gemaakt voor als de JavaScript uit staat of niet werkt.

<img src="https://github.com/Hadil24A/proof-of-concept/assets/144008714/0ac5680f-cb92-448a-8a72-2329336c5aeb" width="600px">

## Bouwen
Als laatst heb ik de server.js aangepast.

## Integreren
* [Commit 2](https://github.com/Hadil24A/proof-of-concept/commit/11bebdf102cbb4efd69fbdf8ed187d128d315fb7)

# Donderdag 6 juni
## Analyseren
**To-do:**
* svg's in partials
* svg infographic
* popover / pop-up
* mobile styling

## Schetsen
Om het voor mezelf te verduidelijken, heb ik een schets gemaakt van de pop-up en welke data ik moet inladen.

<img src="https://github.com/Hadil66/proof-of-concept/assets/144008714/e6a35dc0-1501-4db9-aac0-ce36aec65e04" width="500px"> 

## Bouwen
**EJS + server.js:**
Ik heb de data ingeladen en een popover gemaakt voor meer informatie.
```
    <% tno.forEach(tno => {%>
        <p><%= tno.intro%></p>
        <article popover id="moreInf">

            <% tno.chapters.forEach(chapter => {%>
                <p><%= chapter.id%> <%= chapter.title%></p>
                <img src="/images/<%= chapter.id %>.<%= chapter.title %>.svg" alt="<%= chapter.title %>">
                <%= chapter.content%>
            <% }) %>
        </article>
    <% }) %>
```

[Commit 2](https://github.com/Hadil24A/proof-of-concept/commit/adca9995f949fb9e51fa9349072defedad6cbd53)

## Bouwen en integreren
Ik heb wat basic styling toegevoegd.
[Commit 3](https://github.com/Hadil24A/proof-of-concept/commit/36e9b03d18496dbe9d3a68a95b5d264e31e54296#diff-46467272678c3da621692b13b96d47ed25128fa8027d8dbedd84684c6336fb51)

# Vrijdag 7 juni
## Bouwen 
Ik heb als [Issue](https://github.com/Hadil24A/proof-of-concept/issues/2) ontvangen dat het handiger is om partials te gebruiken.  
Dat vond ik ook en deze issue is nu ook geclosed.

# Weekend 7-9 juni
## Integreren
[Commit 3](https://github.com/Hadil24A/proof-of-concept/commit/87a3ce7e7798c8aa5906d7ce86620b1c6dd7aa96)

## Bouwen ⬏
Ik heb de popover gestyled.
```
.popoverButton {
    border-radius: 50%;
    cursor: pointer;
    background: var(--warning-50);
    border: none;
    width: 24px;
    font-size: 20px;
    margin: 1em;
    animation: buttonClickAnimation 1.5s infinite linear;
}

@keyframes buttonClickAnimation {
  0%, 
  100% { scale: 1; }
  50% { scale: 1.1; }
}

  .moreInf-1, 
  .moreInf-2, 
  .moreInf-3, 
  .moreInf-4, 
  .moreInf-5 {
    padding: 2em;
  }

  .popup {
    width: 326px;
    border: none;
    background: var(--tno-grey);
  }

  .popup .title {
    color: var(--tno-blue);
    font-weight: 600px;
  }
```
