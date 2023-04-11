## Reserveer interactie bouwen

Mijn doel voor deze sprint bestond vooral uit het bouwen van een werkende reserveer interactie waarmee een gebruiker data kan invullen en opslaan voor later gebruik. Na de workshops over formulieren en POST en de gegeven data bij de API, begon ik met het opzetten van een formulier waarmee de data opgeslagen kon worden. De API documentatie gaf de volgende informatie: 

``` 
De volgende structuur is vereist:

{
    "author":"Pietje Puke",
    "dateStart":"2023-03-25",
    "dateEnd":"2023-04-25",
    "timeStart":"2023-04-23T8:00:00+00:00",
    "timeEnd":"2023-03-23T10:00:00+00:00",
    "smartzoneId":"clene4gw60aqg0bunwwpawr1p"
}

```

Gebaseerd op ervaring en een snelle MDN zoekopdracht heb ik een form opgezet met de volgende inputs gebaseerd op bovenstaande volgorde:

```
                <input type="text" name="author" id="userInput">

                <input required type="date" name="dateStart" id="startDInput">

                <input required type="date" name="dateEnd" id="endDInput">

                <input required type="datetime" name="dtimeStart" id="startDTInput">

                <input required type="datetime" name="dtimeEnd" id="endDTInput">
```

Voor de "smartzoneId" data realiseerde ik me dat ik deze data uit de API moest halen zodat deze geselecteerd zou kunnen worden door gebruikers in plaats van dit moeten uittypen. Ik heb toen een tip gekregen van Krijn die mij wees naar een artikel dat in Teams was gepost over een pagina die gebruikt had gemaakt van een ``` <select> ``` element en ``` <optgroup> ``` labels. Ik gebruikte dit element om een lijst op te zetten met de smartzoneId data uit de API met behulp van een for loop in EJS.

``` 
                <select required multiple="true" title="Smartzone:" name="smartzoneId">
                    <optgroup label="Smartzones">

                        <% for(let i = 0; i < smartzones.length; i++){ %>
                            <option value="<%= smartzones[i].id %>" name="smartzoneId"><%= smartzones[i].name %></option>
                            <% } %>

                    </optgroup>
                  </select>
```

Het enige dat verder mist is een submit knop om de data ook echt te posten en ik voegde verder een snelle placeholder image als exit knop totdat ik de styling echt zou doen. De uiteindelijke opzet bestond dus uit:

```
<section id="reserve-form" class="reserveHidden">
            <img src="/images/close-window.png" class="exitButton">
            <form action="/" method="post">
                <label for="userInput">Username: </label>
                <input type="text" name="author" id="userInput">

                <label for="startDInput">Start date: </label>
                <input required type="date" name="dateStart" id="startDInput">

                <label for="endDInput">End date: </label>
                <input required type="date" name="dateEnd" id="endDInput">

                <label for="startDTInput">Start Time: </label>
                <input required type="datetime" name="dtimeStart" id="startDTInput">

                <label for="endDTInput">End Time: </label>
                <input required type="datetime" name="dtimeEnd" id="endDTInput">

                <select required multiple="true" title="Smartzone:" name="smartzoneId">
                    <optgroup label="Smartzones">

                        <% for(let i = 0; i < smartzones.length; i++){ %>
                            <option value="<%= smartzones[i].id %>" name="smartzoneId"><%= smartzones[i].name %></option>
                            <% } %>

                    </optgroup>
                  </select>
                  
                <input type="submit" value="Reserve" class="submitButton">  
            </form>
```

De data die werd verstuurd bestond uit het volgende:

```
  values: {
    author: 'das',
    dateStart: '2023-04-22',
    dateEnd: '2023-04-30',
    timeStart: '2023-04-22T22:20:00Z',
    timeEnd: '2023-04-30T22:29:00Z',
    smartzoneId: 'clepg22u74dlo0aus87j3rscd'
  }
}
```

