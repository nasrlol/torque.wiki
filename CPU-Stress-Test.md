nov 15 - 18:

Ik had verwacht dat Scala een beetje zoals de meeste programmeer talen ging zijn. Functional programming was een term waar ik wel al van had horen praten en een vaag idee van had ( eigenlijk totaal geen idee ). Ik ben dus begonnen met een aantal tutoriaals te beginnen. Nog niet volledig afgewerkt, documentatie door te lezen  en in het algemeen een beetje een idee te krijgen van waar ik mee bezig was. 

Update: Nog altijd geen idee. Functional programming wilt dus maar niet tegoei binnen dringen. Maar heb wel na ontzettend veel geknoei iets heel stoms aan de draai gekregen. 

Niet enkel de programmeer taal is een challenge, maar ook het idee zelf. 

Wat zet een CPU onderdruk? Welke vorm van operaties? Welke delen van de CPU moet ik onder druk zetten.  
Ik hoopte mij ergens te kunnen baseren op Linkpack [[https://www.netlib.org/linpack/]] maar die is geschreven in Fortran... Wat ik niet meteen de meest leesbare vind. 

Documentatie van Linpack heeft mij wel een beetje kunnen sturen naar enkele wiskundige berekeningen die ik een de cpu kan laten doen. Zoals dus de Choalesky Decomposition. Die ga ik wat later proberen implementeren in code.

Ik denk dat de aanpak van wiskunde problemen in combinatie met functional programming momenteel wel mooi hand in hand gaan. Het idee van functional programming vraagt ergens dat je dus met immutable variabele werkt wat dus zorgt voor minimale geheugen lezen en schrijven. 

Dit is zie je wel bij mijn eerste stress test die implementeer ( priem getallen vinden ). 

Van die test gesproken. Ik was niet zeker hoe zo een simpele test mijn CPU dus onderdruk kon zetten.
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/04918d2e-5720-4639-b7f6-450caf0edd8d" />
Maar zoals je hier dus kan zien. Links de meeting van mijn cpu temperatuur. Niet de meest ideale meeting maar geeft dus een idee en rechts 4 instanties van priem getal vinden aan het draaien met ```sbt```. Toont dus duidelijk aan dat mijn CPU van een idle ~35c naar ~70c gaat. Nu temperatuur betekent niks  als het een niet zware en voorspelbare oefening is. Maar het idee blijft dus wel om verschillende soorten tests te draaien en te samen geven ze wel een beter beeld.
