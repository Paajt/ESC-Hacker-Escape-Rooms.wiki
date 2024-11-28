

**Möte 1**
**14e november **
**Alla var närvarande**

Afred fortsätter med datumbokning
Pelle och Patrik fortsätter med filter
Emily och Joel hämtar korten
Vi gör 3 olika Javascript filer till att börja med.
Alla har gjort egna Branches som vi arbetar med.

Vi diskutera hur vi ska göra med stjärnorna på korten då vissa har till exempel 4,5 i betyg.
Vi håller kontakten under dagen för att stötta varandra
Pratar om att eventuellt hoppa in på handledning vid behov
Joel och Emily börjar med att parkoda

**Möte 2**
**19e november **
**Alla är närvarande**

Vi checkar in vart vi är och delar med oss med vad vi hunnit med hittills
Vi lyfter problem och stöttar varandra i det.
Discord har fungerat bra även om vissa kände att dom själva inte checkat in så mycket men så kände dom flesta. Men vi har kommit med förslag och hjälp varandra via discord mellan våra möten. Vi har delat skärmklipp och film av vad vår kod gör.
Vi pratar om strukturen från lektionen men känner att vi redan kommit igång och vet inte om vi får tid att sätta igång med objektorienterad programmering. 
Vi kommer titta på att ta hem API en gång och lägga det i en variabel i main.js och använda oss av export och import men väntar med det.
Vi diskutera tags och hur vi sorterar api och diskuterar olika lösningar.
Nu fortsätter vi med våra egna delar idag och hörs av via discord fram till nästa möte.
Vi pratade om att det kändes svårt att granska pull requests som vi skickat in till varandra då man inte kan läsa kod tillräckligt bra än utan man litar på att den som skickat in det har kollat så allt stämmer i koden.

**Möte 3**
**21e november **
**Alla är närvarande**

Vi har visat varandra allas jobb för att förbereda inför muntliga redovisningen på torsdag nästa vecka. 
Vi diskuterar även om hur man merga ihop alla delar på ett smidigt sätt.
Vi bestämde oss för att merga Alfreds del först då den inte hade några konflikter innan vi löser Joels del som hade konflikter. Vi skulle hinna in och läsa och kommentera pull request på förmiddagen och sedan ses igen på eftermiddagen för att arbeta vidare.
Joel och Emily möts kl 13 och löser merge konflikten samt knyter ihop säcken med parkodning på deras challenges del.

**Möte 4**
**26 november**
**Alla närvarande**

Pelle, Joel och Emily och Alfred sätter sig och kodar ihop efter mötet på filtrera challenge rutan.
Patrik har stjärnor kvar att filtrera och sen slå ihop med main.
Vi diskuterar hur grupper känner inför G och VG kriterier. Vi känner att det känns ok med G.
Vi tittar på hur man kan länka till egna pull request på GitHub. 
Vi arbetar för att hinna med kvarvarande delar idag för att sedan kika på allt ihop och se så att allt fungerar tillsammans. Vi satsar att skriva ett manuellt test ihop på torsdagsmötet som vi ska utföra på koden.
Alfred börjar med att skriva manuella test på bokningsrutan.


**Möte 5**
**28 november**
**Alla närvarande**

Manuella Test på challengesdelen är skrivna och även booking delens test
Patrik fixar testet till filter idag
Alfred formaterar alla filer idag
Vi kör manuella tester idag inför inlämningen imorgon
Om vi stöter på något oväntat under testningen så skriver vi till varandra direkt på discord


**Test: Loading top 3 rated challenges and loading of challenges page cards**
1.	Surf to webpage
1.2	 Check that top 3 challenges cards is visible with right info from API-page
Right info should be:
1.3	 Cat image
1.4	 Icon (online or onsite)
1.5	 Stars representing rating numbers
1.6	 Title
1.7	 Text showing onsite if onsite, otherwise no text
1.8	 Number of participants
1.9	 Description
1.10	Button showing text: Take challenge online if online otherwise button showing: Book this room.


1.11	Check that we come to booking page by clicking button on card 1 
1.12	Check that we come to booking page by clicking button on card 2
1.13	 Check that we come to booking page by clicking button on card 3

2.	Click on all buttons on start page (except on cards)
2.1 Check that challenges.html page loads
2.2 Check that all 30 challenges cards appear on page
2.3 Check that all information on cards corresponds to API-page information
Right info should be:
2.4	Cat image
2.5	Icon (online or onsite)
2.6	Stars representing rating numbers
2.7	Title
2.8	Text showing onsite if onsite, otherwise no text
2.9	Number of participants
2.10	Description
2.11	Button showing text: Take challenge online if online otherwise button showing: Book this room.
3. Check that we come to booking page when we press on cards 1-30 button.

**Test: Open Booking Modal**

1. Modal should open when clicking on a card button.

2. It should cover the entire screen.

3. It should display a
                3.1. Title with “Title of room” being dynamic.
                3.2. It should display “What date would you like to come?”
                3.3. It should display a label with a date input below it.

4. There should be a “Search available times” button.
                4.1. If no date is chosen the user can’t continue.
                4.2. If there is no available time the a message appears informing the user.
                4.3. If a time exist for the selected date continue to test 5.

5. The same title is displayed with updated (step).

6. Four different inputs with labels should be displayed.
                6.1. Name label with input
                6.2. E-mail label with input
                6.3. What time? label with dynamic times connected to the challenge.
                6.4 How many participants? Label with dynamic participant option from challenge.

7. There should be a “Submit booking” button.
                7.1. If inputs are empty the user can’t continue.
                7.2. If e-mail is not an e-mail the user can’t continue.
                7.3. If everything is correct the user can continue to step 8.

8. The window is updated to display.
                8.1. “Thank you!”.
                8.2. A button that closes the window should be visible and continue to step 9.

9. The user is returned to where they were when they clicked the card button.
