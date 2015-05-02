De WIKI is nu over maar je kunt nog steeds op de [oude Wiki](https://code.google.com/p/tvgrabnlpy/w/list) kijken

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

###Door een bug in de debugging code in versie 2.1
kan de grabber, bij een fout op een detail pagina van tvgids.nl, hangen. Dit kan resulteren in een zeer hoge processor belasting, totdat je de grabber killed `pkill python2`. Kijk bij dit commando wel uit dat je tegelijkertijd geen andere python2 code killed. Dit is gefixed in [versie 2.1.5]( https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/stable-2.1.5), deze is zojuist stabiel gezet.  
Op dit moment (1 mei) falen alle detail grabs op tvgids.nl. Dit komt door een herstyling van hun pagina's.  
Ook zijn er problemen met de teveblad.be pagina's.  
Hier wordt aangewerkt, maar met versie 2.1.5 zou hij niet moeten hangen.  
Een eerste ruwe versie [2.1.6-beta](https://github.com/tvgrabbers/tvgrabnlpy/releases/tag/beta-2.1.6-p20150502) is beschikbaar

###Bugfix voor verandering op tvgids.tv
Sinds 1 maart 2015 geeft tvgids.tv de huidige datum iets anders weer, waardoor de fetch faalt. De laatste stabiele versie 2.0.4 is aangepast.
De stabiele versie van 2.1 bevat de patch.

###Samenvatting

tv_grab_nl_py is een [XMLTV](http://xmltv.org)-compatibele grabber voor Nederlandse en Vlaamse televisie die [TVGids.nl](http://www.tvgids.nl), [TVGids.tv](http://www.tvgids.tv), [TeVeBlad.be](http://www.teveblad.be) en [RTL.nl](http://www.rtl.nl) als bron gebruikt.

Prettige eigenschappen zijn:
  * detailinformatie wordt gecached
  * categorie-informatie wordt geconverteerd zodat de kleurcodering werkt in de EPG van MythTV
  * instelbaar aantal dagen dat met detailinformatie wordt opgehaald
  * links naar [[zenderlogo's|Logos]] worden automatisch toegevoegd

Sinds versie 2:
  * meerdere bronnen
  * meer kanalen
  * meer [[configuratie mogelijkheden|Over_de_configuratie]]
  * tot 14 dagen programma informatie!
  * deels seizoen/episode informatie

###English Summary

tv_grab_nl_py is an [XMLTV](http://xmltv.org)-compatible grabber for Dutch and Flemish television that uses [TVGids.nl](http://www.tvgids.nl), [TVGids.tv](http://www.tvgids.tv), [TeVeBlad.be](http://www.teveblad.be) and [RTL.nl](http://www.rtl.nl) as a source.


