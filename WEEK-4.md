# Week 4: Wrapping up

## 1.Manipulate, filter and sort data

Mijn zoekbalk moet een substring zoeken, maar de API van het Rijksmuseum biedt geen optie om dit te doen. De gebruiker moet de juiste naam invoeren met de juiste vorm (hoofdletters en kleine letters), bijvoorbeeld als de gebruiker "Rembrandt" invoert in de zoekbalk, zal hij een lege/foutieve staat zien, omdat de naam in de API-array staat als "Rembrandt van Rijn".

Ik wilde dit probleem oplossen door mijn eigen JSON-bestand te maken en ermee te werken, maar het aanpassen van de substring die overeenkomt met mijn array kost veel tijd en ik heb daar de afgelopen dag geen tijd voor gehad.

Ik heb ook gedacht aan de autofill-functionaliteit, maar helaas werkt het niet. Ik heb Robert gevraagd om mij te helpen, maar hij had ook geen idee waarom mijn code niet werkt.

Helaas kost dit op het einde ook tijd die ik niet heb, dus dacht ik eraan om het in de toekomst nog eens te proberen.


Stuk van mijn versie 2 "data.js" module:
    export async function getZoekenData(searchQuery){
        const Alldata = await fetchData(API_URL, API_KEY);
        const AllMakersArray = Alldata.artObjects.map(artObject => artObject.principalOrFirstMaker)
        const AllTitlesArray = Alldata.artObjects.map(artObject => artObject.title)

        // Define an array of autocomplete suggestions
        const suggestions = [...new Set([...AllMakersArray, ...AllTitlesArray])];
        // Filter suggestions based on user input
        // const filteredSuggestions = suggestions.filter(suggestion => suggestion.toLowerCase().includes(searchQuery.toLowerCase()));

        let zoeken = '';

        if(suggestions.includes(searchQuery)){
            searchLoading();
            zoeken = 'involvedMaker=' + searchQuery;
            const data = await fetchZoekURL(API_URL,zoeken);
            searchResultaten(data);
        }

        else if(suggestions.includes(searchQuery)){
            searchLoading();
            zoeken = 'title=' + searchQuery;
            var data = await fetchZoekURL(API_URL,zoeken);
            searchResultaten(data);
        }

        else {
            searchLoading();
            let ul = document.querySelector('main>ul');

            ul.innerHTML = '';

            ul.innerHTML = `
              <li class="geenResulteten">
                <img src="./images/error.svg" alt="geenResulteten image">
                <p> Sorry! </p>
                <p> Er is geen resultaten.
                probeer andere zoekwoorden </p>
              </li>
            `;
        }
    }

    const searchInput = document.getElementById('main form label input');
    const suggestionsContainer = document.getElementById('main form div');

    searchInput.addEventListener('input', async function() {
      const searchQuery = this.value;
      const suggestions = await getZoekenData(searchQuery);

      // Clear existing suggestions
      suggestionsContainer.innerHTML = '';

      // Add new suggestions to suggestionsContainer
      suggestions.forEach(suggestion => {
        const suggestionDiv = document.createElement('div');
        suggestionDiv.textContent = suggestion;
        suggestionsContainer.appendChild(suggestionDiv);
      });
    });

__________________________________________

## 2.Improve UI

Ik heb willekeurige UI-statistieken aangepast waar nodig:
* Loeding statevoor de applicatie.
* Loeding statetijdens het zoeken.
* Empty/Error state als er geen resultaten zijn gevonden voor de invoerwaarde.
* Loeding statetijdens het ophalen van details van een object.

Ik weet dat er nog meer staten in mijn app moeten komen, zoals:
* error voor eerste app-gegevens ophalen.
* error voor de detailpagina van een object.
* Zero state voor de app.
* ...
Helaas had ik geen tijd om alle staten aan te passen.

__________________________________________


## 3. Code review

Mijn app was niet af om te kunnen testen en te reviewen, maar tijdens mijn werk door het hele proces heb ik mijn code wel uitgelegd aan verschillende mensen en feedback gekregen.

Zo kreeg ik bijvoorbeeld het advies om Engelse termen te gebruiken in mijn code, zoals in functienamen, variabelen en commentaren

