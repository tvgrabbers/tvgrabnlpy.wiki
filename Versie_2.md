 [[Home|Home]]  
 [[Over de Installatie|Installatie]]  
 [[Over de configuratie|Over_de_configuratie]]  
 [[Een aantal handige Links|Links]]  
 [[Vaker gestelde vragen en antwoorden|FAQ]]  
 [[Versie 2|Versie_2]]  
 [[De beschikbare Logos|Logos]]  
 [Problemen en foutmeldingen](https://github.com/tvgrabbers/tvgrabnlpy/issues)  
 [Vragen en opmerkingen](https://groups.google.com/forum/#!forum/tvgrabnlpy)  
 [Latest stable 2.1](https://github.com/tvgrabbers/tvgrabnlpy/releases/latest)  

# Introductie

Met trots kondigen wij de nieuwe versie 2 release aan.

# Details

Versie 2 is geheel vernieuwd. Zo wordt informatie uit meerdere bronnen gehaald: tvgids.nl, tvgids.tv, rtl.nl en teveblad.be. Zie ook de --[[help|Over_de_configuratie#help]] en --[[long_descr|Over_de_configuratie#long_descr]] opties.
Dit betekent naast vele ander zaken:
  * Programma gegevens to 14 dagen vooruit.
  * Seizoen/Episode informatie voor de rtl zenders, de twee Belgische zenders, NPO1, 2, 3 en BBC1, 2. Aan verdere uitbreiding wordt gewerkt.
  * Het configuratie bestand is gewijzigd. Dit wordt automatisch bijgewerkt. In het configuratie bestand kun je nu ook de meeste startopties instellen. Start tv_grab_nl.py een keer met --[[save-options|Over_de_configuratie#save_options]]  om de standaard instellingen op te nemen. Je kunt zo verschillende configuraties definiëren. Bijvoorbeeld een voor de nachtelijke complete run en een snelle die 's middags alleen naar wijziging voor vandaag voor de belangrijkste zenders kijkt.
  * Er is een nieuw tweede configuratie bestand: tv_grab_nl_py.set. Dit wordt de eerste keer automatisch aangemaakt en gevuld. Elke keer wordt dit bijgewerkt.
    Hierin vindt je vertaal tabellen voor de genre definities, zowel tussen de verschillende bronnen als naar MythTV (de --[[cattrans|Over_de_configuratie#cattrans]] optie). Ook vindt je instellingen voor de titel afhandeling. Kijk er eens een keer. Er staat een beschrijving in het bestand.
  * De beschrijving filtering is verbeterd. Helaas betekent dit dat de MythTV doublure check op de beschrijving naar oudere opnames niet werkt. Gelukkig zijn er nu voor de bovengenoemde zenders ProgramID's. Helaas heb ik voor de drie SBS zenders geen bruikbare extra bronnen kunnen vinden.
  * Er wordt nu een sessie log gemaakt. Je kunt dit vinden onder de naam van het configuratie bestand met .log toegevoegd. Voeg wanneer je vragen of problemen hebt dit log bij.
  * Met ingang van versie 2.1 kun je ook op kanaal niveau je instellingen tunen. De configuratie wordt de eerste keer automatisch bijgewerkt. Daarnaast zijn nu de kanalen van de andere bronnen, die niet op tvgids.nl voor komen beschikbaar en zijn er mooie nieuwe iconen van teveblad.be.
  * En zo is er nog veel meer. [Haal hem op op](https://github.com/tvgrabbers/tvgrabnlpy/releases/latest), [[lees de Installatie instructies|Installatie]] en probeer het: 
