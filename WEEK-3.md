# Week 3: Design & refactor

## 1. Handle routes to manage state

*  Window: hashchange event

Dit event moet in de main js file staan en roept de router functie aan. De router functie controleert vervolgens de verandering in de URL en haalt de juiste data op wanneer de gebruiker op een link op de pagina klikt.

*  Routie - hash router

Ik was bezig om mijn code in modules te verdelen en te begrijpen hoe ik hash events kan toevoegen aan mijn code. Ik had de routie file gemist om aan mijn code toe te voegen. Daarna heb ik geleerd dat ik moet begrijpen in welke volgorde mijn functies werken, welke functie eerst wordt uitgevoerd, welke data hij wacht en waar deze data vandaan komt.


## 2. Refactor code into modules

*  Mijn basis modules files tot nu toe: [modules](https://github.com/SundousKanaan/web-app-from-scratch-2223/tree/main/userstory/script/modules)

Het is handig om de JavaScript-code naar modules te verdelen, waarbij elke module een specifieke rol heeft. Ik heb geleerd dat wanneer ik modules wil koppelen, ik mijn variabele- en functienamen moet exporteren en importeren. Anders zal de code niet begrijpen waar hij zijn data moet halen en naar waar hij de data moet sturen.


## 3. Design code logics

*  Activity diagram

![ Activity diagram](https://github.com/SundousKanaan/web-app-from-scratch-2223/blob/main/userstory/images/activity-diagram.png?raw=true)
