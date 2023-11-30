# Analyseren
## DOD
* Je hebt een breakdownschets met uitleg hoe je in het component responsive design, progressive enhancement, performance en toegankelijkheid toepast
* Je hebt een component gebouwd op basis van web standaarden, progressive enhancement, toegankelijkheid, responsive design en performance
* Je het het component getest op toegankelijkheid, performance en responsive design, en de bevindingen gedocumenteerd in de wiki
* Je hebt een gebruikerstest gedaan, en de bevindingen gedocumenteerd in de wiki
### User story: "Als oba-lid wil ik op zoveel mogelijk pagina's zo snel mogelijk geholpen worden als ik ergens niet uit kom.".

Ik begon met analyseren nadat we met ons team components hadden verdeeld onder elkaar. Mijn component was 'chatbot' en ik ging vervolgens op internet kijken naar andere chatbots. Op basis van deze voorbeelden begon ik met het maken van een morphological chart. Achteraf kon ik nog wat beter mijn best doen tijdens deze fase, want bij de sprint review bleek dat de OBA ook een soortgelijke chatbot had op hun  'zoeken-pagina'.

![image](https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/1ad8ebe8-84b4-41e7-bb73-41c4943e7118)
![image](https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/44a53a48-085d-429f-a2ba-f24b2516e0e5)

# Ontwerpen
## Morphological chart
We hebben tijdens de les de opdracht gekregen om een morphological chart te maken. Dit was de eerste keer dat ik er van gehoord had. Ik had mijn component al gekozen dus ik kon snel aan de slag. Ik koos 4 variabelen: plaats op het scherm, animatie, soort interactie/button en type inhoud. Op basis hiervan vulde ik de 12 vakjes in en maakte ik 8 schetsen. Ik koos uiteindelijk tussen een combinatie van 1 en 7; een fixed/sticky button die een chat uitklapt.

<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/21e931f0-4b9f-4307-a748-e237f62dc33e" width="800" height="550"/>
<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/24a69ae6-00c3-41c0-a5df-5f359ccb6c56" width="800" height="600"/>
<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/dcadeaea-0bc8-4c33-b5d2-a9b9a2327021" width="800" height="550"/>

## Wireflow
Hier heb ik de interactie en het uiterlijk van mijn component getekend. Ik heb twee verschillende opties gemaakt, omdat ik er nog niet uit was of ik een chatbot of gewoon een contactvenster ging maken. In de schetsen heb ik aangegeven wat klikbaar is door een rode cirkel.

<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/61f04f27-7302-408d-9727-fb7b768a5888" width="650" height="450"/>
<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/145d681d-d33e-40d9-8b34-a49dec1a9494" width="650" height="450"/>
<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/9baad7f1-6e4f-4c4d-9269-bcf5ab7b7353" width="650" height="450"/>

