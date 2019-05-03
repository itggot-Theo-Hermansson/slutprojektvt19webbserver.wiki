Projektplan
1. Projektbeskrivning
Inloggningssystem och även registrering
Separata gränssnitt för olika kunder
Företagskunder, Privatpersoner samt Admin funktioner.
Webbshop
Profilsidor
Redigering av profil
Kundsupport
Kategorier av varor
Kopplade bilder till varor
Sökfunktion

2. Vyer (sidor)
* Landing Page
* Admin Panel
* Webshop Indelat I olika kategorier av varor
* Login sida för företag och vanliga kunder
* Registrerings Sida
* Kundsupport Sida
* Admin sida där kundsupport tas hand om
* Admin sida för att se order historik
* Sida där användaren får bekräftat att ett köp är genomfört

3. Funktionalitet (med sekvensdiagram)
![](https://i.gyazo.com/73773c784513bccaf064e54654016702.png)

![](https://i.gyazo.com/ceaba021a938fa8081ab81ef702f9fdd.png)

Färgen tog slut i paint vilket leder till att support_tickets inte och edit profile inte är med.

4. Arkitektur (Beskriv filer och mappar)
Arbetet använder sig av MVC arkitektur vilket leder till att vi har en separat fil för alla funktioner som anropas i app.rb där alla routes ligger. En Views map till diverse slim filer sedan en public map där css läggs vilket inte är känslig information för sidan. 

5. (Databas med ER-diagram)

![](https://i.gyazo.com/65d558e696bcc0e77d9edbc59b145e5f.png)