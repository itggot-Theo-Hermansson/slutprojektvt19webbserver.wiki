# 03/21-19

## Vad har jag gjort idag?

Idag har jag börjat på projektplanen och planerat in de olika funktionaliteter som skall finnas på hemsidan. Jag har funderat lite över kring vad jag vill göra och har kommit fram till att jag skall göra en komplex webbshop med mycket funktioner. Det som gör sidan mer komplex är att det kommer att finnas fler många till många relationer, exempelvis olika priser beroende på vilken user_type som användaren är. Jag har även funderat kring admin funktioner som bidrar till att jag kan se exempelvis orderhistorik.

## Vilka problem har uppstått?

Inga större problem enbart lite funderingar kring vad för typ av funktionalitet som skall finnas på hemsidan. Jag hade även lite funderingar kring hur jag skulle göra diverse saker, jag känner även att jag vill komma igång snabbt som gör att jag oftast har lite problem till vad som skall prioriteras.

## Vad ska jag göra nästa gång?

Nästa gång kommer jag att göra ett ER diagram och även skissa på hur hemsidan skall se ut. Eventuellt börja koda.

# 03/21-19

## Vad har jag gjort idag?

Denna lektionen har jag börjat med kodningen av hemsidan och även strukturerat upp databasen. Det finns nu olika kategorier till de olika produkterna. Jag har även börjat skissa på ER diagram och funderar kring hur de olika relationerna ser ut mellan de olika funktionerna. Eftersom jag har funderat kring att få in många till många relationer behöver jag konstruera databasen på ett effektivt sätt med ett flertal tabels för att göra det mer strukturerat. Olika tabels för users, produkter, order historik samt ytterligare funktionalitet som senare kommer att läggas till på sidan. 

## Vilka problem har uppstått?

Enbart små fel med databasen där den inte vara kapabel till att upptäcka en kolumn men löstes efter lite strukturering. Detta var ett exempel på hur lätt det är att lägga in för mycket information i ett tabel som även skapar logiska fel. Många tabels gör det enklare att både vidareutveckla hemsidan men att förstå sig på hur allt ligger ihop.

## Vad ska jag göra nästa gång? 

Vid nästa tillfälle kommer jag att färdigställa eventuell sökfunktion samt strukturera upp webbshoppen. Även tänka på ytterligare funktionalitet som kan läggas till på hemsidan. 

# 04/04-19

## Vad har jag gjort idag?

Under dagens lektion har jag påbörjat att applicera MVC struktur. Jag fick skifta fokus från att färdigställa sökfunktion till att rengöra och strukturera arbetet för att underlätta för kommande kod. Detta görs av säkerhetsskäl där enbart redirects och routes skall ligga i app.rb och där av hämta funktioner från en alternativ fil. Detta gör även att man inte behöver skriva onödig mängd kod utan istället kan man hämta samma funktion i flera olika routes. Exempel på detta är login verification som bidrar till att dem sidor som inloggning krävs för, inte kan nås utan ett session_id som tilldelas under inloggningsproccesen.

## Vilka problem har uppstått?

Under lektionen har jag haft problem med att lagra username i en session som försvinner efter en lyckad log in har skett. För att lösa detta problem använde jag mig av byebug för att undersöka vad egentligen som session[:username] tilldelades. Jag såg då att jag hämtade värdet fel och att denna verifiering inte fungerade som den skulle. Genom att skriva om villkoret lite och se till att rätt värde sattes till en array kunde detta löses. 

## Vad ska jag göra nästa gång?

Vid nästa tillfälle skall jag skifta fokus tillbaka till webshopen och färdigställa en sökfunktion. Jag kommer även att lägga till en undersida som möjliggör att användare kan skapa support tickets och få hjälp, kallat kundsupport. Med detta krävs även diverse admin funktioner för att kunna lösa dessa. 

# 11/04-19

## Vad har jag gjort idag?

Under dagens lektion har jag arbetet med att både få upp ett kundhjälps system samt ytterligare admin funktioner som gör att admins kan se orderhistorik. De admin funktioner jag beskrev förra veckan bidrar till att jag kan ta bort eller lösa support tickets. Jag skiftade fokus från sökfunktionen till mer fokus på själva webbshoppen där jag snart har färdigställt beställnings funktionen. 

## Vilka problem har uppstått?

De problem som uppkom under lektionen hade att göra med vart jag skulle lagra produkt_Id för att generalisera köp funktionen. Detta problem löstes genom att jag fick skicka med ett Id från databasen till den hemsida som formen fanns på. Detta gjorde att jag kunde få reda på vilken produkt som mängden skulle minskas på, samt läggas i orderhistoriken. 

## Vad ska jag göra nästa gång?

Under nästa tillfälle kommer jag att färdigställa webbshoppen och fortsätta med att lägga till ytterligare funktionalitet för olika användare. I nuläget finns enbart funktioner för admin och vanliga användare, där företags kunder återstår.

# 25/04-19

## Vad har jag gjort idag?

Under lektionen har jag arbetat med att färdigställa webbshoppen och dess grundfunktioner. Detta har jag lyckats med vilket leder till att projektet snart är färdigt. Detta genomfördes genom att fixa product Id och en generell köp funktion. Detta är pushat till github och det som återstår på sidan är små funktioner för användaren. Jag har även fixat så att när företags kunder loggar in på hemsidan så dras momsen bort av de varor som kan köpas. Detta bidrar till ytterligare ökad komplexitet, jag funderade även kring vad som skulle ske när en vara har beställts.

## Vilka problem har uppstått?

Under dagens lektion har jag haft problem med internal server error där jag felkonverterade listor. Detta löstes genom att ta reda på vilken datatyp det var och sedan konvertera den till en integer för att kunna uppdatera antal varor kvar i databasen.

## Vad ska jag göra nästa gång?

Vid nästa tillfälle ska jag färdigställa små funktioner vilket gör att sidan blir färdig. Ett exempel på ett av dessa små funktioner är vad som skall ske när en produkt har beställtss


