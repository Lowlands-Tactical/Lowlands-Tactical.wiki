### Missie Template?

De missie template is een scenario die het minimale aan benodigdheden in de missie verwerkt heeft zodat dit als basis dient voor de scenarios die wij hier binnen LT spelen.

Een missie maken is zwaar, het kost tijd en veel van de handelingen doe je handmatig en is daarmee onderworpen aan menselijke fouten, iets wat het speelplezier op een vrijdag avond teniet kan doen. Om veel van deze problemen weg te nemen is er een template gemaakt die het maken van een missie makkelijker moet maken en veel van het moeilijke werk waar het vaak fout mee kan gaan uit handen neemt.
<p align="center">
<b>Snelkeuze</b><br>
<i><sup>Klik op een hoofstuk om er direct naar toe te springen</sup></i><br>
<a href="https://github.com/Lowlands-Tactical/Lowlands-Tactical/wiki/Missie-Template#Downloaden-van-het-template">Downloaden</a> |
<a href="https://github.com/Lowlands-Tactical/Lowlands-Tactical/wiki/Missie-Template#Inhoud">Inhoud</a> |
<a href="https://github.com/Lowlands-Tactical/Lowlands-Tactical/wiki/Missie-Template#Attributes">Attributes</a> |
<a href="https://github.com/Lowlands-Tactical/Lowlands-Tactical/wiki/Missie-Template#Permadeath">Permadeath</a> |
<a href="https://github.com/Lowlands-Tactical/Lowlands-Tactical/wiki/Missie-Template#UPSMON">UPSMON</a> |
<a href="https://github.com/Lowlands-Tactical/Lowlands-Tactical/wiki/Missie-Template#Gear">Gear</a> |
<a href="https://github.com/Lowlands-Tactical/Lowlands-Tactical/wiki/Missie-Template#Gear-Voertuigen">Gear Voertuigen</a>
<br><br>
</p>

***

