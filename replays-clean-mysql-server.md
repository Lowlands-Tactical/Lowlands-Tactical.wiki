# Achtergrond
Replays nemen ontzettend veel schijfruimte in beslag. Voor platte JSON bestanden is dat niet zo'n ramp, voor Databasesjes wat meer. Dus dit moet af en toe opgeruimd worden. (Edit 20180517: En ik kom er net achter dat de server events blijft wegschrijven naar de database waardoor het automatisch opvult.)

# Voorbereidingen
Zorg ervoor dat een .json van de replay netjes gemaakt is en het doet. Deze JSON-bestanden zijn niet meer op nieuw te maken wanneer je alle events of referenties naar dat event weggooid.

# Puin ruimen
Controlleer of er scenarios zijn die niet verbogen hoeven te zijn:
* `SELECT id,missionName,map,playerCount FROM replays WHERE hidden=1;`

Maak een scenario niet meer verborgen (vervang XXX met het id):
* `UPDATE replays SET hidden=0 WHERE id=XXX;`

Als je eenmaal klaar bent met het maken van platte .json, dan wordt het tijd om de boel op te schonen. Om te beginnen, leeg het tabel:
* `TRUNCATE TABLE events`

Maak een MySQLdump voor backup:
* `$ mysqldump r3 > r3.sql`

Drop de database:
* `DROP DATABASE r3`

Creëer een nieuwe database:
* `CREATE DATABASE r3`

Import the database:
* `$ cat r3.sql | mysql r3`

Check of de website het doet.