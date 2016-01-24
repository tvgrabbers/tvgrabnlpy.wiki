[[Home|Home]]  
[[Over de Installatie|Installatie]]  
[[Over de configuratie|Over_de_configuratie]]  
[[Een voorbeeld van een flexibel script|Voorbeeld_flexibel_script]]  
[[Een aantal handige Links|Links]]  
[[Vaker gestelde vragen en antwoorden|FAQ]]  
[[Versie 2|Versie_2]]  
[[De beschikbare Logos|Logos]]  
[Problemen en foutmeldingen](https://github.com/tvgrabbers/tvgrabnlpy/issues)  
[Vragen en opmerkingen](https://groups.google.com/forum/#!forum/tvgrabnlpy)  
[Latest stable 2.1](https://github.com/tvgrabbers/tvgrabnlpy/releases/latest)  

#Installatie Versie 2

##Algemeen

  * Download de laatste versie en hernoem deze zo nodig naar: `tv_grab_nl_py`
  * Maak een backup van je bestaande grabber: `mv /usr/bin/tv_grab_nl /usr/bin/tv_grab_nl.backup`
  * Maak een symlink naar de nieuwe grabber: `ln -s /waar/ik/de/grabber/neerzet/tv_grab_nl_py /usr/bin/tv_grab_nl`
  * Maak de grabber executable: `chmod ugo+x /waar/ik/de/grabber/neerzet/tv_grab_nl_py`
  * Vanaf versie 2.1.6 bevindt zich een extra bestand in het pakket: teveblad_channels.html.  
    Dit bevat informatie over de beschikbare kanalen op teveblad.be en moet je in je homedirectory plaatsen. Het wordt dan automatisch naar de .xmltv directory gekopieerd. Met het herstel van de oude teveblad.be pagina's is dit bestand niet langer noodzakelijk.

##Configuratie

  * Haal de lijst met tv kanalen op: `tv_grab_nl_py --configure of: tv_grab_nl --configure` al naar gelang hoe een en ander gesymlinked is. Doe dit als dezelfde user die ook gebruikt gaat worden bij het ophalen van de programmagegevens! Voor MythTV is dit doorgaans 'mythtv' en voor TVheadend 'tvheadend'. Wanneer je als root bent ingelogd, kun je eenvoudig van gebruiker veranderen met het `su` commando: `su mythtv` of `su tvheadend`.
  * De lijst wordt standaard neergezet in: `${HOME}/.xmltv/tv_grab_nl_py.conf`, als die directory niet bestaat dan wordt deze automatisch aangemaakt. Alternatief is de `--config-file` optie.
  * OMDAT EEN COMPLETE FETCH MEER DAN EEN DAG DUURT, STAAN VANAF VERSIE 2.1 BIJ EEN VERSE CONFIGURATIE ALLE KANALEN DISABLED! Je moet dus alvorens iets binnen te kunnen halen, bij de gewenste kanalen '# ' ervoor weghalen!
  * <voor versie 2 en later> Wanneer je altijd andere dan de standaard opties wilt gebruiken, kun je dat in het configuratie bestand aanpassen.  `tv_grab_nl_py --save-options` plaatst deze daar. Door tegelijkertijd andere opties mee te geven, pas je deze in het configuratie bestand aan. Je kunt dit altijd opnieuw doen of het configuratie bestand met de hand bewerken. Hiernaast zie je een lijst van alle beschikbare opties.
  * Vanaf versie 2.1 kun je ook per kanaal de configuratie aanpassen. Zie het configuratie bestand of [[over de configuratie|Over_de_configuratie]] voor een toelichting. Dit is geheel vernieuwd.
  * Indien je een oud configuratie bestand hebt, wordt dat de eerste keer automatisch bijgewerkt, inclusief de met een # uitgeschakelde of ontbrekende kanalen. Deze worden uitgeschakeld in de configuratie geplaatst.
    In de toekomst komt er mogelijk een gebruikersvriendelijkere methode.
  * Edit de gedownloade lijst, haal voor de regels met kanalen die je wilt ophalen het '#' weg
  * ALLE KANALEN (176) VOLEDIG VOOR EEN DAG BINNENHALEN KOSTE MIJ CA. 2 UUR EN 20 MINUTEN! Kanalen die je niet belangrijk vindt, maar waarvan je wel de programmering wilt hebben, kun je individueel in FAST mode zetten. Je krijgt dan merendeels geen beschrijvingen en genre info, maar het gaat veel sneller.

##Opties

  * Zie `tv_grab_nl_py --help`.
    Je kunt deze opties ook in het configuratie bestand instellen en verschillende configuraties maken. Met `--config-file <mijn_configuratie>` selecteer je welke configuratie je wilt gebruiken. Je kunt dan bijvoorbeeld een keer per nacht voor alle zenders een uitgebreide scan doen en aan het eind van de middag met een aangepaste configuratie in fast mode alleen voor die dag en voor de belangrijkste zenders. Voeg voordat je de configuratie gaat bewerken de beschikbare opties toe met: `tv_grab_nl_py --save-options --config-file <bestand>` (versie 2.0. Vanaf versie 2.1 staan deze er al)
  * Als je voorheen tv_grab_nl gebruikte, geef dan de --[[compat|Over_de_configuratie#compat]] optie mee of zet compat = True in het configuratie bestand, dan worden de correcte xmltvid's gegenereerd.
  * Standaard worden logo's automatisch toegevoegd aan de xmldata. De optie is --[[logos|Over_de_configuratie#logos]]. Uitzetten kan natuurlijk ook met  `--nologos`. Let op: mythfilldatabase trekt de logo's binnen en zet ze neer in `${HOME}/.mythtv/channels` (dus, de homedirectory van de user die mythfilldatabase draait). Oude logo's worden niet overschreven, dus als je al je logo's nieuw wilt hebben maak dan deze directory even leeg. Met dank aan Michel van der Laan zijn er de volgende [[Logo's|logos]]
  * De grabber kan HD programma's markeren (wanneer tvgids dat aangeeft). Wanneer je alleen analoog opneemt, wil je dat waarschijnlijk niet. Je kunt dit activeren met --[[mark-HD|Over_de_configuratie#mark_HD]]. Standaard staat dit uit.
  * Wil je de nederlandse categorie/genre termen gebruiken of wil je deze vertalen naar de door MythTV gebruikte engelse termen? Je stelt dit in met --[[cattrans|Over_de_configuratie#cattrans]] of `--nocattrans`.
  * De tabel, die gebruikt wordt voor deze vertaling kun je vinden in `${HOME}/.xmltv/tv_grab_nl_py.set`, evenals een aantal andere tabellen, die gebruikt worden. De eerste keer worden deze tabellen met standaard waarden gevuld en nieuw gevonden waarde worden automatisch toegevoegd. Kijk hier rustig eens en pas wat je niet bevalt aan. Misschien wil je zelfs naar je eigen waarden vertalen? Pas dan de vertaal tabel in [[tv_grab_nl_py.set|Over_de_configuratie#tv_grab_nl_pyset]] aan naar je voorkeuren.
  * Hoeveel Omschrijving wil je meenemen? Dit stel je in met --[[desc-length|Over_de_configuratie#desc_length]] `<aantal letters>`. Standaard staat dit op 475.
  * Wat wil je doen, wanneer twee programma's in tijd niet netjes op elkaar aansluiten? Dit regel je met --[[overlap_strategy|Over_de_configuratie#overlap_strategy]] `<strategy>` en --[[max_overlap|Over_de_configuratie#max_overlap]] `<min>`
  * Hoeveel dagen wil je ophalen? Dit regel je met --[[offset|Over_de_configuratie#offset]] `<dagen>`, --[[days|Over_de_configuratie#days]] `<dagen>`, --[[slowdays|Over_de_configuratie#slowdays]] `<dagen>`, --[[rtldays|Over_de_configuratie#rtldays]] `<dagen>` en --[[tevedays|Over_de_configuratie#tevedays]] '<dagen>`.
    * offset    is wanneer te beginnen 0 is vandaag en is de standaard.
    * days      zijn het aantal dagen vanaf offset. Tezamen kan dit maximaal 14 zijn, maar voor bijvoorbeeld BBC is vaak maar voor 7 dagen te vinden. ( dus --offset 0 --days 14 of --offset 13 --days 1). De eerste vier dagen worden van tvgids.nl gehaald, de overige van tvgids.tv.
    * slowdays  Het aantal dagen waarvoor detail gegevens van tvgids.nl/tvgids.tv opgehaald moeten worden. Dit kost veel tijd.  Ook dit telt vanaf offset.
    * rtldays   Aanvullend wordt er voor de rtl zenders informatie van rtl.nl opgehaald. Dit levert seizoen/episode informatie en betere start tijden op. Dit gebeurt in een keer en kost dus bijna geen tijd. Maximaal 14 dagen inclusief de offset.
    * tevedays  Voor een aantal zenders wordt aanvullende informatie van de belgische zuster-site teveblad.be gehaald. Dit levert o.a. seizoen/episode informatie op. Maximaal 8 dagen inclusief de offset.

##Configuratie-opties

  * Optioneel kun je cron gebruiken om dagelijks de informatie te verversen:
    * Save het volgende stukje in ~/bin/mythfilldatabasecron
    ```
    #!/bin/bash
    export QTDIR=/usr/lib/qt3
    /usr/local/bin/mythfilldatabase
    ```
    * Edit de crontab: crontab -e en voeg een regel toe met:
    ```
    24 05 * * * /home/paul/bin/mythfilldatabasecron
    ```

  * Alternatief kun je het volgende script gebruiken. Als je dan quiet uitzet (--verbose, of quiet = False in het configuratiebestand)  en je cron hebt ingesteld om resultaat te mailen, krijg je het verslag per mail. Ook kun je zo verschillende configuraties gebruiken.
```
#!/bin/bash
conffile=${1:-"$HOME/.xmltv/tv_grab_py.conf"}
xmlfile="/tmp/tvgrabnl-xmlout.xml"

if [ ! -f $conffile ]; then
    echo "Ik kan het configuratie bestand: $conffile niet vinden"
    exit
fi

/usr/local/bin/tv_grab_nl.py --config-file $conffile --output $xmlfile

errorcode=$?
if [ $errorcode -ne 0 ]; then
    echo "tv_grab_nl.py is met errorcode $errorcode afgesloten"
    echo "Controleer je logbestand ${conffile}.log"
    exit
fi

/usr/local/bin/mythfilldatabase --syslog local5 --file --xmlfile $xmlfile --sourceid 1

```

Pas het configuratie bestand en het sourceid aan naar je eigen waarden.
