**Om na een update van nieuwe/geüpdate bronnen/kanalen gebruik te kunnen maken, moet je altijd eerst een keer met de `--configure` optie, wanneer nodig aangevuld met de `--config <configuratie bestand>` optie, draaien. Je configuratie wordt dan bijgewerkt!**  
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

# Over de configuratie
In de oude grabber was de configuratie simpel. Je haalde de eerste keer de kanalen binnen, haalde de ongewenste kanalen uit het configuratie bestand en dat was het grotendeels. Daarnaast kon je met commandline opties een paar dingen sturen.

Met versie 2 en zeker versie 2.1 is veel meer mogelijk en is dit veel ingewikkelder geworden.
In versie 2 kan je de meeste commandline opties ook in het configuratie bestand zetten en zijn er een paar opties bijgekomen, maar alle opties gelden voor alle kanalen. Ook is er een tweede configuratie bestand bijgekomen, waarmee je allerlei vertaalslagen kunt sturen. Onder anderen om de verschillen tussen de huidige vier bronnen te ondervangen.

In versie 2.1 kun je nu ook op kanaal niveau de nodige zaken instellen. Om te beginnen, waar je de programma gegevens en de kanaal iconen vandaan haalt, maar ook een deel van de algemene opties plus een paar nieuwe.  
Dit betekent dat je bepaalde opties naast de standaard instellingen op verschillend plaatsen en niveaus kunt instellen. Bovendien weigert het programma illegale instellingen en vervangt die dan door een instelling op een lager niveau.

In versie 2.2 is dit nog wat verfijnt.

Welke instelling wordt er nu uiteindelijk gebruikt? En waar moet ik ze veranderen om het gewenste resultaat te krijgen?

De eerste vraag kun je beantwoorden door in je log bestand te kijken. Daarin worden alle algemene instellingen vermeld, plus alle daarvan afwijkende kanaal instellingen. Om antwoord te kunnen geven op de tweede vraag moet je de rangorde van de verschillende instellingen kennen.  
De volgorde is:
  * De programma defaults
  * De algemene instellingen in het configuratie bestand. De `[Configuration]` sectie. Deze moet altijd bovenaan onder de twee header regels staan
  * De kanaal instellingen in het configuratie bestand. Om te beginnen de `[Channels]` sectie, die direct onder de `[Configuration]` sectie maar boven alle andere moet volgen. En vervolgens de secties per kanaal: `[Channel 1]` of `[Channel RTL-telekids]` voor kanalen die geen numeriek ID van TVgids.nl hebben.  
  Secties voor niet bekende of gedeactiveerde kanalen worden genegeerd, evenals onbekende secties. Alles onder zo’n  onbekende sectie header wordt behandeld alsof je er een ‘#’ voor gezet hebt. Totdat er opnieuw een bekende header gevonden wordt.
  De eerste twee regels van het configuratie bestand:
```
# encoding: utf-8
# configversion: 2.1
```
  moet je absoluut laten staan. Anders heb je kans dat het programma de configuratie niet of onvolledig leest.
  * En als hoogste prioriteit, de commandline opties. Tenzij je een ongeldige waarde meegeeft winnen deze altijd.  
