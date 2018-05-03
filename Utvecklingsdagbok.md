2018-03-15
### Vad har jag gjort?
Kommit på idé på hemsida, skrivit en projektbeskrivning  och börjat skissa på hur gränssnittet skall se ut. 

### Vad var svårt? / Vad hade jag problem med?
Bestämma vilken typ av många till många relation hemsidan skulle ha.

### Vad ska jag göra nästa gång?
Göra klart skissen på gränssnittet och göra ett ER-diagram för databasen. Ska förhoppningsvis också börja koda lite HTML. 

2018-03-22

### Vad har jag gjort?
Klar med skissarna och skapat ett ungefärligt ER-diagram, samt börjat utveckla grunderna på hemsidan. 

### Vad var svårt? / Vad hade jag problem med?

Kopplingarna och relationer inom ER-diagrammet, men löste det snabbt.

### Vad ska jag göra nästa gång?
Skapa databasen för tjänsten samt göra sekvensdiagram.

2018-03-29

### Vad har jag gjort?
Lagt in delarna i projektbeskrivningen och gjort klart sekvensdiagram, samt jobbat på databasen.

### Vad var svårt? / Vad hade jag problem med?
Exakt hur sekvensdiagram fungerar fick jag lite problem med. Men efter lite research löste det sig.

### Vad ska jag göra nästa gång?
Börja att utveckla hemsidan och dess funktioner på riktigt.

2018-04-12

### Vad har jag gjort?
Kodat klart första sidan, både funktionalitet och css.

### Vad var svårt? / Vad hade jag problem med?
Fick lite problem med javascript och animationer, löstes dock senare.

### Vad ska jag göra nästa gång?
Fortsätta utveckla själva "shoppen".

2018-04-19

### Vad har jag gjort?
Skapat login sidan och lagt in formulär och lite css.

### Vad var svårt? / Vad hade jag problem med?

Glömde avsluta mina forms med end-tag, så skapades lite problem, men kom över det hyfsat snabbt. Annars gick allt annat bra.

### Vad ska jag göra nästa gång?
Göra klart login-systemet och börja på någon annan funktion om jag hinner.

2018-04-26

### Vad har jag gjort?
Gjort klart login-systemet med hjälp av modules. 

### Vad var svårt? / Vad hade jag problem med?

Hade problem med att få inloggningssystemet att fungera med modules, eftersom man inte kan använda redirect och session osv. Men löste det sen. 

### Vad ska jag göra nästa gång?
Själva shoppen, lägga in produkter, bilder, priser osv och få det att fungera med databasen.

2018-04-28 - 2018-05-02

### Vad har jag gjort?
Under denna tid har jag jobbat hemma. Det började med att jag gjorde "shoppen". Dvs att jag lade in hemsidans olika produkter med bilder, pris osv. Sedan lade jag till en sökfunktion för produkterna samt ett filtersystem. När "framsidan" för shoppen var klar, började jag utveckla sidan och funktionen som lägger till en produkt och mängd i ens order. Jag skapade därför inputs, för enskilda varor när man klickat sig fram, som sedan fördes in i databasen tillsammans med ens användar-id. När detta var klart skapade jag lite små funktioner såsom köphistorik, ta bort varor från orderlista och en "tack för köpet sida". Vid arbetandet av alla views har jag även spenderat tid åt css.

### Vad var svårt? / Vad hade jag problem med?

Det svåraste var nog att få databaserna att fungera med hemsidan, till exempel att ta bort order, lägga till order, se olika orders och filtrera listor med hjälp av databaserna. Detta löste jag dock genom att försöka göra alla namn på exempelvis variabler och databas-rader och kolumner så anpassade som möjligt. Jag valde även att lägga till item_id i databasen så att man skulle slippa hämta viss information genom namnet på en vara, eftersom detta kan skapa problem, då det tex kan finns olika varor med samma namn eller om ett namnbyte på en vara skulle ske. Att jag använt mig av modules har också varit till stor hjälp rent tidsmässigt. 

### Vad ska jag göra nästa gång?
Nästa gång skall jag lägga till eventuella förbättringar, t.ex att åtgärda cross-site-scripting etc. Kanske också lägger till något på min projektbeskrivning.

2018-05-03

### Vad har jag gjort?
Idag har jag finslipat det sista. Jag har lagt till några modules för att göra koden ännu mer lättläst och strukturerad. Jag har även åtgärdat cross-site-scripting genom att skapa en funktion som "replacear" vissa karaktärer inom de "farliga" inputsen så att exempelvis ingen användare kan skriva egen kod där. Jag har även förhindrat användandet av "otillåtna" tecken inom vissa inputs, som till exempel username eller "item-quantity". På grund av detta har jag skapat en till sida som fungerar som "error" sida om något av ovanstående skulle ske. Jag har även slutfört min projektbeskrivning, genom att skriva om min filstruktur.

### Vad var svårt? / Vad hade jag problem med?

Det svåraste generellt var nog att det finns så många olika sätt för folk att utnyttja olika inputs. T.ex att användare skriver in egen kod där, eller att de i "inspektorn" redigerar attribut för inputsen osv. Detta gjorde att jag var tvungen att gå igenom många av mina inputs för att "säkra" dem, vilket var lite tidskrävande.  

### Vad ska jag göra nästa gång?
Klar med projektet!



