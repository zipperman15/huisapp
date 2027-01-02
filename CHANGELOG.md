# Huis-app — wat is er veranderd

## 10.179
- claudePlakVerwerk/claudePlakBlad: soorten label, warmte {maand,gj}, nachtblok {wat,van?}; knop ook in Deel met Claude.

## 10.178
- koelWaakhond(): elke 2 min; nooitUit-stekker uit -> aan + push; 4 uur < 2 W terwijl aan -> push (max 1x per 12 uur).

## 10.177
- gangAutoUit: 1 minuut (was 3), elke 20 s; net-aan bescherming 1 minuut.

## 10.176
- Lamppaneel: − en + (data-lpd, 10%) naast 20/50/100; kamerschuif: − en + (data-kdstap); volknop 44 px.

## 10.175
- leer.kandidaten: apparaten met waarheid.bron 'thermostaat' nooit via de meter.
- gangDagDrempel: zet niets meer, herstelt alleen opgeslagen tholddark.
- stand.badVandaag + Deel met Claude badkamervloerVandaag (min per uur, temp, doel, verwarmt, geschat).

## 10.174
- Fout: GESCHIEDENIS 10.171 had doen als string; Nog te doen itereerde per teken (108x undefined). Entry hersteld, tedoen accepteert alleen arrays met id, rekentest bewaakt de vorm.

## 10.173
- Merk en type: Plakken van Claude (HUISAPP-LABELS [json]); koppelt op naam, behoudt bestaande velden.

## 10.172
- stand.apparaatOpen {zonderMerk, zonderLabel}; Nog te doen: merktype en energielabel.
- Deel met Claude: apparatenMerk (naam, soort, merk, type, label, labelKwh, gemetenKwh; geen opm).

## 10.171
- /api/apparaatinfo (GET lijst, POST opslaan/verwijderen) in extra.apparaatInfo; apparaatLijst() vult vooraf in uit apparaten (tv-model via :8001, cast-model), roborock, batterijLijst, Hue productnamen, Smart Life, vaste items.
- 68-apparaatinfo.js: lijst per soort, invulformulier, nieuw apparaat.
- Vriezeradvies vergelijkt met labelKwh.
- Lijst toont gemeten kWh/jaar naast het label en waarschuwt bij 30%+ meer; Govee erbij.
- Fout: warmteBlad bestond twee keer (maandinvoer opende de weekmeter). Weekmeter heet nu warmteMeterBlad.

## 10.170
- Migratie combiOven: Oven en Magnetron -> Combi-oven.

## 10.169
- body.menuvol #paneel overflow-x:hidden (geen zijwaarts schuiven).
- Migratie kookplaatSamen: leer.hernoem('Kookplaat','Inductie kookplaat',true).

## 10.168
- gangDagDrempel(): elke 5 min; overdag (zon op+30 .. onder-30) tholddark=0 op de lichtsensors van gang-bewegingssensors, eigen waarde bewaard in inst.gangDrempel en 's avonds terug.
- Sluipstekker-advies: 'De app zet hem 's nachts al uit'.

## 10.167
- Nieuw-venster: knop 'Begrepen'.

## 10.166
- gangAutoUit: verse /sensors bij elke beslissing; lamp die < 3 min geleden aanging nooit uit; alleen als er een ganglamp aan is.

## 10.165
- gong: speakers in een kamer met een tv altijd overslaan (inst.gongTvKamer=true om terug te zetten).

## 10.164
- vuurwerk: 30 fps, dpr max 1,5, minder vonken, strokes per kleur gebundeld (soepel-test weer groen).

## 10.163
- 67-vuurwerk.js: canvas-vuurwerk boven de dakrand (pijlen, 5 soorten, zwaartekracht, fonkelen, rook), kleurflits, aftellen + nieuwjaarswens; drukte per tijd; oude SVG/span-vuurwerk uit.

## 10.162
- gangAutoUit: 3 minuten in plaats van 10.

## 10.161
- gangAutoUit(): elke minuut; hal/gang Hue-lampen uit na 10 min zonder beweging op gangsensors, tenzij binnen 3 uur via de app aangezet. inst.gangAutoUit=false zet het uit.

## 10.160
- smartlife thermo.verwarmt: zonder work_state/valve_state/heating(-state) -> aan && doel-temp >= 0,3; verwarmtGeschat.
- badVerleden: 28-31 dec uit badBlok, vanaf 1 jan gemeten; daarvoor niets.
- Deel met Claude: knoppen .knop.vol / .knop.

## 10.159
- duw(true) elke seconde: alleen p1-delta; volledige stand() elke 4 s, bij expliciete duw() of nieuwe luisteraar.
- leerGebeurtenis uit/klaar: logBoek('Energie'), ontdubbeld met leer-melding; wieWeek opgeschoond van apparaatnamen.

## 10.158
- kijkHueExtra: ZLLLightLevel (lux, dark, tholddark) per bewegingssensor via mac; mac niet naar de telefoon.
- stand.gangOverdag: hal/gang-lampen aan zonder app tussen zonsopgang+30 en ondergang-30.
- Deel met Claude: bewegingssensors + gangOverdagAan.

## 10.157
- stekVerleden(): elk uur per meterstekker perDag uit sluipLog stek (volle dagen) -> leer.zetWaarheid op sleutel stekker:tuya:<id>.
- zetWaarheid accepteert sleutel; apparatenlijst ontdubbelt op naam (waarheid, dan meeste metingen).
- Rekentest (22).

## 10.156
- leer.zetWaarheid(naam, perDag, {bron, w}): dagen overschrijven, oudere dagen weg, vreemde vermogens weg; kwhJaar/uur-per-dag uit volle waarheid-dagen.
- badVerleden(): elk uur uit sluipLog warm[BAD_ZONE].
- Rekentest (21).

## 10.155
- leer.houdBeurten(naam, filter): beurten weg + dag-app/min en gemiddelde opnieuw.
- Migratie badvloerOpruim: Badkamervloer-beurten van voor 10.152 buiten badBlok (+-15 min) weg.
- Rekentest erbij (20).

## 10.154
- nachtBlokken: app-wijzigingen binnen 10 min van t0 (lampWattVan / stekkerwatt) >= 60% -> automatisch antwoord; antwoord blijft bij samenvoegen.
- roborock Q7: kleine codes via FOUTEN; robotVast-tip per borstel.

## 10.153
- Meetpunten per stekker (extra.meetpunten, /api/meetpunt), voorNa in sluiprapport (7 dagen voor vs na uit sluipLog); migratie vriezerIjsvrij 31-12 11:00; knop in rapport.

## 10.152
- leer.kandidaten: namen met een app-gebonden apparaat (bron app) niet via patroonherkenning; test toegevoegd.

## 10.151
- CSS: body.energie namen licht + donkere pil voor tuin/voordeur; geen dag-filter in energie.

## 10.150
- leer.verwacht('tv:aan') bij tv aan/uit (elke 5 s gecontroleerd).

## 10.149
- Weer: morgenMax. Ontdooi-seintje 19:00 bij morgenMax <= 0, nov-mrt, max 1x/14 dagen, alleen met vriezer-stekker.

## 10.148
- tuya: altijdAan bij nooitUit, schakelbaar false; tegel toont slot + watt. Plek buiten/schuur/tuin -> kamer tuin (zonder eigen assign).

## 10.147
- Tekst stookgrens verduidelijkt.

## 10.146
- Warmtemeter: extra.warmteStanden, /api/warmte (GET/POST, weg), perioden met graaddagen (EP.gdDag), MJ/graaddag, vergelijking; blad 66-warmtemeter.js; Nog-te-doen na 7 dagen; routes6.

## 10.145
- apparaten.ververs: bekende _tv-adressen elke ronde proberen als ze niet in tvs staan; bedien speaker naar laatst gezien adres.
- sluip: reeks/rustW (30 min stabiel, tv uit, overdag) -> stand-by; sluipStand.rust; rapport gebruikt rust boven meet; grens gebruikt rust.
- Winterthema: ijspegels alleen bij vorst (<1 graad of __vorst), dun/ongelijk.

## 10.144
- robotVast(): bij staat 'loopt vast'/fout of 3 ritjes <10 min binnen 90 min: logboek, push (hoog), app-melding; max 1x per 2 uur.

## 10.143
- apparaten.stand: per speakernaam alleen het laatst geziene adres; bediening ook naar dat adres.

## 10.142
- zelfcheck: sl.stekkers is een aantal, lus over sluipIds(); tips daarna verschenen nooit.
- Migratie badvloerNaam: geleerde Magnetron 300-600 W -> Badkamervloer (samenvoegen) bij badThermo.
- foutlog: veld bij = ontstaansregel uit de stack.

## 10.141
- lichtLagen/lichtBronnen: radial gradient per lamp (plek uit plattegrond, hoogte per soort, eigen kleur/bri); avondBasis schaalt met totale helderheid.
- Bollamp matglas + voet; kat binnen uit; warmte-raster, tv-tegel; tikvlakken >= 44 pt (nuvaak, minikop, schakel, koof, tekstknop, greep, potlood).

## 10.140
- smartlife.zet: aan:false bij thermostaat zonder schakelaar = laagste setpoint (badkamervloer buiten schema).
- mzVorigLicht als var (TDZ bij vroege live-update).

## 10.139
- smartlife.zet omwikkeld: aan:false naar nooitUit-stekker geweigerd + logboek; tuyaSoort nooit lamp bij nooitUit.
- Kerstthema 6-26 dec, daarna alleen met online kerstboomrol; Kerst-moment tot 26 dec.