Alles zag er goed uit aan de HTML kant van de interactie dus ik begon aan het werken in de JS van de pagina. Omdat Suus tijdens de workshop een goed voorbeeld had gemaakt dat ik makkelijk kon implementeren, heb ik deze nagemaakt met mijn eigen data zodat de data naar de correcte API gepost zou worden. De data bestond dus uit de correcte waardes en de data werd de correcte kant opgestuurd na dit te checken met een console.log, maar ik kreeg errors. Helaas bleef ik undefined errors krijgen en kreeg uiteindelijk een Hygraph undefined error. Ik koos er dus voor om naar Joost te gaan omdat hij onze API onderhoudt. Wij kwamen er hier achter dat de verstuurde datetime data een error gaf en niet overeen kwam met de gevraagde waardes. Dit bleef zich herhalen na meerdere veranderingen in hoe we de data verstuurde maar hier kwam uiteindelijk helaas niets uit. Ik ben uiteraard ook naar mijn teammates gestapt om te checken of ze hetzelfde probleem hadden en dit hadden ze inderdaad. Wel werkte het op een punt wel voor hun en dit kwam door een andere implementatie van de datetime waardes. Ik nam deze voor de zekerheid over om toekomstige errors hopelijk te voorkomen en liet het op advies van Joost verder liggen voor nu.

De uiteindelijke Js implementatie bestond dus uit:

```
router.post('/', (request, response) => {
  request.body.timeStart = request.body.dateStart + 'T' + request.body.timeStart + ':00Z';
  request.body.timeEnd = request.body.dateEnd + 'T' + request.body.timeEnd + ':00Z';    
  const url1 = `${baseurl}/reservations`
  postJson(url1, request.body).then((data) => {
    let newReservation = { ... request.body}
    console.log(JSON.stringify(data))

   if (data.success) {
        response.redirect('/?reservationPosted')
        console.log("yep")

    }
    else {
    const errorMessage = data.message
    const newData = { error: errorMessage, values: newReservation }
    console.log(newData)
    }
  })
})
```

## Styling veranderingen

Na een gesprek met de opdrachtgever waarin we onze verwachtingen gelijk hadden gezet begon ik met het veranderen van mijn pagina naar de gewenste stijl. De stijl bestaat uit een combinatie van een bestaand design van voormalige teamleden Milan en Thomas en de huidige app die gebruikt wordt door CtC. 

Het miro bord waar dit design te vinden is: https://miro.com/app/board/uXjVPhWkx-E=/?share_link_id=780656671687

Omdat mijn design in grote lijnen al overeen kwam met het gevraagde design, hoefde ik geen elementen toevoegen maar vooral veranderingen maken aan bestaande elementen. Het eerste dat me opviel was het feit dat de hele applicatie los stond van de pagina dus ik probeerde dat meteen na te maken door padding toe te voegen aan 1 van mijn container elementen. Helaas bleek het niet zo simpel te zijn en ik moest heel wat rond spelen met height, margin, padding en position elementen om mijn lijst en kaart samen los te krijgen van de rest van pagina. Dit is uiteindelijk gelukt en het tweede dat mij opviel was het kleurgebruik in het gevraagde design. Gelukkig had ik gebruik gemaakt van css variabelen voor veel van de kleuren en heb ik mijn twee hoofdkleuren kunnen omwisselen om veel van de elementen meteen de goede kleur te geven.

Ik heb toen tijdelijk de bestaande zoekfunctie verstopt omdat het in de huidige vorm niet past bij de rest van het design. Ik heb toen nog een border radius meegegeven aan de kaart en lijst om de ronde hoeken na te maken. Verder heb ik nog een box-shadow gemaakt en de achtergrond kleur van de body verandert om overeen te komen met de nieuwe stijl. 

Het laatste deel dat gestyled moest worden was de lijst met smartzones. Gelukkig bestond mijn design al uit individueel gegroepte `<li>` elementen dus ik moest weer alleen wat kleine dingen veranderen om de stijl gelijk te krijgen. Mijn eerste stap bestond uit de hoeken zichtbaar te maken door een box-shadow toe te voegen. Hiermee kon ik de exacte spacing zien en bepalen tussen de verschillende `<li>` elementen. Na wat margin toe te voegen tussen de elementen en wat padding op de tekst, begon het al meer op het nieuwe design te lijken. De knoppen moesten ook aangepast worden dus heb ik de border-radius nagemaakt en heb ik een gradient gemaakt voor 1 van de knoppen zoals te zien is in het design. Ten slotte heb ik de scrollbar veranderd naar een meer passende stijl met behulp van w3.

Gebruikte gradient generator: https://cssgradient.io/

Gebruikte box-shadow generator: https://www.cssmatic.com/box-shadow

Before:

![image](https://user-images.githubusercontent.com/45001009/225781915-bd205a6e-21b5-4fa3-9a77-a9a045f21096.png)


After: 

![image](https://user-images.githubusercontent.com/45001009/230912889-58ca15ed-eda6-4c73-ba45-9b7e2612f096.png)
