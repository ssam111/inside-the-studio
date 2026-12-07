# Inside the Studio

Mijn Digital Garden over mijn eigen muziekstudio. Hier maak ik beats, neem ik vocalen op en mix en master ik tracks. In deze Learning Log leg ik vast hoe ik die ruimte en mijn manier van werken vertaal naar het web.

- [Website](https://inside-the-studio.nl)
- [GitHub-repository](https://github.com/ssam111/inside-the-studio)

## Projectaudit · 7 december 2026

_Technische inventarisatie door Codex, op basis van de lokale projectmap en de hieronder gelinkte DLO-opdrachten. Een bestand bewijst dat er een proef is gemaakt; het bewijst geen deelname aan een les, gesprek, zelftest of eigen schets. Eerdere persoonlijke teksten in deze Learning Log zijn concepten met AI-hulp en moeten aan de eigen ervaring worden getoetst._

### Richting en bewijs

Mijn onderwerp is mijn eigen muziekstudio; het sfeerwoord is **flowstate**. Mijn nieuwe idee is om één muziekproductie **achterstevoren** te tonen: een afgerond nummer, de laatste mix- en masterkeuzes, de bewerkte vocalen, de beat en het eerste idee, de werkplek en uiteindelijk de deur van de studio. Per scherm krijgt één stap aandacht. Het beeld door de deuropening kan aan het einde de route naar het begin afronden. Dit is een **conceptvoorstel**, nog geen uitgevoerde website. Er staat nog geen afgerond audiobestand in de projectmap.

De studiovisualisaties zijn door mij als referentie aangeleverd. Ze tonen sfeer en compositie; ze zijn geen screenshots van uitgevoerde opdrachten en geen bewijs dat alle getoonde inrichting echt is geplaatst. In de lespresentatie `260916ontwerpprincipes.pdf` worden contrast, nabijheid en uitlijning behandeld; die kunnen de blik per stap sturen. De keuze voor volgorde, tekst, beeld en audio moet daarna in schetsen worden onderzocht.

De [Definition of Done van Sprint 1](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130841) vraagt onder meer meerdere schetsrichtingen, onderbouwd beeldonderzoek, een responsive Digital Garden met minstens twee thema's, CSS-variabelen voor kleuren, `@font-face`, publicatie en een Learning Log. De [Definition of Done van Sprint 2](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130842) voegt een duidelijke uitleg over gegevens en toestemming, een formulier, HTML-validatie en toegankelijkheidstests toe. DLO vermeldt ook dat beoordeeld ontwerp, tekst en code door de student gemaakt en uitgelegd moeten kunnen worden; AI mag helpen met uitleg, debuggen, controleren en verbeteren. Daarom staan AI-proeven en voorstellen hieronder als zodanig benoemd.

### Opdrachtenoverzicht tot en met 7 december

| Sprint en opdracht | DLO-bron en wat er moet zijn | Huidig bewijs in deze map | Nog nodig, inschatting en prioriteit |
| --- | --- | --- | --- |
| 0 · Projectstart, GitHub en publicatie | [Week 0](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130845): repo, startmodel, domein, Learning Log en uitleg van het publicatieproces. | Repo, `index.html`, `CNAME`, deze README en live domein. De lokale branch liep bij de audit één commit achter op GitHub. | De eigen werkwijze voor committen en publiceren in VSCodium nog controleren; 30–60 min · **A**. |
| 0 · Zelftest en eigen leerdoelen | [Week 0](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130865): 38 vragen uit het hoofd, als nulmeting. | Geen resultaat of eigen leerdoel vastgelegd. | Zelftest zelf doen en echte uitkomst kort noteren; 45–60 min · **B**. |
| 0 · Schetspracticum | [Week 0](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130865): rechte lijnen, vlakken/grid, telefoon, schets van een website met annotaties en interactie/animatie in het practicum. | Geen foto's of eigen schetsen. | Oefeningen op papier uitvoeren en relevante foto's hier toevoegen; 1–2 uur · **B**. |
| 1 · Digital Gardens analyseren | [Onderwerp verkennen](https://dlo.mijnhva.nl/d2l/le/lessons/759393/folders/3130889): twee Gardens analyseren, eigen toon/inhoud/ervaring beschrijven. | Onderwerp en sfeerwoord staan hieronder; analyse met bronnen ontbreekt. | Twee voorbeelden met waarnemingen en conclusie vastleggen; 45–60 min · **B**. |
| 1 · HTML-presentatie over het onderwerp | [Presentatieopdracht](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2572578): 5 minuten, maximaal 15 slides, circa 50 beelden, 10 onderzochte links en intro van maximaal 180 tekens. | `oefeningen/presentatie/` ontbreekt lokaal; op GitHub stond alleen het startmodel. | Bronnen verzamelen en eigen presentatie bouwen/toelichten; 3–5 uur · **A**. |
| 1 · Visual research en Miro | [Visual research](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2558777): sfeerwoord, circa 25 beelden, abstracte kleuren/vormen/typografie en vier beelden met ontwerpuitgangspunten. | Flowstate en vier aangeleverde studiovisualisaties. Geen verzameling van circa 25 beelden, bronnen of Miro-bewijs. | Onderzoek doen, herkomst/observaties vastleggen en vier keuzes onderbouwen; 2–3 uur · **A**. |
| 1 · Crazy 8 en mobiele schetsen | [Crazy 8](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2558778) en [mobile-first workshop](https://dlo.mijnhva.nl/d2l/le/lessons/759393/folders/3152544): acht snelle ideeën en vijf homepagevarianten in één kolom. | Geen eigen schetsen of foto's. | Papierwerk uitvoeren, annoteren, beste richting kiezen en foto's in README zetten; 1,5–2 uur · **A**. |
| 1 · Een kolom HTML en mini style guide | [Workshop 3](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2558781) en [schets/style guide](https://dlo.mijnhva.nl/d2l/le/lessons/759393/folders/3152544): eerst eigen inhoud in semantische HTML, daarna kleuren en meerdere letteropties onderzoeken. | Een digitale homepageproef en kleuroefeningen; geen onderbouwde keuze uit eigen schetsen of fontvergelijking. | Inhoud/structuur op schetsen baseren en style guide documenteren; 1–2 uur · **A**. |
| 1 · Light/dark, picture, kleur en grid | [Light/dark](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2549562), [picture](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2547165) en [grid/media queries](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2558787): de technieken oefenen in de gegeven starters. | Lokale AI-proeven in `oefeningen/`; enkele browserbeelden. Officiële CodePen-forks en alle oefeneisen zijn niet aangetoond. | Starters en eisen naast de proeven leggen; ontbrekende oefeningen zelf doorlopen; 1–2 uur · **B**. |
| 1 · Digital Garden en Sprint 1 DoD | [Sprint 1](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130841): persoonlijke, responsive site met twee thema's, kleurvariabelen, `@font-face`, onderbouwde vormgeving en Learning Log. | Live inventaris/gallery in `index.html`, thema's en grid. De CSS staat nu apart in `css/site.css`. `css/normal.css` met `@font-face` is niet aan de hoofdpagina gekoppeld. De omgekeerde procesroute ontbreekt. | Eigen ontwerp uit schetsen toepassen, font en semantiek controleren, publiceren; 3–6 uur · **A**. |
| 2 · Privacy en toestemming onderzoeken | [Maandag Sprint 2](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130853): toestemmingsvoorbeelden vergelijken en keuzes in het werkvel uitleggen. | Geen onderzoek of privacytekst. | Voorbeelden analyseren en eigen gegevenskeuzes beschrijven; 1–1,5 uur · **A**. |
| 2 · Formulier, wireflow en privacyuitleg | [Formulierstructuur](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2600019) en [woensdag Sprint 2](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130854): meerdere formulierideeën, begrijpelijke toestemming, gegevens vergeten en responsive uitwerking; DLO gebruikt Web3Forms. | De homepage heeft geen formulier of uitleg over gegevens. | Doel en velden bepalen, schetsen, formulier bouwen en een echte verzending testen; 3–5 uur, toegangssleutel nodig · **A**. |
| 2 · HTML-validatie | [Vrijdag Sprint 2](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130855): live URL met W3C-validator controleren, fouten herstellen en voor/na vastleggen. | [Live site op 7 december vóór en na publicatie gecontroleerd](https://validator.w3.org/nu/?doc=https%3A%2F%2Finside-the-studio.nl%2F): beide keren meldde de Nu Html Checker **geen fouten of waarschuwingen**. De tweede controle was na de CSS-verplaatsing. | Bij volgende inhoudelijke wijziging opnieuw valideren; een voor/na-verbetering kan pas worden vastgelegd als er een echte fout wordt gevonden · **A**. |
| 2 · Toegankelijkheidstest | [7 december](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130856) en [Sprint 2 DoD](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130842): keyboard, screenreader en WCAG-checklist in duo; verbeterpunt met bewijs in README. | Geen testrapport. De huidige site heeft nog geen formulier om te testen. | Site afronden, met toetsenbord en schermlezer testen, bevindingen en verbetering vastleggen; 2–3 uur · **A**. |
| 2 · Geek 2 en practica | [7 december](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130856): verplichte Geek-bijeenkomst en position/dialog-practicum. | Geen bewijs van deelname of uitwerking. | Les/practicum uitvoeren en echt leerpunt noteren; 1–2 uur · **B**. |

### Conceptvoorstel voor de volgende ontwerpronde

De bezoeker start met een **zelf te starten audioplayer** en de naam van één eigen track. Daarna volgt een korte route met duidelijke terug- en vooruitlinks: **eindresultaat → mix/master → vocalen → beat/idee → werkplek → deur**. Elke stap kan één beeld, één korte uitleg en eventueel één geluidsfragment tonen. Een zichtbare voortgangsregel geeft oriëntatie zonder alle stappen tegelijk op het scherm te zetten. Op mobiel blijft de leesvolgorde één kolom. De audioplayer krijgt eigen bediening; betekenisvolle geluidsverschillen moeten ook in tekst uitgelegd worden. Dit voorstel sluit aan op flowstate en de Sprint 1/2 eisen, maar de precieze schermen en inhoud volgen uit eigen beeldonderzoek en schetsen. Het audiobestand ontbreekt nu, dus een werkende speler kan pas met echt materiaal worden getest.

### Inhaalvolgorde van twee à drie werkdagen

1. **Dag 1:** beeldonderzoek, de presentatiebronnen, Crazy 8 en vijf mobiele schetsen afronden; beste route kiezen. Documenteer echte bronnen en schetsfoto's direct hier.
2. **Dag 2:** eigen tekst/beelden en een track verzamelen; de site in één kolom structureren en de omgekeerde route met twee thema's uitwerken. De AI-proeven uit `oefeningen/` dienen als technische voorbeelden.
3. **Dag 3:** privacykeuzes, formulier en toegankelijkheid afmaken; live W3C-, keyboard-, screenreader- en formuliertest uitvoeren; de resultaten en verbeteringen hier vastleggen en publiceren. Richtpunt is de Sprint 2 deadline van **vrijdag 11 december 2026**; het tijdstip **09:00** komt uit mijn projectbrief en is in de bekeken DLO-pagina's niet opnieuw bevestigd.

### Technische controle en herkomst van feedback

De docentfeedback is niet als oorspronkelijke tekst teruggevonden. Volgens mijn eigen terugkoppeling was het **idee goed**, maar sloot de code/werkwijze onvoldoende aan op wat in de les was behandeld. De punten hieronder zijn daarom **Codex' technische beoordeling**, geen citaat van de docent.

- De oude `index.html` had inline CSS. Op 7 december heeft Codex dezelfde regels naar `css/site.css` verplaatst en het stylesheet gekoppeld. Dat volgt de DLO-richtlijn om inhoud en vormgeving te scheiden. `css/normal.css` bevat nog een ongebruikte `@font-face`; een passende letterkeuze vraagt eerst een eigen typografievergelijking. De site toont vooral studio-inventaris en beeld, nog geen route door het muziekproces.
- Het formulier, de privacyuitleg, eigen audio en gedocumenteerde toegankelijkheidstests ontbreken. De schetsen, beeldverzameling en presentatie zijn ook nog niet als voltooid werk aangetoond.
- De webring had een fout bij de vorige link van het eerste item en bij willekeurige keuze. Codex heeft die in `scripts/main.js` gecorrigeerd. Verwijzingen in de responsive en gridproef die naar ontbrekende bestanden wezen, zijn lokaal hersteld.
- Op 7 december zijn 39 lokale bestandsverwijzingen gecontroleerd (0 ontbrekend), `scripts/main.js` met Node op syntax gecontroleerd en zeven randgevallen van de webring getest. `git diff --check` gaf geen fouten. De [live HTML-controle](https://validator.w3.org/nu/?doc=https%3A%2F%2Finside-the-studio.nl%2F) gaf vóór en na de publicatie geen fouten of waarschuwingen. Deze controle zegt niets over de nog ontbrekende privacy- en toegankelijkheidseisen.
- De lokale homepage is na de CSS-verplaatsing in de browser bekeken op een breed scherm en op 390 px. Het stylesheet en alle zes studiobeelden laadden, de mobiele hoofdindeling bleef één kolom, er was geen horizontale overflow en de browser meldde geen JavaScript-fouten. Er is nog geen aparte schermlezertest gedaan.
- Bij het begin van de audit liep de lokale branch één commit achter op GitHub en stonden er niet-gecommitte wijzigingen. De online README meldde een voltooide presentatie en beeldverzameling, terwijl het lokale bewijs ontbrak. Deze audit corrigeert die status. De oorspronkelijke verwijderingen in de lokale werkmap zijn buiten deze publicatie gehouden.

## Week 0 · 9–13 november 2026

### Project opzetten

De GitHub-repository is lokaal gekloond en geopend in VSCodium. Het domein `inside-the-studio.nl` is bij TransIP ingesteld met vier A-records voor GitHub Pages en staat in [CNAME](CNAME).

De lokale kopie liep één commit achter op GitHub. Op 19 november is `main` bijgewerkt naar commit `7ced313`. De uitgebreide lokale Learning Log en het bestaande screenshot zijn daarbij bewaard. Een eigen commit en push vanuit VSCodium moeten nog worden gecontroleerd.

### Overige opdrachten

| Opdracht | Stand van zaken |
| --- | --- |
| Zelftest | Resultaat en eigen leerpunt ontbreken nog. |
| Vier practica en huiswerk | Welke sessies je hebt gedaan en welk werk daarbij hoort, is nog niet bevestigd. |
| Schetsoefening | Foto van de uitgevoerde oefening ontbreekt nog. |
| Checkout | Eigen antwoorden ontbreken nog. De vragen gaan over je keuze voor GitHub, je domeinkoppeling en hoe je wijzigingen publiceert. |
| Reflectie | Concept op basis van het echte projectverloop staat hieronder. |

- [Sprint 0 in DLO](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130845)

### Reflectie · Week 0

_Concept met AI-hulp op basis van het projectverloop._

Ik heb veel tijd gestoken in het opzetten van mijn website. Het domein, de projectmap en GitHub waren uiteindelijk geregeld. Het verwarrendste moment was toen VSCodium nog mijn oude README liet zien, terwijl er op schijf al een nieuwe versie stond. Er zat nog tekst in mijn tab die ik niet had opgeslagen. Ook liepen mijn lokale project en GitHub op een gegeven moment uit elkaar. Een volgende keer wil ik na een kleine wijziging meteen kijken wat er in VSCodium staat, wat er op schijf staat en wat al online staat. Dan zie ik eerder waar het verschil ontstaat.

## Week 1 · 16–20 november 2026

### Onderwerp en sfeer

Mijn eigen studio is de plek waar dit project om draait. Het sfeerwoord is **flowstate**. Zoals ik het omschreef: ‘Alleen ik en de muziek zijn op de wereld.’ Op de website wil ik dat gevoel oproepen met één duidelijk focuspunt en genoeg ruimte om rustig te kijken.

### Mijn studio als beeldreferentie

Met de studiovisualisaties die ik later heb toegevoegd, heb ik de eerdere ideeën over focus, contrast en herhaling concreet gemaakt voor mijn eigen ruimte.

#### Zicht vanuit de zithoek

De donkere ruimte en het warme licht trekken je blik naar het bureau achterin. Het oranje licht vormt de basis voor het accent op de homepage.

![Visualisatie van mijn studio vanuit de zithoek](oefeningen/responsive-garden/studio-eigen.jpg)

#### Mijn werkplek

Het scherm en de twee monitoren vormen samen één groep. Op de website heb ik de opname- en productieapparatuur op dezelfde manier bij elkaar gezet.

![Visualisatie van mijn werkplek met scherm, monitoren en microfoon](oefeningen/responsive-garden/studio-werkplek.jpg)

#### De zithoek

De lichte bank valt op tegen de donkere wanden. Dat contrast komt terug in de themakleuren en helpt om werkplek en zithoek visueel van elkaar te onderscheiden.

![Visualisatie van de zithoek in mijn studio](oefeningen/responsive-garden/studio-zithoek.jpg)

#### Door de deuropening

Het deurkozijn omlijst het beeld en de lijnen van de ruimte leiden naar het bureau. Zo krijgt het idee van tunnelvisie een beeld uit mijn eigen project.

![Visualisatie van mijn studio vanuit de deuropening](oefeningen/responsive-garden/studio-ingang.jpg)

### CSS-proeven met AI-hulp

In de [CSS-proeven](oefeningen/css-proeven/index.html) staan twee radioknoppen voor een licht of donker thema en vier afbeeldingen voor de combinaties van schermbreedte en kleurvoorkeur, een radiale gloed, een herhalend patroon en een grid dat van één naar twee kolommen gaat. DLO vraagt voor Oefening 2 een kattenwinkel op basis van een CodePen-fork en voor Oefening 3 vier varianten van een hardloopbeeld. De lokale proeven testen dezelfde CSS-technieken met studiobeelden. [Oefening 3](oefeningen/responsive-hardloopbeeld/index.html) is nu lokaal uitgewerkt met de Nike-foto uit het DLO-startpakket, in twee uitsneden en twee tinten. De CodePen-fork voor Oefening 2 staat nog open.

### Testresultaten

Chrome is getest met een lichte en een donkere kleurvoorkeur. Op 390 px toont de proef één kolom en de detailafbeelding. Op 1000 px toont de proef twee kolommen en de brede afbeelding. De themaschakelaar en beide gradients zijn ook gecontroleerd.

Ook de twee andere combinaties zijn in Chrome getest. Bij beide schermbreedtes kiest het picture-element het beeld dat bij de kleurvoorkeur past. Beide radioknoppen wisselen het thema van het voorbeeldblok.

#### Browserbeelden van de technische proeven

Dit zijn screenshots van de lokale oefeningen met AI-hulp. Ze laten de schermweergave zien; de vereiste eigen CodePen-forks en lesdeelname zijn hiermee nog niet aangetoond. Het hardloopbeeld hoort bij de DLO-oefening over `<picture>` en is geen onderdeel van het studioconcept.

![Light & Dark 101 in de lichte stand](readme-images/light-dark-101-licht.png)

![Light & Dark 101 in de donkere stand](readme-images/light-dark-101-donker.png)

![CSS-proeven op een smal scherm in het donkere thema](readme-images/css-proeven-mobiel.png)

![CSS-proeven op een smal scherm in het lichte thema](readme-images/css-proeven-mobiel-licht.png)

![DLO-picture-oefening met een breed hardloopbeeld in het donkere thema](readme-images/hardlopen-breed-donker.png)

![DLO-picture-oefening met een smal hardloopbeeld in het lichte thema](readme-images/hardlopen-smal-licht.png)

### Opdrachten en bewijs

| Opdracht | Stand van zaken |
| --- | --- |
| Digital Gardens verkennen | Eigen observaties en bronnen ontbreken nog. |
| HTML-presentatie | Het presentatiebestand ontbreekt in de lokale werkmap. GitHub bevat alleen het startmodel. De vereiste eigen presentatie is dus nog niet aangetoond. |
| Practicum Light & Dark Theme | [Oefening 1](oefeningen/light-dark-101/index.html) is lokaal uitgewerkt met AI-hulp. Beide thema’s zijn getest in Chrome. De CodePen-fork staat nog open. |
| Visual research | Het sfeerwoord en vier studiovisualisaties staan hierboven. De circa 25 verzamelde beelden, abstracte vergelijking en vier onderbouwde keuzes ontbreken nog. |
| Crazy 8 | Foto van de acht ideeën ontbreekt nog. |
| Vijf mobiele homepageschetsen | Voor 20 november. Vijf varianten van dezelfde homepage in één kolom, gebaseerd op een Crazy 8-idee, met aantekeningen bij de keuzes. Foto’s ontbreken nog. |
| Practicum kleur, gradients en patronen | Twee werkende gradientproeven staan hierboven. De volledige DLO-eisen zijn nog niet gecontroleerd. |
| Reflectie | Concept over Flowstate en het beeldonderzoek staat hieronder. Reflectie op de schetsen volgt zodra die er zijn. |

- [Sprint 1 in DLO](https://dlo.mijnhva.nl/d2l/le/lessons/759393/units/3130841)
- [Huiswerk voor vrijdag](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2572585)

### Reflectie · Week 1

_Voorlopige ontwerpnotities met AI-hulp; het uitgevoerde beeldonderzoek en de eigen schetsvergelijking moeten nog worden toegevoegd._

Toen ik over flowstate vertelde, zei ik: ‘Alleen ik en de muziek zijn op de wereld.’ Dat gaf me een concretere richting dan alleen ‘muziekproductie’. In het beeldonderzoek vind ik vooral het verschil tussen donker en licht bruikbaar. In de visualisatie van mijn studio trekt het warme licht je blik naar de werkplek. In het beeld vanuit de deur versterkt het donkere kozijn die focus. Een idee voor mijn homepage is om één onderdeel meteen aandacht te geven, bijvoorbeeld met een verlicht studiobeeld. Bij het schetsen wil ik vergelijken of dat nog duidelijk is op een klein scherm, waar beeld en tekst onder elkaar staan.

## Maandag 23 november · Workshop 4

### Opdracht 16 · Naar een responsive design

De [responsive Flowstate-proef](oefeningen/responsive-garden/index.html) is met AI-hulp opgebouwd vanuit het beeldonderzoek. De kop, intro en foto staan op mobiel onder elkaar. Vanaf 46 rem krijgt de foto een iets bredere tweede kolom, zodat het beeld groter kan zonder de tekstregel op te rekken. Dit is een digitale proef op basis van het beeldonderzoek. Er waren geen foto's van eigen schetsen beschikbaar.

Vergelijk in de duobespreking of het grote studiobeeld de tekst helpt of te veel aandacht trekt en of de overgang bij 46 rem natuurlijk voelt. Die duobespreking heeft hier nog niet plaatsgevonden.

In de [homepageproef](oefeningen/responsive-garden/index.html) staat mijn eigen studio centraal. De intro vertelt kort dat ik beats maak, vocalen opneem en tracks mix en master. De details over mijn apparatuur staan verderop bij de inventaris. De zithoek staat er in algemene termen bij. De bass traps, het plafondfoam, de leds en de ronde tafel zijn details uit de visualisaties.

### Opdracht 17 · Voorbeelden voor de duobespreking

- [Mozilla](https://www.mozilla.org/en-US/) — vergelijk hoe het uitklapbare menu de hoeveelheid links hanteerbaar houdt.
- [Learn Responsive Design](https://web.dev/learn/design/) — bekijk hoe de reeks lessen geordend blijft bij verschillende breedtes.
- [De CSS-proeven in dit project](oefeningen/css-proeven/index.html) — vergelijk het geteste grid van één kolom op 390 px met twee kolommen op 1000 px.

Deze drie voorbeelden liggen klaar voor de bespreking. De klaskeuze en het gesprek met een ander duo zijn nog niet vastgelegd.

[Workshop 4 in DLO](https://dlo.mijnhva.nl/d2l/le/lessons/759393/lessons/3130878) · [Opdrachten 16 en 17](https://dlo.mijnhva.nl/d2l/le/lessons/759393/folders/3130898)

### Bi-weekly Geek 1 · Voorbereiding

De bronnen in DLO belichten drie kanten van het internet: de fysieke verbindingen, de afhankelijkheid van grote cloudbedrijven en de vraag wie invloed heeft op het web.

- De BBC-video is de kijkbron voor het verschil tussen een apparaat, het netwerk en de server die een antwoord terugstuurt. [BBC Click](https://www.youtube.com/watch?v=eHp1l73ztB8)
- De storing bij AWS laat zien hoe één leverancier meerdere ogenschijnlijk losse diensten tegelijk kan raken. [Analyse van The Guardian](https://www.theguardian.com/commentisfree/2025/oct/22/the-guardian-view-on-the-cloud-crash-an-outage-that-showed-who-really-runs-the-internet)
- Het interview met Tim Berners-Lee geeft aanleiding om te vragen wie bepaalt hoe het web zich ontwikkelt en hoeveel zeggenschap gebruikers zelf hebben. [Interview met Tim Berners-Lee](https://www.theguardian.com/technology/2026/jan/29/internet-inventor-tim-berners-lee-interview-battle-soul-web)

**Mogelijke hoofdvraag:** Welke verantwoordelijkheid heeft de overheid voor internetdiensten die burgers nodig hebben? Onderzoek welke openbare diensten bij een cloudstoring uitvallen, welke alternatieven er zijn en wie verantwoordelijk is voor herstel. Een bronnenvergelijking tussen een storingsverslag en een overheidsdocument kan technische oorzaken en verantwoordelijkheden uit elkaar houden.

Dit zijn voorbereidende notities met AI-hulp. Deelname aan de verplichte werkgroep of een eventuele handgeschreven herkansing is hier niet bevestigd.

### Check-out · Voorbeeldantwoorden

1. **Wanneer werkt de vormgeving niet meer?** Als een kop buiten het scherm valt, een foto te veel plaats inneemt of een tekstregel erg lang wordt. Laat tekst omslaan, begrens de regelbreedte en laat beelden meeschalen.
2. **Wat is de volgende responsive stap?** Controleer de proef rond het omslagpunt van 46 rem en bij ingezoomde tekst. Verplaats het omslagpunt als de tekst of de foto daar te krap wordt.
3. **Hoe is de Garden opgebouwd?** De proef gebruikt een mobile-first grid. Eerst staat alles in één kolom. Een media query geeft de foto op een breder scherm een tweede kolom. `clamp()` schaalt de titel mee en CSS-variabelen regelen de themakleuren.

Dit zijn antwoorden op basis van de gebouwde proef. De mondelinge toelichting blijft een eigen oefening. [Checkout in DLO](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=content&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-2558785)

### Grid 101 en Media Queries 101

De [lokale Grid 101-proef](oefeningen/grid-101/index.html) oefent vier onderwerpen uit het practicum met materiaal uit Inside the Studio. Het eerste raster laat kolommen, tussenruimte en overspannen zien. De kaarten gebruiken grid voor beeld, titel, tekst en link. Een media query zet bij de uitgelichte kaart het beeld naast de tekst op brede schermen. De verzameling kaarten krijgt met `auto-fit` extra kolommen zodra er ruimte is.

Deze uitwerking is met AI-hulp gemaakt. De officiële CodePen-starters zijn nog niet geforkt. [Practicum in DLO](https://dlo.mijnhva.nl/d2l/le/lessons/759393/lessons/3130875)

## Woensdag 25 november · Mijn Digital Garden online

De hoofdpagina staat op [inside-the-studio.nl](https://inside-the-studio.nl). De pagina heeft een korte intro, de apparatuur per groep en zes visualisaties van mijn studio. Op mobiel staat de intro boven het beeld. Op een breder scherm staan ze naast elkaar. Mijn kleurkeuze sluit aan op het warme licht in de ruimte.

De ontwerpprincipes uit de les helpen om die keuzes uit te leggen. Het donkere beeld geeft ruimte aan een duidelijk lichtpunt. Nabijheid groepeert apparatuur die ik samen gebruik. Het grid houdt de volgorde begrijpelijk wanneer de schermbreedte verandert.
