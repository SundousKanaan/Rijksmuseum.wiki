# Week 2 - Hello API

## 1. Pick a User Story and sketch the User Interface

*  papier schets

**Home pagina schets 1:** De naam van de museum gaat met animatie letter per letter met een schilderij in.

![ home-schets1](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/home-schets1.png?raw=true)

**Home pagina schets 2:**  Een schilderijencarrousel op de achtergrond waarbij de pagina de volledige hoogte van 100vh inneemt en alle elementen in de header geplaatst zijn.

![ home-schets2](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/home-schets2.png?raw=true)

**Zoekpagina:** De gebruiker kan zoeken naar verschillende waarden, waaronder objecttype en kunstenaarsnaam. 
<br> Daarnaast is er een lijst beschikbaar van de top 10 objecten. Zodra de gebruiker begint te zoeken, verschijnen de zoekresultaten in een lijst en verplaatst de lijst met de top 10 objecten naar beneden.

![ zoeken-schets](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/zoeken-schets.png?raw=true)
![ resultaten-schets](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/resultaten-schets.png?raw=true)

**Details pag** Er staat een foto van het object op de achtergrond met de bijbehorende data. De gebruiker kan op de foto klikken om de volledige foto te bekijken.

![ resultaten-schets](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/resultaten-schets.png?raw=true)


**Flow schets** 

![ flow schets](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/flow-schets.png?raw=true)

***

*  hi-fi versie

  Dark mode

![ prototype-darkmode](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/prototype-darkmode.png?raw=true)


  Light mode

![ prototype-lightmode](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/prototype-lightmode.png?raw=true)


***


*  Sketch User Flow in a Wireflow

![ flow](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/flow.png?raw=true)

## 2. Loading data from the API and build the User Interface

Ik kon de algemene API-link ophalen en de directe data verkrijgen, maar ik was nog niet in staat om de link met variabelen correct op te halen.
 
<br>Ik heb de data van de eerste 5 schilderijen opgehaald voor mijn header en de top 10 objecten opgehaald voor mijn top 10 carrousel. Vervolgens heb ik met behulp van JavaScript alle nodige HTML-elementen gemaakt.

            async function fetchData(API_URL, API_KEY, id , type , artist , title, schilderij ) {

                const res = await fetch(API_URL)
                const data = await res.json()
                TOP10(data)

                const API_schilderijen_URL =
                `https://www.rijksmuseum.nl/api/nl/collection?&key=${API_KEY}&ps=100&&type=schilderij`;
                fetch(API_schilderijen_URL)
                    .then(response => response.json())
                    .then(data => {
                        headerfotos(data);
                    })
                    .catch((err) => { console.error('Error:', err)});
                return data
            }

## 3. Add feedback to the User Interface and test

*  UI states

Ik heb alleen een error state en een loading state als UI-states. Aangezien er geen favorietenpagina is in mijn app, kan ik de lege status niet gebruiken.

**Loading state:** 

Schets 1: Een afbeelding van een object verschijnt blok voor blok, of er verschijnen meerdere afzonderlijke objectafbeeldingen na elkaar.

![ loading-state-schets1](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/loading-state-schets1.png?raw=true)

Schets 2: De naam van het museum verschijnt met daaronder een laadlijn.

![ loading-state-schets2](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/loading-state-schets2.png?raw=true)


**Error state:** 

Gewoon een symbole van een schilderij met de type error 

![ error-state-schets](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/error-state-schets.png?raw=true)

**hi-fi versie**

![ ui-states](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/ui-states.png?raw=true)

**Loading:** Ik heb in het script.js bestand de loading-functie ( displayLoading() ) opgeroepen om te werken tijdens de gegevens fetchen.

**Error:**

***

*  Promises chaining 

In de router heb ik een functie gemaakt met een routie erin. De routie controleert de URL wanneer er op een link op de pagina wordt geklikt en roept vervolgens de juiste functie op. Als de URL iets heeft na het hekje (#), dan controleert het welke functie aan dat deel is gekoppeld en activeert het.

Hier heb ik de data van 1 kunstwerk gehaald volgens de objectNumber die in de href van de target <a> staat.

            export async function onRouteChanged(data) {
                routie({

                    'object/:objectNumber': async function (objectNumber) {
                        var item_details = get_details(objectNumber);
                    }
                })
            }


. 