## Breakdownschetsen
Ook bij de breakdownschetsen heb ik nog twee opties opengehouden. Achteraf ben ik hier compleet van afgeweken door problemen met JS, maar als je naar mijn [eerste versie](https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/wiki/Wiki#eerste-versie) kijkt, zie je dat alles buiten JS wel gelukt was.

<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/ee183f69-202a-401a-a45f-249712574a46" width="650" height="450"/>
<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/6170319a-9369-4baf-8f6b-f541ca80ad0f" width="800" height="450"/>

# Bouwen
Mijn uiteindelijke idee was dus om een chat te maken, die je open en dicht kan klappen. Op mobiel is het fullscreen wanneer het geopend is, en op desktop neemt het ongeveer een derde van het beeld in beslag. Ik ben mobile-first begonnen met code en probeer vervolgens met JS de chat in- en uitklapbaar te maken. 

Na een hele tijd proberen lukte dit me jammer genoeg nog steeds niet. Ik vroeg Krijn om hulp en we beslisten dat het niet handig is om dit met JS te doen. Ten eerste werkt het gewoon niet en ten tweede is een component wat 100% afhankelijk is van JS niet progressively enhanced. Ik maakte op advies van Krijn het component opnieuw, maar dan op basis van het details element. Ik heb tijdens het bouwen een [artikel](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details) over details en een [artikel](https://www.scottohara.me/blog/2022/09/12/details-summary.html#:~:text=The%20open%20attribute%20of%20the,when%20absent%20the%20collapsed%20state.) over het 'open' attribuut van details.
Deze oplossing had ook positief effect op de performance van het component. Het is me voor het eerst gelukt om 100% performance en 100% accessibility te krijgen.

![image](https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/3e865083-a7f5-4a1a-a981-482a003ad895)


### Eerste versie 
![image](https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/45a61692-2126-4708-97b8-12c6081e9bcc)
<img src="https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/86b4338e-d0c5-4315-9f3f-0fcf6c6266c5" width="700" height="375"/>

### Tweede versie
![image](https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/f41d6a9c-5639-4aec-9aeb-3086ec60b4f3)

### Derde versie
Ik heb een expert code review gedaan bij Maikel gedaan. Hij wees me erop dat ik voor alle messages in de chat maar één atom hoef te gebruiken. Ook vertelde hij me dat mijn idee om een aparte pagina te maken voor de chatbot op mobiel geen goed idee is. De reden daarvoor is dat dit de 'flow' van de gebruiker belemmerd, omdat die nu ineens op een andere pagina is beland zonder te weten waarom.

## Component inladen
Ik heb een folder voor components gemaakt met de route: src/lib/components. Hierin heb ik een component aangemaakt door een bestand te maken genaamd ``Help.svelte``. Vervolgens heb ik in mijn pagina de component ingeladen door in het script: `` import Help from '$lib/components/Help.svelte';`` te zetten. Om het component op mijn pagina in te laden hoefde ik alleen ``<Help/>`` in te voeren.

De code van het component zag er uiteindelijk zo uit:

```html
   <details class="desktop">
        <summary> Hulp nodig? </summary>
        <summary> Sluit chat </summary>
        
        <div class="chat">  
            <h3>Vragen over je betalingen?</h3>  
            
            <ul class="conversation">
                <li class="received">
                    Hoi! Ik ben de chatbot van oba.nl. Waar kan ik je mee helpen?
                </li>
                <li class="sent">
                    Hoe kan ik het tegoed van mijn pas opwaarderen?
                </li>
                <li class="received">
                    Hoi! Ik ben de chatbot van oba.nl. Waar kan ik je mee helpen?
                </li>
                <li class="sent">
                    Hoe kan ik het tegoed van mijn pas opwaarderen?
                </li>
            </ul>
            
            <form>
                <input type="text" placeholder="Typ hier je vraag">
                <button type="button">
                    <img src="src/lib/assets/send.svg" height="24" width="24" alt="stuur bericht" loading="lazy">
                </button>  
            </form>  
            
        </div>
        
    </details>

```

# Testen
Toen ik mijn component aan Krijn liet zien, zag hij meteen een groot zwaktepunt. Hij deed een test en liet zien dat mijn component niet zonder JavaScript werkte. Hij gaf me meerdere voorbeelden van oplossingen. Toen ik besloot om het details element te gebruiken besefte ik dat mijn oude design erg lastig werd om te bouwen. Ik veranderde mijn plan en ging een wat simpeler component bouwen, zonder al te veel animatie.

Ik heb na het bouwen van mijn component een lighthousetest en een 'tabtest' gedaan. Deze waren beide positief.


![image](https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/f841a528-46b1-4020-88c7-3a6e86478ed9)
![image](https://github.com/IvarSchuyt/dont-repeat-yourself-component-building-block/assets/112855849/08d965de-9db2-47c7-8894-40cf570299db)


Op de laatste foto zie je dat je naar het inputveld kan tabben. Je kan ook de chat openen/sluiten en de button gebruiken met tab.