## 10.138
- rolVeilig: stekker met koel/vriez-naam verliest rol (kerstboom/ledstrip/sluip) en krijgt plek; kerstboomstap slaat offline en nooitUit over.
- foutlog.js (lege catches → meldFout, ook van de telefoon via /api/foutlog; e-mail/MAC/IP/sleutels weggepoetst), planner.js (setInterval centraal, geen overlap, hangen gemeld), reken.js + rekentests als publicatiepoort.
- Gong-cast: sessie i.p.v. ongedefinieerde app. Grotere tikvlakken (padlink, ocstip).

## 10.137
- Tado batteryState uit dagelijkse /zones in batterijLijst (grof: goed/bijna leeg; AA/AAA).

## 10.136
- isWeg()/wegGezien: overgeslagen weggehaalde meldingen niet meer van inst.weg gesnoeid. lampweg-meldingen alleen nog met inst.lampWegMelden.

## 10.135
- overstapBasis: gemDag met SEIZOEN-profiel per maand; weekOverzicht prijs via prijsDag (weekend dal, doordeweeks 25% dal).

## 10.134
- prijsAltijdAan (88/168 dal) en prijsNacht; basisNu prijs; nacht>=1.5 advies via sluipUrenJaar; koelStand niet dubbel naast vriezerstekker (soort dubbel).

## 10.133
- leer: app-kWh per meting begrensd op meter min 0,8x basis; 5 min te veel actief -> oudste sluiten; oude dagen met app > totaal geschaald.

## 10.132
- Badkamerthermostaat verwarmt aan/uit -> leer.verwacht(bad:vloer, venster 75 s); leer: venster per verwachting, recent 90 s, grootste passende sprong.

## 10.131
- PLAUSIBEL/leerOnlogisch(): zelfcheck-tip bij geleerd vermogen buiten logisch bereik; leerFixBlad hernoemt (samen) of vergeet.

## 10.130
- Badkamerschema standaard 6:45-7:45 op 20 graden; eenmalige migratie bad2045 voor bestaand schema.

## 10.129
- Takenlijst: vriezer schoonmaken (doen vriezerschoon).

## 10.128
- leer.js: dagVan/uurVan met vaste Intl-formatter + memo per minuut (profiel: 0,62 -> 0,024 ms per meting). apparaten: bekendeIps alleen opgeslagen ips; volledige scan bij start als laatste >6 u (_volledig onthouden).

## 10.127
- apparaten: routinescan alleen bekende ips (speakernamen.json + _tv), volledige scan alleen leeg/verzoek/kwijt max 1x per 6 u.

## 10.126
- INSTELLEN sluiptest: sluipstekker offline of niet gecontroleerd -> sluipControleBlad.

## 10.125
- Licht bij donker: offline tuya overslaan, mislukte lampen bij naam.

## 10.124
- isLamp(): lampen niet als nachtverdachte en niet in logboekCheck raar-aan.

## 10.123
- nachtBlokken(): onbekende blokken 23-8 u met verdachten (badkamer, wijzigingen, stekkers), antwoorden via /api/ochtend {blok,wat} -> leer.label. /api/basisnu + basisNuBlad. leer.onbekendLijst.

## 10.122
- leer.js MAX_DUUR per apparaatsoort: te lang -> onbekend, oude duren opgeschoond. vasteVerbruikers: alleen bereikbare lampen, speakers alleen weg bij tv-sluipstekker, modem 8 W.

## 10.121
- smartlife wattVan(): cur_power, anders/bij 0 gemiddelde uit add_ele per 10 min. Prestaties: stekkers met codes.

## 10.120
- sluipLog slaat stekkers zonder cur_power over (was 0 W); rapportadvies geen meting.

## 10.120
- Vriezer-advies: winterkanttekening (nov-mrt) bij jaarbedrag.

## 10.119
- apparaten.js: speakernamen.json onthoudt laatst bekende castnaam per ip; onbekende naam opnieuw vragen (voorkwam dat Speaker N in woon viel en de gong overal oversloeg). sluipLog: badkamer elektrisch verwarmt per uur; ochtendtip bij >=10% nacht.

## 10.118
- Deel met Claude: tekst vooraf klaarzetten, kopieerTekst() synchroon (execCommand, werkt op iOS/http), terugval met knop Kopieer alles.

## 10.117
- naVerplaatsen(): stekkermetingen tellen pas vanaf rondgang.sinds (rapport + ochtendcheck). Plek Koffiehoek. Schatting koffiehoek vervalt bij coffee/corner of gekozen plek.

## 10.116
- hue() timeout 6 s, laad() één vraag tegelijk, stand() deelt lopende berekening. haalWeer timeout 8 s + 2 min pauze na fout (hamerde bij elke stand()). Timeouts Smart Life/Tado/Govee 15 s, Govee niet overlappen. Spotify 30 s als niets speelt en app dicht. SSE: keepalive, volgelopen verbinding weg; app sluit live na 30 s achtergrond (wandtablet niet), 3 s-terugval alleen in beeld.

## 10.115
- Voorstel wifi-rustig toegepast: netwerkscan bij start/12 u/speaker kwijt/op verzoek, 8 tegelijk; speakers+tv 30 s zonder open app (wek bij SSE); tv uit na 2 missers; Deco 3 min (1 min met autoWeg, 10 min na 3 fouten); P1-zoeken met terugval tot 60 min.

## 10.114
- nooitUit(): vriezer/koelkast (naam of plek) nooit sluip, geen sluiptip; rapport toont gemiddeld W, kWh/jaar, oordeel >300 kWh. Stekkernieuw: Ja, sluipstekker / Alleen meten.

## 10.113
- Ochtendcheck (/api/ochtend, 65-ochtend.js): push om 8:00, stappenblad vannacht/stekkers/tips/RTL, opent 1x per toestel per dag. Nachtvenster sluiprapport 1-7 uur. Vaste verbruikers: vriezer buiten, koffiehoek, oven/kookplaat (schatting).

## 10.96
- Gong: speakers in kamer met Samsung-tv aan overslaan, tv-belpagina speelt gong (&gong=1). castSpreek STOP met sessionId.

## 10.95
- badSchema standaard 06:30-08:00.

## 10.94
- badSchema: Smart Life-thermostaat (badkamer) op tijdblok, flankgestuurd; /api/badschema; kaart + blad in Energie. Live: oude HLS-stukjes weg bij start, liveBestand pas na ffmpeg-start.

## 10.93
- raamDicht (auto Tado uit bij snelle temp-daling, terug bij stijging/45 min). weekOverzicht + /api/week + zondag-push + weekBlad. Bel-live 15 s, foto bij batterij < 25%.

