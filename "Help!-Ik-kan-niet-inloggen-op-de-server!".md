Het komt voor dat het vrijdag avond is, je mods zijn denk je allemaal geupdate, je hebt alle nodig mods ingeladen, je joined de server en je wordt er vanaf getrapt!

**Belangrijk!: zorg dat je arma niet opstart met de "--noLogs" parameter. Doe je dit wel, dan zal je belangrijke informatie misschien missen wat het mogelijk maakt om dit probleem te debuggen.**


Een eenvoudige reden om gekicked te worden is omdat je een mod teveel ingeladen hebt die niet mag van de server. Je krijgt dan een grote melding met onjuist keys over @addon_x/y.pb etc etc. De oplossing hiervoor is of de mod updaten (sommige mod veranderen hun keys met elke update, ACE3, TFR, AiA_TP hebben daar een handje van) of als je een mod teveel hebt uit de opstart halen.


Als je dit niet hebt en je wordt zonder reden van opgaaf weggetrapt, dan moet je in je .RPT-log kijken. Dit is een log-bestand waar ArmA 3 bijhoud wat hij allemaal doet, wat er goed en fout gaat. Deze bestanden verzamelt hij en kan je vaak hierzo vinden:
`C:\Users\$JOUW_NAAM\AppData\Local\Arma 3`

De bestandsnamen bestaat uit de naam van de applicatie (ArmA 3) en de datum+tijd wanneer ArmA 3 is opgestart. Door dit bestand te openen en vaak helemaal naar beneden te scrollen wanneer het gebeurd is zie je wat er aan de hand is.

Een veel voorkomende issue is dat je een mod niet ingeladen hebt, die krijg je vaak te zien door de melding:
>    Missing Module

>        nld_main

>        alive_main

In dit geval moet je gewoon ArmA 3 opnieuw opstarten met de missende mod erbij en dat zou dan goed moeten gaan.