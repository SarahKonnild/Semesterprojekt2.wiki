_Alle fremmødt_

**Gruppemøde**
* Snak om de diskussioner som er foregået i messengerchatten
    * Træls når folk ændrer i ting man har lavet, uden at få en godkendelse først
    * Når der skal laves ændringer, på den store eller lille skala, så skal personen som er ansvarlig for den kode, kontaktes skriftligt. Der skal ikke laves ændringer i funktionalitet og refactoring uden at det bliver godkendt først. 
* Gjort status
    * Præsentationen færdig - klar til test
    * Domain færdig - kan merges, men ikke testet pga mangel på data
    * Persistens
         * Implementeret alle getters
         * Alle update-funktioner implementeret
         * Alle remove-funktioner, pånær 1, implementeret
         * Ændringer til SQL-filen - hvis systemet skal testes så skal der opdateres til nyeste SQL-fil
* **Beslutninger taget**
   * Finder cast på deres ID i databasen og merger på det
   * Merge skal bruge ens regDK-ID, men ikke navn, for at kunne sammenflette
   * For at bevare programmets primære formål, skal man også kunne indhente rollelisten på folk/casts
   * At få ændret:
        * Fjern ProductionCompany på Movie og Production, Production på Broadcast og fix de huller som skabes
        * CastRoleMap bibevares
        * Gjort for at mindske koblingen imellem klasserne

**Vejledermøde**
* Rapportudkastet ser fint ud og viser at vi er på rette spor
* **Eksamenssnak**
    * Fakultetets vejledninger kan referes til [her](https://mitsdu.dk/da/mit_studie/ingenioeruddannelserne)
    * Eksamensdatoer
    * Projektaflevering (afleveres fredag 29. maj klokken 12)
        * Skal indeholde: 
             * Projektrapport (PDF)
                 * Omfang: 35-50 A4 sider, inkl. procesevaluering på 5-10 A4-sider
                 * Bilag: Ubegrænset
                 * Formaliaafsnit:
                      * Forside
                      * Titelblad
                      * Resumé/abstract
                      * Forord
                      * Indhold
                      * Læsevejledning
                      * Redaktionelt
                 * Indhold:
                      * Indledning
                      * Faglige vidensgrundlag
                      * Metoder og planlægning
                      * Hovedtekst
                      * Diskussion
                      * Konklusion
                      * Perspektivering
                      * Procesevaluering
                      * Referenceliste
                 * Bilag
                      * Oversigt over kildekode
                      * Brugervejledning
                      * Samarbejdsaftale
                      * Vejlederaftale
                      * Projektlog
                      * Rapportkontrolskema
                      * Inceptionsdokument
                      * Andet
             * Javaprojekt som ZIP-fil. Det behøver ikke kunne eksekveres, da der vurderes på, hvordan projektet er lavet fremfor at det virker.
             * SQL-Scriptfil
             * Videoaflevering (Erstatter gruppeeksaminationen, så den mundtlige eksamen kun dækker over den individuelle del)
                  * Videopræsentationen af semesterprojektet præsenterer produktet og processen (max 30 min)
                  * Skal ikke præsentere rapportens hovedtekst-afsnit/indhold
                  * Alle gruppemedlemmer skal deltage i præsentationen, gerne med video af medlemmerne. Det skal være tydeligt hvem der taler, ved fx at nævne navn når der snakkes/video. 
                  * Bestemmer selv indhold, men bør indeholde:
                       * Produktet/det kørende program. Fremhæv overensstemmelser mellem virksomhedsproblemet vha. brugsmønstermodellen og fremhæv de bagvedliggende løsningselementer med reference til beslutningerne taget i designmodellen
                       * Præsentationen af processen. Fra problemstilling, metoder, tidsplan, m.m. til resultater, diskussion og konklusion, samt læringsprocessen, teamrollerne, udfordringer, arbejdsfordeling, m.m.
              * Bilag er med til at bedømme, om der er lavet for meget/lidt arbejde. Projektet vurderes bl.a. også ud fra de bilag som er vedlagt.
* Projekteksamen gennemføres via Zoom og vurderes på baggrund af produkt + videopræsentation + individuelle eksamen. Der måles i bruttotid:
    * Bedømmelse af rapporten (15 min)
    * Individuel eksamen (30 min)
    * Samlet bedømmelse (15 min)
    * Tilbagemelding (30 min)
* Forberedelse til eksamen:
    * Husk studiekort
    * Brug vejleders Zoom-link
    * Bliver sendt i venterum indtil alle har været oppe, men undgå venligst at tale om eksamen og de spørgsmål som blev stillet før alle har været oppe
    * Spørgsmål: Hvad vil I selv fortælle om? (2-4 minutter)
         * Projektbeskrivelsen
         * Problemformuleringen
         * Rapportkontrolskemaet
         * Krav, analyse og design (inkl. database)
         * Implementering (ikke kodespecifikt men mere fokus på hvordan brugsmønstrene er implementeret og reflekteres i koden)
         * Iterationsplanlægning og resultaterne fra de to iterationer
         * Diskussion og konklusion
    * Må godt medbringe en annoteret projektrapport
* Refleksionsdokument:
    * Udarbejdes efter projekteksamen for at inddrage erkendelsen fra eksamen
    * Udarbejdes sammen
    * Afleveres senest 2 dage efter eksamen, medmindre andet aftales med vejleder
    * 4 spørgsmål som skal besvares (primært)
         * Hvilke forventninger havde vi til projektet?
         * Hvad har vi fået ud af projektet?
         * Hvilken feedback har vi fået?
         * Er det godt nok?