__________________________________________

## 4. Een router issue

Ik heb mijn objectgegevens in een 'article'-element gezet, maar toen ik probeerde om de 'terug'-knop te activeren, werkte mijn router niet om mijn hash-event uit te voeren.

Object data invullen:

            let article = document.querySelector('body>article');

            export async function get_details(objectNumber) {

                const obj_data = await fetchObjectDetails(objectNumber)

                // console.log("done fetch obj data", obj_data.artObject)

                let objDetails = obj_data.artObject;
                let description = objDetails.description;
                if (description === null) {
                    description = "Er is momenteel geen beschrijving beschikbaar voor dit werk, informatie zal worden bijgewerkt zodra deze beschikbaar is.";
                }

                article.style.display = "grid";
                // article.setAttribute(id, "test" `${objDetails.objectNumber}`);

                article.innerHTML =
                `
                    <button></button>
                    <img src="${objDetails.webImage.url}"
                    alt="${objDetails.longTitle}">
                    <a href="#object/">
                        <svg viewBox="0 0 32 32" xmlns="http://www.w3.org/2000/svg" fill="#000000">
                            <g id="SVGRepo_bgCarrier" stroke-width="0"></g>
                            <g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round"></g>
                            <g id="SVGRepo_iconCarrier">
                                <defs>
                                    <style>
                                        .cls-1 {
                                            fill: none;
                                            stroke: #ffffff;
                                            stroke-linecap: round;
                                            stroke-linejoin: round;
                                            stroke-width: 2px;
                                        }
                                    </style>
                                </defs>
                                <title></title>
                                <g id="chevron-bottom">
                                    <line class="cls-1" x1="16" x2="7" y1="20.5" y2="11.5"></line>
                                    <line class="cls-1" x1="25" x2="16" y1="11.5" y2="20.5"></line>
                                </g>
                        </g>
                        </svg>
                    </a>

                    <section>
                        <div>
                            <h2>${obj_data.artObject.title}</h2>
                            <p> Kunstenaar: ${obj_data.artObject.principalMaker}</p>
                        </div>
                        <h3>Description:</h3>
                        <p>${description}</p>
                    </section>
            `

                return article;

            }

Mijn roiuter:

            'object/#object ': function (){
            console.log('kaas')
            let article = document.querySelector('body>article');
            article.innerHTML='';
            article.style.display = "none";
        }

Ik heb het nog een keer geprobeerd en het is gelukt om het te fixen!

Stuk van mijn object data invullen:

        article.innerHTML =
        `
           <a href="#object/zoeken_page"></a>
            <a href="#object/open_image"></a>
            <a href="#object/details_page"></a>
            ...
        `

Mijn gefixt roiuter:

        'object/open_image': function (){
            article.classList.add('openimg');
        }
        ,
        'object/details_page': function (){
            article.classList.remove('openimg');
        }
        ,
        'object/zoekbalk': function (){
            header.style.display='none';
        }
        ,
        'object/zoeken_page': function (){
            article.innerHTML='';
            article.style.display = "none";
            main.style.padding='2em 1em 0 1em';

            mainElementen.forEach(mainElement =>{
                mainElement.style.display ='';
            })
        }

__________________________________________

## 5. Reflectie

Ik was echt slecht met API en hoe ik met hun moet werken. Ik weet zeker dat ik ben nu beter, niet alles prima gegaan, maar toen ik mijn "getZoekenData(searchQuery)" gemaakt, was ik echt blij me, want ik moest in 1 function verschilende functions roepen en met hun verwerken.

De eerste function was fetchData om de orginele ling te fetchen en mijn objects data te halen, maar van dit link kan ik niet volgens de "object type" zoeken, want de type van de objecten staat in de link met de object nummber in. Dus moet ik objects nummber halen en dan in de "fetchObjectDetails(objectNumber)" verwerken en de data halen en dan meer zoek opties kan maken zoals de type en de material.

Ik ben echt trost op dit function waar heb ik het gevol van "Ja, ik kan nu iets zelf doen met de API!"

In het eind heb ik het idee van, als ik ga dit nog een keer doen, kan ik wel iets beter doen als vormgeving en coderen.