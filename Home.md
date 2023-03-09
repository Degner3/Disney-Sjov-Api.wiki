# kode dokumentation
  ## globale variabler
      mypage: number: current side for vis alle funktioner
      myAppElement: indeholde dom element med id= myApp
## CSS id classes
    id: showAllButton
    id: MyApp
    id: searchInput
    id: searchButton

## setUpShowAllButton
    find vis alle knappen i DOM med id=showAllButton
    reset myPage til 1
    addEventListner skal kalde fetchCharacterPage()

## setupSearchForm()
    find input element med id=searchInput
    find søge knap med id=searchButton
    Add event listner der validerer value på searchInput og kalder fetchByName( name string) eller alerter bruger om indtastning

## loadingScreen()
   vis loading animation i dom elementet myApp

## fetchCarachterPage()
    kald loadingScreen()
    fetch fra api baseret på myPage URI https://api.disneyapi.dev/characters?page= myPage husk at bygge som Template string
    hvis vi har data kald showCharacterPage(data) med det data vi har fået.
    hvis vi ikke data så vis bruger at der gik noget galt kald showError("fejl 404")

## setUpNavButton()
    create element for begge knapper
    addEventListner til elementer, der enten ligger 1 til eller trækker 1 fra myPage og kald fetchCarachterPage()
    append knapper til myApp

## showCharacterPage(array)
    kald setUpNavButton()
    kvæver array med dataobjecter
    map array vis navn og billede med template string.

## fetchByName(mySearchString)
    kald loadingScreen()
    kræver en string
    bruger API endpoint filter character med URI https://api.disneyapi.dev/character?name= mySearchString

## showSearchResult(array)
    kræver array med dataobjekter
    map array vis navn og billede mad template string



# HTML documentation
   ## html til siden
      husk at loade script med defer
      header med h1 Disney sjov
      footer med link til API

      form element med:
      * input felt med id searchInput
      * button element med id searchButton

      button til vis alle med id showAllButton
      section element med id myApp til appen
