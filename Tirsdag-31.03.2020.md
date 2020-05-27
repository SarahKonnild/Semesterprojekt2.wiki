_Alle fremmødt_

* Påbegyndt udarbejdelsen af sekvensdiagrammer for de avancerede brugsmønstre
* De steder i sekvensdiagrammerne hvor parametrene står med stort første bogstav, er der reference til objekter
* Sekvensdiagrammerne erklæret ok og færdige

**Vejledermøde**
* Jeppe ikke glad for System-klassen i analyseklassediagrammet, men vi kan fint forklare hvorfor den er der
   * Kunne tilføje en "Kreditering"-klasse som ligger imellem Medvirkende og Udsendelse
   * Fjern systemklassen - hvordan kan klassediagrammet ellers designes?
   * System-klassen er en bjørnetjeneste i analyseklassediagrammet, da den skjuler nogle af de forhold/relationer som skal tages stilling til i projektet
   * HUSK: Analyseklassediagrammet skal bruges som et punkt for analyse af, hvilke klasser der skal være
   * Hvordan skal hierarkiet vises i analyseklassediagrammet?
       * Se dokument Jeppe har tilsendt
       * Hierarkiet skal ikke laves i analysediagrammet
       * Rollerne bør ikke have en klasse i analysediagrammet. Lav i stedet en bruger-klasse som kan have constructors i stedet
       * Bruger-klassen skal have forbindelse til alle klasserne som den skal kunne ændre, men hvem der skal kunne hvad er først senere
* Hvis der skal laves et login-system, hvordan laver man så systemet?
   * Bruger med en rolle som parameter, som måske kan have klasser som arver fra Brugeren, som specificere hvilke funktionaliteter der skal bruges. Dette gør, at der ikke skal laves pile imellem de forskellige roller. 
* Tid til at få konkretiseret nogle opgaver til Sprint-backloggen. Hvad skal nås i 1. iteration. Sprintet skal aktiveres, men længden er mindre relevant. Sprintet = implementering. 