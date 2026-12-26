# Voorstel: app rustiger voor de wifi (op basis van 10.114)

Niet uitgebracht: nog toepassen op de broncode, testen, ondertekenen en publiceren.
Toepassen vanuit de broncodemap: `patch -p1 < wifi-rustig.patch`

- apparaten.js: hele netwerk aflopen bij het opstarten, elke 12 uur, als een speaker kwijt is (max. 3x, om het half uur) of bij Zoeken; 8 adressen tegelijk i.p.v. 32. Speakers en tv elke 30 s als niemand de app open heeft, anders 10 s; bij openen meteen vers. Tv pas uit na 2 gemiste antwoorden.
- deco.js: elke 3 minuten (1 minuut als automatisch Afwezig aan staat); na 3 mislukkingen elke 10 minuten.
- energiemeter.js: zoeken naar een onvindbare P1-meter na 5, 10, 20, 40 en daarna elke 60 minuten; 8 adressen tegelijk.
- server.js: geeft door of de app ergens open staat.

Getest met een nagebouwde tv (apparaten.js) en een teststart van de server. Deco en P1 zijn alleen op syntaxis gecontroleerd, niet met echte apparaten.
