Målet är att tillåta många fotografer.

Teknisk lösning:  
Fotograferna registrerar sig hos Christer Nilsson.  
De lägger upp sina kataloger och bilder mha Utforskaren.  
Dessa speglas direkt till Google Drive.  

Var femte minut kontrolleras om något ändrats.  
I så fall hämtas strukturen, ej bilderna, och uppdaterar fotografens json.  
Alla fotografers json mergas sedan och sparas på därefter på servern.  

### Nästa steg

Istället för att polla var femte minut, kan man låta servern lyssna på notfieringar från Google Drive.  
När en sådan dyker upp, processas dessa bilder.  
Väntetiden kommer att sjunka från nuvarande fem minuter till sekunder.  