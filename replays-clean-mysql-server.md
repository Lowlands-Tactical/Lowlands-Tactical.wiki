# Achtergrond
Replays nemen ontzettend veel schijfruimte in beslag. Voor platte JSON bestanden is dat niet zo'n ramp, voor Databasesjes wat meer. Dus dit moet af en toe opgeruimd worden.

# Voorbereidingen
Zorg ervoor dat een .json van de replay netjes gemaakt is en het doet. Deze JSON-bestanden zijn niet meer op nieuw te maken wanneer je alle events of referenties naar dat event weggooid.

# Pruning
Check if there are any hidden scenarios that might need unhiding:
	`SELECT id,missionName,map,playerCount FROM replays WHERE hidden=1;`

Unhide it if needed:
	`UPDATE replays SET hidden=0 WHERE id=XXX;`

Nuke the events, make tea, get coffee:
	`DELETE FROM events WHERE replayId IN (SELECT id FROM replays WHERE hidden=1);`