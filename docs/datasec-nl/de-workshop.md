# De workshop

## Data Discovery Canvas

De workshop begint altijd met de Data Discovery Canvas. Het doel van deze canvas is om alle data in beeld te brengen die geclassificeerd moet worden.

<figure><img src=".gitbook/assets/Data Discovery Canvas.png" alt="De Data Discovery Canvas"><figcaption><p>De Data Discovery Canvas</p></figcaption></figure>

**Process**
Bij de analyse van het proces worden de verschillende stappen in kaart gebracht. Dit begint met het identificeren van elke afzonderlijke stap die nodig is om het proces te voltooien. Deze stappen worden op post-its geschreven, zodat ze gemakkelijk verplaatst en herschikt kunnen worden. De post-its worden op het canvas geplakt, wat een visuele weergave van het proces oplevert. Dit helpt bij de volgende stappen.

**Systems**
In deze stap wordt bekeken welke systemen en applicaties nodig zijn om het proces uit te voeren. Vaak is dit een combinatie van systemen met gestructureerde data (databases e.d.) en systemen met ongestructureerde data (documenten, presentaties, e-mails). Zo kan er bijvoorbeeld een document worden gegenereerd in een systeem met gestructureerde data, dat vervolgens per e-mail naar een collega of een externe partner wordt verstuurd. Het doel is niet om alle datastromen in kaart te brengen, maar om te bepalen waar welke data wordt opgeslagen. Dit helpt bij de volgende stap.

**Document types & Data elements**
In deze stap wordt alle data beschreven. Vaak zijn dit documenten zoals Word-, PowerPoint- of Excel-bestanden. Al deze ongestructureerde data wordt op post-its geschreven en op het canvas geplakt. Vervolgens wordt bekeken of er specifieke informatie te identificeren is die mogelijk gevoelig is. In deze methodiek heten dat data-elementen. Dit kunnen persoonsgegevens zijn, zoals naam, BSN of geboortedatum, maar ook andere gegevens, zoals offertenummers, klantnummers, klantnamen, identificatienummers voor intellectueel eigendom, specifieke kolommen in een database, enzovoort. Ook al deze data-elementen worden op post-its geschreven. Als een documenttype te herkennen is aan een data-element, wordt de post-it van het data-element op of bij het documenttype geplakt. De overige data-elementen worden los van de documenttypen op het canvas geplakt.

## Data Classification Canvas

Dit canvas wordt gebruikt om informatie in te delen in een van vier classificatieniveaus en om per classificatieniveau maatregelen te beschrijven.

<figure><img src=".gitbook/assets/Data Classification Canvas.png" alt="De Data Classification Canvas"><figcaption><p>De Data Classification Canvas</p></figcaption></figure>

**Impact of Breach**
Het classificeren van data is essentieel om de juiste beveiligingsmaatregelen te kunnen treffen en de integriteit en vertrouwelijkheid van informatie te waarborgen. Bepaal voor elk documenttype of data-element het classificatieniveau aan de hand van de volgende niveaus:

1.  **CLEAR**
    * **Beschrijving:** Informatie die openbaar gedeeld mag worden. Er gelden geen beperkingen voor de verspreiding van deze data.
    * **Voorbeelden:** Persberichten, openbare rapporten, marketingmateriaal.
2.  **GREEN**
    * **Beschrijving:** Informatie die binnen de organisatie en met partners gedeeld mag worden, maar niet openbaar gemaakt mag worden.
    * **Voorbeelden:** Interne beleidsdocumenten, operationele procedures, niet-openbare onderzoeksresultaten.
3.  **AMBER**
    * **Beschrijving:** Informatie die beperkt moet blijven tot een specifieke groep binnen de organisatie. Deze data mag zonder toestemming niet buiten de organisatie gedeeld worden.
    * **Voorbeelden:** Projectplannen, interne e-mails, klantgegevens.
4.  **RED**
    * **Beschrijving:** Zeer gevoelige informatie die alleen gedeeld mag worden met specifieke personen binnen de organisatie. De verspreiding van deze data moet strikt gecontroleerd worden.
    * **Voorbeelden:** Vertrouwelijke bedrijfsstrategieën, financiële gegevens, persoonsgegevens van medewerkers.

Vragen die kunnen helpen om het classificatieniveau te bepalen:

* Hoe erg is het als deze data in verkeerde handen valt?
* Wie mag deze data inzien?
* Wat zijn de gevolgen als deze data uitlekt?
* Zijn er wettelijke verplichtingen waaraan we moeten voldoen met betrekking tot deze data?

Een gedetailleerde schadetabel die kan helpen bij het bepalen van het classificatieniveau staat in de [bijlage](bijlagen.md).

**Measures**
Nadat de documenttypen en data-elementen zijn geclassificeerd, worden de maatregelen geformuleerd. Elk hoger classificatieniveau voegt maatregelen toe aan het voorgaande niveau. Dat wil zeggen dat voor een document dat als Amber is geclassificeerd, ook de maatregelen voor Clear en Green genomen moeten worden. Voorbeelden van zulke maatregelen zijn het versleutelen van gevoelige informatie, toegangscontroles zodat alleen geautoriseerde personen toegang hebben tot bepaalde data, het inrichten van insider risk management en het implementeren van Data Loss Prevention (DLP)-policies om te voorkomen dat gevoelige data onbedoeld gedeeld of gelekt wordt.

Als al deze stappen zijn doorlopen, is bekend welke data binnen een proces wordt verwerkt, wat de classificatie van die data is en hoe deze beschermd moet worden.
