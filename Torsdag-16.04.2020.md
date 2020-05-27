_Alle fremmødt_

* BESLUTNING: Aftalt at lave navneændringer på metoderne i de forskellige lag, så de giver bedre mening ift. hvad de gør:
   * Remove og ikke delete
   * Skal kalde metoderne "toDatabase"/"fromDatabase"/"inDatabase" (også i persistens)
   * Alle brugsmønstre implementeres
   * Der bruges Strings til at repræsentere objekterne som skal lagres i persistenslaget. **Kan prøve at eksperimentere med at lave Mappers til 2. iteration** men for nu er String-løsningen det der er tid til:
        * key = rolle i broadcast
        * value = id på medvirkende
        * , = attributseparator
        * _ = adskiller key-value sæt
        * ; = adskiller key-value par
        * : = adskiller value-values

_key1;value11:value12:value13_key2;value21:value22:value23_