### Downloaden van het template
Download de template van onze GitHub: [https://github.com/Lowlands-Tactical/LT_Template_3G.VR](https://github.com/Lowlands-Tactical/LT_Template_3G.VR)

[Voor een directe link naar een alles omvattende ZIP-bestand klik hier!](https://github.com/Lowlands-Tactical/LT_Template_3G.VR/archive/master.zip)

En plaats deze in je MPMissions of Missions mapje in je ArmA 3 profiel, dit profiel vind je meestal hier:
* _C:\Users\INLOG-NAAM\Documents\Arma 3 - Other Profiles\SPELERNAAM\_

Scenarios in MPMissions dien je bij te werken vanuit de Multiplayer Editor. Dit krijg je door de editor te openen en onder het menu "Play" de optie "Play in Multiplayer" te selecteren. Dit is een vereiste omdat de scripts in de template niet goed omgaan in single-player.
<br><br>
<p align="center">
  <img src="http://i.imgur.com/GtBH7Ki.png">
<br><br>
  <sup>Pak de folder in je .ZIP uit in je Arma 3 Missiefolder</sup>
</p>

De naam van dit mapje is opgedeeld uit twee delen **Alles voor de punt** & **Alles na de punt**. Alles voor de punt is de titel van het scenario. Dit moet beginnen met "LT_". Spaties zijn verboden, dit moeten underscores (_) zijn. Alles achter de punt in de titel is het eiland. Verneuk dit gedeelte en je ziet de scenario niet meer terug in de editor noch op de server. 

<details>
  <summary>Klik hier voor een lijst met beschikbare eilanden</summary>

| Eiland | Extensie | Eiland | Extensie | Eiland | Extensie |
| --- | --- | --- | --- | --- | --- |
| Altis | .Altis |Rosche 2.0 | .WL_Rosche | Desert | .Desert_E | Kulgojev | .cain |
| Stratis | .Stratis | Virolahti | .vt7 | Takistan | .Takistan | Al Rayak | .pja310 |
| Tanoa | .Tanoa |  Porto | .Porto | Zargabad | .Zargabad | Proving Grounds | .ProvingGrounds_PMC |
| Livonia | .Enoch |  Utes | .Utes | Shapur | .Shapur_BAF | Bukovina | .Bootcamp_ACR |
| Rahmadi | .intro |  Chernarus (Autumn) | .Chernarus | Bystrica | .Woodland_ACR |
| Sahrani | .Sara |  Chernarus (Summer) | .Chernarus_Summer | Takistan Mountains | .Mountains_ACR |
| Southern Sahrani | .SaraLite | Chernarus (Winter) | .Chernarus_Winter| Malden | .Malden |
| United Sahrani | .Sara_DBE1 |  Chernarus 2020 | .cup_chernarus_a3| Everon | .eden |
| Desert Island | .Desert_Island | Hellanmaa | .hellanmaa | Hellanmaa (winter)| .hellanmaaw |
  
</details>

### Inhoud
Met het moeilijkste uit de weg kan je nu aan de slag met de missie maken!
<br><br>
<p align="center">
  <img src="https://i.imgur.com/6nmS9TU.jpg">
<br><br>
  <sup>Het template gezien vanuit de VR omgeving</sup>
</p>

Van links naar rechts:
* Linksonder een set van 4 ALiVE modules nodig voor ALiVE en zodat het stats gaat bijhouden
* Daarboven vind je twee briefing modules om een missie en de setting op te schrijven. Mag je dit te beperkend vinden, dan kan je briefing.sqf bijwerken naar wens.
* Daar boven zijn 3 secties/groepen en een command en control group en de daarbij behorende voertuigen
* Links daarvan is een respawn marker als een Nederlandse vlag, deze zie je pas als je naar de map gaat.
* Linksboven is een texture helper met de LowTac logo, erin gezet om te testen. Kan je weghalen.
* Midden in de screenshot zie je 2 modules en een trigger, dit is niet vereist, maar je kan door de trigger vergroten, verkleinen of te draaien het gebied afbakenen waar de missie is.
* De rechterhelft wordt in gebruik genomen voor ALiVE Combat Support. De middelste spawned artillerie, middelste vertelt wanneer ze respawnen, hoe vaak en welke item je nodig hebt om het te kunnen gebruiken. De bovenste rij van 3 * modules zijn transport (linker 2) en CAS (rechts)
* Helemaal onderin is de ZEUS module voor de missiemaker/server-admin

Verplaats alles behalve de modules links-onder naar daar waar je ze wil hebben. Zoek een leuke plek om te respawnen, zoek een leuke plek voor een ammobox etc etc. Gooi je vijanden en burgers neer met ALiVE of doe het handmatig en je hebt je missie gemaakt.

***

Lowlands Tactical (LT) moet met z'n tijd mee. Waar de voorgaande templates de bedoeling hadden om het werk van de missiemaker lichter te maken en een standaard van LT en consistentie in de missies te krijgen, veranderde alles toen de 3DEN editor werd vrijgegeven. De oude templates en de bijbehorende scripts zijn hiermee overbodig gemaakt en verwarrend voor de paar missie makers die niet doorgewinterd in de esotherische wijsheden van de vele bestanden die ArmA 3 vereist wat leidde tot de nodige frustratie en verhitte discussies. Daarmee zijn er ook andere zaken die beter konden, reden genoeg om een nieuwe template maken.

Deze derde generatie template is met het volgende in het achterhoofd gemaakt:
* Zoveel mogelijk moet vanuit de 3DEN ingesteld en gemaakt kunnen worden. Bij wijze van uitzondering hoeft de missiemaker in enkele gevallen de bestanden van de template bij te werken.
* De template moet een LT standaard en structuur bieden waar alle soldaten met een vaste loadout, frequenties en organisatie structuur aanbieden. Aan de andere kant moet het flexibel genoeg zijn dat een missiemaker ervoor kan kiezen de radios aan TFR over te laten en de spelers te laten spelen als Russen of vrijheidsstrijders. Zelfs zover gaan dat de wapens en magazijnen van de standaard loadout aangepast kunnen worden.
* Om een langzaam evolueerende loadout van de verschillende units retroactief van kracht te laten zijn moet de template "Future Proof" zijn.
* Aanpassingen aan de template moeten backwards compatible zijn zodat wijzigingen aan de template ook effect hebben op de oude scenarios zonder dat deze aangepast hoeven te worden.
* Zoveel mogelijk instellingen moeten uit de handen van de missiemaker genomen worden. Deze moet of vanuit de template of vanuit de server geregeld worden.

Het is om deze redenen dat de template is opgesplitst in twee gedeeltes:
* De mod met daarin alle nodig opstart scripts, instellingen en loadouts van de soldaten.
* De template voor missiemakers met daarin referenties naar de mod.

Daarom zit er een "lt_template_base.pbo" in de @lt_units modset. ([De broncode hiervan kan je hier vinden](https://github.com/Lowlands-Tactical/LT_Template_Base)) Verder zijn ACE modules niet meer nodig omdat dit vanuit de server is ingesteld en niet het scenario. Een wijziging in het beleid binnen LT ten aanzien van de scenarios kunnen daarmee of alle scenarios die deze template draaien gespeeld worden.

***

### Attributes
Er worden 3 concepten met de 3G template geïntroduceerd:
* Camo: het mogelijk maken voor alle eenheden van spelers de camo te bepalen
* TFR: Aanbieden de LT standaard te gebruiken of dit aan TFR over te laten hoe die dit doet
* Rollen: Er kan per unit voor spelers een rol aangewezen worden met een van te voren bepaalde loadout

**Het wordt geadviseerd om dit te hanteren, maar het hoeft niet.** Als je zelf in 3DEN een loadout maakt en iemand mist een deel van de apparatuur om effectief de klus te klaren of TFR doet niet 100% wat je wil, dit is dan jou.

Deze 3 aspecten zijn in 3DEN te behandelen.

Na het openen en hernoemen van je template kan je de camo instellingen aanpassen in de "General Attributes" van het scenario
<br><br>
<p align="center">
  <img src="https://i.imgur.com/UpGOjF8.png">
<br><br>
  <sup>General Atrributes menu</sup>
</p>

Bij het openen hiervan krijg het volgende te zien:
<br><br>
<p align="center">
  <img src="https://i.imgur.com/MMGpeQg.jpg">
<br><br>
  <sup>Het General attributes menu geopened</sup>
</p>

Zoals je kan zien is bovenaan een nieuwe sectie erbij gekomen genaamd Lowlands Tactical: Scenario Settings

* Choose Camouflage: Dit stelt de missiemaker in staat alle spelers een bepaalde uniform, vest, helm en rugzak toe te kennen.
* Mission TFR settings: Hier hoeft niet aangezeten te worden.

Verder zijn er de nodige invoervelden die niet meer via description.ext gaan. Alle velden met *** in de inhoud dienen door de missiemaker vervangen te worden met een passende tekst relevant tot de scenario.

Voor elke eenheid bestemt voor spelers zijn ook twee nieuwe velden bijgekomen.
<br><br>
<p align="center">
  <img src="https://i.imgur.com/mzculYU.jpg">
<br><br>
  <sup>De nieuwe velden</sup>
</p>

Als eerste kan de rol van de betreffende eenheid gekozen worden. Tijdens het starten van de scenario zal de speler de toegekende loadout krijgen. Door de "exclude" aan te vinken geef je aan dat de betrefende eenheid niet valt onder de globale camo selector. Dit is bijv handig voor snipers, crew of andere units waar dit niet direct van toepassing is.

Met deze twee opties gepresenteerd geeft dit de missiemaker wat vrijheid. Zo kan de missiemaker ervoor kiezen om zelf handmatig alle units een loadout te geven, maar wel de camo globaal te laten bepalen. 
* Hiervoor kiest deze dan bij de attributen van de scenario de camo van keuze, maar geeft met EDEN/Arsenal de unit een specifieke loadout. De template respecteerd dit, gooit de items en magazijnen in een nieuw jasje en klaar.
* De missiemaker wil dat iedereen bad-ass bandana's draagt en korte broeken omdat we NL gesteunde guerilla's zijn in een banane republiek: Camo uit, rollen aan.
* De missiemaker wil eigenlijk geen van beide en wil alles zelf instellen: Dan zet ie alles uit en harm no foul.

Het framework erom heen is tamelijk flexibel en is in staat om de missiemaker voor allerlei scenarios het 1 en ander te voorzien. De template heeft op dit moment een standaard lichte infanterie peloton zoals we die binnen LT hanteren staan, hier kan inspiratie of voorbeeld uit geput worden.



***

### Permadeath
De template staat standaard ingesteld om te respawnen op de Nederlandse-vlag marker die je op de kaart ziet. Deze omzetten naar een PermaDeath/Dood=Dood scenario is kinderlijk eenvoudig geworden dankzij de editor.

Ga naar Attributes -> Multiplayer en ga dan naar de Respawn sectie:
<br><br>
<p align="center">
  <img src="https://i.imgur.com/mzculYU.jpg">
<br><br>
  <sup>Respawn sectie van het MP Attributes menu</sup>
</p>

Zet Respawn op "Switch to Spectator. Rulsets op "Mission fail when everyone is dead" en "ace_spectator".

***

### UPSMON
We hebben het [UPSMON script](http://www.armaholic.com/page.php?id=21935) geport naar de @Template_Base mod. Met deze modules kun je patrouilles laten lopen in een gebied zonder dat je waypoints hoeft neer te zetten. De patrouilles zijn volledig dynamisch en verbeteren de standaard AI van ArmA **aanzienlijk**.

De UPSMON modules staan onder 'Modules (F5) > Lowlands Tactical Modules' in de 3DEN editor.

Om met UPSMON te werken moet je als eerste de UPSMON Main Module plaatsen. Deze zorgt dat alle hoofd-settings worden geladen van UPSMON. In de module kun je diverse dingen aanpassen. De omschrijvingen daarvan worden als tooltip weergeven als je je muis erboven houdt. Het is eigenlijk niet nodig om de instellingen van deze module aan te passen aangezien daar al door de mensen van UPSMON goed is over nagedacht.

Wel is de debug optie zeer handig. Deze zet je aan door de UPSMON Main Module te openen (dubbel klikken met linker muisknop) en vervolgens 'Debug On/Off' op Enabled te zetten. De debug optie zorgt ervoor dat je kunt zien waar de patrouilles lopen en geeft de routes die de groepsleiders lopen.

**Patrol Module**<br>
Plaats een ellipse- of rectangle-marker op de kaart dat aangeeft in welk gebied jij de patrouilles wilt laten lopen. ArmA geeft die marker een naam en die naam moet je nu even onthouden of kopiëren. Vervolgens plaats je de UPSMON Patrol Module. Open de Patrol module en plak of vul de markernaam in het daartoe bestemde veldje markerName. Binnen de patrol module zijn diverse instellingen die je kunt aanpassen. Ik zal hieronder de meest gebruikte/voorkomende opties bespreken.

|       Naam      |          Functie        |
|   ------------- |      -------------     |
| Nofollow | De patrouille zal alleen binnen het marker-gebied de vijand volgen. |
| Random     | Laat UPSMON de groep willekeurig in het gebied plaatsen. Er zijn 4 opties: `Willekeurige posities in het volledige gebied, In willekeurige gebouwen op de hoogst mogelijke plek. (Handig voor snipers)`, `In willekeurige gebouwen op de begane grond. (Als je een CQB missie wilt doen)` en `In willekeurige gebouwen zonder vookeur van hoogte.` Als je een van de laatste drie opties hebt gekozen is het aangeraden om de optie No Waypoints aan te zetten en dan te kiezen voor de laatste optie.   |
| No Waypoints            | De groep krijgt geen waypoints totdat de vijand is ontdekt.                  |
| Fortify          | De groep zal het dichtstbijzijnde gebouw ingaan en daar stelling nemen.           |
| NoSmoke        | De vijand gooit geen rookgranaten           |

Na dat de patrol module naar wens is ingesteld, Plaats een groepje infanterie binnen de marker en synchroniseer de groepsleider van de groepje aan de UPSMON Patrol Module. Synchroniseren doe je door rechtermuisknop op de groepsleider te doen en dan Connect > Sync to... ([voorbeeld](https://community.bistudio.com/wiki/File:3den_entityMenuConnect.jpg)) te doen. Je krijgt dan een blauw lijntje die je vervolgens kunt vast zetten aan de UPSMON Patrol Module. De groepsleider is nu met de UPSMON Patrol Module gesynced.
<br><br>
<p align="center">
  <img src="http://i.imgur.com/5HIMTGx.png">
<br><br>
  <sup>Voorbeeld van het eindresultaat</sup>
</p>

**Garrison Module**<br>
We hebben het [GARRISON script](http://www.armaholic.com/page.php?id=22522) van zorilya geport naar de @Template_base mod. Deze module zorgt ervoor dat de AI meer realistisch is bij CQB gevechten. Het script plaatst eenheden in gebouwen en laat ze ook door gebouwen patrouilleren waardoor je echt het gevoel krijgt dat je elk raampje en deurtje en gebouwtje moet checken.

De Garrison Module kun je vinden onder Modules (F5) > Lowlands Tactical Modules.

Hieronder de stappen!
1. Plaats de Garrison Module op de kaart
2. Stel de Garrison Module in
De garrison module is al ingesteld met een aantal standaard waardes. Indien je deze wilt aanpassen staat hieronder een uitleg wat de velden doen:

|       Naam      |          Functie        |
|   ------------- |      -------------     |
| Radius | Hoe groot het gebied is waarin de groep in gebouwen geplaatst kan worden. |
| Stationary     | ftp://games.lowtac.nl  |
| Occupy percentage | Blijven de eenheden op hun plekje of mogen ze rondlopen/van hun plek weggaan.              |
| Maximum           | Hoeveel procent kans er is dat een eenheid in een gebouw wordt geplaatst (van 0 - 100). |
| Warping       | Moeten de eenheden naar hun gebouwpositie lopen of worden deze daar direct geplaatst? |
| CQC AI       | Een verbetering op de AI waarbij de AI echt CQC tactieken gaat gebruiken om de tegen de vijand te vechten.|

3. Plaats groep en sync deze aan de Garrison Module<br>
Plaats de groep op de kaart en synchroniseer deze aan de Garrison module. Let op; je kunt meerdere modules gebruiken, maar een groep kan maar aan 1 garrison module gesynchroniseerd zijn.

**Defense Module**<br>
De defense module is een module in de lowlands tactical template waarmee je een verdedigings positie/objective kunt maken. Volg de onderstaande stappen of kijk deze [uitleg](https://www.youtube.com/watch?v=suEWERtfPpI).

1. Plaats een Trigger<br>
Plaats een trigger en stel deze in zoals jij dat wilt. Houd wel het vinkje "repeatable" uit; we willen niet dat de defense module meerdere malen wordt geactiveert.

2. Plaats de Defense Module (F5 --> Lowlands Tactical Modules)

3. Sync de **Defense Module** met de **Trigger**

4. Stel de Defense Module in<br>
Stel de module in zoals jij dat wilt. Hieronder is een nadere uitleg van de beschikbare velden te vinden.

| Naam | Functie |
| ------------- |------------- |
| MarkerName | Indien een marker is geplaatst welke de verdedigingspositie aangeeft vul je die hier in. De marker kan zowel een gebied zijn (rectangle/ellipse) of een normale "icon". Indien het veld is leeggelaten wordt de positie van de module gebruikt. |
| Defense area size | Vul de grootte van het verdedigingsgebied in. Het verdedigingsgebied is het gebied waar de vijand naartoe trekt. Dit werkt in combinatie met de marker. Als de marker een ["icon"](https://community.bistudio.com/wiki/setMarkerShape) is, of het veld markername is leeggelaten moet bij dit veld een getal worden ingegeven. |
| Faction | De factie die is geselecteerd wordt door de module gespawnt. |

<details>
  <summary>Custom Faction</summary>
  
Indien er word gekozen voor Custom is het mogelijk om een eigen factiecompositie te maken. De array is als volgt opgebouwd:
  
```sqf
LT_Custom_units = [];
LT_Custom_car = [];
LT_Custom_ifv = [];
LT_Custom_tank = [];
LT_Custom_heli = [];
LT_Custom = [LT_Custom_units,LT_Custom_car,LT_CUstom_ifv,LT_Custom_tank,LT_Custom_heli];
```
Voeg deze dan vervolgens in de [init-custom.sqf](https://github.com/Lowlands-Tactical/LT_Template_3G.VR/blob/master/init-custom.sqf) van de missie.
</details>

| Naam | Functie |
| ------------- |------------- |
| Amount of waves | Hoeveel waves de defense module zal starten/spawnen. Indien per wave een compositie moet worden gespawnt dan moet hier -1 ingevuld worden. |
| Time between waves | De tijd tussen de golven/waves in. Indien de tijd random moet zijn dan kan de minimum waarde en de maximum waarde worden ingevuld met een komma ertussen zoals dit: `30,60` |
| Amount of infantry/vehicles/air groups per wave | Amount of infantry/vehicles/air groups per wave. |

<details>
  <summary>Aangepaste Compositie</summary>
  
Als bij **Amount of waves** -1 is ingegeven is het mogelijk om zelf een compositie te maken van de spawns per wave. Indien er drie waves moeten worden gespawnt moet er bij alle velden (inclusief Amount of rounds per barrage) aantallen gescheiden door komma's ingevuld worden. Verder is het nog zo dat als in een wave -1 wordt ingegeven er een random aantal zal worden gespawnt. Zie ook de [uitleg](https://www.youtube.com/watch?v=suEWERtfPpI) voor meer informatie hierover.
  
```Voorbeeld composities:
Infantry: 		2,2,2
Cars: 			0,1,0
Mechanized: 		0,0,1
Armor: 			0,0,0
Airvehicles: 		0,0,0
Artillery rounds: 	3,0,3

Voorbeeld met random spawns:
Infantry: 		-1,-1,4
Cars: 			 0,-1,0
Mechanized: 		 0, 0,1
Armor: 			 0, 0,0
Airvehicles: 		 0, 0,0
Artillery rounds: 	 3, 0,3
```

Voeg deze dan vervolgens in de [init-custom.sqf](https://github.com/Lowlands-Tactical/LT_Template_3G.VR/blob/master/init-custom.sqf) van de missie.
</details>

| Naam | Functie |
| ------------- |------------- |
| Groupsize of infantry groups | De groepgrootte van een infanterie groep. |
| Fly height of helicopter | De vlieghoogte van de helicopters. Minimumwaarde is 100. |
| Minimum/Maximum spawn distance | De minimum en maximum spawn afstand vanaf de verdedingspositie. |
| Direction of attack | 3 mogelijkheden om te bepalen waar de vijand vandaan zal komen. `Module direction` (De kant waar de module naartoe wijst is de kant waar de vijand vandaan komt) `Random Direction` (Simuleert dat de vijand van alle kanten komt behalve als tussen de minimum en maximum afstand water te vinden is. `Markers` (Hiermee kan worden aangegeven per eenheidstype waar deze moeten worden gespawnt) |
| Infantry/Vehicle/Airvehicles spawn markers | Indien bij direction of attack wordt gekozen voor de optie markers dienen hier de markers ingevuld te worden. Het is mogelijk om meerdere markers in te voeren. Doe dat door de markers te scheiden met een komma. Voorbeeld `infy1,infy2,infy3` |
| Group behaviour/speed | Werkt hetzelfde als met waypoints. Zie daarvoor de BIS [Wiki](https://community.bistudio.com/wiki/2D_Editor:_Waypoints) |
| Artillery enabled | Zet de artillerie aan |
| Type of artillery | Het type artillerie dat zal worden gebruikt. |
| Amount of rounds per barrage | Aantal rounds per golf/wave van de defense module. |
| Delay between rounds | De tijd tussen de neerslagen van de rounds. |
| Playerdamage | Of de artillerie schade moet doen aan spelers of niet. Dit is geldt dan alleen voor directe schade aan spelers. |

**Additionele info**<br>
Er is een mogelijkheid om het huidige wave-nummer op te vragen via script. Daarvoor is het belangrijk dat je de module een naam geeft. Als je de module open hebt; klik je het tabje "System: Init" open. Daar staat het veld "Variable Name". Vul daar een naam in bijvoorbeeld `defmod`. Zie het plaatje hieronder.
<br><br>
<p align="center">
  <img src="http://i.imgur.com/herfFHK.png">
<br><br>
  <sup>Variablename.</sup>
</p>

Als je dat hebt gedaan kun je vervolgens met de volgende code het wave-nummer ophalen:

`defmod getVariable ["LT_DefenseWave",0]`

Wil je dat bij elke nieuwe wave een functie wordt getriggerd? Gebruik dan een [Public variable eventhandler](https://community.bistudio.com/wiki/addPublicVariableEventHandler). In [init-custom.sqf](https://github.com/Lowlands-Tactical/LT_Template_3G.VR/blob/master/init-custom.sqf) vul je dan volgende code in:

	_mijnWaveFunctie = {
		_var = _this select 0;
		_value = _this select 1;
		_waveno = _value select 0;
		_logic = _value select 1;
		_loc = nearestLocation [(getpos _logic), ""]; 
		hint format ["Golf %1 is onderweg naar %2", _waveno, _loc];
	};
	"LT_DefenseWave" addPublicVariableEventHandler {[_this select 0, _this select 1] call _mijnWaveFunctie;};

Hiermee wordt telkens als er een nieuwe wave start de functie `_mijnWaveFunctie` gestart. Deze laat vervolgens een hint in het scherm van alle spelers tonen met daarin welke golf is gespawnt en welk gebied zij naartoe gaan.

**Addaction Module**<br>
De Module is volledig instelbaar binnen het command [addaction](https://community.bistudio.com/wiki/addAction) wat binnen ArmA 3 beschikbaar is. Het voordeel van de module is dat localities volledig door de missiemaker kunnen worden ingesteld, waardoor er veel scriptwerk kan worden omzeild. Een AddAction maken voor een missie maakt de missie dynamischer en geeft de missiemaker meer invloed op gebeurtenissen. Daarnaast kan een AddAction ook zorgen voor meer diepgang en inleving in het scenario.

1. Plaats de module
2. Sync aan object indien van toepassing
3. Stel de module in
<br><br>
<p align="center">
  <img src="http://i.imgur.com/2emKVEH.png">
<br><br>
  <sup>AddActionModule</sup>
</p>

**Uitleg van de velden**<br>
| Naam | Functie |
| ------------- |------------- |
| Title | De tekst die hier wordt ingevuld is de naam van de action |
| Handle | Hier zijn drie opties mogelijk: Script, File of Function. |
<details>
<summary>Handle Opties</summary>
Script: De module voert het scriptje uit wat bij het veldje "script" is ingevuld.<br>
File: De module voert een bestandje uit welke bij het veldje "script" is ingevuld.<br>
Function: De module voert een functie uit welke bij het veldje "script" is ingevuld.
</details>

| Naam | Functie |
| ------------- |------------- |
| Script | Vul hier de functie of bestandsnaam in als je bij "Handle" File of Function hebt geselecteerd. Indien je Script hebt geselecteerd vul dan hier het scriptje in dat moet worden uitgevoerd als de AddAction wordt gedaan. |
| Arguments | Eventuele arguments die je nodig hebt bij het uitvoeren van het script/functie/file. |
| Visible for | Voor wie is de addaction zichtbaar? Dit kan een side zijn, maar kan ook iedereen zijn. **Let op:** er is een bijzondere optie toegevoegd; de optie **Player**. Deze zorgt ervoor dat de player als object wordt gezien. In dat geval hoe je dus niet een object te syncen, speler is het object. |
| Remove action after use | Als de addaction is uitgevoerd, bij wie moet dan de optie om de addaction nogmaals uit te voeren worden verwijderd? |
| Optional parameters | Voor de optional parameters verwijs ik naar de [wiki van BIS](https://community.bistudio.com/wiki/addAction). |

**Cleanup Module**<br>
De cleanup module is bedoeld om units van een bepaalde factie in een marker op te ruimen wanneer een trigger afvuurt. Deze module is handig voor het opruimen van units die dmv de unit-spawners en autozone's gespawned worden. Deze modules vereist de volgende twee parameters in tekst en gescheiden door comma's: 

* Naam van de marker
* Sides die verwijderd moeten worden (hint: geaccepteerde sides staan in de hint van de velden).

**ACEX Fortify**<br>
Voor missiemakers is er een middel beschikbaar voor spelers zelf hun eigen fortifications neer te zetten dmv van de ACEX Fortify. ACEX Fortify bestaat uit twee delen:

* Het gereedschap voor de spelers ("ACE_Fortify")
* Enablen op de server

*Belangrijk:* Het is belangrijk om te weten dat dit alles na init plaats vindt. Dit doet het niet goed in unscheduled space. Ergo: gooi het in de _init-custom.sqf_ of erna in _init.sqf_.

1) Geef om te beginnen de spelers die het nodig hebben de hamer door het object "ACE_Fortify" toe te voegen. Je kan er iedereen 1 geven door `player addItemToVest "ACE_Fortify";` aan het einde van _init.sqf_ te pasten. Of je kan een item dmv _customgear.sqf_ vervangen of als het echt niet anders kan met Arsenal je units kitten, maar dit is niet aangeraden.

2) **Enkel op de server uitvoeren:** `missionNamespace setVariable ["acex_fortify_fortifyAllowed", true, true];` om Fortify aan te slingeren. Dit kan met een trigger met het vinkje 'Server only' oid of dit tussen een `if (isServer) then {}` zetten.

3) **ENKEL DE SERVER** moet iets als de volgende uitvoeren:

`[west, 100, [["Land_BagFence_01_Long_green_F", 5], ["Land_BagBunker_01_Small_green_F", 15], ["Land_BagBunker_01_large_green_F",30], ["CUP_B_ZU23_CDF",60] ]] call acex_fortify_fnc_registerObjects;`

Parameters:
* side
* budget
* Array van arrays met van `[Object, prijs]`

Pas dit naar wens aan.

4) Om ACEX Fortify uit te zetten voer het volgende **op de server uit**: `missionNamespace setVariable ["acex_fortify_fortifyAllowed", false, true];`.

Ter referentie, zie de _init.sqf_ van Prettig Dronken v3: https://github.com/Ligthert/LT_A3_MPMissions/blob/master/LTPD_Prettig_Dronken_v3.Napf/init.sqf#L37

***

### Gear
Via het bestandje [customGear.sqf](https://github.com/Lowlands-Tactical/LT_Template_3G.VR/blob/master/customGear.sqf) dat in de missie template te vinden is kun je variabelen aangeven waarmee je de standaard wapens/uitrusting/magazijnen kunt aanpassen naar jouw wens. Je kunt [hier](https://gist.github.com/WhistleTDNL/0b400e55c994a35db444d5ddce8dee76)  zien welke variabelen dat zijn en wat de default waarde is, en de rollen die daarbij horen. Daarnaast kun je in  [setGear.sqf](https://github.com/Lowlands-Tactical/LT_Template_Base/blob/master/gear/setGear.sqf) nog verder inzoomen  welke rollen bij welke variabelen horen.

De template is zo gemaakt dat bij de initialisatie van de missie eerst wordt gechecked of er variabelen zijn ingevuld in 'customGear.sqf'. Indien dat niet zo is dan worden de standaard waardes gepakt die in de template zijn vastgesteld. Om het even in puntjes uit te drukken:

1. 'customGear.sqf'

2. Template defaults


In het voorbeeld dat ik ga gebruiken verander ik de standaard primary wapen (Dimaco) voor een MX. Daarvoor gebruik ik Arsenal, want met behulp van Arsenal kun je de classnames van wapens snel uit ArmA halen. Indien je dat niet handig vindt kun je altijd [op de wiki van BIS](https://community.bistudio.com/wiki/Arma_3_Assets) kijken of [op de website van CUP](http://friedenhq.org/tmp/CUP_Class%20List/classlist.html) om de classnames van wapens en de daarbij behorende magazijnen te zoeken. Heb je dat laatste gedaan volg dan stap 1 en ga daarna verder vanaf stap 5.

1. Start ArmA 3 op en open de editor. Open je missie.

2. Selecteer een van de soldaten en doe rechtermuisknop. Selecteer dan "Edit loadout".
<br><br>
<p align="center">
  <img src="http://i.imgur.com/vs19qZU.png">
<br><br>
  <sup>Rechtermuiskop op de unit brengt het menu naar voren</sup>
</p>

3. Eenmaal in Arsenal aangekomen klik ik op het desbetreffende wapen dat ik wil gebruiken in de missie (De MX). Vervolgens klik ik op "EXPORT". Daarmee wordt de huidige gear van de soldaat naar het klembord geplaatst.
<br><br>
<p align="center">
  <img src="http://i.imgur.com/BxHf3fv.png">
<br><br>
  <sup>BIS Virtual Arsenal</sup>
</p>

4. Open je favoriete texteditor en doe CTRL + V (Plakken). Je krijgt nu een loadout script te zien, met daarin de classnames van de loadout van het soldaatje:
<br><br>
<p align="center">
  <img src="http://i.imgur.com/awtKhTg.png">
<br><br>
  <sup>Geplakte loadout in Notepad++</sup>
</p>

5. Het wapen dat ik wil veranderen heeft de classname "NLD_MX" en staat vermeld bij regel 34:
`this addweapon "NLD_MX"`

_**Let op! Omdat ik het wapen ga veranderen moet je ook rekening houden dat de munitie misschien ook moet worden verandert. Zoek deze er dus ook bij! (Ik laat het in dit voorbeeld buiten beschouwing)**_

6. Ga naar de missie-map in ‘Mijn documenten’ (zie eerste post van Sacha van dit topic) en open het volgende bestandje:`customGear.sqf`<br>
7. Zoek in het hierna genoemde excel-bestandje naar het primaire wapen (of wat je wilt veranderen). Dat is in dit voorbeeld de volgende variabele lt_template_rifle.<br>
8. Zet de variabele lt_template_rifle in het bestandje "customGear.sqf", vervolgt door een = -teken en zet dan de classname die je hebt gevonden via Arsenal of via de eerder genoemde websites er achter. Als laatste doe je ; om de regel af te sluiten.

Het moet er dan zo uit komen te zien:
`Lt_template_rifle = “NLD_MX”;`

***

### Gear Voertuigen
Het is nu ook mogelijk om gear toe te voegen aan de inventory van voertuigen en ammoboxen. Als je een voertuig plaatst in de editor kun je in de attributes van dat voertuig het type rol selecteren.
<br><br>
<p align="center">
  <img src="http://i.imgur.com/UpYck0k.png">
<br><br>
  <sup>Voertuigen Gear selectie</sup>
</p>

De gear is gekoppeld aan de gear die in de Lowtac Gear/Items settings module of customGear.sqf is ingevuld. Dus als je wat wijzigd in de gear settings, wordt dit ook meegenomen in de ammobox of voertuig.