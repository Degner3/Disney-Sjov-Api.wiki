# kode dokumentation
  ## globale variabler
      mypage: number: current side for vis alle funktioner
      myAppElement: indeholde dom element med id= myApp
## CSS id classes
    id: showAllButton
    id: MyApp

## setUpShowAllButton
    find vis alle knappen i DOM med id=showAllButton
    reset myPage til 1
    addEventListner skal kalde fetchCharacterPage()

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
   
