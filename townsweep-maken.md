# TownSweep scenario maken?
Om een townsweep PD scenario te maken onderneem de volgende stappen

## description.ext
In de `Params` sectie van _description.ext_ voeg de volgend twee entries toe aan het einde:
```
  class ts_patrols_multipl
  {
    title = "Patrols MultiPlier (players * MultiPlier)";
    values[] = {0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21};
    texts[] = {"0.1","0.2","0.3","0.4","0.5","0.6","0.7","0.8","0.9","1","1.1","1.2","1.3","1.4","1.5","1.6","1.7","1.8","1.9","2","3","4"};
    default = 2;
  };
  class ts_faction
  {
    title = "Enemy Faction";
    values[] = {0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23};
    texts[] = {"CSAT","Rebels (CSAT)","AAF","Rebels (AAF)","CSAT (Tanoa)","Tanoa Rebels","Russians (VDV 76)","Russians (VDV 31)","Ukraine (95AF)","Takistani Insergents","Takistani Army","ChDkz","Sahrani Liberation Army","Russia (EMR)","Russia (Flora)","NAPA","Royal Army Corps Sahrani","Takistani Locals","PMC","African Rebels","African Army","African UN Peacekeepers","Asian Army","Asian Insurgents"};
    default = 14;
  };
```

# init-custom.sqf
Voeg de volgende regels toe aan _init-custom.sqf_:
```
call LT_fnc_town_init;

_ts_main = ["townsweep_main","Town Sweep","",{},{true}] call ace_interact_menu_fnc_createAction;
[player, 1, ["ACE_SelfActions"], _ts_main ] call ace_interact_menu_fnc_addActionToObject;

_action = ["townsweep_select_AO","Select AO","",{call lt_fnc_town_select},{call ALIVE_fnc_isServerAdmin}] call ace_interact_menu_fnc_createAction;
[player, 1,["ACE_SelfActions","townsweep_main"], _action] call ace_interact_menu_fnc_addActionToObject;

_action = ["townsweep_increase_AO","Increase AO (+100m)","",{call lt_fnc_town_increase},{call ALIVE_fnc_isServerAdmin}] call ace_interact_menu_fnc_createAction;
[player, 1,["ACE_SelfActions","townsweep_main"], _action] call ace_interact_menu_fnc_addActionToObject;

_action = ["townsweep_decrease_AO","Decrease AO (+100m)","",{call lt_fnc_town_decrease},{call ALIVE_fnc_isServerAdmin}] call ace_interact_menu_fnc_createAction;
[player, 1,["ACE_SelfActions","townsweep_main"], _action] call ace_interact_menu_fnc_addActionToObject;

_action = ["townsweep_activate_AO","Populate AO","",{call lt_fnc_town_populate},{call ALIVE_fnc_isServerAdmin}] call ace_interact_menu_fnc_createAction;
[player, 1,["ACE_SelfActions","townsweep_main"], _action] call ace_interact_menu_fnc_addActionToObject;
```

# Group Markers
Gooi dit:
```
execVM "\lt_template_base\scripts\QS_icons.sqf";
```
in _initPlayerLocal.sqf_. Sessies zullen dan minder nasty zijn en minder " _Waar ben je!?_ "

# In de 3DEN editor

* Verwijder alle REDFOR
* Verwijder alle GREENFOR
* Verwijder alle respawn punten behalve die van BLUFOR (maak er een leuke vlag van).
* Verwijder alle BLUEFOR voertuigen en crew
* Verwijder alle ALiVE modules
* Plaats alle BLUFOR units op een leuk en afgelegen stukje waar nooit iemand komt.

Briefing kan je dmv modules doen of briefing.sqf aanpassen.

Na dit gedaan te hebben kan je in de editor een standaard factie en wapenset voor BLUFOR en kies in description.ext een vijandige factie uit kiezen.