## 10.92
- sluipLos: losTot 3 uur (ook 's nachts); /api/apparaat tv/xbox/speaker aan zet eerst sluipstekker aan; client toont melding/fout uit antwoord.

## 10.91
- gongTerugzetten: tv en lampen die via HDMI-CEC meegaan met de gong weer uit (75 s, niet hal/voordeur, stopt bij eigen actie).

## 10.90
- Bel: auto-live bij aanbellen + jpg uit dezelfde stroom; Eufy picture-property genegeerd na eigen foto; popup toont live/foto; eufyBelCheck direct na SSE.

## 10.89
- Sluipstekker-controle (/api/sluip controle, GET /api/sluip/controle), bewaking schakelen/offline, gemeten stand-by.

## 10.88
- Speaker-flag beeld (Chromecast-model) uit volumeblok. leer.koelTel/koelCheck (koeldraait, koellang, koelstil) als melding + push.

## 10.87
- Lampentegel schakelt kamerlampen; pijltje (data-lijst) opent lampenlijst.

## 10.86
- Sluipstekkers (rol sluip, sluipRonde, /api/sluip, 58-sluip.js). leerMeldingen respecteren weg/later en ontdubbelen. schakelaarLamp hue:-prefix. isTvBox (KPN TV+): geen gong/volume, pauze bij bel. DOEN_GEDAAN gong/eufylive/deel/sluip. Sferen bovenin via paletknop (kamerSferenHtml). Lampenlijst direct onder tegel. Xbox power-on (LiveID uit certificaat).

## 10.85
- opruimen1085, koelvraag, koelmaand + opgegevenHist, momentweg-check, film2-migratie, prestaties-API/venster, inst.verborgen voor apparaten, Govee kleur + kalibratie (/api/govee/kal), geluid terug na gong (stop cast, KEY_PLAY), Alle lampen: sferen + lampen apart, backup + extra/logboek.

## 10.84
- inst.gong.volumes per speaker, gongTest met speaker/volume, UI-rij per speaker.

## 10.83
- deurbelGong (zelfgemaakte WAV via /geluid/gong.wav, apparaten.speelGeluid), gongMag (weekend tot 03:30), KEY_PAUSE voor belOpTv, eufy houdWarm + snellere ffmpeg/HLS-start.

## 10.82
- bladSluitbaar via MutationObserver voor elk .lpblad; leer.bekendVermogen begrensd op meterniveau; kijkHueExtra na 5 s.

## 10.81
- sheet(): vaste sluitknop (.lpsluit), dichtvegen, Escape.

## 10.80
- Ontwerpen knusfilm/liefde/knus; lampRol spots op naam; kerst-rol; Govee kleur (colorRgb) en kelvin uit col; LAMP_MAX_W tegen onzinnige lampmetingen; deelSchoon namen en MAC-sleutels.

## 10.79
- 57-delen.js: Deel met Claude (export JSON met plattegrond, lampen, apparaten, momenten, regels, leer-samenvatting, vragen), opgeschoond (deelSchoon).

## 10.78
- ONTWERPEN: rol-gebaseerde sferen (lampRol, ontwerpVerdeling). Volumekaart bovenin kamer (grid, geen overloop). leer.twijfel/twijfelAntwoord/twijfelOplossen + melding. ALLE_APPARATEN.

## 10.77
- leer.opgegeven: verbruik uit een andere app (kWh/dag), gaat voor op eigen schatting; dutyCycle voor koel-apparaten; /api/opgegeven; invulvenster.

## 10.76
- Kleurensferen (56-kleursferen.js): 12 paletten + verras me, verdeling op hoek rond het midden van de plattegrond, soort-afhankelijke verzadiging/helderheid, live proef, bewaren als moment.

## 10.75
- Batterijen: soort per Hue-model (HUE_BATTERIJ), één regel per apparaat (MAC), koopoverzicht met kopieerknop; Eufy als accu.

## 10.74
- UI: routes (Instellingen › …, Kamer › …, Energie › …) automatisch klikbaar (55-ganaar.js): gaPad opent pagina, sectie en uitklappers, flitst het doel; meldingen krijgen Ga naar-knop.
- eufy: startStationLivestream → ffmpeg (foto: 1 frame jpg; live: HLS fmp4, 30 s), /api/eufy/live, /eufy-live/<token>/, fotoinfo, ffmpeg-installatie via pkg.
- UI: Foto nu / Live op camerakaarten, live-blad met aftelklok.

## 10.73
- lampweg-melding volgt schakelaarLampen; knop ook op lampweg-; meldingen wrap.
- deurbel: venster wacht op vers beeld (poll 2 s), push wacht tot 15 s op foto nieuwer dan het aanbellen.

## 10.72
- meldingen: nogMeerHtml (Apparaten meten, uitgestelde items terughalen).

## 10.71
- doenkaarten: Doen-knop (data-doenga2); DOEN_GA siri/spreektest/tabletscherm met siriBlad en tabletBlad (QR).

## 10.70
- eufyHulp: stappenvenster met live status, afvinklijst, regio, opnieuw verbinden, details.
- apparatenBlad: lerenHtml in eigen blad; energie toont apparatenKaartHtml; menu Apparaten.

## 10.69
- eufy: zetLand (regio wisselen + herstart), geenDiag (stations, huizen, regio, laatste logregels), land in stand; UI regio-keuze en details.

## 10.68
- leerWizard: minimale drempel 1,5 W.

## 10.67
- leerWizard: knoppen Hij staat aan / Hij is uit (gemiddelde verschil over tot 20 s) voor sprongen onder de ruis.

## 10.66
- leerWizard: koel-flow (rust met motor → trek → erin), cyclus-vlag in handMeting.
- meetLijst: onbekende sprongen (Vertel → leerVraag), koelkast/vriezer.

## 10.65
- voordeurIds alleen binnen donkerVenster (zonsondergang–avondTot, ochtendVan–zonsopkomst) en met donkerLampen; state buitenSpaar; client tekent gespaarde lampen niet uit.

## 10.64
- stand(): memo 2 s zolang cache.t gelijk; lampKamer één keer per stand.
- robot-regexen: dweilt/verkent overal (klaar-bericht, afwezig-beweging, header).
- menu: Automatisch → Momenten, scrolt naar #autosectie.

## 10.63
- allesUit: ook Smart Life-stekkers met rol ledstrip/kerstboom.

## 10.62
- leerWizard: lwKlok (aftelring) bij rust/laat/nameten, statusregels met drempel, delta, hits en seconden.

## 10.61
- leerWizard: tijdvenster op de klok van de tablet (fix hangen), rust = getrimd gemiddelde 8 s, drempel 0,45×spreiding, 3 hits, gemiddelden over aan-periode en 6 s na uit; handMeting middelt aan/uit tot 50% verschil.

## 10.60
- leerWizard(pre): beurtduur/beurt/beurtklaar-stappen voor programma-apparaten; keuzelijst met vaste apparaten; beurtknop → wizard.
- Nog te doen: meetLijst (herleren, n<2, zeker<60, niet gemeten) met Meten-knop.

## 10.59
- leerWizard: stappen kies/rust/aan/laat/uit/klaar op /api/p1nu (buffer per seconde), /api/leerhand → leer.handMeting (aan/uit-sprong, piek, stand-by), daarna herrekenAlles.
- menu: Apparaat meten en Nog te doen (met teller).

## 10.58
- leer: beurt bewaart bruto + aftrek (lampen per id/helderheid, herkende apparaten in seconden); herreken()/aftrekWh() met lampWatt-callback.
- server: minLijn met lamp- en herkend-snapshots, meetTussen met aftrek, perKeer bewaart bruto/aftrek/tarief, herrekenAlles elke 6 uur.

## 10.57
- leer.beurtStart(naam, duur): niet eerder klaar dan duur-10 min; aftrek van herkende apparaten en bekende lampen/stekkers tijdens de beurt; te lang 'herkend' (>20 min) wordt teruggeteld.

## 10.56
- kiosk: schermWaak (wakeLock, bewegingsdetectie 32x24 via camera, deurbel wekt, 2 min → zwart, nacht dim; stand per toestel), kioskExtraItems.
- /api/siri (allesuit, weg, thuis, moment+naam, robot, stroom) met tekstantwoord; siriHtml met stappen en Probeer.
- tv: Bose volume, camerarij, schermbeveiliging met /?tablet&tv=1 na 5 min; geen naamvraag in kiosk/tv.

## 10.55
- tekening: bezoeker/pakketje bij voordeur (eufy.laatst < 2 min), trommel via hOn, golven bij Bose (muziek of tv), robot rijdt ook bij dweilen/verkennen; huisSleutel uitgebreid.

## 10.54
- apparaten.spreek: Google TTS via Default Media Receiver, alleen als de speaker idle is; volume terug na afloop.
- hon: begintijd per apparaat, klaar-hook; server machineKlaar (kWh uit minuutbuffer P1 boven basis), perKeer, zegOpSpeaker (8-21, iemand thuis).
- robot: kWh uit accuverbruik per rit; leer 'uit'/'klaar' → perKeer + logboek.
- deurbel: deurbelZachter altijd (Spotify + speaker in kamer met tv aan), foto als ntfy-bijlage (fallback tekst).
- deco: gastWifi (ssid/ww, alleen via /api/gastwifi bij gastmodus), wieVerandert per persoon → logboek; /api/gastmodus.
- UI: sprekenHtml, deurbel-instellingen, perKeerHtml, restHuisHtml, menu Gasten met wifi-QR; stroomkaart telt licht + apparaten.

## 10.53
- energiemeter: uurGemDag (zelfde dag in 14-dagenritme, anders zelfde weekdag; min. 2 dagen per uur, 18 uren); kop gebruikt die als normaal.

## 10.52
- kop: € per uur live (tariefNu: dal/normaal uit contract) met ▲/▼ t.o.v. uurGem; regel vandaag vs normaal tot nu (verwachtTotNu).

## 10.51
- vergelijkBlad: dagoverzicht P1 (kwh, dal, terug, kosten, piek, uren, metingen); energiemeter houdt piek/piekT/n per dag bij, uren voor 8 dagen.

## 10.50
- gezondheid per koppeling (ok/waarom/sinds) in de stand en bij Koppelingen; push na een uur stuk (vanaf 7:00).
- kamerVolumeHtml: volume per speaker in de kamer (− / schuif / +) via /api/media.
- popups weekoverzicht, jaaroverzicht, lamptypes en na-update vervangen door toastKnop.
- eufy: diagnose geenApparaten 60 s na verbinden.
- kluis.js: AES-256-GCM voor deco.json en hon.json, sleutel in .kluissleutel (600); oude bestanden worden omgezet.
- tests: eenheden.js (importcontrole, Q7-frame/kaart, kluis, nagebouwde Deco E4R en luci).

## 10.49
- deco.js luci: Content-Type application/json zoals tplinkrouterc6u; foutcode van de login in de melding.

## 10.48
- binnenBeeld houdt rekening met safe-area-inset-top/bottom (beginscherm-app op iPhone).

## 10.47
- deco.js: valt terug op de gewone Deco-login (/cgi-bin/luci/;stok=/login?form=keys/auth/login, sysauth-koekje, h=md5(admin+ww)) als de E4R-handdruk niet antwoordt. Getest tegen een nagebouwde Deco van beide soorten.

## 10.46
- SmartThings verwijderd (Samsung eist betaald ontwikkelaarsplan voor API_ONLY-apps); smartthings.js/.json worden bij start gewist.
- binnenBeeld(): kopmenu en robot-kamerkeuze altijd binnen het scherm.

## 10.45
- roborock.js: require('zlib') ontbrak (unit-test in node -e had zlib als REPL-global en miste het). Alle modules gecontroleerd op ontbrekende imports.

## 10.44
- weekOverzicht: alleen als geen blad open is en 8 s geen tik; niet onder webdriver (testen faalden zondag na 18 uur).

## 10.43
- teDoenBlad: inTeVullen + update-stappen samen, knop Doen (DOEN_GA / data-instellen); kaart telt beide. Nieuwe live-stappen eufy en robotkamers.
- SmartThings 403 op /v1/apps: uitleg dat Samsung een betaald ontwikkelaarsplan eist.

## 10.42
- deco.js: lokale E4R-login (code=7/16, RSA PKCS1 + AES-CBC, zoals tplinkrouterc6u), client_list en gastnetwerk; telefoons kiezen; Afwezig automatisch (10 min). deco.json mode 600, /api/deco GEVOELIG. Getest tegen een nagebouwde Deco.
- Plattegrond gebruikt inst.lampHoogte als soort; keuze in plattegrond schrijft lampHoogte terug.
- Instellingen in rubrieken (Huis / Apparaten en diensten / Jij en je telefoon / Beheer); koppelSamenvatting met alle koppelingen.
- Robot-icoon bovenaan (bovenaanzicht).

## 10.41
- Kop: energie + tandwiel → menuknop (#kopmenu) met popover; minikop data-mk=menu; fix: klik via minikop sloot het menu meteen weer.
- Robot-icoon (zijaanzicht). Lamphoogte: inst.lampHoogte (+ hoogteGok uit Hue-archetype/naam), eenmalig blad + kaart bij Nog in te vullen.
- Eufy code/captcha-veld leeg na versturen. SmartThings/hOn: koppelfouten in stand.fout.
- Tests: klikproef/klik7 via menu.

## 10.40
- Ramen (raamHtml) alleen met inst.ramen === true; schakelaar bij Weergave en thema's.

## 10.39
- Stofzuiger-knop in de kop (54-robot.js): tik = robotBlad, vasthouden 420 ms = kamerkeuze, loslaten op kamer = start.
- Licht/donker vóór eerste render uit localStorage huisDag (max 3 uur oud, anders 8-17 uur).
- perKamer: herkende apparaten in .app i.p.v. .kwh; kamerkaart toont licht en apparaten apart.
- Q7-kaart: diagnose (aantal delen/andere berichten) in kamersFout; onversleutelde kaartdelen ook proberen.
- Eufy v4: setInternalLogger + niveau Warn; laatste login-waarschuwingen (geschoond van e-mail/tokens) in de foutmelding bij 'Login failed on both backends'; status fout zonder automatische herhaling.

## 10.38
- Eufy: na npm install met al geladen bibliotheek → herstart van het proces (o.herstart) i.p.v. opnieuw requiren; voorkomt 'CategoryProvider with name EufySecurityClientProvider already exists'.

## 10.37
- Uitklapbare Stap voor stap bij SmartThings (stap 1 en 2) en hOn.

## 10.36
- Eufy: bibVersie/kanBijwerken in stand; installeer eufy-security-client@4 (Node ≥24) of @3.8; automatisch één keer bij 'API response data is missing'; oude client sluiten voor herstart.
- P1: ip niet meer wissen na een gemiste meting (na herstart gebeurde dat direct); zoeken elke 5 min.
- mkstatus: innerText-regels met ' · ' samenvoegen.

## 10.35
- smartthings.js: PAT → API_ONLY-app (POST /v1/apps) → OAuth authorization_code (redirect httpbin.org/get, code plakken) → refresh elke dag. Oven: op temperatuur/klaar; koelkast: deur >2,5 min open.
- hon.js: Salesforce-login zoals pyhOn (account2.hon-smarthome.com, aura login), alleen refresh token bewaard; /commands/v1/appliance + context; bericht als was/droger klaar.
- Beide veilig geladen (leeg-stand als bestand ontbreekt), /api/smartthings en /api/hon zijn GEVOELIG.

## 10.34
- Q7: kamers via service.get_map_list + service.upload_by_mapid (protocol 300/301, base64 → AES-ECB met sleutel uit sn+model → hex → zlib → protobuf veld 12). dps 121 = werkstand; foutcodes ≥2000 zijn meldingen. kamersFout zichtbaar.
- Eufy: ruwe reden bij inlogfout.

## 10.33
- Eufy: 'Socket closed before the connection was established' vertaald; waakhond probeert ook na netwerkfout opnieuw; losse 'connection error' tijdens verbonden niet meer als fout getoond.
- Wifi-zoeken: tado-brug en Eufy HomeBase als al gekoppeld als die koppelingen bestaan.

## 10.32
- B01-herkenning hoofdletterongevoelig; protocol en model in de robotstand en in de melding 'alleen volgen'.

## 10.31
- Roborock B01-protocol (Q7-serie): AES-128-CBC met localKey, iv = md5(random+B01_HASH)[9:25], dubbele PKCS7; opdrachten via dps 10000 (service.set_room_clean, service.start_recharge, service.find_device, prop.get/prop.set). Kamerlijst nog niet (zit in de kaart).

## 10.30
- GET /api/contractbackups en POST /api/contractterug: contract (en leeg voorschot) terugzetten uit de nachtelijke back-ups. Contractvenster toont het aanbod als het contract leeg is.

## 10.29
- Fix: oude [data-contract]-handler kaapte de knop Energiecontract en zette S.inst.contract='1' (alleen lokaal; server negeert strings). Contractvenster opent een tick later.
- Nog in te vullen (contract, voorschot, warmte, afvaladres, beheercode, ntfy) in Meldingen.
- Batterijenoverzicht (/api/batterijen), lamp valt vaak weg, ventileren-push, nachtpad 5% warm, kosten per moment, apparaten deze maand, nachtverbruik-melding.

## 10.28
- Smart Life-thermostaat zonder kamernaam → badkamer (was standaard woonkamer); magnum/douche → bad. Kerstster weg.

## 10.27
- Uurgrafiek (/api/p1uur, 10 s-gemiddelden + maxima, piek met tijd, scrubben).
- Temperatuur per kamer vandaag (/api/temps, elke 10 min).
- Muziekpagina kleurt mee met de hoes. Iconen in de snelknoppen bovenin.
- Stappen vanzelf afgevinkt (extra.gezien: tv, tvbel, gast, robot); voortgang en lijst Gedaan.
- Jaaroverzicht wacht tot je niets aantikt; 0 verjaardagen niet meer getoond.

## 10.26
- Moment-voorbeeld in de tekening (lang drukken › Laat zien in het huis).
- Tv-pagina: camerabeeld rechtsonder na Eufy-gebeurtenis (45 s), stroomkosten vandaag.

## 10.25
- Welkomstscherm korter (1,1 s eerste keer per 6 uur, anders 0,1 s; fade 0,38 s).
- Robot in de tekening in de kamer die hij zuigt (bezigKamers), borstel, spoor, schudden bij fout.
- Kamerweergave: licht vandaag (kWh, €, aandeel).

## 10.24
- Fix: morph verving het .oogveld-omhulsel van wachtwoordvelden elke seconde (niet te typen); getypte waarden blijven staan (_getypt), behalve bij een nieuwe waarde van de app.
- Bezig-teken: streep bovenin + spinner op de aangetikte knop bij POST > 250 ms.
- Nog-te-doen als kaarten in Meldingen; badge telt mee.
- Eufy-foutmeldingen vertaald.

## 10.23
- Daglicht-melding (3 uur licht overdag) standaard uit (inst.dagLichtMeld === true om aan te zetten).

## 10.22
- inst.robotBijWeg: robot start 60 s na afwezig (1×/dag). Hue-beweging genegeerd zolang de robot rijdt.
- bundel.py weigert bestandssoorten die oudere versies niet accepteren.

## 10.21
- Robot: knop per kamer (naam-koppeling met Roborock-kamers, verdiepingsbewust, hal = gang).
- Siri/Opdrachten-uitleg met kopieerbare URL en moment-codes.
- Morph laat het open-attribuut van <details> staan (klapte dicht bij live-updates). Tailscale-adres gecachet.

## 10.20
- Momenten: opeenvolgende lampstappen in dezelfde kamer parallel (6 tegelijk); bridge-uitlezing na lichtstappen gedebounced.
- GESCHIEDENIS in de app ingekort tot 25 versies (± 45 KB kleiner).

## 10.19
- Afwezig-modus: aan via Ik ga weg of knop; push bij licht aan (niet door app), Hue-beweging, Eufy-beweging; na 15 min overzicht van wat nog aan staat; uit als een telefoon thuis de app opent of iets bedient.
- Gastpagina /gast (telefoonweergave van de tv-pagina), QR in Instellingen › Tablet.
- Maandag 9:00 push met stroom van vorige week (vs week ervoor en vorig jaar; P1 bewaart tot 400 dagen).
- Melding als binnenlicht overdag 3 uur brandt, met uitknop. lanAdres gecachet.

## 10.18
- Fix: update vanaf oudere versies werd geweigerd ('tv.html hoort niet bij de app'). De tv-pagina gaat nu mee als tv-pagina.js.
- Kleine updates: ondertekende lijst.json met sha256 per bestand + delen/<naam>.gz; de tablet haalt alleen gewijzigde bestanden op, valt anders terug op de volledige bundel.

## 10.17
- Live-stroom (SSE) stuurt deltas per hoofdsleutel i.p.v. de volledige stand: ± 22 KB/s → ± 1,4 KB/s per telefoon. Nieuwe verbinding krijgt eerst de volledige stand.

## 10.16
- Robotstofzuiger als stap in momenten en regels (aan = zuigen, uit = dock).
- Pushbericht als de robot klaar is of vastzit.
- Energie op de telefoon: huis krimpt bij scrollen (paneel ± 290 → 460 px).

## 10.15
- index.html gzip + cache op de server (1 MB → ± 280 KB), ETag blijft.
- Grotere tikvlakken (terug, tekstknoppen, schuifjes); schakelaars krijgen role=switch en een naam; kleurvakjes een label.
- Robotstofzuiger in het huisoverzicht en op de tv-pagina.
- Dubbele thermostaten in één kamer krijgen een onderscheid; smal invulveld bij vast tarief opgelost.

## 10.14
- Robotstofzuiger (Roborock) bedienen via de Roborock-cloud (MQTT): start, pauze, dock, per kamer zuigen, zuigkracht, zoek mij.
- Status live tijdens het zuigen (stand, batterij, m², foutmelding in gewone taal).

## 10.13
- Huis-app op de tv (`/tv`): grote pagina, bediening met de pijltjes en OK: momenten, kamers, muziek, Alles uit.
- Deurbel op de tv: wordt er aangebeld terwijl de tv aan staat, dan opent de tv 30 seconden het beeld van de deurbel.
- Instellingen: Open op de tv, Test de deurbel, deurbel op de tv aan/uit.

## 10.12
- Te-doen na update, plattegrond knipperen en lampsoort, leren per kamer, robot in huis, Eufy opnieuw


## 10.11
- Plattegrond, Roborock, nieuwe telefoon, zelfcontrole, poppetjes, snellere muziek, geen namen in code


## 10.10
- Koppelingen gegroepeerd, netwerkzoeker, thermostaatcodes, Eufy cache+waakhond, energie-scroll, veeg-rondje, kopindeling, geen namen in code


## 10.9
- DOM-morph, moment tik-stop, govee direct volgen, Bose naar tv, schakellog, kopknop woonkamer


## 10.8
- Momentstappen parallel, om-en-om parallel, geen volledige hertekening bij alleen metertikken


## 10.7.2
- Tijdvensters i.p.v. exacte minuut, regels opnieuw proberen, back-up inhalen


## 10.7.1
- Licht bij donker: gemist uitzetten wordt ingehaald


## 10.7
- Energieadvies met verdieping (stookschema, sluimer, groepenzoeker), bladen scrollen


## 10.6.3
- Zelf testen hervat waar het stopte


## 10.6.2
- Kerstboom als momentstap, Latenight zet kerstboom uit, slaperig/lijstNaam blijven bewaard


## 10.6.1
- Tijdzone vast op Europe/Amsterdam (Termux rekende in UTC), buitenlampen opnieuw proberen


## 10.6
- Moment stoppen (terug naar de stand ervoor), tv-licht volgt de woonkamer


## 10.5.1
- Spotify Klaar-knop robuust, momenten buiten seizoen beheerbaar


## 10.5
- Batterij-push, bewaking via healthchecks.io, wekelijkse back-up-vraag, gebruikstellers


## 10.4
- Moment Latenight, Samsung-tv aan/uit, deurbel in het donker zet licht aan; schakelaar-bolletjes


## 10.3
- Start met huisoverzicht zonder gekozen kamer; scrollpositie rijen behouden


## 10.2.1
- Fix: confetti ontbrak (klusjes/verjaardag), ntfy-bevestiging; opschonen


## 10.2
- Inslapen met fade-out, Overal in huis, Muziek volgt je, Wekker met muziek, Nu speelt op rustscherm


## 10.1
- Nieuwe muziekpagina (speler, speakers met schakelaar en volume, zoeken, favorieten, recent, top)


## 10.0.2
- Speakertitel uit Spotify


## 10.0.1
- Spotify: directe update na volgende/vorige


## 10.0
- Spotify: speakers zelf aanzetten via eenmalige inlog (device-auth)
- Ochtendmist alleen over de tuinen


## 9.9.9
- Speakerlijst als uitklapmenu


## 9.9.8
- Echt tabletvolume bij Spotify op de tablet (Termux:API)


## 9.9.7
- Energieverdeling met apparaten en basisverbruik; kleine UI-fixes


## 9.9.6
- Leven op de bank, bureau en in de tienerkamer; geen slapers; dakverlichting op de rand; kleine plaatsingsfouten


## 9.9.5
- Kat-grapjes en mijlpalen weg, straatlamp weg, camera vast in de tuinen met uitleg


## 9.9.4
- Camerabeeld in voortuin/achtertuin
- ntfy: duidelijke status en bevestiging na testbericht


## 9.9.3
- Eufy installeren: voortgang en foutmelding, opnieuw proberen
- Vol-scherm menu tot onderaan


## 9.9.2
- Spotify-speaker kiezen: duidelijke route via de Spotify-app, app kijkt zelf mee
- Instellingen, Favorieten en Meldingen als vol scherm op de telefoon; pijltjes recht
- Invulvelden blijven staan bij verversen; oogje bij wachtwoorden

## 9.9.1
- Containers naast de lantaarn


## 9.9
- Energiepagina herordend


## 9.8
- Spotify op Cast-speaker zelf starten
- Containers met detail
- Oude code opgeruimd


## 9.7
- Instellingen opnieuw ingedeeld
- Kopiëren zonder https
- Ja-knop lamp op schakelaar
- Verborgen speakers ook uit lijst


## 9.6
- Instellingen in groepen (accordeon)
- Afvalsoorten overslaan
- ntfy testbericht
- Openen bovenaan

## 9.5
- Volle container


## 9.4
- Eufy-koppeling (deurbel, camera)
- Huis meer zoals het echte: voordeur, waskamer, keuken, lampen hal en walk-in
- Selectierand, ramen volgen het weer


## 9.3
- Code opgeschoond en opgemaakt, CSS ontdubbeld
- tvVoorstel aangezet
- Visuele regressietest


## 9.2
- Kindermodus met bedtijd, Welterusten en Lezen


## 9.1
- Kat binnen, gamer, badstoom, schermgloed, Fugglers
- Lamptegel in lampkleur
- Dagring energie


## 9.0
- Lampje per lamp, ramen, zonnevlek, plinten
- Rustscherm en vandaag-strook op tablet
- Melding bij stroomuitval


## 8.9
- Fix muurkleuren
- Tijdslimiet op externe verbindingen
- Hue-opdrachten in blokjes bij zelf testen
- Energieplan-cache, opruimen oude data
- Diverse visuele fixes


## 8.8
- Termijn met warmtetarief komend jaar
- Rapport uitgebreid
- Leren: chips, meldingen, bevestiging, robuuster bij P1-uitval
- Diverse tekst- en layoutfixes


## 8.7
- Betrouwbaarder zelf testen (storingscontrole, herhalen, marge, per model, overslaan wat zeker is)
- Warmtetarief per periode


## 8.6
- Energierapport
- Zelf testen wacht op echte nieuwe meterwaarden (fix 0 W)
- Groepstest per kamer en alle lampen
- Stand-by begrensd


## 8.5
- Stappen-venster bij leren met aftellen en eindoverzicht
- Fix: lampen gingen na start leren meteen weer aan
- Hele beurt opnemen bij wasmachine/vaatwasser/droger
- Elke meting telt mee (wisselend vermogen)
- Pop-up en push bij onbekend verbruik


## 8.4
- Leermodus test zelf elke lamp en (optioneel) stekker één voor één
- Contract vergelijken, regels per apparaat, P1 zoeken, termijnmelding
- Geen automatisch inzoomen meer bij tikken op een kamer
- Fix: contractblad bij oude instelling, dynamische prijzen


## 8.3
Leermodus: alle lampen gaan uit, ook bij de voordeur (en als je wilt de slimme stekkers, behalve die van de tablet), automatiseringen pauzeren, en na afloop gaat alles terug zoals het was. De basis wordt gemeten zodra het echt rustig is (1 tot 3 minuten), met voortgang en een live meter met grafiek. Na elke meting zie je het vermogen en hoe zeker het is, met de hint om hem weer uit te zetten; aankondigen geldt 2 minuten, en na 15 minuten niets stopt het leren vanzelf. De koelkast stoort niet meer tijdens het leren. Per kamer zie je hoeveel er geleerd is, je eigen apparaten staan erbij, en de gevoeligheid is in te stellen. Herkennen: twee apparaten tegelijk, typische duur per apparaat, vergeten uit-sprongen worden opgeruimd, Weet ik niet wordt een week niet meer gevraagd. Wasmachine of droger herkend: melding met hoe laat hij klaar is en als hij klaar is. Melding als je basisverbruik stijgt. Vandaag: wat nu aan staat, een tijdlijn en kosten per apparaat. Grootste besparingen, stand-by totaal, per apparaat wanneer het aan staat, de laatste keren, kosten per uur en de kamer. Zoeken in je apparaten, uitleg Hoe leert de app, alles wissen. Afrekening: verloop van kosten en betaald per maand, uitleg waar je je termijn aanpast, een week van tevoren een melding. Warmte per dag (ook de verwachting), per kamer naar stookuren en wat één graad lager scheelt; in januari een herinnering voor de nieuwe prijzen. Het energie-icoon bovenin knippert zolang de app leert. Geleerde gegevens gaan mee in de back-up.

## 8.2
De leermodus is veel slimmer. De app meet elke seconde, kent de ruis van jouw huis, bewaart de opstartpiek en herkent sprongen pas als ze echt stabiel zijn. Zeg vooraf wat je aanzet (Ik zet nu aan: Waterkoker) en de app hoeft niets te vragen; twee keer meten maakt het zekerder, en ook stand-by en verschillende standen worden geleerd. Beurt opnemen voor wasmachine, droger en vaatwasser: duur, kWh en kosten per beurt. Alles wat de app zelf schakelt of ziet veranderen (lampen, stekkers, tv, Xbox, speakers, de pomp van de verwarming) leert hij automatisch, zonder vragen. Lampen ijken op 100, 50 en 25 procent en in kleur, ook de Kruidvat- en Govee-lampen. In het dagelijks leven herkent de app apparaten (met hoe zeker hij is, en rekening houdend met tijdstip en gezinsfase), koppelt aan en uit, telt hoe lang iets aan stond en herkent de koelkast zelf. Onbekende grote verbruikers vraagt hij overdag. Je ziet hoeveel procent van je verbruik vandaag verklaard is, je apparaten op kosten per jaar met tips, en je basisverbruik per nacht. Warmte: de app zoekt de stookgrens van jouw huis, rekent warm water apart, neemt wind en zon mee, voorspelt de komende 14 dagen en laat zien hoe goed de schatting was. De afrekening krijgt een marge. Controle P1 tegen je leverancier en meetfouten worden gemeld. Alles uit laat de voordeurlampen nu met rust. Opnieuw leren vervangt de oude meting pas als de nieuwe klaar is.

## 8.1
Energie helemaal opnieuw. Bovenaan de verwachte afrekening (bijbetalen of terug) en of je termijn past bij je verbruik. Je contract met prijzen per periode (dal en normaal apart) en vaste kosten; plak je gegevens in één keer via Energiecontract → Gegevens plakken, ze blijven alleen op je tablet. Stroom en warmte per maand. Warmte wordt per dag geschat uit de buitentemperatuur en wordt nauwkeuriger als je elke maand je GJ invult (vanaf de 1e een herinnering). Apparaten leren: zet alles uit, de app meet je basisverbruik, zet dan één apparaat tegelijk aan en geef het een naam; lampen kan de app zelf ijken. Wat je nu verbruikt, verdeeld over lampen, stekkers en overig. Verbruik per gezinsfase, en in schoolvakanties vraagt de app of er meer mensen thuis waren. Melding bij ongewoon hoog verbruik, alleen overdag. Energie-knop bovenin. Spotify: bij een speaker zonder muziek staat Spotify hier afspelen, en play gaat naar de gekozen speaker. Bij een soundbar staat tv-geluid als de tv aan is. Overloop heet weer Gang, kamers met het licht uit zijn overdag iets donkerder, de jassen hangen midden op de trap en wisselen tussen Kamer, Momenten en Muziek gaat zonder knipperen.

## 8.0.2
Bij Tablet en lampen staat niet meer hoeveel minuten de app draait, maar gewoon Werkt goed (met de batterij als die bekend is). Alleen vlak na een herstart zie je dat, met de reden erbij.

## 8.0
Grote doorlichting in drie rondes. Eigen nette vensters in plaats van de grijze iPhone-popups. Bij Automatisch een tijdlijn Vandaag nog. Gepland kun je een kwartier uitstellen. Veeg een melding naar links om hem weg te halen. Na Ik ga weg hoor je of er nog een raam open staat of een stekker veel trekt. Bij Kamers zie je op welke verdieping elke kamer zit, zodat je de twee overlopen uit elkaar houdt. Muziek toont bewegende balkjes als een speaker speelt. Energie: lege dagen als stippellijn, piekverbruik bij de uurgrafiek en een legenda voor de kleuren in het huis. In het huis: warmte boven de radiator als de verwarming brandt, een nachtlampje bij de kinderen, 's nachts de kat in haar mand, de lantaarn in de achtertuin gloeit als daar licht brandt en de fietsen zijn weg in de vakantiemodus. Namen van tuin, hal en overlopen beter leesbaar overdag. Grotere tekst als optie. Onder de motorkap: bestanden worden veilig opgeslagen (geen kapotte bestanden bij stroomuitval), fouten worden bijgehouden voor Diagnose, geheugengebruik per uur, de reden van de laatste herstart, een rem op te veel opdrachten tegelijk en de verbinding herstelt zichzelf steeds rustiger.

## 7.9.3
Branden de lampen bij de voordeur, dan zie je dat nu ook overdag goed: oranje gloed, een lichtbundel en een lichtplek op het pad.

## 7.9.2
App bijwerken staat nu onderaan bij Instellingen. Automatisch installeren en wanneer dat gebeurt (meteen of na twee dagen) zitten onder Geavanceerd, want daar kijk je zelden naar.

## 7.9.1
Licht bij donker: de Smart Life-lampen bij de voordeur gaan elke dag vanzelf aan als het donker wordt en om 23:30 uit, en 's ochtends om 07:00 aan tot de zon op is (alleen als het dan nog donker is). De tijden van zonsopkomst en -ondergang zijn die van de dag zelf in Almere, dus het schuift mee met de seizoenen. Ze gaan altijd aan in warm wit. Tijden en lampen pas je aan bij Instellingen en kamers. De lantaarns bij de voordeur in de tekening branden nu als die echte lampen branden.

## 7.9
Opgelost: na in- en uitzoomen zakten de kamernamen en lampjes halverwege de kamers (een oude fout sinds de kijkdoos); ook de kerstboom kon na inzoomen op de verkeerde plek staan. De avond voor de ophaaldag staat er een knipperende container in de voortuin, in de kleur van de bak. Meer detail in huis: een thermostaat die oranje kleurt, een klok met de echte tijd, een kalender in het kantoor, fotolijstjes op de overloop, een boekenplank, een speaker die meetrilt, standbylampjes, bloeiende kruiden, kussens per seizoen, en een robotstofzuiger als je die hebt. Feestdagen: een schoen bij de deur in de Sinterklaastijd, een kerstster, oranje vlaggetjes bij EK en WK, een bloemetje op moeder- en vaderdag, schooltassen bij de deur en een kaarsje op 4 mei. Buiten: mezen in de winter, een eekhoorn in de herfst, een egel op zomeravonden, vlinders, een BBQ op warme avonden, fietsen, een straatlantaarn, hagel, noorderlicht als het zichtbaar kan zijn, een supermaan en wolken die met de wind meedrijven. De tuinset staat 's winters binnen. Inrichten: per kamer de muurkleur, breedte en plek kiezen en meubels verbergen; eigen icoontjes; een moment maken van hoe het nu is; eigen kleuren bewaren; lang drukken op aan/uit geeft de vorige kleur; dubbeltik op Alles uit zet terug wat er brandde; sneltoetsen. Muziek: nummer zoeken, de wachtrij zien, volume per speaker, een lichtshow, een maximum volume in de kinderkamers, een wekker die zachtjes harder wordt, slaapmuziek die uitfadet en 's avonds een andere afspeellijst. Energie: vergelijking met een gemiddeld huishouden en CO2, gas, je voorschot, verbruik per uur als je op een dag tikt, en exporteren naar een spreadsheet. Meldingen: later herinneren, een dagelijkse samenvatting via ntfy, vochtig of koud in huis, tablet te warm, Hue-update, lege batterijen, een lamp die vaak wegvalt, negatieve stroomprijs, en hoe lang een stroomstoring duurde. Gezin: briefjes, een boodschappenlijst, klusjes met sterren, aftellen, en per nacht wie er slaapt. Een kinderslot, een eigen startpagina, de kat spint als je erop tikt, confetti bij mijlpalen en op verjaardagen (met liedje). Updates zijn ruim drie keer kleiner, de app test zichzelf na een update, je kunt terug naar de vorige versie, en kiezen om pas na twee dagen automatisch te installeren.

## 7.8
Je afvalkalender haalt de ophaaldagen nu zelf op uit Almere Afval: vul bij Instellingen je postcode en huisnummer in, dan krijg je de avond ervoor een melding. Pushmeldingen via de gratis app ntfy, ook als de app dicht is (met een geheim onderwerp, stil tussen 23 en 7 uur). Kun je de tablet even niet bereiken, dan bewaart de app je opdrachten en stuurt ze alsnog zodra hij terug is. De app start eens per week 's nachts vers op, de batterij van de tablet kan met een slimme stekker tussen 40 en 80% blijven, en met Probleem melden verzamel je in één tik wat nodig is om iets uit te zoeken (zonder geheimen). Het logboek is te doorzoeken en te filteren per persoon. Bij App bijwerken zie je wat er nieuw is vóór je installeert, en je kunt een update eerst laten proefdraaien. Weergave: vloeiende overgangen tussen tabbladen, meer diepte als je inzoomt, het paneel kleurt licht mee met de gekozen kamer, lampjes gloeien op bij aan, en de hele app gaat rustig van dag naar nacht. Op een tablet in liggende stand staat het huis links en de bediening rechts; met ?tablet achter het adres krijg je een grote klok. Kleine telefoons krijgen een compactere weergave. Nieuw: kleurenblind-vriendelijke kleuren, een fotomodus en een rijker jaaroverzicht. Het welkomstscherm past zich aan het seizoen aan, met sneeuw in december. Met een certificaat op de tablet werkt de app ook via https en opent hij dan ook als de tablet even weg is.

## 7.7
Bediening: bovenaan zie je wat je op dit uur meestal doet, met één tik. In Momenten staan Langzaam uit (5 tot 30 minuten), Kinderen naar bed en Slapen; geplande acties zie je eronder en kun je schrappen. Lang drukken op een moment: start hem over 10, 20, 30 of 60 minuten, of zet hem als eigen icoon op je beginscherm. Met twee vingers omhoog of omlaag over het huis dim je alle lampen die branden. In de popup van een kamer: licht kopiëren naar meerdere kamers en kleuren uit een foto halen. Snel naar links vegen over een tegel zet hem uit. Goedenacht laat de overloop nog tien minuten zacht aan. Instellingen: licht dat de dag volgt, een nachtlampje (tussen 0 en 6 uur gaat licht zacht aan), wakker worden met licht, grotere tekst, het patroon van de kerstboomlichtjes, je kamers een eigen naam en volgorde geven, een afvalkalender en een overzicht van je gewoontes. Slim: tv aan in de avond stelt Film kijken voor, tv uit na 23 uur stelt voor ook het licht uit te doen. Bij een open raam kun je de verwarming met één tik 30 minuten uitzetten. Meldingen bij vorst, storm en een vergeten kerstboom. Op de verjaardag krijgt de kamer van de jarige feestlicht. Elke lamp telt zijn branduren. Bij Energie: de goedkoopste uren (dynamisch contract), wat stekkers nu verbruiken, water als je een watermeter hebt, en een maandrapport met een doel. De stroomprijs van nu en de gevoelstemperatuur staan in de kopregel. Na een dag weg zie je wat je hebt gemist, en het weekoverzicht laat zien wie wat bediende. Het logboek bij Meldingen stond soms dubbel; dat is opgelost.

## 7.6
Er wonen nu poppetjes in huis: ze dansen in de kamer waar muziek speelt, zitten op de bank als de tv aan is, staan te koken, werken in het kantoor, hangen de was op en liggen 's nachts te slapen (niet in een kamer die deze week op leeg staat). de tienerkamer speelt basketbal, de tienerkamer zit met haar Fuggler, de drieling bouwt een torentje. Overdag veegt er af en toe iemand de voortuin, bij sneeuw gooien de kinderen sneeuwballen, en op kerstavond loopt de Kerstman over het dak (op pakjesavond Sinterklaas). Uit te zetten bij Instellingen. De planten zijn echte planten: een vijg en monstera in de woonkamer, een vrouwentong in de slaapkamer, kruiden in de keuken, struikjes en een bladerheg in de tuin. Muzieknoten zweven weer omhoog in de kamer waar muziek speelt. Er komen verschillende buurkatten langs. Knijpen om in te zoomen volgt je vingers nu direct en klikt soepel vast op de kamer. Sfeer: kaarslichtgloed als de woonkamer gedimd is, zonlicht dat over de vloer schuift, maanlicht in donkere kamers, de maan staat waar hij echt staat, sterrenbeelden, 's avonds het weer van morgen, druppels uit de dakgoot na een bui, lantaarns die 's avonds branden, planten die meewaaien bij wind, rijp bij vorst, tocht bij een open raam, een beslagen badkamerspiegel en de albumhoes op de tv. De kerstboomlichtjes kleuren mee met de koof.

## 7.5
Het huis leeft meer: elke lamp gloeit in zijn eigen kleur, de koof is een lichtlijn en de bollamp staat naast de tv (tik erop om ze aan of uit te zetten). De zon geeft het huis een schaduw die meedraait, wolken trekken schaduwen over het dak, de schemering kleurt het huis langzaam, en de rook wordt dikker als de verwarming hard werkt. Bij licht bewolkt zie je nu zon én wolken. Nieuw in de lucht: een vallende ster, een regenboog na een bui, ochtendmist, bliksem bij onweer en ijspegels bij vorst. Sneeuwpop bij sneeuw, paaseieren, Koningsdag-vlaggetjes, een pompoen met Halloween, cadeautjes onder de boom en een taart op een verjaardag. Kleden, plinten, lichtschakelaars die omklappen, en speelgoed van de drieling dat elke dag ergens anders ligt. De jassen hangen aan de trapkast, de kerstlampjes liggen netjes op de dakrand en de schoorsteen staat weer op het dak. Bediening: lang drukken op een kamer en omhoog of omlaag schuiven dimt, naar een andere kamer slepen kopieert het licht, drie keer tikken zet de hele verdieping aan of uit, knijpen zoomt in en uit. In de popup snelle knoppen 20, 50 en 100% en een kleurstrook voor elke kleur. Vegen tussen Momenten en Muziek, naar beneden trekken om te verversen, en desgewenst schudden voor alles uit. Een nachtscherm tussen 23 en 6 uur. Slim: binnen- en buitentemperatuur in de kopregel, de hele dag in één blik bij Waar brandt licht, een aftelling naar de volgende verjaardag, deze week tegen vorige week bij Energie, en per kamer wat het licht deze maand kost. Zet een kamer op 'Deze week niemand hier' en momenten en regels laten het licht daar uit. Momenten gaan 's avonds laat zachter aan. Een melding als er overdag lang licht brandt, en bij de verwarming zie je wanneer hij op temperatuur is. Een afspeellijst kan een moment starten. Spotify onthoudt je gekozen speaker en speelt niet meer per ongeluk op de tv; speakers die je niet gebruikt kun je verbergen. Betrouwbaarder: een waakhond herstart de server als hij vastloopt, een update die niet goed opstart wordt automatisch teruggedraaid, en je krijgt een melding als een koppeling langer dan een dag niet werkt. Bij geen verbinding verschijnt een balk met uitleg, en zodra hij terug is zie je dat alles weer bij is. Geen witte flits meer bij het openen.

## 7.4
Seizoenen in de tuin: bloemen in de voortuin in de lente, vuurvliegjes op zomeravonden, vallende bladeren en hoopjes blad in de herfst. Bij regen liggen er plassen met kringetjes en glimmen de tegels. De kat komt af en toe in de voortuin zitten, rekt zich uit, valt in slaap en loopt weer weg; soms loopt hij over de schutting van de achtertuin. Met oud en nieuw is er vuurwerk boven het huis, en op een verjaardag hangen er ballonnen aan de voordeur. Draait de wasmachine, dan tuimelt de was in de trommel; staat de kookplaat aan, dan dampt er een pannetje op het fornuis. Het ochtend- en avondrood is feller en rozer.

## 7.3.3
Af en toe komt er een roodborstje aanvliegen dat even op de nok van het dak gaat zitten, rondkijkt, pikt en weer wegvliegt (overdag en als het droog is). De schoorsteen staat weer netjes op het dak in plaats van half buiten beeld.

## 7.3.2
De zolder heeft een eigen naam. De voortuin loopt door tot net voorbij de voordeur, met het tuinpad, de lantaarns en de brievenbus vlak voor de deur.

## 7.3.1
Vogels vliegen niet meer in een rechte lijn: de zwerm gaat een beetje op en neer en elke vogel dobbert op zijn eigen ritme. Het vliegtuig klimt rustig in een flauwe bocht. Ze komen elke keer op een iets andere hoogte langs.

## 7.3
Dimmen zie je direct in het huis: de lichtbundel en de gloed worden groter of kleiner terwijl je schuift. Meubels werpen een zachte schaduw op de vloer als het licht aan is. Speelt er muziek, dan komen er geluidsgolven uit de speaker. Staat de tv aan, dan wisselt het licht in de kamer van kleur zoals bij een echte film. Nieuw bij Instellingen: Diepte bij kantelen. Kantel je telefoon en de kijkdoos beweegt een beetje mee. Updates zijn nu ondertekend. De tablet installeert alleen vanzelf een update met een geldige handtekening; anders vraagt hij eerst om bevestiging met je beheercode. In de hal hangt een kapstok met jassen en in de waskamer een droogrek met was.

## 7.2.3
Kantoor: bureau met poten, toetsenbord en een bureaustoel. Keuken: echte stoelen in plaats van blokken. Drieling: een trapje aan het stapelbed. Veiliger: de plek waar de app updates vandaan haalt kan alleen nog met de beheercode worden gewijzigd. Na herhaaldelijk een foute code duurt de pauze steeds langer. Een nieuwe beheercode heeft minstens 6 cijfers. Opgeruimd: oude code die niet meer gebruikt werd, is weggehaald.

## 7.2.2
Bedden hebben nu een hoofdeinde, pootjes, een matras, een dekbed met omgeslagen rand en kussens: blauwgrijs in de slaapkamer, lila in de tienerkamer (met een Fuggler), blauw met oranje in de tienerkamer. De bank in de woonkamer heeft een rugleuning, armleuningen, zitkussens en twee sierkussens. Planten en andere ronde dingen zijn weer rond in plaats van doosjes. Meubels in donkere kamers zijn 's avonds iets beter te zien. Inzoomen en uitzoomen op een kamer gaat vloeiender: zachtere beweging en het huis wordt tijdens het zoomen niet meer opnieuw getekend.

## 7.2.1
Start je de app op de tablet terwijl hij al draait, dan stopt de tweede kopie nu meteen met een duidelijke melding, in plaats van half door te draaien en steeds foutmeldingen te geven.

## 7.2
Het huis is nu een kijkdoos: elke kamer heeft een plafond, zijwanden en een vloer in perspectief, en meubels hebben een boven- en zijkant. Elke kamer heeft een eigen materiaal: houten vloeren, tegels in de badkamer, keuken, waskamer en hal, zacht tapijt in de slaapkamers, behang in de tienerkamer, de tienerkamer en de drieling, en balken op zolder. Licht speelt de hoofdrol: lampen geven een lichtvlek op de vloer en een gloed op wanden en plafond, en licht lekt naar de buurkamer. De voordeur is plat en staat vooraan in de hal; trappen en dingen aan de muur blijven plat. Het huis heeft een zachte schaduw eronder. De gloed rond de kerstboom is zachter.

## 7.1.4
Ingezoomd op een kamer blijven namen en temperaturen op hun gewone grootte. Op een kleine iPhone worden lange kamernamen iets kleiner in plaats van afgekapt. Regels staan netjes onder elkaar: eerst wat er gebeurt, daaronder wanneer. Teksten lopen natuurlijker, zoals 'de woonkamer' en 'de kamer van de tienerkamer', en 'De temperatuur in de woonkamer zakt snel'. Tijdlijn zegt '2 uur licht vandaag' in plaats van '2 u 0 min'. Het jaaroverzicht staat netjes uitgelijnd. De velden voor de beheercode waren te plat. Bij een muziektimer staat nu 'stopt over' in plaats van 'gaat uit over'. Overdag zijn de tijdlijn en de waarschuwing 'zonder stroom' beter te zien.

## 7.1.3
Overdag (lichte weergave) hebben knoppen, tegels en het sluitkruisje weer zichtbare randen, en is de achtergrond onder korte pagina's niet meer donker. Bij Favorieten staat Aanpassen niet meer onder het sluitkruisje. Namen van kamers blijven leesbaar boven het hek en de trap. De Lampen-tegel zegt nu hoeveel lampen geen stroom hebben, in plaats van een los oranje stipje. Bij momenten en regels staan lampen per kamer gegroepeerd, zodat lange namen niet meer worden afgekapt. Het voorstel bij Favorieten zegt niet meer twee keer Goedemorgen. Vakantiemodus: lampen die hij aanzette gaan ook na een herstart weer uit, en het logboek toont kamernamen. Energie: verbruik rond middernacht telt mee. Govee: één lamp die niet antwoordt, houdt de andere niet meer op.

## 7.1.2
Timers (uit over 30 minuten) blijven gelden als de tablet herstart of bijwerkt. Een regel wordt na een herstart niet nog een keer uitgevoerd. Zet iemand een lamp aan met de wandschakelaar, dan zet de app hem niet meer uit alsof er een stroomstoring was; dat gebeurt alleen nog als veel lampen tegelijk terugkomen. De melding 'staat er een raam open' werkt nu ook als de temperatuur geleidelijk zakt. Weggetikte meldingen over een raam, een leeg huis of de tablet-batterij blijven weg. De melding 'niemand thuis, verwarming aan' komt niet meer als er iemand thuis is (tv, muziek of de app open). Badkamer-vloerverwarming volgt de stappen en grenzen van de thermostaat zelf en gaat tot 35°. De timer verschijnt alleen bij lampen en stekkers die aan staan. Is de Hue Bridge niet bereikbaar, dan wordt het huis grijzer, zodat je ziet dat de lampen misschien niet kloppen.

## 7.1.1
Lampen gaan weer aan op hun laatste helderheid en kleur. Sinds 7.0 kwamen lampen die via de app uit waren gezet soms op de laagste stand terug: dat kwam door een fout in Hue bij zacht uitzetten. Uitzetten gaat nu direct, aanzetten nog steeds zacht.

## 7.1
Rustiger uiterlijk: het huis is de blikvanger, de rest is stiller. Bovenin staat nu gewoon de datum en het weer in een zin. Aan-tegels gloeien zachter in de kleur van de lamp. Alle keuzeknoppen (week, maand, jaar en de instellingen) hebben dezelfde stijl als de tabbladen. Teksten bij kant-en-klare regels en het ochtendoverzicht zijn duidelijker. Staafjes in het energie-overzicht worden niet meer extreem breed.

## 7.0
Tik op een kamer en het huis zoomt erop in, dubbeltik zet de hele kamer aan of uit. Lampen gaan zacht aan en uit. De lucht kleurt mee met de dag, met regen, sneeuw, mist en storm op het huis, en 's avonds een warmere sfeer. Nieuw: timer op een lamp, slaaptimer voor muziek, goedenacht-check, ochtendoverzicht, zoeken bij de ster, 'waar brandt licht' via de regel bovenin. Momenten met Spotify-afspeellijst, wekker met muziek, feestdag-momenten, bioscoop- en schemerstand. Regels op een apparaat, alleen als het donker is, daarna weer uit en een andere tijd in het weekend. Energie per week, maand en jaar, stroomprijs per uur met het goedkoopste blok, en wat er aanging bij een piek. Badkamer-vloerverwarming via Smart Life, schema van vandaag bij Tado, melding bij een open raam. Lampen sleep je in een groep, scènes zitten achter het palet. Kleur-thema, klikgeluid, de kat heeft een naam, tablet-gezondheid, herstel na stroomstoring, nachtelijke back-up op de tablet, jouw jaar in licht en een klokje voor de tablet op /klok.

## 6.5
Pagina's van de ster, bel en het tandwiel sluit je met een rond kruisje rechtsboven. Na een update ververst de app zichzelf op elke telefoon, ook als hij openstaat.

## 6.4
Trappen lopen door tot in het plafond. Luxere keuken met donkere greeploze kasten, gouden grepen, marmeren blad, inbouwkoelkast en -oven en een open plank. Slinger in de tienerkamer weg. Temperaturen in het huis rustiger van kleur.

## 6.3
Bij het scrollen schuift bovenin een compacte balk in beeld met Thuis, de stand van het huis en de ster, bel en het tandwiel, zodat je die altijd bij de hand hebt.

## 6.2
Bij de ster, bel en het tandwiel staat geen tabbalk meer maar een terug-knop. Echte trappen met leuning in hal en overloop. Driedubbel stapelbed bij de drieling (roze bovenop). Basketbalring iets lager, overloop iets breder zodat de naam past. Meubels in de juiste verhoudingen (keuken, waskamer, badkamer, zolder, de tienerkamer) en een lichtslinger in de tienerkamer. Af en toe loopt er een katje door de voortuin.

## 6.1
Walk-in rechts naast de slaapkamer. Geen krans meer binnen: met kerst lichtjes in de heg van de voortuin. Achtertuin betegeld met schutting en planten in potten. Code opgeschoond (ongebruikte onderdelen weg).

## 6.0
Grote opruimronde: minder tekst en ruis, rustigere knoppen, momenten met iconen, nette speakernamen. Energie opnieuw: één groot getal, een grafiek per week of maand en vergelijking met de periode ervoor, plus sluipverbruik. Onderweg gebruiken via Tailscale (Instellingen → Onderweg gebruiken). Automatiseringen: als een apparaat aan- of uitgaat, alleen als het donker is, en daarna weer uit. Voortuin en achtertuin opnieuw, voordeur met krans in de hal, walk-in vast aan de slaapkamer, nieuwe walk-in en badkamer, vlammetje als de verwarming brandt, duidelijker uitklappen bij Instellingen, ramen weg.

## 5.3.6
Groepen tonen alleen nog een aantal als een deel van de lampen brandt.

## 5.3.4
Zolder ingericht: bed, nachtkastje, tv en bureau.

## 5.3.3
Geen overbodig woordje uit meer naast de dimbalk.

## 5.3.2
Groot paneel loopt door tot onderaan het scherm. Terugschuiven volgt je vinger.

## 5.3.1
Overal plafondlampen in plaats van hanglampen. Keuken met koelkast, aanrecht, oven en kastjes; waskamer met wasmachine, droger, wasmand en een plank. De tweede tienerkamer opgeruimd. Naam van de logeerkamer weer zichtbaar.

## 5.3
Versiegeschiedenis in de app: Instellingen → App bijwerken → Wat is er veranderd.

## 5.2.4
Welkomstscherm toont de datum en daarna hoe je huis erbij staat (lampen aan, temperatuur, meldingen).

## 5.2.3
Kerstboom met ballen en slinger. Lampen zijn ook zichtbaar als ze uit staan. Boven heet het nu Overloop.

## 5.2.2
Basketbalring in de tienerkamer hangt hoger.

## 5.2.1
De tweede tienerkamer past bij 12 jaar: bureau, laptop, lichtslinger en poster.

## 5.2
Rijkere kleuren zonder harde randen. Zon met stralen, maan met kraters in de echte stand, af en toe vogels of een vliegtuig. Spulletjes in de kinderkamers, plafondlampen in hal en gang, ledstrip op zolder. Bij Smart Life en Govee kies je wat erin zit (kerstboom of ledstrip).

## 5.1.1
Schoorsteen staat vast op het dak.

## 5.1
Warm poppenhuis: lichtbundels, houten vloeren, dakpannen, sterren en rook uit de schoorsteen. Verwarming bedienen (+, −, uit, schema). Bijwerken in één klik. Ster bovenin.

## 5.0.3
Lang drukken geeft geen Kopieer/Zoek op-menu meer.

## 5.0.2
Bewegend welkomstscherm, grotere knoppen, duidelijkere teksten, geen ramen in badkamer en gangen.

## 5.0.1
Mislukt een update, dan kun je opnieuw downloaden.

## 5.0
Welkom per telefoon, logboek (wie deed wat), Muziek-tab, Energie onder Instellingen, lang drukken op Lampen en groepen, vegen om te dimmen en van kamer te wisselen, ongedaan maken, echte lichtkleuren en zonsondergang.

## 4.5.1
Alles aan/uit reageert meteen.

## 4.5
Direct bijwerken, nieuwe iconen, laadscherm, back-up, vakantiemodus en Xbox.

## 4.4
Vinger op een lamp: snel dimmen en kleur kiezen.

## 4.3
Meldingen en instellingen rechtsboven.

## 4.2
Soepeler tekenen, logbestand begrensd.

## 4.1
Iedere telefoon eigen favorieten; invulvelden blijven staan; echt tandwiel-icoon.

## 4.0
P1-meter, Spotify en beveiliging met beheercode.

## 3.9
Na elke update zie je wat er nieuw is; updates komen sneller binnen.

## 3.8
Automatisch bijwerken via GitHub.
