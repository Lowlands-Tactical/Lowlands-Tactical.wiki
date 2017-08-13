Het maken van scenario's is een kunst op zich en er gaan de eerste paar keren wat tijd zitten tussen het maken tot het spelen van een. En dit is iets waar tijd over heen gaat om voldoende kennis en ervaring op te doen om een scenario bijna perfect te maken. Deze pagina is voor de missie-makers met hints, tips en ten slotte eisen waar een scenario op beoordeeld zal worden.

We stellen redelijk hoge eisen aan onze scenario's. We verwachten dat de scenario meerdere keren gespeeld gaat worden en dient gespeeld te kunnen worden zonder dat de missiemaker aanwezig is. Maar neem het volgende door en het komt allemaal goed! :)

**Het volgende is voor COOP scenario's die gespeeld worden, niet PDs.**

# Hints en Tips #
* De template is gemaakt om de tijd tussen start van de scenario en het overgaan tot actie minimaal te houden. En dit ook de filosofie wat LT wil uitdragen tijdens de scenario's. Zaken die hiervoor in de wegzitten zijn bijv:
  * Onnodige reistijd
  * Vooraf kitten (Arsenal FTW)
* Verwacht gemiddeld 10 spelers per sessie met een afwijking van 2
* Geen tijdsgebonden scenarios, het duurt altijd langer om iets gedaan te krijgen dan geanticipeerd.
* Start ArmA 3 op met de "-showScriptErrors" parameter. Als er iets fout gaat, dan zie je het meteen. Na afloop kan je ook de .RPT-log controlleren (zorg dan wel dat je NIET -noLog aan heb staan)

# Eisen #
Voordat een missie gespeeld kan worden moet deze door minstens 2 man waaronder een staflid getest worden op de dedicated server. Omdat ArmA bij jou thuis anders werkt dan de dedicated server dient dit getest te worden om te controleren of alles naar wens is en draait zoals het hoort te draaien.

* Geen scenario's op Tanao ( **Tijdelijke! Kan veranderen in de toekomst** )
* Voor nu ook even genoeg zombie scenarios...
* [De ORBAT](https://en.wikipedia.org/wiki/Order_of_battle) in de template is de ORBAT, deze mag niet gewijzigd worden;
* Er mogen geen script errors zijn;
* Localities dienen gerespecteerd te worden in (custom) scripts;
* Missies dienen niet van Zeus afhankelijk te zijn. We kunnen er niet vanuit gaan dat de missie maker er is als het (nog een keer) gespeeld wordt;
* Er moet een volledige briefing in de scenario verwerkt zitten zodat ten alle tijden gelezen kan worden wat de bedoeling is;
* Bij aanvang moet er niet handmatig gekit worden. De tijd tussen start en actie wordt hiermee (vaak) onnodig opgerekt;
* Hetzelfde gaat op voor een lange reistijd;
* Laat alles wat je door ALiVE Combat Support doen waar het kan, want de AI maakt aanzienlijk minder fouten (bijna geen) dan spelers;
* Ten aller tijde niet meer dan 160 units op de server (zie: `count allUnits`);
* Triggers of scripts die een locality fout afvuren zijn een NoGo. Vandaar testen met minsten twee spelers triggers en scripts;
* Te weinig AI waardoor spelers zich gaan vervelen of het een te korte missie wordt;
* Gear mag niet iets missen of teveel hebben, je mag dit met Arsenal doen;
* AI mag niet over-powered zijn en de spelers het niet kunnen counteren of ontwijken.


# Missie naamgeving #
De naam van het scenario vereist een beetje aandacht en dit maakt het voor de staf makkelijker om te zien wat voor scenarios er zijn op welke map. Deze naam komt terug op twee plekken:
* Het bestand op de server
* De _description_ wat je ziet in-game

## Naamgeving ##
Geef je missie als volgt een naam:
* Begin met LT, dit staat vanzelfsprekend voor LowTac

Vervolgens voeg je toe:
* OP voor een vrijdagavond cooperatief scenario 
* PD voor een 'PermaDeath' scenario
* PC voor een ALiVE 'Persistent Campaign'
* FUN voor Zeus scenarios of Fun scenarios

Nu heb je LTOP, LTPD, LTPC dit geeft aan wat voor soort scenario het is. Omdat spaties niet mogen in een missienaam gebruiken we een 'underscore' _ en vervolgen we met de naam van de campagne. Daarmee sorteren we de scenarios op de server in een logische volgorde.

Bijvoorbeeld:
* LTOP_D-day

Nu je de naam van de campagne opgegeven hebt is het tijd om de missienaam neer te zetten. Wederom een '_' underscore gevolgd door de missienaam. 

Bijvoorbeeld:
* _LTOP_D-day_Omaha_


Tenslotte geef je aan welke versie het is door wederom gebruik te maken van een '_' underscore gevolgd door een 'v' en het versienummer van de missie.

Bijvoorbeeld:
* _LTOP_D-day_Omaha_v2_

Een kleine moeite om te doen, maar met een groot gevolg op het overzicht op de server. Let op! De missies met namen die niet voldoen aan deze standaard kunnen (en zullen) verwijderd worden.

## Naam in-game/lobby ##
Nu de naam is afgehandeld, dan nu de description. Dit is eenvoudig en lijkt veel op de bovenstaande voorbeeld:
* [LT-OP] D-Day Omaha (v2)

Let op!
* _[LT-OP]_ tussen die vreemde haakjes
* _D-Day Omaha_ titel + eventuele campaign
* _(v2)_ Versie nummer tussen haakjes

## Uploaden naar de server ##
Werk met versie-nummers in de titel van je scenario zodat er snel gezien kan worden welke gespeeld dient te worden en (o.a. file-locking van Windows) moet dit ook in de bestandsnaam verwerkt worden (bijv: scenario_v1.Altis.pbo scenario_v2.Altis.pbo etc) alvorens die geupload wordt naar de server. Bestanden zonder versie nummers of oude scenarios worden regelmatig van de server af gehaald.

# Referenties #
Oude referenties van _vroegâh_
+ http://forums.lowtac.nl/showthread.php?tid=27
+ http://www.tangodown.nl/forum/thread-5867.html