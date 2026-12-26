# Projectplan – SKE Girls Digitale Trainersassistent

## Doel
Een centrale, gebruiksvriendelijke werkruimte voor trainers van SKE Girls. Het project wordt afzonderlijk ontwikkeld van de bestaande evaluatie-app. De huidige evaluatie-app blijft onaangeroerd totdat een integratie expliciet wordt voorbereid en goedgekeurd.

## Principes
- Geel/blauwe SKE Girls-huisstijl, mobielvriendelijk.
- Rollen: beheerder en trainer; trainers zien alleen hun toegewezen teams/speelsters.
- Eén speelster kan aan meerdere trainers toegewezen worden.
- Geen vertrouwelijke spelersdata in een publieke client of onbeveiligde opslag.
- Eerst afzonderlijk bouwen en testen; pas daarna gecontroleerd integreren.

## Modules
1. Dashboard.
2. Teams en speelsters.
3. Trainingsplanner en oefenbibliotheek.
4. Wedstrijdvoorbereiding.
5. Aanwezigheden: trainingen en wedstrijden apart, aantallen en percentages.
6. Evaluaties: bestaande werking en data behouden; integratie pas na schema- en rechtencontrole.
7. Documenten en communicatie.
8. Adminmodule voor veld- en kleedkamerindeling.

## Status eerste prototype
De eerste browserdemo bevat een dashboard, trainingsplanner, wedstrijdnotities, teamtotalen voor aanwezigheden, een kleine oefenbibliotheek en een documenten-startpagina. Gegevens worden voorlopig lokaal in de browser bewaard; er is nog geen authenticatie of gedeelde databank.

## Eerstvolgende technische stappen
- Datamodel en toegangsrollen uitschrijven.
- Bestaande Supabase-tabellen, policies en functies read-only inventariseren vóór integratie.
- Authenticatie en row-level security ontwerpen en testen.
- Datamigratie vermijden zolang ze niet noodzakelijk is.
- Coach/admin-tests uitvoeren met aparte accounts.
