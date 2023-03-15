# Week 1: Hellooo

## 1. Visitekaartje

### Mijn gekozen idee

Ik hou van japan en haar cultuur, dus ik heb gekozen om mijn eigen popje maken en de japanse style gebruiken. Met spelen met CSS achtergrond heb ik alle animaties gemaakt, maar de popje zelf heb ik het op photoshop gemaakt.

[Mijn Visitekaartje](https://sundouskanaan.github.io/web-app-from-scratch-2223/visitekaartje/index.html)

### HTML/CSS/JS Breakdown


## 2. Squadpagina

### Description

Een single-page website waarop ik de visitekaartjes van mijn team laat zien. Ik heb rekening gehouden met mogelijke toekomstige verbeteringen, zoals het alleen weergeven van kaarten als het team uit meer dan vijf personen bestaat.

***

We waren 4 mannen met D namen en ik, dus hebben we S4D als een naam gekozen.

Ik had tijd over toen ik mijn visitekaartje af had, dus heb ik de squadpagina gecodeerd en iframes gebruikt om het werk van mijn groepje te verzamelen. 

Ik heb met arrays gewerkt om alle elementen te activeren in plaats van elk element apart te benaderen.

[Squadpagina](https://sundouskanaan.github.io/web-app-from-scratch-2223/S4D/index.html)

JavaScript:

        var iframeButtons = document.querySelectorAll("main aside ul li button")
        var elementArray = Array.from(iframeButtons); 


        var selectedLi = document.querySelectorAll("main aside ul li")
        var kleinIframe = document.querySelectorAll("main aside ul li iframe")
        var groterIframe = document.querySelector("main > iframe")
        var introSection = document.querySelector("main > section")
        var siteLink = document.querySelector("main > a")


        elementArray.forEach((element, index) => {
            element.addEventListener("click", (event) => {
                for(let i=0; i < selectedLi.length; i++)
                if(selectedLi[i].classList.contains("open")){
                    selectedLi[i].classList.remove("open");
                }

                kleinIframe[index].src;
                var iframe
                iframe = element.parentNode.lastElementChild;
                groterIframe.src = iframe.src;
                siteLink.href = iframe.src;
                siteLink.classList.add("move");
                iframe.parentNode.classList.add("open");

                console.log(iframe);
            });
        });