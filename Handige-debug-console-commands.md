# Gamefaces
## Genees een speler volledig (target)
> [objNull, player] call ace_medical_fnc_treatmentAdvanced_fullHealLocal;

# Fun
## Schiet units om je heen weg (local)
> player addEventHandler ["Fired", { _missile = _this select 6; _objects = nearestObjects [player, ["Man"], 100]; _objects deleteAt (_objects find player); _object = selectRandom _objects; _object attachTo [_missile,[0,0,0]]; [_object,true] remoteExec ["allowDamage",0]; }];