Wanneer je bijvoorbeeld in je configuratiebestand het volgende hebt staan:
```
# encoding: utf-8
# configversion: 2.1
[Configuration]
fast = False
…
[Channel sky-sports-1]
fast = True
```
Nu worden van alle kanalen, behalve van sky-sports-1 de detail gegevens opgehaald.
Wanneer je vervolgens tv_grab_nl.py met de -f of --[[fast|Over_de_configuratie#fast]] optie draait, worden alle kanalen zonder details opgehaald. Geef je daarentegen de -s of--[[slow|Over_de_configuratie#fast]] optie mee, dan worden voor alle kanalen de details opgehaald. INCLUSIEF die van sky-sports-1.

Kort samengevat: Je gebruikt het configuratiebestand (of meerdere configuratiebestanden) om de standaard waarden aan jouw voorkeuren aan te passen. De commandline gebruik je voor ad-hoc instellingen, om het configuratiebestand aan te wijzen. `-C <bestand>` of --[[config-file|Over_de_configuratie#config_file]] `<bestand>` of voor de informatie opties bijvoorbeeld -h of --[[help|Over_de_configuratie#help]].

## Het Configuratiebestand tv_grab_nl_py.conf
Elke regel, die vooraf gegaan wordt door een `#` wordt genegeerd.  Verder heb je een aantal secties. Een sectie header staat tussen blokhaken `[...]`. Tot dat de eerste bekende sectie wordt gevonden, wordt alles genegeerd. Wanneer een onbekende sectie wordt gevonden, wordt opnieuw alles genegeerd. Wanneer je dus ergens een `[` neerzet, dan worden de volgende regels, totdat er een geldige sectieheader gevonden wordt, genegeerd. De sectiesheaders zijn:  

**`[Configuration]`**  
Dit bevat de algemene instellingen en de standaard instellingen voor de kanalen. Deze laatste kun je verderop per kanaal wijzigen  

**`[Channels]`**  
(in versie 2.0 heette dit nog `[TVgids.nl Channels]`)
Een typische regel ziet er als volgt uit:
```
NPO 2;1;2;nederland-2;;npo-2;2;1165803/npo-2.jpg
```
Dit zijn acht instellingen gescheiden door ’;’. Een regel die niet precies 7 ‘;’s bevat wordt genegeerd!  
Vanaf versie 2.2 is dit iets genuanceerder. De eerste drie (het te gebruiken chanid is op plek drie ingevoegd) en de laatste twee liggen vast. Daar tussen in bevinden zich 1 of meer ID's.
  * De eerste is de naam van het kanaal. Deze naam wordt in de xml output gebruikt en kun je naar behoefte aanpassen. Zolang er maar geen ‘;’s in voor komen. Standaard wordt de naam die de eerste bron levert, gebruikt.
  * De groep:  Dit wordt voornamelijk gebruikt om de kanalen in de configuratie te groeperen. Daarnaast wordt dit gebruikt om de Vlaamse kanalen te herkennen. Voor kanalen in groep 2, 8, 9 en 12 wordt standaard (dus als je de optie [[prime_source|Over_de_configuratie#prime_source]] niet hebt ingesteld) TeVeblad.be voor de begin en eind tijden gebruikt. Vanaf versie 2.2 is TeVeblad.be vervangen door Humo.be of een van de andere Vlaamse bronnen. Ook andere configuratie instellingen worden inmiddels door de groep geregeld. Daarom worden eventueel veranderde groepen gereset door `--configure`, tenzij je de optie [[always_use_json|Over_de_configuratie#always_use_json]] op False hebt gezet!
    * 1 'Nederlands',
    * 2 'Vlaams',
    * 3 'Engels',
    * 4 'Duits',
    * 5 'Frans',
    * 6 'Nederlands Regionaal',
    * 15 'Nederlands Sport',
    * 16 'Nederlands Film',
    * 7 'Nederlands Overig',
    * 8 'Vlaams Regionaal',
    * 9 'Vlaams Overig',
    * 14 'Europees',
    * 10 'Internationaal',
    * 11 'Radio Nederlands',
    * 12 'Radio Vlaams',
    * 13 'Radio Overig',
    * 99 'Overig'
  * Vanaf versie 2.2 staat als derde het te gebruiken chanid. Om overlap tussen de id's van de verschillende bronnen te voorkomen bestaat dit uit het bron-id gevolgd door het kanaal-id voor die bron. In principe is dit ook het xmltv-id. Echter vanwege compatibiliteit wordt voor het xmltv-id een bronnummer van 3 of lager weggelaten. Dus 'NPO-1' heeft chanid '0-1', maar nog steeds xmltv-id '1'. Ziggo 'Zender van de maand' heeft een chanid én een xmltv-id van '5-24443943085'. **Vanaf versie 2.2.8** wordt standaard voor alle kanalen het chanid als xmltvid gebruikt. Je kunt eventueel [[legacy_xmltvids|Over_de_configuratie#legacy_xmltvids]] op `True` zetten om dit oude gedrag te handhaven. Dit wordt bij een conversie van een oudere configuratie automatisch voor je gedaan. Je kunt dit globaal of per kanaal instellen. Eventueel kun je ook per kanaal met [[xmltvid_alias|Over_de_configuratie#xmltvid_alias]] je eigen xmltvid instellen. Wanneer door veranderingen op een bron, zoals onlangs bij Humo.be het chanid verandert, dan wordt door [[configure|Over_de_configuratie#configure]] het [[xmltvid_alias|Over_de_configuratie#xmltvid_alias]] op het oude chanid ingesteld.
  * Het ID op TVgids.nl. Om dit kanaal niet van deze bron op te halen, verwijder je het ID. Wanneer dit het eerste ID was, moet je ook de bijbehorende sectie naam met kanaal instellingen aanpassen naar het eerste niet blanco ID in deze lijst.  
Vanaf versie 2.2 Gebruik je het chanid voor de kanaal instellingen en een bron uitschakelen kan met de optie [[disable_source|Over_de_configuratie#disable_source]]
  * Het ID op TVgids.tv.
  * Het ID op RTL.nl.
  * Het ID op TeVeblad.be. Aangezien deze bron niet meer bestaat, is dit in principe blanco
  * Vervolgens vanaf versie 2.2 de ID's van de nieuwe bronnen. Op dit moment zijn dat npo.nl, horizon.tv en humo.be. Voor een actuele lijst gebruik je de optie [[show-sources|Over_de_configuratie#show-sources]] op de command line.
  * [[De icoon bron|Logos]]:
    * 0: 'http://graphics.tudelft.nl/~paul/logos/gif/64x64/' Mooie 64x64 iconen in gif format.
    * 1: 'http://static.TVgids.nl/gfx/zenders/' Mini iconen ook in gif format.
    * 2: 'http://s4.cdn.sanomamedia.be/a/epg/q100/w60/h/' mooie 64x64 iconen, die op TeVeblad.be gebruikt worden. In jpg format.
    * 3: 'http://staticfiles.RTL.nl/styles/img/logos/' Grote iconen van de RTL site in png format.
    * 4: 'http://212.142.41.211/ChannelLogos/02/' Dit zijn de iconen van Ziggo en zijn nog wat groter dan die van 0 en 2, maar niet zo groot als de RTL iconen. Deze zijn in png format.
    * 99: Een door jou zelf geleverd icoon.
    * -1: Geen Icoon bron.
  * De locatie en naam van het icoon op de boven genoemde sites. Wanneer je zelf een icoon wilt invoegen, dan moet je hier de complete url invullen. Voor een actuele lijst gebruik je de optie [[show-logo-sources|Over_de_configuratie#show-logo-sources]] op de command line.

Je kunt een kanaal verwijderen door, of de regel te verwijderen, of een hekje (‘#’) ervoor te plaatsen. Het voordeel van het laatste is, dat bij een volgende scan eventuele aangepaste waarden worden meegenomen.

**`[Channel <kanaal-ID>]`**  
Hier kun je per kanaal de opties instellen.  
Het kanaal ID moet altijd het eerste niet blanco ID zijn. Anders wordt het niet herkend. Vanaf versie 2.2 is dit het chanid maar dit kan ook de naam zijn.  
**Realiseer je wel dat de id's van tvgids.nl, npo.nl en humo.be allen numeriek zijn en dus deels overlappen!**  
Deze secties moeten altijd na de voorgaande twee komen. De actieve kanalen en de standaard instellingen moeten bekend zijn! Vanaf versie 2.2 maakt de volgorde niet meer ui!  
Secties voor niet geactiveerde kanalen kun je rustig laten staan. Ze worden genegeerd. Vanaf versie 2.2 zie je wel een foutmelding als de bijbehorende kanaal definitie helemaal niet gevonden kan worden.  

Secties en opties kunnen zonder problemen meerdere keren voorkomen. De laatste optie geldt. De volgorde is dus van belang. Kanaal specifieke instellingen kunnen pas herkend worden, nadat het kanaal in een `[Channels]` sectie is gedefinieerd. En algemene instellingen in een `[Configuration]` sectie overrulen alle eerdere regels met deze opties.  
Er is echter één maar. Op het moment dat een regel met een kanaal definitie wordt gelezen, dan wordt dit kanaal ingesteld met de op dat moment bekende algemene instellingen. Een latere wijziging van een algemene instelling, die je ook apart voor een kanaaal kunt instellen, heeft op de al ingestelde kanalen geen invloed.  
Theoretisch kan je, nadat je de algemene instellingen gedefiniëerd hebt, voor elk kanaal een aparte `[Channels]` sectie definiëren met de kanaal definitie gevolgd door de `[Channel <kanaal-ID>]` sectie met de specifieke kanaal instellingen. Je kunt ook de `[Channel <kanaal-ID>]` secties niet gebruiken en de kanalen groeperen voorafgegaan door hun eigen `[Configuration]` sectie. Je kunt dan wel de drie opties, die je alleen voor kanaal configuratie kunt gebruiken, niet gebruiken.  
Je kunt altijd in het log checken welke nu de echte instellingen zijn, waarbij de kanaalinstellingen, die gelijk zijn aan de uiteindelijke algemene instellingen, overgeslagen worden.  
**Vanaf versie 2.2 wordt eerst alles ingelezen, alvorens er iets geïnterpreteerd wordt. De volgorde is dus niet langer belangrijk. Een optie die een tweede keer in de zelfde sectie voor komt overschrijft een eerdere.**

## De opties op een rij
Voor de boolean opties betekent: geen waarde, True, On of 1 dat deze aan staat. Alle andere waarden betekenen uit. Op de commandline zet het toevoegen van de optie de waarde doorgaans van False op True. Voor sommige zijn er ook tegengestelde opties die de waarde van True op False zetten. Deze kun je niet in het configuratiebestand gebruiken!  
Voor de numerieke kanaal opties wordt doorgaans de waarde -1 als 'gebruik de standaard waarde' herkend. Maar je kunt eenduidiger de optie verwijderen of met een '#' uitschakelen.
In het log kun je controleren welke de gebruikte waarden zijn.

### help
 Locatie: Commandline  
 Commandline: `--help, -h`  
 Waarden: Boolean  
 Default: False  

### version
 Locatie: Commandline  
 Commandline: `--version, -V`  
 Waarden: Boolean  
 Default: False  

### description
 Locatie: Commandline  
 Commandline: `--description`  
 Waarden: Boolean  
 Default: False  

Dit is iets langer dan de output van –version en wordt bijvoorbeeld gebruikt door tvheadend om informatie weer te geven
  
### long_descr
 Locatie: Commandline  
 Commandline: `--long-descr, -d`  
 Waarden: Boolean  
 Default: False  
 Vanaf versie 2.0

### capabilities
 Locatie: Commandline  
 Commandline: `--capabilities`  
 Waarden: Boolean  
 Default: False  

wordt door MythTV gebruikt en retourneert:
```
baseline
cache
manualconfig
preferredmethode
```
  
### preferredmethod
 Locatie: Commandline  
 Commandline: `--preferredmethod`  
 Waarden: Boolean  
 Default: False  

wordt door MythTV gebruikt en retourneert:
```
allatonce
```

### language  
 Locatie: Commandline  , Algemeen
 Commandline: `--language, -l <lang>`  
 Vanaf [versie 3.0.0](https://github.com/tvgrabbers/tvgrabpyAPI)  

De taal om voor alle log en fout meldingen te gebruiken. Op dit moment Engels en Nederlands.

### show-sources
 Locatie: Commandline  
 Commandline: `--show-sources`  
 Vanaf versie 2.2.0  
 
 Toon een lijst van de beschikbare bronnen met hun ID

### show-detail-sources
 Locatie: Commandline
 Commandline: `--show-detail-sources`  
 Vanaf versie 2.2.0  

Toon een lijst van de beschikbare detail bronnen met hun ID

### show-logo-sources
 Locatie: Commandline  
 Commandline: `--show-logo-sources`  
 Vanaf versie 2.2.0  

Toon een lijst van de beschikbare logo bronnen met hun ID
 
### log_level  
 Locatie: Algemeen  
 Waarden: (integer) 0-127  
 Default: 47  
 Vanaf versie 2.0
 
 Dit is de som van een of meer van de volgende waarden en bepaalt samen met de volgende twee opties wat er naar het log en naar het scherm geschreven wordt. Ik zelf gebruik 7
  *  0 Log niets (gebruik [[quiet|Over_de_configuratie#quiet]] mode om de scherm output uit te zetten, maar een log te behouden)
  *  1 Log fouten en waarschuwingen
  *  2 Log het ophalen van algemene pagina's
  *  4 Log samenvattingen
  *  8 Toon het ophalen van de detail pagina's op het scherm
  * 16 Toon het ophalen van de detail pagina's in het log
  * 32 Log de resultaten van het samenvoegen van de verschillende bronnen (zie [[match_log_level|Over_de_configuratie#match_log_level]] hieronder)
  * 64 Log alle titel manipulaties volgens de tabellen in [[tv_grab_nl_py.set|Over_de_configuratie#tv_grab_nl_pyset]]
  * 128 log alle thetvdb.com failures
  
### match_log_level  
 Locatie: Algemeen  
 Waarden: (integer) 0-7  
 Default: 1  
 Vanaf versie 2.0  

 De waarde 32 hierboven moet meegegeven zijn om iets te doen.
 Het geeft de details weer van de source merges.
  * 0 = Log niets (alleen de samenvatting als dat hierboven geselecteerd is)
  * 1 = Log niet overeen komende programs
  * 2 = Log resterende programs
  * 4 = Log succesvolle matches
  
### mail_log
 Locatie: Algemeen  
 Waarden: Boolean  
 Default: False  
 Vanaf versie 2.2.7  

 Mail het log. Deze optie ondersteunt vooralsnog geen ssl/starttls en geen authenticatie. Wanneer je deze optie activeert, is het verstandig eerst een keer in een console te testen of het werkt. Eventuele fouten komen namelijk niet in het log, want dat is al gesloten. Ze verschijn wel op het scherm via stderr.

### mailserver
 Locatie: Algemeen  
 Waarden: string  
 Default: localhost  
 Vanaf versie 2.2.7  

 De dns-naam van je mailserver. 

### mailport
 Locatie: Algemeen  
 Waarden: Integer  
 Default: 25  
 Vanaf versie 2.2.7  

 De poort waarop jouw mailserver luistert. 

### mail_log_address
 Locatie: Algemeen  
 Waarden: String  
 Default: postmaster  
 Vanaf versie 2.2.7  

 Het e-mail adres waarnaartoe je log gestuurd moet worden. 

### quiet
 Locatie: Commandline, Algemeen  
 Commandline: `--quiet ,-q /--verbose , -v`  
 Waarden: Boolean  
 Default: False  

 Stuur wel of niet tekst naar het scherm
 
### configure
 Locatie: Commandline  
 Commandline: `--configure, -c`  
 Waarden: Boolean  
 Default: False  

Haal de kanaal gegevens bij de verschillende bronnen op en creëer een configuratiebestand. Wanneer het al bestaat, hernoem dit tot .old en gebruik de er in gevonden instellingen als basis. Specificieer eventueel met [[--config_file|Over_de_configuratie#config_file]] een pad en bestandsnaam.  
Gebruik deze optie ook om de kanaal gegevens bij te werken. Met name na een versie update. **Bestaande instellingen worden altijd gehandhaafd.** Maar inmiddels ongeldige kanaalid's worden verwijderd.
  
### group_active_channels  
 Locatie: Commandline. Algemeen  
 Commandline: `--group_active_channels`  
 Waarden: Boolean  
 Default: False

Deze optie heeft alleen een functie tezamen met `configure`. Wanneer deze met `--configure` meegegeven wordt, dan worden alle actieve kanalen bovenaan in de `[Channels]` sectie geplaatst. Laat je deze de volgende keer weg, dan worden ze weer in hun normale groep geplaatst. Wanneer je dit altijd wil dan kun je deze optie ook in je configuratiebestand op `True` zetten. De commandline optie verandert de waarde in het configuratie bestand nooit.

### config_file
 Locatie: Commandline  
 Commandline: `--config-file, -C <bestand>`  
 Waarden: Pad en bestandsnaam  
 Default: `[HOME]/.xmltv/tv_grab_nl_py.conf`

Gebruik dit configuratie bestand. Voor het log wordt deze waarde met de toevoeging '.log' gebruikt. Gebruik je de standaard, dan wordt eerst '.conf' eraf gehaald. Dus `[HOME]/.xmltv/tv_grab_nl_py.log`.  
Wanneer er onvoldoende rechten zijn of het bestand niet bestaat, volgt een fatale fout.  
Wanneer je dit in combinatie met [[--configure|Over_de_configuratie#configure]] gebruikt, dan wordt de configuratie naar dit bestand geschreven.
  
### save_options
 Locatie: Commandline  
 Commandline: `--save-options, -O`  
 Waarden: Boolean  
 Default: False  
 Vanaf versie 2.0

Sla de huidige opties op in het configuratiebestand

### always_use_json  
 Locatie: Algemeen  
 Waarden: Boolean  
 Default: True
 Vanaf versie 2.2.6

Wanneer deze waarde op False gezet wordt, dan worden wijzigingen van de kanaalnamen, de kanaalgroepen en de prime_source door de gebruiker nooit overschreven door waarden in `sourcematching.json`. Helaas kan dit betekenen dat ook sommige andere updates niet goed verwerkt worden. Heb je geen aangepaste waarden, laat dit dan gewoon op True staan. Alle updates vanuit `sourcematching.json` worden dan altijd verwerkt. Dit geldt alleen voor waarden die tijdens `--configure` gebruikt worden. Veel tabellen worden ook tijdens elke 'grab' gebruikt en hierop heeft deze waarde geen invloed.

### output_file
 Locatie: Commandline. Algemeen  
 Commandline: `--output ,-W <bestand>`  
 Waarden: Pad en bestandsnaam of None  
 Default: None
 
 Standaard wordt de XML output naar het scherm gestuurd (de waarde None). Geef hier alternatief een bestandsnaam en een pad. Beiden worden, wanneer ze niet bestaan, aangemaakt. Wanneer er onvoldoende rechten zijn, volgt een fatale fout.

### output-windows-codeset
 Locatie: Commandline  
 Commandline: `--output-windows-codeset`  
 Waarden: Boolean  
 Default: False  
 Vanaf versie 2.2.2

Standaard wordt de xmltv output in utf-8 gecodeerd. Speciaal voor msWindows gebruikers veranderd deze optie de codeset in cp1252. Dit is de standaard codeset voor Windows. Schermoutput wordt onder windows al met deze codeset gecodeerd.

### cache
 Locatie: Commandline  
 Commandline: `--cache, -A <bestand>`  
 Waarden: Pad en bestandsnaam of None  
 Default: `[HOME]/.xmltv/program_cache`

Gebruik dit cache bestand. Wanneer je hier ‘None’ geeft, dan wordt de cache uitgeschakeld.  
Voor de sqlite database, die vanaf versie 2.2 gebruikt wordt, wordt `.db` achter de opgegeven naam geplakt.
  
### use-only-cache
 Locatie: Commandline  
 Commandline: `--use-only-cache, -U`  
 Values: Boolean  
 Vanaf [versie 3.0.0](https://github.com/tvgrabbers/tvgrabpyAPI)  
 
 Vanaf [versie 3.0.0](https://github.com/tvgrabbers/tvgrabpyAPI) kun je er voor kiezen om uitsluitend op basis van al bekende data in de database een xmltv output bestand te creëren. Dit werkt heel snel en zal zeker voor TVheadend gebruikers, aangezien daar de programma gegevens niet in een database gebufferd worden, interesant zijn.

### clean_cache
 Locatie: Commandline  
 Commandline: `--clean_cache`  
 Waarden: Boolean  
 Default: True  

Verwijder verouderde gegevens uit de cache. Dit gebeurt automatisch aan het begin van elke run en deze optie doet dus feitelijk niets. Is voor historische compatibiliteit gehandhaafd.
  
### clear_cache
 Locatie: Commandline  
 Commandline: `--clear_cache`  
 Waarden: Boolean  
 Default: False  
 
 Verwijder alle gegevens uit de cache. Dit heeft het zelfde effect als het cache bestand verwijderen  
 Vanaf versie 2.0 is de cache een sqlite database. Hierin staan naast de cache ook andere gegevens, zoals voor de ttvdb lookup en kanaal gegevens. Het is dus beter om deze optie te gebruiken in plaats van het bestand te wissen

### clear_ttvdb
 Locatie: Commandline  
 Commandline: `--clear_ttvdb`  
 Waarden: Boolean  
 Vanaf versie 2.2.0  
 
 Wis alle in de database opgeslagen ttvdb gegevens.  
 Bij elke aanvraag wordt eerst in de database gekeken. Wanneer deze serie niet bekend is dan gebeurt er een lookup op de thetvdb.com site. Wordt de serie niet gevonden dan wordt er een leeg record met de huidige datum opgeslagen. Dit zodat deze niet steeds weer opnieuw opgevraagd wordt. Wanneer er een ID gevonden wordt, dan wordt alle episode informatie in de database opgeslagen. Wanneer een ID record meer dan 30 dagen oud is dan wordt alles weer opnieuw opgevraagd.

### add-ttvdb-title
 Locatie: Commandline  
 Commandline: `--add-ttvdb-title <serie titel> [<taalcode>]`  
 Waarden: string  
 Vanaf versie 2.2.0  
 
 Met de nieuwe thetvdb.com lookup kan het gebeuren dat een serie niet gevonden wordt terwijl deze wel op thetvdb aanwezig is. Een voorbeeld is 'Castle'.  Omdat er eerder al een serie 'Castle' is geweest staat deze op thetvdb als 'Castle (2009)'. De lookup werkt daarom met aliassen en deze is al aanwezig. Je kunt met deze optie handmatig een serie aan de database toevoegen. Wanneer er meerdere hits zijn kun je kiezen. Wanneer de titel spaties bevat dan moet je deze tussen aanhalingstekens plaatsen. Standaard worden via deze optie de Nederlandse, de Englse, de Duitse en de Franse episode titels toegevoegd. Optioneel kun je achter de titel een extra twee-letterige taalcode toevoegen. 

### cache_save_interval
 **Deprecated vanaf 2.2.0** is met de sqlite database niet meer van toepassing  
 Locatie: Commandline. Algemeen  
 Commandline: `--cache-save-interval ,-S <aantal>`  
 Waarden: een integer waarde  
 Default: 1000  
 Vanaf versie 2.1

 De details die opgehaald worden, worden in een cache bestand ~/.xmltv/program_cache bewaard. Voor elke detail fetch, wordt hier gekeken of de gegevens al bekend zijn . Aan het begin van elke run worden de gegevens van voor vandaag verwijderd. Tussendoor wordt de cache opgeslagen. Dit gebeurt op de achtergrond terwijl het ophalen van de gegevens gewoon door gaat, maar duurt wel even. Elke fetch duurt ongeveer een seconde. Dit om de bron niet te overbelasten. Een waarde van 1000 betekent dus ongeveer elke 500 seconden = ruim 8 minuten ( 500 van TVgids.nl en 500 van TVgids.tv). Wanneer je de samenvattingen (4) in het log aan hebt staan, wordt regelmatig de lengte van de wachtrij weergegeven.

 Om precies te zijn is dit iets ingewikkelder. Details kunnen van TVgids.nl en van TVgids.tv  gehaald worden. De gegevens van TVgids.nl zijn veel completer, maar zijn er maar voor vier dagen en voor minder kanalen. Wanneer er dus een TVgids.nl pagina bekend is, dan heeft dit altijd de voorkeur. Dus zelfs wanneer er al eerder van TVgids.tv een detail pagina is opgehaald en in de cache zit, dan wordt een TVgids.nl pagina toch opgehaald! Wanneer een TVgids.nl detail fetch faalt( meestal omdat hij niet bestaat, de ‘Internal Server Error’ fouten), dan wordt opnieuw in de cache gekeken en wordt eventueel alsnog een TVgids.tv pagina opgehaald.
 
### xmltvid_alias
 Locatie: Kanaal  
 Waarden: string  
 Default: None  
 Vanaf versie 2.2.8  

 Met deze optie kan je een xmltvID forceren. Wanneer je ook `compat` hieronder ingesteld hebt, dan wordt aan deze string nog '.TVgids.nl' toegevoegd. Wees voorzichtig dat je niet een al bestaand ID instelt. De twee kanalen kunnen dan door elkaar gaan lopen.  
 Deze optie wordt voornamelijk door `--configure` gebruikt, wanneer door omstandigheden een chanid verandert. In `sourcematching.json` staat een lijst van in de afgelopen 3 maanden veranderde chanids. Wanneer tijdens `--configure` een van deze chanids actief aangetroffen wordt, dan wordt het chanid aangepast en het alias op de oude waarde gezet. Uiteraard mits het alias niet al ingesteld is. In het log zul je hiervan een melding vinden. Het is dan aan jou om te kiezen om of dit alias te blijven gebruiken of om in MythTV, TVheadend of wat je ook gebruikt het xmltvID aan te passen en het alias te verwijderen.  
Waarschijnlijk kiezen we er vanaf versie 2.2.8 ook voor om aan de uitzonderingspositie van de chanids die met '0-' of '1-' beginnen een eind te maken, door het chanid zonder dat voorvoegsel als `xmltvid_alias` in te stellen. Het is dan wederom aan iedereen persoonlijk de keus om de aliassen te gebruiken of in je TV programma de xmltvID's aan te passen. `--configure` zal nooit een bestaand alias aanpassen.

### legacy_xmltvids
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--legacy_xmltvids ,-X`  
 Waarden: Boolean  
 Default: False (behalve bij een pre 2.2.8 configuratie. Bij de conversie wordt deze op True gezet)  
 Vanaf versie 2.2.8  

 Vanaf versie 2.2 werd, met het toenemend aantal bronnen, het sourceid voor het kanaalid gevoegd om het chanid en daarmee het xmltvid te krijgen. Dit chanid is het derde item in elke kanaal string.  
 Voor de toen al bestaande bronnen is toen een uitzondering gemaakt. NPO 1 heeft dus een chanid van `0-1` en een xmltvid van `1`. Aan deze uitzondering komt nu een eind, tenzij je deze waarde op `True` instelt. Wanneer een oudere configuratie wordt aangetroffen, dan wordt, om het moment van verandering aan jouw te laten, bij de conversie deze optie op True gezet. Er verandert dus niets. We raden wel aan om bij een nieuwe situatie, deze optie op False te laten staan en overal de chanids als xmltvid te gebruiken. 

### compat
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--compat ,-x`  
 Waarden: Boolean  
 Default: False

 Voeg in de xml output '.TVgids.nl'  toe aan het kanaal ID. Dit is hoe tv_grab_nl het deed en is voor compatibiliteit hiermee. Normaal (en voor nieuwe kanalen) kun je dit uit laten staan.
 
### logos
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--logos / --nologos, -n`  
 Waarden: Boolean  
 Default: True

 Voeg, voor zover bekend, de url naar een kanaal icoon toe aan de xml output. Zie eerder bij de beschrijving van de `[Channels]` sectie. [[Dit zijn de logo's|Logos]].
 
### use_utc
 Locatie: Commandline. Algemeen  
 Commandline: `--use_utc ,-u`  
 Waarden: Boolean  
 Default: False

 Gebruik utc tijd voor de programma tijden in de xml output. Normaal wordt er een tijdsverschil van +0100 of +0200(zomertijd) toegevoeg voor de CET(= Central European Time: Berlijn/Amsterdam) tijdzone.  
 Voor versie 3.0 is de commandline optie veranderd in `--utc`of `-u` en terwijl `use_utc` in de configuratie nog wel herkend wordt, wordt een waarde van `output_tz = UTC` aanbevolen.
 
### output_tz  
 Locatie: Algemeen  
 Waarden: Een valide tijzone string  
 Default:  `Europe/Amsterdam`  
 Vanaf [versie 3.0.0](https://github.com/tvgrabbers/tvgrabpyAPI)  
 
 De tijdzone om voor de output te gebruiken. Voor de Vlaamse/Nedrlandse grabber is dit `Europe/Amsterdam` of CET

### max_simultaneous_fetches
 Locatie: Algemeen  
 Waarden: Integer  
 Default: 5
 Vanaf versie 2.2.9  

 Met het toenemend aantal bronnen kan het gebeuren dat je internet verbinding overbelast raakt. Dit zie je door een toenemend aantal 'failures' zoals 'incomplete read failures'. Deze waarde stelt een maximum aan het aantal gelijktijdige pagina's dat opgehaald mag worden. Dit heeft weinig invloed op de totale loopduur van een run. Dit wordt voornamelijk bepaalt door het hoogste aantal pagina's dat door één bron wordt opgehaald en de verplichte wachttijd tussen elke fetch. Tenzij je veel failures ziet kun je deze waarde het beste ongewijzigd laten. Wanneer je een oudere internet verbinding met een beperkte bandbreedte hebt, kun je deze naar 3 of 2 zetten.
 
### global_timeout
 Locatie: Algemeen  
 Waarden: Integer  
 Default: 10
 Vanaf versie 2.2.9  

 Dit is het aantal seconden dat maximaal gewacht wordt bij elke fetch. Wanneer het langer dan deze tijd duurt, faalt hij. Deze waarde bestond al, maar is nu naar de configuratie gehaald. Normaal gesproken is er geen reden deze waarde te veranderen, maar mogelijk kan het verhogen er van het aantal fouten doen afnemen.

### fast
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--fast ,-f /--slow, -s`  
 Waarden: Boolean  
 Default: False  

 Haal wel of niet detail gegevens op van TVgids.nl of TVgids.tv. Dit zijn met name de beschrijving en 't genre, maar ook acteurs, regiseur e.d. Sommige van deze gegevens worden ook in de basisgegevens van TeVeblad.be en RTL.nl aangeleverd.
 
### offset
 Locatie: Commandline. Algemeen  
 Commandline: `--offset ,-o <0-14>`  
 Waarden: (integer) 0-14  
 Default: 0  
 Vanaf versie 2.0  

 De dag om te beginnen met het ophalen van gegevens. 0 is vandaag, 1 is morgen, enz.
 
### days
 Locatie: Commandline. Algemeen  
 Commandline: `--days ,-g <0-14>`  
 Waarden:  (integer) 0-14  
 Default: 14  

 Het aantal dagen om op te halen. Dit begint te tellen bij de offset. Offset=1, days=1 betekent dus alleen van morgen. De eerste 4 dagen komen van TVgids.nl, de rest van TVgids.tv. Uiteraard mits het kanaal daar bekend is. Wanneer het alleen op TVgids.tv bekend is worden daar alle dagen opgehaald. Zie ook de [[append_TVgidstv|Over_de_configuratie#append_TVgidstv]] optie bij de kanaal instellingen.

### slowdays
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--slowdays , -G <0-14>`  
 Waarden:  (integer) 0-14   
 Default: None

 Het aantal dagen waarvan detailgegevens opgehaald worden. Dit kan nooit groter zijn dan days. Als het onbepaald is (None), wordt dit gelijk gesteld aan days. Behalve natuurlijk in fast mode. Dan wordt deze instelling genegeerd. Wanneer je deze op iets anders dan None of de waarde van days insteld, dan wordt automatisch naar slow mode overgeschakeld.
 
### rtldays
 **Deprecated vanaf 2.2.0** Gebruik gewoon days
 Locatie: Commandline. Algemeen  
 Commandline: `--rtldays , -r <0-14>`  
 Waarden: (integer) 0-14  
 Default: 14  
 Vanaf versie 2.0  

 Het aantal dagen dat van RTL.nl wordt opgehaald. Dit kan nooit groter zijn dan days. Feitelijk staan op RTL.nl van veel verder(maanden) in de toekomst gegevens. Ik heb dit echter zelf op dit maximum (gelijk aan TVgids.tv) gesteld.
 
### tevedays
 **Deprecated vanaf 2.2.0** Gebruik gewoon days
 Locatie: Commandline. Algemeen  
 Commandline: `--tevedays , -b <0-8>`  
 Waarden: (integer) 0-8  
 Default: 8  
 Vanaf versie 2.0  

 Het aantal dagen dat van TeVeblad.be wordt opgehaald. Dit kan nooit groter zijn dan days.
 
### use_npo
 **Deprecated vanaf 2.2.0** gebruik [[disable_source 4|Over_de_configuratie#disable_source]]  
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--nouse-NPO , -N`  
 Waarden: Boolean  
 Default: True  
 Vanaf versie 2.1.7  

Schakel npo.nl voor superieure start/eindtijden voor de Nederlandse publieke NPO en regionale kanalen voor drie dagen uit of aan. Dit kan globaal of per kanaal.  
Deze superieure tijden houden ook correcte eindtijden in, waarbij de programma-info/reclame breaks apart geprogrammeerd zijn! 

### disable_source
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--disable-source <ID>`  
 Waarden: Integer  
 Default: None  
 Vanaf versie 2.2.0  
 
 Deze optie kan meerdere malen meegegeven worden en op alle drie de niveaus. Steeds om een bron uit te schakelen. Voor alles kanalen of voor één kanaal. Met [[--show-sources|Over_de_configuratie#show-sources]] krijg je een lijst van de sources.

### disable_detail_source
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--disable-detail-source <ID>`  
 Waarden: Integer  
 Default: None  
 Vanaf versie 2.2.0  

Deze optie kan meerdere malen meegegeven worden en op alle drie de niveaus. Steeds om een detail bron uit te schakelen. Voor alles kanalen of voor één kanaal. Met [[--show-detail-sources|Over_de_configuratie#show-detail-sources]] krijg je een lijst van de sources.

### prime_source
 Locatie: Kanaal  
 Waarden: (integer) -1-8  
 Default: Als source 2 of 4 beschikbaar is dan deze, voor de kanalen in groep 2 en 8 (Vlaams): 6. Voor de rest het eerste niet blanko ID in de volgorde:0, 7, 1, 5, 6, 8. Met ingang van versie 2.2.6 is de default voor de Nederlandse regionale kanalen van 4 naar 5 overgeheveld. Ook staan er een paar uitzonderingen in sourcematching.json.
 Vanaf versie 2.1  

  Dit is de bron, die de start en eind tijden levert en primair de titel. Dus standaard voor RTL kanalen RTL.nl, voor Vlaamse kanalen Humo.be en voor de rest de eerst beschikbare. Een waarde van -1 betekent gebruik de default.  
Met de komst van de nieuwe bron `NPO.nl` vanaf versie 2.1.7, worden voor die kanalen altijd de begin en eindtijden van NPO.nl gebruikt. Deze zijn ver superieur. Deze kanalen zijn:

    * NPO 1
    * NPO 2
    * NPO 3

    * NPO Nieuws
    * NPO Cultura
    * NPO 101
    * NPO Politiek
    * NPO Best
    * NPO Doc
    * NPO Zapp Xtra
    * NPO Humor TV

    * Omrop Fryslan
    * RTV Noord
    * RTV Drenthe
    * RTV Oost
    * Omroep Gelderland
    * Omroep Flevoland
    * Omroep Brabant
    * Regio TV Utrecht
    * RTV NH
    * Omroep West
    * RTV Rijnmond
    * L1 TV
    * Omroep Zeeland

En de Radio kanalen:

    * Radio 1
    * Radio 2
    * 3FM
    * Radio 4
    * Radio 5
    * Radio 6
    * FunX

Om een andere `prime_source` in te stellen zet je voor deze kanalen eerst [[use_npo|Over_de_configuratie#use_npo]] = False. **m. i. v. versie 2.2 niet meer van toepassing**
  
### append_tvgidstv  
 Locatie: Kanaal  
 Waarden: Boolean  
 Default: True  
 Vanaf versie 2.1  
 
  Wanneer een kanaal zowel op TVgids.nl en op TVgids.tv beschikbaar is, dan worden voor de eerste vier dagen geen gegevens van TVgids.tv gehaald. Feitelijk kijkt de TVgids.tv thread voor elke fetch of die dag al op TVgids.nl beschikbaar is. Voor het eerste kanaal is er dus enige overlap. Voor met name Veronica wil je dit niet. Veronica deelt een kanaal met Disney XD. Op TVgids.nl worden hierover geen details gegeven. Op TVgids.tv wel!
  
### prefered_description
 Locatie: Kanaal  
 Waarden: (integer) -1-8  
 Default: De langste beschrijving die is aangetroffen  
 Vanaf versie 2.1.5  
 
Sorry voor de spelfout, maar die zag ik pas na de commit.  
Standaard wordt de langst gevonden beschrijving gebruikt. Doorgaans betekent dit de beschrijving op TVgids.nl. Wanneer je voor een kanaal de voorkeur geeft aan een bepaalde bron, dan stel je dat hiermee in. Wanneer deze niet leeg is, dan wordt deze gebruikt. Anders wordt de langst beschikbare gebruikt.  
Met de nieuwe vpro.nl bron kan ik iedereen aanraden deze in te stellen voor de daar beschikbare tv zenders. De radio zenders hebben doorgaans geen beschrijving. Voeg daartoe [`prefered_description = 7`](https://github.com/tvgrabbers/tvgrabnlpy/wiki/Over_de_configuratie#prefered_description) aan de relevante zenders in je configuratie toe.  
De beschikbare tv zenders zijn:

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

### disable_ttvdb
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--disable-ttvdb`  
 Waarden: Boolean  
 Default: False  
 Vanaf versie 2.2.0  
 
 Aanvankelijk gebruikte de nieuwe thetvdb.com lookup om seizoen/episode nummers op te halen functionaliteit die met MythTV mee geïnstalleerd wordt. Deze is nu onafhankelijk aanwezig.  
Met deze optie kun je deze of algemeen of per kannaal uitzetten. Dit met name als je veel mislukte lookups krijgt. Voor de regionale kanalen (groep 6) en de radio kanalen (groep 11) staat deze optie altijd uit. Er wordt standaard in het Nederlands, het Engels en eventueel generiek gezocht en voor de kanalen in groep 4 en 5 ook in respectievelijk het Duits of het Frans. Wanneer deze optie algemeen uit staat, dan kun je hem NIET per kanaal activeren! Dus alleen de waarde True heeft zin en een lookup vindt uitsluitend plaats als de waarde zowel algemeen als voor het kanaal False is. Daarnaast moet het een serie zijn en moet er een subtitel zijn.  
 Zie ook [[--add-ttvdb-title|Over_de_configuratie#add-ttvdb-title]]

### mark_hd
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--mark-HD , -H`  
 Waarden: Boolean  
 Default: False  
 Vanaf versie 2.0  

 Op TVgids.nl en TeVeblad.be worden programma’s gemarkeerd, die ook in HD beschikbaar zijn. Wanneer je uitsluitend analoog opneemt/kijkt, dan is dit niet relevant. Deze optie bepaalt of het in de xml output wordt opgenomen.
 
### add_hd_id
 Locatie: Kanaal  
 Waarden: Boolean  
 Default: False  
 Vanaf versie 2.1.7  

 In plaats van de HD markering in de gewone output op te nemen, zoals in de vorige optie, wordt een tweede listing aangemaakt met `-hd` toegevoegd aan het xmltvid. Hierin worden dan de HD markeringen opgenomen. Bijvoorbeeld voor NPO-1 gebruik je dan `1` voor het SD kanaal en `1-hd` voor het HD kanaal. Dit kost geen extra tijd en het maakt het voor bijvoorbeeld MythTV eenvoudiger het juiste kanaal te selecteren. Wanneer deze voor een kanaal op `True` gezet wordt, dan wordt de vorige optie genegeerd.

### cattrans
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--cattrans / --nocattrans, -t`  
 Waarden: Boolean  
 Default: True

 Met deze optie kun je de laatste vertaalslag van de genres/subgenres uitzetten.

 TVgids.nl, TVgids.tv en TeVeblad.be geven een genre/categorie van het programma aan. TVgids.nl ook een subgenre/subcategorie. RTL.nl kent geen genres. De genres van TVgids.tv en TeVeblad.be worden intern naar een TVgids.nl genre/subgenre vertaald. Het MythTV webinterface kan op grond van genres de programma’s een kleur geven. Tot op zekere hoogte kent het ook de niet Engelse namen, maar de Engelse  lijst is completer. Bovendien is het aantal genres dat TVgids.nl en TeVeblad.be kennen beperkt. Alle series zijn bijvoorbeeld ‘Drama’ (TVgids.nl) of ‘serie’ (TeVeblad.be) en bij TVgids.nl wordt het type in het subgenre aangegeven. TVgids.tv daarentegen kent alleen eindeloos veel  subgenres en is erg chaotisch. En dan heb ik het nog niet over de typefouten. TVgids.tv genres behandel ik dan ook als sugenres, die ik aan een TVgids.nl genre probeer te koppelen.  Deze vertalingen gebeuren op grond van de lijsten in ‘tv_grab_nl_py.set’. Daarnaast probeert tv_gids_nl_py onbekende genres/subgenres op grond van sleutelwoorden te herkennen en voegt deze vervolgens toe aan de lijst. Ongewenste vertalingen kun je zelf in ‘tv_grab_nl_py.set’ aanpassen. Wanneer je niet met MythTV werkt, maar met een ander programma, dat andere genres kent, dan kun je dit ook veranderen.

### overlap_strategy
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--overlap_strategy , -a <average|stop|start|none>`  
 Waarden: average|stop|start|none  
 Default: avarage

### max_overlap
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--max_overlap, -m <minuten>`  
 Waarden: een integer waarde `<minuten>`  
 Default: 10

 Dit is alleen relevant voor de tijdgegevens van TVgids.nl. Bij de andere bronnen wordt geen eindtijd gegeven. Deze berekent tv_grab_nl_py zelf. (bij TVgids.tv staat de eindtijd wel op de detail pagina, maar die wordt genegeerd) De eind tijd van het laatste programma wordt op 6:00 uur (TVgids.tv) of 7:00 uur (RTL.nl/TeVeblad.be) gezet of op 23:59 wanneer het na die tijd begint.

 Soms sluit de begintijd van een programma niet aan op de eindtijd van het vorige programma. Ze kunnen overlappen of er kan een gat zitten. Dit kan betekenen dat er tijdelijk geen uitzending is. Of dat ze een van tweeën hebben aangepast en de ander niet. Deze twee opties samen bepalen wat te doen.
  * avarage: neem het gemiddelde
  * stop: neem de eindtijd en pas de begintijd aan
  * start: neem de begintijd en pas de eindtijd aan
  * none (of een ongeldige waarde): doe niets. Wanneer het verschil groter is dan 'max_overlap' wordt ook niets gedaan.
  
### desc_length
 Locatie: Commandline. Algemeen, Kanaal  
 Commandline: `--desc-length , -l <karakters>`  
 Waarden: een integer waarde `<letters>`  
 Default: 475

 Dit is de maximum lengte die de beschrijving (inclusief spaties en het aan het begin toegevoegde subgenre) mag hebben. Wanneer het langere is, dan wordt het op een spatie afgekapt en wordt er een ellips (…) toegevoegd. Ik heb dit zelf op 1000 staan. Wanneer je hem op 0 zet, dan wordt naar fast mode overgeschakeld.

### kijkwijzerstijl
 Locatie: Algemeen  
 Waarden: long|short|single|none  
 Default: short  
 Vanaf versie 2.2.0  
 
 Je kunt nu in je configuratie aangeven of en hoe je de kijkwijzer info wilt opnemenen. Ik heb gemerkt dat in MythTV alleen het eerste item wordt ingelezen en dan maar maximaal 16 karakters en geen icoon.  
 Hiervoor is de nieuwe optie `single`. Deze geeft na de leeftijds aanduiding (AL, 6+, 9+, 12+ of 16+) de van toepassing zijnde letters (GASTHD) voor geweld, angst, seks, grof taalgebruik, druks en/of alcoholmisbruik en discriminatie.  
 `short` is hoe het in 2.1 wordt weergegeven met een korte tekst en het icoon per item. 
 `long` gebruikt een iets meer beschrijvende tekst
`none` laat de gehele aanduidingen weg.  
In [versie 3.0.0](https://github.com/tvgrabbers/tvgrabpyAPI) is dit veranderd in `ratingstyle` maar de oude waarde wordt ook herkent.

### use_split_episodes
 Locatie: Algemeen, Kanaal  
 Waarden: Boolean  
 Default: True  
 Vanaf versie 2.2.0  
 
 Episodes kunnen uit twee delen bestaan. Wanneer die achter elkaar uitgezonden worden, kunnen die bij de verschillende bronnen als één of als twee programma's weergegeven worden. Dit laatste met name bij TeVeblad.be. Standaard worden in de output de twee afzonderlijke episodes weergegeven. Wanneer deze optie op False staat worden ze als één programma weergegeven.

## tv_grab_nl_py.set

Dit bestand bevat allerlei vertaal tabellen. Enerzijds om de verschillende bronnen in overeenstemming te brengen en anderzijds naar de Engelse namen die in MythTV gebruikt worden. Wanneer je tv_grab_nl_py tezamen met een ander programma gebruikt, dan kun je dat hier ook aanpassen. Wanneer je structurele verschillen tegenkomt voor deze andere programma's, dan kun je ons ook een aangepast bestand met toelichting geven. We voegen dat dan bij als alternatief.
Bij elke grab wordt dit bestand ingelezen en aan het eind weer met mogelijke wijzigingen weggeschreven.

### De `[role translation]` sectie
Dit zijn de vertalingen van de door met name TVgids.nl gebruikte roltitels. Links de door de websites gebruikte namen en rechts de in de output gebruikte namen. Deze tabel wordt niet automatisch aangevuld met nieuwe roltitels. Wanneer ik ze tegenkom, dan voeg ik ze toe aan de default. Hier onder de standaardwaarden.
```
acteurs = actor
commentaar = commentator
componist = composer
presentatie = presenter
regie = director
regisseur = director
scenario = writer
scenario schrijver = writer
```

### De `[no title split list]` sectie
Toen we nog alleen TVgids.nl als bron hadden, hadden we geen subtitels/episodetitels. Deze werden nog al eens door een dubbele punt gescheiden achter de titel gevoegd. Wanneer het geen film is en er geen subtitel bekend is, wordt daarom gekeken of de titel misschien op deze dubbele punt gesplitst kan worden.  
Dit gebeurt ook vaak bij spin-off series, waar het een onderdeel van de titel is en die wil je dus niet gesplitst hebben. Een aantal bekende zijn:
```
csi: miami
csi: new york
law & order: special victims unit
ncis: los angeles
ncis: new orleans
```
Je kunt deze lijst zelf aanvullen.

### De `[remove group name list]` sectie
Sommige zenders/omroepen hebben thema uitzendingen. De titel van deze uitzendingen bestaat dan uit deze thematitel een dubbele punt en de echte naam. Een voorbeeld is `KRO detectives`, maar je hebt ook regelmatig thema reeksen van speelfilms, zoals bijvoorbeeld onlangs `Première`. Een voordeel is dat je voor opnameregels de thematitel kunt kiezen, mits de titel door titel split gesplitst is. De echte titel is dan de subtitel. Een nadeel is dat er geen automatische herkenning mogelijk is voor metadata. Ook wordt de titel niet gesplitst als er nu via TeVeblad.be of RTL.nl wel een subtitel is. En als derde voegen niet alle bronnen die thematitel in, waardoor het samenvoegen van de verschillende bronnen lastig is. (al proberen we hier wel naar te kijken). Dit is een lijst van thematitels, die standaard van elke titel verwijderd worden. Je kunt deze zelf bewerken/aanvullen.

### De `[rename title list]` sectie
Het gebeurt nogal eens dat er meerdere serietitels circuleren of dat een zender/omroep/bron z'n eigen interpretatie van een titel gebruikt. Dit maakt het samenvoegen van de bronnen lastig, maar ook het opstellen van opname regels. Een aantal voorbeelden. De rechter titel is de titel die in de output gebruikt wordt in de opmaak zoals jij aangeeft. De linker titel wordt automatisch naar kleine letters omgezet. Je kunt naar behoefte bewerken/aanvullen.
```
inspector banks = DCI Banks
navy ncis = NCIS
commissaris witse = Witse
flikken gent = Flikken
cagney & lacey = Cagney and Lacey
george gently = Inspector George Gently
vpro tegenlicht = Tegenlicht
```

### De `[TeVeblad.be genres]` sectie
**Deze sectie is met het vervallen van de bron verdwenen.**
TeVeblad.be heeft vergelijkbaar aan TVgids.nl een vaste groep genres, die goed overlapt, maar deels iets andere namen gebruikt. Dit is de vertaal lijst van deze genres, waarbij eventueel een TVgids.nl subgenre achter de dubbele punt bijgevoegd kan worden.
```
amusement = amusement: 
andere = overige: 
documentaire = informatief: documentaire
film = film: 
kinderen = jeugd: 
kunst & cultuur = kunst en cultuur: 
magazine = magazine: 
muziek = muziek: 
nieuws = nieuws/actualiteiten: 
reality = informatief: realityprogramma
serie = serie/soap: 
sport = sport: 
```

### De `[npo.nl genres]` sectie
### De `[horizon.tv genres]` sectie
### De `[humo.be genres]` sectie
De vertaal tabellen voor de genres van de respectievelijke bronnen. De eerste twee kennen dubbele genres, humo.be alleen een enkele.  
De Horizon.tv genre codes, deze is (nog) niet compleet!:
```
 13946303 => Speelfilm
 13946304 => Thriller
 13946306 => Avontuur
 13946307 => Sci-fi
 13946308 => Komedie
 13946310 => Romantiek
 13946311 => Drama
 13946312 => Actie
 13946314 => Western
 13946315 => Historisch
 13946316 => Horror
 13946318 => Musical
 13946319 => Nieuws
 13946321 => Weer
 13946322 => Actualiteiten
 13946323 => Documentaire
 13946324 => Discussie
 13946336 => Show
 13946338 => Variété
 13946340 => Talkshow
 13946352 => Sport
 13946353 => Evenementen
 13946355 => Voetbal
 13946356 => Tennis/squash
 13946357 => Teamsporten
 13946359 => Atletiek
 13946360 => Motorsport
 13946361 => Watersport
 13946362 => Wintersport
 13946363 => Paardensport
 13946364 => Gevechtssport
 13946369 => Kids/jeugd
 13946370 => Kids 0 - 6
 13946371 => Jeugd 6 - 14
 13946372 => Jeugd 10 - 16
 13946386 => Muziek
 13946388 => Rock/pop
 13946389 => Klassiek
 13946390 => Volksmuziek
 13946391 => Jazz
 13946392 => Musical/opera
 13946393 => Ballet
 13946404 => Kunst/cultuur
 13946406 => Beeldende kunst
 13946407 => Religie
 13946410 => Film/cinema
 13946415 => Mode
 13946420 => Maatschappelijk
 13946423 => Economie
 13946424 => Beroemdheden
 13946438 => Educatie
 13946439 => Natuur
 13946440 => Technologie
 13946441 => Geneeskunde
 13946443 => Sociologie
 13946444 => Educatie divers
 13946455 => Vrije tijd
 13946456 => Reizen
 13946457 => Klussen
 13946458 => Auto en motor
 13946459 => Gezondheid
 13946460 => Koken
 13946461 => Shoppen
 13946462 => Tuinieren
 13946471 => Lifestyle
 13946472 => Special
 13946488 => Shorts
 13948023 => Tv drama
 13948024 => Thriller
 13948025 => Actie
 13948026 => Sci-fi/horror
 13948027 => Komedie
 13948028 => Melodrama
 13948031 => Historisch
 13948032 => Waar gebeurd
 13948033 => Detective
 179979844153 => Erotiek
```

### De `[TVgids.tv genres]` sectie
De TVgids.tv genres zijn veel chaotischer en lijken, gezien de regelmatig voorkomende typefouten, ad-hoc gebruikt te worden. Ook lijkt de editor van Discovery Channel bedacht te hebben, dat dit veld zeer geschikt is voor een subtitel of korte beschrijving. Sinds kort lijkt de TLC editor dit ook op te pakken. We behandelen deze dus als subgenres.  
We proberen deze subgenres op sleutelwoorden te matchen aan de TVgids.nl genres, waarbij we dit als subgenre behouden. Ook is er een korte lijst in het programma van matches. Dit zijn vooral veel sporten. Wanneer er geen match gevonden wordt, dan wordt het genre op `Overige` gezet. Alle nieuwe matches worden aan deze lijst toegevoegd en kun je eventueel bewerken. Regelmatig update ik deze lijst. Op dit moment is dit die startlijst:
```
euromillions = Amusement
erotisch magazine = Amusement
reality-reeks = Amusement
keno = Amusement
loterij = Amusement
spektakel = Amusement
informatief programma = Informatief
reportage = Informatief
biografie = Informatief
schooltelevisie = Informatief
peuterprogramma = Jeugd
kleuterprogramma = Jeugd
tekenfilm = Jeugd
animatiereeks = Jeugd
theatershow = Kunst en Cultuur
concert = Muziek
musical = Muziek
weerbericht = Nieuws/Actualiteiten
verkeersinfo = Nieuws/Actualiteiten
actualiteitenmagazine = Nieuws/Actualiteiten
actuele reportage = Nieuws/Actualiteiten
praatprogramma over de actualiteit = Nieuws/Actualiteiten
voetbal = Sport
darts = Sport
golf = Sport
wielrennen op de weg = Sport
baanwielrennen = Sport
tennis = Sport
veldrijden = Sport
volleybal = Sport
motorcross = Sport
religieuze uitzending = Religieus
docusoap = Informatief
sitcom = Serie/Soap
```

### De `[genre conversion table]` sectie
Dit is de vertaal tabel, die gebruikt wordt door de [[cattrans|Over_de_configuratie#cattrans]] optie. Wanneer deze uit staat, dan wordt deze tabel niet gebruikt.  
Van de verschillende bronnen levert TVgids.nl de meest uitgebreide genre informatie. RTL.nl levert geen en TeVeblad.be en TVgids.tv worden hier naartoe vertaald. Enerzijds is dit een beperkte lijst van hoofdgenres vrijwel gelijk aan TeVeblad.be en anderzijds een uitgebreide lijst van subgenres, die aanzienlijk minder chaotisch is dan van TVgids.tv. Deze hoofdgenres zijn:
```
amusement  
film  
serie/soap  
informatief  
sport  
jeugd  
kunst en cultuur of kunst/cultuur 
magazine  
muziek  
nieuws/actualiteiten  
natuur
wetenschap
religieus
documentaire
overige  
```
en volgens hun site, maar ik ben ze nog niet of amper als hoofdgenre tegengekomen. Wel als subgenre:
```
comedy
misdaad
theater
erotiek
animatie
```
De XMLTV standaard kent alleen een genre en geen subgenre. Deze tabel vertaald genre/subgenre naar een enkel genre. Standaard zijn dat de genres die in MythTV herkend worden, maar je kunt dit veranderen naar elke set die je wilt. Aan het begin van de tabel staan alle hoofdgenres met het standaard genre dat voor de output gebruikt wordt. Daaronder staan alle combinaties. Wanneer er achter het '=' teken niets staat dan wordt de standaard van het hoofdgenre gebruikt. Nieuwe combinaties worden aan de lijst toegevoegd. Wanneer je een bepaalde combinatie anders wilt vertalen, dan vul je deze vertaling achter het '=' teken in. Onbekende (nieuwe) hoofdgenres worden naar 'Unknown' vertaald. (de eerste regel `: = Unknown`). Je kunt zo af en toe controleren of er nieuwe combinaties zijn, die je anders wilt vertalen dan naar de vertaling van het hoofdgenre.  
Tot slot wordt het subgenre altijd aan het begin van de beschrijving ingevoegd.
