# Achtergrond
Replays nemen ontzettend veel schijfruimte in beslag. Voor platte JSON bestanden is dat niet zo'n ramp, voor Databasesjes wat meer. Dus dit moet af en toe opgeruimd worden.

# Voorbereidingen
Zorg ervoor dat een .json van de replay netjes gemaakt is en het doet. Deze JSON-bestanden zijn niet meer op nieuw te maken wanneer je alle events of referenties naar dat event weggooid.

# Pruning
Check if there are any hidden scenarios that might need unhiding:
* `SELECT id,missionName,map,playerCount FROM replays WHERE hidden=1;`

Unhide it if needed:
* `UPDATE replays SET hidden=0 WHERE id=XXX;`

Check hoeveel records er genuked moeten worden:
* `SELECT COUNT(*) FROM events WHERE replayId in (select id from replays where hidden=1);`

Nuke the events, maak thee of koffie:
* `DELETE FROM events WHERE replayId IN (SELECT id FROM replays WHERE hidden=1);`

Het kan zijn dat de MySQL server barfed over max-locked-tables oid, je kan dan het aantal records limited:
* `DELETE FROM events WHERE replayId in (select id from replays where hidden=1) LIMIT 250000;`

Drop de table:
* `DROP TABLE events`

Maak de table opnieuw:
* `iets`

Maak een MySQLdump voor backup:
* `$ mysqldump r3 > r3.sql`

Drop de database:
* `DROP DATABASE r3`

Creëer een nieuwe database:
* `CREATE DATABASE r3`

Import the database:
* `$ cat r3.sql | mysql r3`

Check of de website het doet.