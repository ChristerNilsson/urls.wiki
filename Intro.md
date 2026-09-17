Telefonnummer till Thomas Axelsson.  
Bo Ländin tar över som domare idag. Björn har hantverkare hemma.

### Lottningstidpunkt

Vi går tillbaks till torsdag kvällar 23.59.   
Begäran om personlig frirond ska ske före 11.00 torsdagar och gäller ronder minst en vecka senare.

### Förra rondens skräll

Stefan Lind 159 elos.  
Skrällarna blir mindre och mindre, rond för rond  

### Ansikten

Här kan man klicka på ett namn och se hur den personen ser ut i två dimensioner.  
Man kan dessutom träna upp sin förmåga att känna igen dessa spelare.  
I båda riktningarna, dvs namn till bild och bild till namn.  
Länken finns i ett av mina mail till er.   

### Presentation av nya deltagare

T ex första schackklubb och årtal. (Klippan 1967)  
```
* Mikael Näslund
* Ivan Franchuk
* Valeri Ivanyuhin

* Camilo Garcia Giraldo
* Stefan Lindh
* Jovan Nikander

* Göran Adamsson
* Jockum Wahlberg
* Andreas Segeljakt

* Bo E Eriksson
* Stefan Bäcklin
* Anders Hillbur
* Jan Karlsson
```

### Buggen

Dick Viklund upptäckte problemen först och larmade mig 10 sep 17:36.  
Han skulle möta en person med en poängs skillnad, istället för det normala noll eller möjligen en halv.  
När jag kontrollerade detta upptäckte jag dessutom att Bele Ullmark skulle få den otrevliga frironden, trots att han hade vunnit ett parti.  

Peter Halvarsson var programmeraren som konstaterade att min felrapport var korrekt.  
Han letade upp felet genom att se vad lottningsmotorn spottade ur sig.  
Han visste inte exakt vad som orsakade den felaktiga lottningen utan gjorde ett hjärtbyte för att spara tid.  
(Det visade sig senare att det bara var nageltrång)  
På fredagen stod det klart att man kunde slippa problemet genom att byta ut hela schweizermotorn.  
Under lördagen och söndagen testades detta på tusentals turneringar.  
Och på söndagkvällen genomfördes bytet publikt och ni fick mitt mail 23:59.  

* Lottningsprogrammet består av två delar
   * det man ser (skärmen) 
   * det man inte ser 

* Det man inte ser består av två delar
   * databasen
   * algoritmen

* Alla tre delarna var felfria
* Problemet var att deras versionsnummer inte stämde överens.
* När man gör större förändringar testar man normalt på tusentals turneringar. 
* Man kör den äldre och den nya versionen parallellt och kontrollerar att de lottar exakt lika.

Algoritmen (dvs Schweizer) kommer i nya versioner då och då.
Det beror på beslut fattade av FIDE:s Tekniska Kommission (visa)
Ett beslut som är aktuellt är att ändra frirondens värde från ett till en halv.
Det var en sådan mismatch som orsakade den felaktiga lottningen.

I den tekniska Kommissionen ingår bl a Roberto Ricca (JaVaFo closed Java) och Otto Milvang (Gacruz open, python)  
Det finns fler motorer, t ex Bierema Boyz Programming, bbp (C++) och det är denna som nu används av medlemssystemet.  

Jag anser att all kod i samband med turneringar och motorer bör vara öppen.  
(Jmf Linux, Stockfish, Lichess, krypton osv)

Nu är den slutna JaVaFo utbytt mot den öppna bbp, vilket är alldeles utmärkt.  

### Mobiltelefonerna!