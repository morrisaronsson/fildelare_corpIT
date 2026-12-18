Reflektioner

Att sätta upp servern och de två klienterna var egentligen inte så svårt, jag bara följde Kokchuns videor och lektioner och applicerade det sedan genom att bygga ut och lägga till ytterligare en klient. 
Det har varit mycket att ladda ner och fixa med, men jag har fått rätt på allt efter ett tag. 

Jag valde att göra nya ip för varje uppgift. Då kan jag ha igång dem och gå tillbaka till dem med vagrant halt istället för att köra vagrant destroy -f varje gång. 

Till uppgift 4 använde jag Claude och det var mycket fram och tillbaka medan jag arbetade med det. 
Några problem jag behövde lösa var tex:

Jag fick permission denied då de gamla nycklarna inte gällde nya maskiner så jag behövde kopiera om dem. 

`libsemanage` saknades. `seboolean` kräver Python-bindningar, så jag installerade `python3-libsemanage` 

Den nya tasken hade YAML-indragsfel så jag rättade till det. 

Jag märkte att det tar en stund för filen att dyka upp i windows. Först trodde jag att det blivit fel någonstans men det räckte med att vänta och testa igen. 

---

Sammanfattning
Det har varit en väldigt krävande lab med mycket att ta in men jag har hängt med bra känner jag och jag förstår hur det fungerar och är uppbyggt även om jag måste fortsätta att arbeta mer på det. 