# Actuele Info

HEB JE WENSEN, PROBLEMEN, WEET JE EEN GEWELDIGE NIEUWE BRON, KLOPT ER VOLGENS JOU IETS NIET, WIL JE EEN ANDER OUTPUT FORMAT, HEB JE EEN PRACHTIG IDEE? ga naar de [issues pagina](https://github.com/tvgrabbers/tvgrabnlpy/issues) en open een verzoek!

Als je op de hoogte gehouden wilt worden van belangrijke zaken: abonneer je dan op onze [Google Group](https://groups.google.com/forum/#!forum/tvgrabnlpy)! Check ook regelmatig je log op upgrade berichten!

**Om na een update van nieuwe/geüpdate bronnen/kanalen gebruik te kunnen maken, moet je altijd eerst een keer met de `--configure` optie, wanneer nodig aangevuld met de `--config-file <configuratie bestand>` optie, draaien. Je configuratie wordt dan bijgewerkt!**

[[Home|Home]]  
[[Over de Installatie|Installatie]]  
[[Over de configuratie|Over_de_configuratie]]  
[[Een aantal handige Links|Links]]  
[[Vaker gestelde vragen en antwoorden|FAQ]]  
[[Over Versie 2|Versie_2]]  
[[De beschikbare Logos|Logos]]  
[Problemen en foutmeldingen](https://github.com/tvgrabbers/tvgrabnlpy/issues)  
[Vragen en opmerkingen](https://groups.google.com/forum/#!forum/tvgrabnlpy)  
[Latest stable versie](https://github.com/tvgrabbers/tvgrabnlpy/releases/latest)  

## 15 oktober 2016
[Versie 2.2.20](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.20) is uit. Vlak nadat twee weken geleden 2.2.19 uitkwam (met met name verbeterde gecombineerde zenders zoals Veronica), kwamen er weer storende veranderingen bij vpro.nl naar boven. Hopelijk kunnen we deze voortaan zonder een nieuwe versie verhelpen. In elk geval is vpro.nl op dit moment met de zendernamen aan het spelen, dus als je Duitse zenders of Veronica gebruikt is een nieuwe --configure aan te raden.  
De nieuwe verbeterde gecombineerde zenders herken je door een chanid (xmltvid) dat met "11-" begint. Wanneer je geen zin hebt om in MythTV, TVheadend of wat je ook gebruikt je xmltvid aan te passen, dan kun je in je configuratie ook een [[xmltvid_alias|Over_de_configuratie#xmltvid_alias]] instellen. Bijvoorbeeld voor Veronica door onderaan toe te voegen:
```
[Channel 11-veronicadxd]
xmltvid_alias = veronica
```
Of als je [[legacy_xmltvids|Over_de_configuratie#legacy_xmltvids]] niet gebruikt:
```
[Channel 11-veronicadxd]
xmltvid_alias = 1-veronica
```
Vergeet niet ook `11-veronicadxd` in plaats van `1-veronica` te activeren!

## 9 september 2016
[versie 2.2.18](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.18) is uit.

## 1 september 2016
Irritant het ene moment werkt nieuwsblad.be goed en dan weer niet. In de volgende release, die met een week of zo komt zit een als het goed is definitieve fix.  
Ook vpro.nl blijft experimenteren met nieuwe format code. Ik heb een regex aan sourcematching toegevoegd, die werkt, alleen de aanroep staat iets verkeerd in de code. Wanneer je vpro.nl direct weer werkend wil hebben en niet wilt wachten op de volgende releas, kijk dan bij [issue 69](https://github.com/tvgrabbers/tvgrabnlpy/issues/69) welke kleine aanpassingen nodig zijn.  

Ik heb toch maar even waar ik aan bezig was even uit de code gehaald en een [beta 2.2.18](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.18-p20160901) met een paar kleine fixes gemaakt.
* Een definitieve fix voor het probleem met het centraal deactiveren van een bron
* Een fix voor nieuwsblad.be. Naast de weekdag-namen worden nu ook datums in allerlei formaten herkent
* Een fix voor vpro.nl, die op dit moment lekker met allerlei opmaak codes aan het spelen. We kunnen die nu zodra we ze herkennen er uit filteren. Dat konden we al, maar de aanroep daarvan is iets naar voren geplaatst en ook aan configure toegevoegd.

## 29 augustus 2016
Het lijkt er op dat nieuwsblad.be de wijzigingen weer teruggedraaid heeft.  
Toch niet. Voeg voor nu : 
 ```
disable_source = 8
```
toe aan de [configuration] sectie van je configuratie.

## 28 augustus 2016
Op het laatste moment had ik nog een kleine url aanpassing voor nieuwsblad.be aan 2.2.17 toegevoegd ("vandaag" in plaats van bijvoorbeeld "zondag") en dat werkte. Ik had echter niet gekeken of er andere dingen veranderd waren, die door het falen van de url verborgen waren, alleen of de url werkte. Nu blijkt er ook iets aan het tijd format verandert te zijn, waardoor nieuwsblad.be nog steeds, maar nu iets luidruchtiger faalt. Voor het moment is de bron uitgeschakeld en een complete fix voor de bron volgt snel.

## 27 augustus 2016
[versie 2.2.17](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.17) lijkt te doen wat het moet doen.

## 20 augustus 2016
Vpro.nl is verder met z'n format bezig geweest, waardoor ze opnieuw faalden. In [versie 2.2.17 beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.17-p20160820) is dit verwerkt.

## 10 augustus 2016
Vpro.nl heeft een attribuut iets verandert waardoor het filter op illegale karakters (", <, >) in titels niet meer werkte. Dit is in [2.2.17 beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.17-p20160810) aangepast.

## 8 augustus 2016
Het viel me op dat veel tvgids.tv detail pagina's faalden. Het lijkt er op dat ze een vrij domme zoek en vervang functie hebben om links in de beschrijving toe te voegen. Dit gaat fout bij paardensport en tafeltennis. paarden, sport, tafel en tennis worden apart herkent en er wordt een bizarre knoop van links in links gecreëerd. Aangezien Rio al weer snel voorbij is heb ik een snelle ad-hoc zoek en vervang gemaakt en deze direct stabiel gezet. Ondertussen ga ik nadenken hoe dit in de toekomst generiek te herkennen. Zie [versie 2.2.16](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.16).  

Inmiddels staat er ook een [2.2.17 beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.17-p20160810) met een meer structurele oplossing. Deze gebruikt een tabel in sourcematching voor de vervangingen. Voorlopig wil ik nog eerst kijken naar een bevredigende regex die al deze ingevoegde links vang. Wat er gebeurt is dat eerst paardensport en tafeltennis door hun vervangen zijn door `<a href="/op-tv/paardensport" title="Paardensport op tv" class="inconspicuous">paardensport</a>` en `<a href="/op-tv/tafeltennis" title="Tafeltennis op tv" class="inconspicuous">tafeltennis</a>` waarna in beiden drie keer de sport en tennis opnieuw vervangen is door een vergelijkbare link. Kijk maar naar hun detail webpagina van "NOS Rio Live".  Ik denk dat dit in het verleden vaker is voorgekomen, maar toen had ik het nog niet goed herkend.

## 31 juli 2016
De nieuwe versie [v2.2.15](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.15) is stabiel en tvgids.tv lijkt zijn problemen opgelost te hebben!

## 25 juli 2016
Een nieuwe versie [v2.2.15 beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.15-p20160725) met een fix voor een iets veranderd format op oorboekje.nl.  
Ook bleek het centraal uitschakelen van de tvgids.tv bron een paar onverwachte problemen te veroorzaken. Dat is ook in deze versie verholpen, maar voor nu hebben we tvgids.tv weer ingeschakeld. We adviseren voor nu om:
```
disable_source = 1
```
aan je configuratie toe te voegen om geen foutmeldingen over tvgids.tv te krijgen. We houden de bron in de gaten!
## 23 juli 2016
Al weer een week zijn er problemen bij tvgids.tv. Tot nadere orde hebben we daarom deze bron uitgeschakeld. Wanneer deze weer stabiel is zullen we hem weer activeren.

## 5 juli 2016
Vanavond of morgen komt de finale alfa release van tv_grab_py_API uit.  
ttvdb werkt en alles lijkt stabiel. Nog een weekje aan de details werken, zoals de log messages en dan gaat het beta. Inmiddels zit de [DataTree module](https://github.com/tvgrabbers/DataTree) aan versie 1.1.1 en gaat deze ook vanavond of morgen naar 1.1.2. Voor zij die zich ongerust maken, 2.2.* blijft nog zeker tot het einde van het jaar ondersteund. Maar met de nieuwe API verbeteren meerdere dingen en dat nog afgezien van dat het onderhoud gemakkelijker wordt.
 * Het is aanzienlijk sneller geworden. Alleen vandaag en nog onbekende dagen worden van het net opgehaald. De rest komt uit de database.
 * Het merge proces is slimmer geworden, al zal ik daar de komende maanden nog verder aan moeten bijslijpen.
 * Caching gebeurt nu vóór het merge process, maar na de verwerking per bron. De afweging van de bronnen in het merge proces gebeurt dus elke keer weer volwaardig opnieuw. TheTVdb is daarin een volwaardige participant. Hopelijk verdwijnt daarmee het ongrijpbare fenomeen dat seizoen/episode info op het laatste moment verdwijnt.
 * Alle ondersteunende data is naar aparte data bestanden op internet verhuisd. Bijna alle veranderingen bij de bronnen kunnen nu transparant opgevangen worden. Zoals nu bijvoorbeeld al de maandelijkse verandering van de url bij horizon. De grote uitzondering zijn veranderingen in hun lokale ID's voor de zenders. Maar ook daar wordt over nagedacht.

En dan vergeet ik nog heel veel, zoals het stabielere fetch proces via de Requests module of de betere tijdzone ondersteuning...  
Zie [3.0.0 alfa 4](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/alfa-3.0.0-p20160707)

## 23 mei 2016
Afgelopen weekend heb ik de [DataTree module](https://github.com/tvgrabbers/DataTree), die ik de afgelopen maanden heb ontwikkeld en het hart is van de nieuwe versie 3 API, een apart repository gegeven, gedocumenteerd, er een setup.py aan toegevoegd en in de Python library uitgebracht. Helaas was mijn naam al in gebruik en het heeft nu de naam DataTreeGrab gekregen. Kijk gerust eens, zeker als je ideeën hebt voor nieuwe bronnen.

## 30 april 2016
Lang leve de koninginmoeder.  
Sinds 28 april blokt horizon.tv totaal. Er zijn ideeën om het op te lossen. Te gelijke tijd zijn er een aantal meer structurelere issues onder onze aandacht gebracht. Binnen zeer korte tijd kunnen jullie een beta verwachten voor de horizon problemen. Mogelijk dat wij deze beta iets langer beta houden tot de andere issues getackeld zijn. Dit betekent niet dat deze beta niet stabiel is. Het verleden heeft bij horizon.tv ook geleerd dat deze issues tijdelijk kunnen zijn.  
Helaas is Horizon weer veranderd. Zie de bijgewerkte [stabiele 2.2.14](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.14). Deze basis url is nu naar sourcematching.json verplaatst. Nieuwe wijzigingen van deze soort bij horizon.tv (of bij andere sources) kunnen nu transparant geupdate worden.

## 18 april 2016
Opnieuw veranderingen op oorboekje.nl. Deze keer heb ik andere IDs moeten gebruiken. De XMLTVID's blijven hetzelfde, maar je moet wel na de update een keer met `--configure` draaien om deze IDs te updaten. [2.2.13](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.13)

## 10 april 2016
Door kleine veranderingen op oorboekje.nl en vpro.nl werkten deze niet meer. Tevens een kleine fix voor de nocattrans modus en een paar updated log messages. [Versie 2.2.12](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.12)

##16 maart 2016
Een eerste werkende [3.0.0 alfa](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/alfa-3.0.0-p20160316) is te downloaden. Er moet nog veel gedaan worden, maar voor wie nieuwsgierig is... Terugkoppeling is zeer welkom! Een installatie script ontbreekt o.a. nog. Je moet daarom de relatieve directory structuur in de download handhaven. Slow modus is in deze versie uitgeschakeld. Evenals het downloaden van de databestanden. Deze versie creëert z'n eigen configuratie bestand `tv_grab_nl_py3.conf`, dus een bestaande versie 2.2 configuratie wordt genegeerd. 

## 11 maart 2016
[2.2.11](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.11) nu stabiel met ook een fix voor iets veranderd format voor de genres op vpro.nl

## 4 Maart 2016
Door een recente kleine verandering op oorboekje.nl faalt deze bron structureel. Dit is in [2.2.11 beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.11-p20160304) gefixed.

## 21 februari 2016
Door enkele kleine veranderingen op de vpro.nl site, faalt deze nu structureel met een ElementTree error. Een [fix](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.10-p20160221) kun je [hier](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.10-p20160221) vinden. Voor het geval er nog andere veranderingen opduiken staat deze nog in beta, maar hij is absoluut stabiel. Hier de [stabiele versie 2.2.10](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.10)

## 11 februari 2016
Het werk aan versie 3 vordert gestaag. Het is grappig, sinds ik onderstaande bericht schreef, zijn het aantal views hier drastisch gedaald tot minder dan een derde. Ik interpreteer dit als een waardering voor de up-to-date info hier! :-)  
In versie 3 gaan er een aantal zaken met name onder de motorkap veranderen. Zo ben ik voor het ophalen van de pagina's naar de [requests module](http://requests.readthedocs.org/en/master/) en voor de tijdzone ondersteuning noor de [pytz module](https://pypi.python.org/pypi/pytz/) overgestapt. Door de eerste is het ophalen van de pagina's stabieler geworden en door de tweede kun je de output aan een andere tijdzone aanpassen. Het is zeer waarschijnlijk dat deze al op je systeem aanwezig zijn. Op dit moment ben ik bezig de bron definitie volledig data gestuurd te maken. Dit betekent, dat nieuwe bronnen eenvoudig te maken zijn, maar ook dat kleine updates vanwege veranderingen op een bronpagina ongemerkt langs zullen komen. Het script haalt gewoon de nieuwe data beschrijving hier van github op. Het grootste gedeelte van het script wordt hiermee naar een API verplaatst, die je installeert en het oude script wordt nu een heel simpel frontend, dat de nodige databestanden ophaalt om de API te configureren. Ook alle teksten zijn uit de code gehaald. Op dit moment alleen nog Engels, maar voor de release komt daar ook Nederlands bij en wie weet nog meer talen.  
Al met al wordt het, wanneer deze nieuwe versie klaar is, vrij eenvoudig een grabber voor een ander gebied te maken: Je moet één of meerdere bronnen definiëren (wat niet meer dan een dag per stuk kost) en een aangepast frontend (wat nog geen uur kost). Wanneer je ook een andere taal wilt toevoegen, komt daar nog wat saai vertaal werk bij.  
Wanneer alles zo vordert als tot nu toe, verwacht ik een eerste release rond eind maart!  

## 29 januari 2016
[versie 2.2.9](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.9) staat klaar. Voorlopig kun je alleen noodzakelijke onderhoudsupdates verwachten. De komende maanden werk ik aan Versie 3!

## 24 januari 2016
De waarschijnlijk definitieve [beta 2.2.9](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.9-p20160124) staat klaar. Tevens ontdekte ik dat bepaalde verwijzingen in `sourcematching.json` naar deze nieuwe bronnen een crash bij `--configure` bij de oudere versies kan veroorzaken. Deze verwijzingen zijn voor nu verwijderd!  
Het is praktisch wanneer jullie dit soort problemen [HIER](https://github.com/tvgrabbers/tvgrabnlpy/issues) melden, zodat wij ze kunnen oplossen! Ipv op andere sites te klagen over een 'buggy script'! :-( Het staat iedereen vrij een beter product te schrijven!  
Uit de aard van het programma is er een korte doorlooptijd en kunnen er sneller dingen doorheen glippen. Het alternatief is jullie steeds een half jaar of langer op updates te laten wachten!

## 14 januari 2016
[Versie 2.2.8](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.8) is net uit en hier een [beta 2.2.9](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.9-p20160124).
Deze versie heeft een virtuele bron (11), waarin we meerdere zenders binnen een kanaal kunnen samenvoegen. Dit schijnt op Canaal Digitaal en TV Vlaanderen te gebeuren. Bijvoorbeeld:
```
NPO Zapp Xtra 6:00 - 20:00
Humor TV 20:00 - 6:00
```
We hebben er op dit moment een paar toegevoegd, maar als je verzoeken hebt, horen wij ze graag. Je herkent ze door hun chanid/xmltvid dat met '11-' begint!

## 5 januari 2016
Door een verandering in de genre weergave op vpro.nl falen sommige programma's. Mogelijk treed deze fout alleen bij Python 2.7.10 op en niet bij 2.7.9! In het log zie je meldingen zoals:
```
2016-01-05 05:50:04 : Traceback (most recent call last):
2016-01-05 05:50:04 :   File "/usr/bin/tv_grab_nl_py", line 11163, in get_programs
2016-01-05 05:50:04 :     config.new_cattrans[self.proc_id][pg] = (u'Overige', u'')
2016-01-05 05:50:04 : TypeError: unhashable type: 'list'
```
Het line nummer kan iets afwijken. Dit wordt in principe door de andere bronnen opgevangen. In de loop van deze maand komt versie 2.2.8 waarin dit ondervangen wordt. Deze is nu [hier in Stable](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.8) te vinden.

## 17 december 2015
[Versie 2.2.7](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.7) met een nieuwe Vlaamse bron Primo.eu. Deze levert een paar extra kanalen en meer info voor de bestaande Vlaamse en andere kanalen. Deze bron is net als Horizon van Ziggo een streaming-media site. Ik verwacht dan ook dat deze data vrij accuraat is.  
Wanneer je [Versie 2.2.6](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.6) al geïnstalleerd hebt, dan heb je inmiddels ook een paar updates in `sourcematching.json` langs zien komen.  
Nieuw in deze versie ook de optie om je log te mailen! Zie de [[mail_log optie|Over_de_configuratie#mail_log]]

## 30 november 2015
[Versie 2.2.6](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.6) is stabiel. Check voortaan regelmatig je log voor aankondigingen van updates.

## 27 november 2015
Door een kleine fout in de vpro.nl bron, crasht deze op het eind van de maand. De andere bronnen voltooien gewoon de fetch. Een fix is in [2.2.6 beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.6-p20151127) opgenomen. Ergens komende week verwachten we deze versie stabiel te verklaren.  
In deze laatste beta zijn ook nog een paar datatabellen aan `sourcematching.json` toegevoegd. En er is een nieuwe optie `always_use_json` aan je configuratie toegevoegd. Deze staat standaard aan. Wanneer je custom kanaal namen, groepen of prime_source settings in je configuratie hebt, kunnen deze door data in `sourcematching.json` overschreven worden. Door deze optie op False te zetten voorkom je dit. Helaas betekent dit ook dat ook sommige updates niet doorkomen, dus laat deze op True staan, tenzij je weet wat je doet.

## 23 november 2015
Mede dankzij een hoop uitzoekwerk van 'kyl416' (hij wil z'n echte naam niet noemen) is er binnenkort weer een nieuwe versie. Veel van de bron combinatie zijn geupdate. De Vlaamse en de Nederlandse listings van Comedy Central, Fox, MTV, Nickelodeon en TLC, en de Franse en Duitse listings van RTL en Arte zijn gesplitst. Voor de kanalen BBC 3, BBC 4, Veronica en Ketnet zijn de combi listings gescheiden van de afzonderlijke. Je kunt dus kiezen voor Veronica met of zonder de Disney XD gegevens. Bij de combi listings wordt aan het eind de data van de afzonderlijke listings ingevoegd. **Hiervoor moet deze zender wel nog in je configuratie staan, al mag deze met een `#` uitgeschakeld zijn!** Je moet eventueel je XMLTVid aanpassen:
```
Gecombineerde XMLTVid's							Gescheiden XMLTVid's	
BBC Three / CBBC:			5-24443943013		BBC 3:    300
BBC Four / Cbeebies:		5-24443943080		BBC 4:    301		Cbeebies:  cbeebies
Ketnet / Canvas+ / Eén+:	 ketnet-canvas-2	 Ketnet:   8-ketnet	 Eén+:      8-eenplus
Veronica / Disney XD		veronica			Veronica: 34		Disney XD: 311  
```
Verder is de verdeling in de taalgroepen in de configuratie verbeterd. Dit levert ook een nieuwe optie: [[group_active_channels|Over_de_configuratie#group_active_channels]]. Wanneer je deze samen met [[--configure|Over_de_configuratie#configure]] op de commandline mee geeft worden alle actieve kanalen boven in je configuratie, bij elkaar geplaatst. Wanneer je dit standaard wilt, dan kun je deze optie ook in je configuratie op True zetten.  
Alle informatie die hiervoor nodig is is uit de code gehaald en in een apart bestand `sourcematching.json` geplaatst. Dit wordt elke keer van Github gedownload. Wanneer dit bestand geüpdate wordt, dan krijg je nu in je log een bericht om met [[--configure|Over_de_configuratie#configure]] je configuratie bij te werken. Hiervoor zie je in je configuratie een nieuwe waarde `data_version = ...`. Dit is de laatste verwerkte versie van dit bestand. Ook krijg je nu in je log een bericht wanneer er een nieuwe stabiele release is, eventueel met een korte toelichting. Een bijkomend gevolg is dat de minimum Python versie naar 2.7.9 omhoog gegaan is. Eerdere versies kunnen niet goed/veilig met https overweg. Maar updates zoals hierboven genoemd, zijn nu veel eenvoudiger. **En aarzel vooral niet om correcties te melden!**  
Op dit moment is deze versie [2.2.6](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.6-p20151127) nog in beta

## 16 november 2015
Speciaal voor onze Vlaamse gebruikers een nieuwe bron: www.nieuwsblad.be. Deze bron levert naast een aantal op Humo.be verdwenen zenders, de Vlaamse Regionale zenders. Bovendien levert het een backup als Humo weer zijn ID's gaat veranderen.  
[Versie 2.2.5](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.5).  
Vooralsnog levert deze bron alleen tijden en titels. Mogelijk kan ik later nog proberen de beschrijvingen van hun detailpagina's toe te voegen, maar daar moet ik nog over nadenken. Of misschien weet iemand een betere bron voor deze Vlaamse Regionale zenders en misschien ook voor extra (Vlaamse) radio zenders?  
Verder nieuw seizoen/episode info van de tvgids.nl detail pagina's

## 10 november 2015
[Versie 2.2.4](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.2.4) is stabiel!
**Vergeet niet om je configuratie te updaten door de eerste keer met de `--configure' optie te draaien!**

## 4 November 2015 
Er is weer een nieuwe grotere Beta update [Versie 2.2.4](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.4-p20151106)  
Deze voegt een nieuwe Bron vpro.nl toe met met name extra radio kanalen  
In de laatste [beta(3)](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.4-p20151106) is deze bron nog verder uitgediept. Ik kan iedereen aanraden om deze bron als voorkeursbeschrijving in te stellen. Voeg daartoe [`prefered_description = 7`](https://github.com/tvgrabbers/tvgrabnlpy/wiki/Over_de_configuratie#prefered_description) aan de relevante zenders in je configuratie toe.  
Daarnaast lost het een [probleem (issue 46)](https://github.com/tvgrabbers/tvgrabnlpy/issues/46) met de Humo.be site op.  
Verder een paar kleine fixes en extra zender iconen.  
Vergeet niet je configuratie te updaten met de `--configure` optie!  
De laatste beta verwijdert daarmee ook oude ongeldige sourceid's van met name humo.be.  
De beschikbare tv zenders op vpro.nl zijn:

    * NPO 1
    * NPO 2
    * NPO 3
    * NPO Cultura
    * NPO Doc

    * Eén
    * Ketnet
    * VRT Canvas
    * BBC 1
    * BBC 2
    * BBC Three
    * BBC Four
    * ARD
    * ZDF
    * WDR Fehrsehen
    * N3 (NDR)

    * RTL 4
    * RTL 5
    * RTL 7
    * RTL 8
    * NET 5
    * SBS 6
    * SBS 9
    * Veronica/Jetix
    * ONS
    * ARTE
    * TV 5 Monde Europe
    * Brava NL
    * Mezzo
    * Eurosport
    * HBO 1
    * ComedyCentral
    * Fox Live
    * 13Th Street
    * Syfy
    * Discovery Channel
    * National Geographic
    * TLC
    * 24Kitchen

En de Radio kanalen:

    * Radio 1
    * Radio 2
    * 3FM
    * Radio 4
    * Radio 5
    * Radio 6

    * VRT/Radio 1
    * VRT/Radio 2
    * Klara
    * BBC Radio 3
    * NDR3
    * WDR3

    * 89,3 Radio West
    * R Omroep Brabant
    * R Omroep Zeeland
    * Radio Gelderland
    * Radio M Utrecht
    * Radio Noord
    * Radio Oost
    * Radio Rijnmond

    * BNR Nieuwsradio
    * Arrow Classic Rock
    * Classic FM
    * Q-Music
    * Radio 538
    * Radio Veronica
    * Sky Radio
    * SLAM! FM

## 17 September 2015 Versie 2.2.0 is uit!
Zoals hier beneden al vermeld is er veel vernieuwd. Daar kan ik nog aan toevoegen:
 * Nieuwe Humo.be bron ter vervanging van TeVeblad.be
 * Bijgewerkte NPO.nl bron, nu ook met de publieke radio zenders
 * Door verdere tuning is de database veel sneller geworden. Dit betekent wel dat deze niet 100% crash bestendig is. Daarom wordt er aan het begin van elke run een backup gemaakt. Hierop wordt bij problemen automatisch teruggevallen.
 * Met het toenemende aantal bronnen met deels numeriek kanaal ID's kunnen deze gaan overlappen. Daarom is er voor gekozen om voor de chanids (en dus de xmltvid's) het bronnummer ervoor te plaatsen. In de configuratie staat dit chanid nu als derde (na de naam en de groep) in de kanaal definitie regel. Uit compatibiliteits-overwegingen wordt deze voor bron 0 en 1 (tvgids.nl en tvgids.tv) bij de vertaling naar xmltvid weggelaten. xmltvid's voor de al in versie 2.1 bestaande kanalen blijven dus onveranderd. Dus als dit `chanid` begint met `0-` of `1-` dan haal je dit eraf om het (oude) xmltvid te krijgen. Bij hogere bronnummers is het chanid ook het xmltvid.
 * De code/algoritmes om de verschillende bronnen in elkaar te schuiven is opnieuw bekeken. Ook wordt het nachtelijke gat dat bij Humo.be en NPO.nl voorkomt nu generiek gedicht met data uit de andere bronnen.
 * De theTVDB.com lookup is nu volledig geïntegreerd. Deze werkt ook zonder de MythTV python-bindings.
 * De nieuwe versie is beperkt onder Windows 7 getest en er zijn een paar aanpassingen gedaan. Zij lijkt nu zonder problemen te werken.

## De eerste beta release van [versie 2.2.0](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.0-p20150912) is uit!
Kijk [hier](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.2.0-p20150912) voor een iets bijgewerkte versie!

## Fundamentele veranderingen bij teveblad.be per 1 september.
De teveblad.be lookup werkt niet meer. [Hier](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.1.12) kun je een versie met uitgeschakelde tevebad.be bron vinden. Intussen zal ik aan een update werken. Hou deze pagina in de gaten.  
Een analyse van de 'nieuwe' hln.be site toont dat het lastig of onmogelijk wordt deze te implementeren. Het is een flash app. Ik heb wel een paar mogelijke Vlaamse vervangers geïdentificeerd. Deze implementatie gaat in de 2.2 branch plaats vinden. Dus nog even geduld.

## [Versie 2.1.11](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.1.11) met de oplossing voor het cookie block
Drie dagen na het stabiel verklaren van 2.1.10 is er [Versie 2.1.11](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.1.11) met een hele kleine fix waardoor de uitgebreidere tvgids.nl html detailpagina's weer opgehaald kunnen worden. Een kleine modifier als toevoeging aan de url blijkt genoeg te zijn om de blokkende pop-up te voorkomen.  
Om mij onduidelijke reden werkt dit met name overdag niet altijd. Mogelijk omdat de site dan drukker bezocht wordt. In 2.2 wordt daarom pas wanneer het cookie block drie keer gezien wordt, definitief voor die run naar de json pagina's overgeschakeld.

## Eerste Alfa test versie 2.2.0
Er is een eerste [testversie 2.2.0 alfa](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/alfa-2.2.0-p20150829) te downloaden. Hieraan is veel vernieuwd.  
 * Vernieuwde log module
 * Verbeterde configuratie, waardoor eenvoudiger nieuwe bronnen toegevoegd kunnen worden. Je kunt elke bron geheel of per kanaal deactiveren met de [[disable_source|Over_de_configuratie#disable_source]] en [[disable_detail_source|Over_de_configuratie#disable_detail_source]] opties. Met de opties [[--show-sources|Over_de_configuratie#show-sources]] , [[--show-detail-sources|Over_de_configuratie#show-detail-sources]] en [[--show-logo-sources|Over_de_configuratie#show-logo-sources]]  kun je de beschikbare bronnen zien.
 * Beter stabiliteit met uiteraard alle verbeteringen uit versie 2.1.
 * Een nieuwe bron `horizon.tv` van Ziggo met nu meer dan 230 kanalen
 * thetvdb.com lookup voor ontbrekende seizoennummers op horizon.tv. Dit gebruikt MythTV functionaliteit en werkt dus uitsluitend wanneer de MythTV python-bindings geïnstalleerd zijn.
 * De cache wordt nu als een sqlite database opgeslagen. De eerste keer wordt de oude geconverteerd. Dit duurt enige minuten. Ook wordt de configuratie geconverteerd. Maak dus een backup van je oude configuratie. Hierin worden ook ttvdb data en kanaal gegevens gecached.
 * Verbeterde source merging.
 * Verder nieuwe opties: [[clear_ttvdb|Over_de_configuratie#clear_ttvdb]], [[kijkwijzerstijl|Over_de_configuratie#kijkwijzerstijl]], [[add-ttvdb-title|Over_de_configuratie#add-ttvdb-title]] en [[use_split_episodes|Over_de_configuratie#use_split_episodes]].
 * En meer.  

Voorlopig is deze versie nog in ontwikkeling. Het hoofdplan ligt vast en ik wil hem jullie niet onthouden. Waarschijnlijk komt de eerste beta begin september.  
Wat staat er nog in de planning? Niet noodzakelijkerwijs in deze hoofdversie.
 * Interactieve configuratie met standaard line-ups. Hiervoor bestaat een xmltv protocol. Dit is vrij ingewikkeld en schuif ik dus waarschijnlijk door naar 2.3. Hiervoor is het belangrijk dat ik lijsten met zenders van de verschillende providers en abonnementen krijg. Ik heb ze alleen van Ziggo in Utrecht, dus lever gerust aan. Ook zou er dan een download locatie moeten zijn om deze te kunnen downloaden.
 * Een grafisch configuratie interface. Hiermee ben ik al eerder bezig geweest. Met de nieuwe sqlite database zijn er in dit opzicht nieuwe mogelijkheden. Het is zeer waarschijnlijk dat ergens in 2.2 er een eerste versie komt. Dit wordt dan in GTK.
 * Python 3. Dit werkt grotendeels, maar niet noodzakelijkerwijs compleet.
 * ms-Windows. Al snap ik niet waarom mensen hieraan de voorkeur geven. Toch wil ik eens gaan testen. Ik hoorde dat mensen er problemen mee hebben en krijg graag terugkoppeling. Inmiddels crasht het niet meer, maar er lijken nog zaken rondom unicode fout te gaan. (bijv. missende zender namen en logo's in de configuratie)
 * En al gaande kom ik vast weer dingen tegen.

## Hoge CPU belasting
In het verleden is vaker opgemerkt dat een 'hang' vaak samen gaat met een hoge CPU belasting. Dankzij Frans Glorie is de oorzaak geïdentificeerd. in de laatste beta van [versie 2.1.10](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.1.10) is dit opgelost en is de interne communicatie verbeterd. Ook zijn een aantal redenen voor vastlopers geïdentificeerd. Dit resulteert dus ook in een betere stabiliteit. Als er in de komende week geen nieuwe problemen opduiken gaat deze versie stabiel.  
Deze is nu stabiel verklaard.

## TvHeadend
TvHeadend blijkt de --output optie niet te gebruiken. Daardoor kan het gebeuren dat er logberichten door de output heenkomen. Met dank aan Paul Sijben hier een kort workaround script:  
```
#!/bin/bash

XML_OUT=${HOME}/tv_out.xml
[ -f $XML_OUT ] && rm -f $XML_OUT
/home/tv_grab_nl.py $@ --output $XML_OUT

if [ $? == 0 -a -f $XML_OUT ]; then
    cat $XML_OUT
fi
```
Plaats een link naar dit script in de plaats van de grabber of noem het `/usr/bin/tv_grab_nl`. Zoals je ziet heb ik het python script buiten het pad gezet. Anders zie je ze allebij.  
Vanaf versie 2.1.10 is dit scriptje deel van het pakket. Vanaf versie 2.2, die een dezer dagen komt, is het niet meer nodig.

## 22 juni 2015
Een beta met een vernieuwde npo fetch staat klaar: [versie 2.1.9](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.1.9) Wanneer het nu een backup cache bestand aantreft, probeert het dit nu ook te herstellen. Als laatste is er een detectie voor een nieuw probleem. tvgids.nl plaatst er nu een complete andere pagina tussen om je te vragen over cookies. Bij de eerste detectie wordt nu teruggevallen op de json pagina. Ik kijk nog of en hoe ik deze bevestiging kan emuleren.  
Enkele fixes toegevoegd.

## 15 juni 2015
Ik heb zojuist geconstateerd, dat zowel npo.nl als de tvgids.tv details falen. Ik onderzoek momenteel de oorzaken. Tot nadere orde wordt geadviseerd slowdays = 4 te gebruiken. use_npo = False werkte niet. Om deze tot nader orde op False te kunnen zetten en de huidige foutmeldingen te vermijden, dien je naar [versie 2.1.8](https://github.com/tvgrabbers/tvgrabnlpy/releases/latest) te upgraden.  
Een fix for the tvgids.tv failure is nu te downloaden [versie 2.1.9-beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.1.9-p20150616)  
De NPO pagina is verdwenen, maar er is een alternatief. De analyse gaat even tijd kosten. Hij kent helaas niet de correcte eindtijden, maar mogelijk kan ik van daaruit ook de 6 NPO radio zenders meenemen.

## Nieuwe versie 2.1.7
Er waren al een paar Beta's langs gekomen, maar nu lijken de kinderziektes eruit. Op het laatste moment heb ik nog een kleine aanpassing gemaakt om een bug in mythfilldatabase te compenseren. Sport programma's met een episodenummer m.n. op RTL7 worden daar in een Serie veranderd. Deze episode nummers worden nu verwijderd. Ik kijk weinig sport, dus het was me nooit opgevallen.  
De start en eind tijden voor de NPO zenders worden nu van npo.nl opgehaald. Deze lijken zeer accuraat en geven zelfs de reclame/programmainfo pauzes deels weer. Om dit uit te schakelen, zet je globaal of per kanaal [[use_npo|Over_de_configuratie#use_npo]] op False  
TeVeblad.be is weer terug naar zijn oude pagina. Deze bevat iets volledigere episode informatie.  
Je kunt nu voor van een kanaal tegelijkertijd twee verschillende listings creëren, een met HD tagging en een zonder. De eerste krijgt dan "-hd" achter het xmltvID gevoegd. Zet daartoe [[add_hd_id|Over_de_configuratie#add_hd_id]] voor dat kanaal op True. Een eventuele waarde voor [[mark_hd|Over_de_configuratie#mark_hd]] wordt genegeerd.  
Toegevoegd zijn verder (deze info was tot nu toe nog niet geïmplementeerd):  
  * Kijkwijzer info van TVgids.nl en RTL.nl  
  * imdb start-rating van TVgids.tv  
  * country, original title, new, last-chance en premiere van TeVeblad.be  

## Versie 2.1.6 nu stabiel
Met extra [[kanaal iconen|Logos]] van Ziggo/UPC en [[een voorbeeld van een flexibel script|Voorbeeld_flexibel_script]]  

## Redundancy bij falende pagina's
Er is inmiddels nog een kleine fix [2.1.6-beta-3](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.1.6-p20150507). Aangezien de oude teveblad.be pagina's terug lijken te zijn, is de oude fetch voor redundancy bij het falen van de nieuwe fetch ingevoegd. Zolang de oude pagina's werken is het bestand: `teveblad_channels.html` niet strikt noodzakelijk. Dit aangezien dit bestand een uittreksel van deze pagina's bevat.  
En nu ook met een redundant tvgids.nl detail fetch, namelijk de minder uitgebreide json pagina's: [2.1.6-beta-4](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.1.6-p20150509)

## Blanco teveblad.be pagina's sinds 29 april 2015
Sinds 29 april zijn de individuele zender pagina's effectief leeg! Dit betekent ook dat alle sindsdien gemaakte configuraties geen informatie over teveblad.be bevatten.  
Op dit moment wordt gekeken naar alternatieven. Het wordt aangeraden tot die tijd tevebladdays op 0 te zetten.

Er is nu (3 mei) ook hiervoor een Fix beschikbaar: [2.1.6-beta-2](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.1.6-p20150504). In de download vind je ook een bestand `teveblad_channels.html`. Dit moet je in je home-directory of in de .xmltv directory plaatsen. Dit bestand bevat de kanaal informatie die voorheen van de nu lege pagina's gehaald werd. Wanneer je configuratie van na 29 april stamt, moet je deze verwijderen en kun je nu een correcte aanmaken. Dit bestand is ook nodig om te bepalen welk kanaal op welke groeps pagina aanwezig is.  

## Herstyling van de tvgids.nl detail pagina's per 29 april 2015
Op dit moment (1 mei 2015) falen alle detail grabs op tvgids.nl. Dit komt door een herstyling van hun pagina's.  
Hier wordt aan gewerkt, maar met versie 2.1.5 zou hij niet moeten hangen.  

Een versie [2.1.6-beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.1.6-p20150502-2) met vernieuwd grab protocol is  per 2 mei beschikbaar.

## Door een bug in de debugging code in versie 2.1
kan de grabber, bij een fout op een detail pagina van tvgids.nl, hangen. Dit kan resulteren in een zeer hoge processor belasting, totdat je de grabber killed `pkill python2`. Kijk bij dit commando wel uit dat je tegelijkertijd geen andere python2 code killed. Dit is gefixed in [versie 2.1.5]( https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.1.5), deze is zojuist stabiel gezet.  

## Bugfix voor verandering op tvgids.tv
Sinds 1 maart 2015 geeft tvgids.tv de huidige datum iets anders weer, waardoor de fetch faalt. De laatste stabiele versie 2.0.4 is aangepast.
De stabiele versie van 2.1 bevat de patch.
