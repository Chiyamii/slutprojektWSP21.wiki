Welcome to the slutprojektWSP21 wiki!

Dokumentation:

* 5 feb: Skapade databasen med de olika tabellerna och värdena samt började jobba på designen av index-sidan.
* 12 feb: Var lite mindre produktiv denna lektionen, men justerade cssen och skapade första sidan som kommer använda sig av sessions.
* 26 feb: Lade till register och login då jag insåg att jag behövde det för att lägga till user_id när man gör en category.
* 5 mars: Funkar nu att lägga till en category med bilder, dock visas inte bilderna i category/index av någon anledning så har brottats med det.
* 12 mars: Brottades vidare med bilderna och listade ut att bilderna inte visades då de inte helt sparades. Följde den rekommenderade länken från bild-presentationen och fick det till slut att fungera. Därefter började jag justera cssen så att bilderna lägger sig rätt och fortsätter på en ny rad om det är fullt.
* 19 mars: Då jag hade gjort färdigt sidan för alla "mappar" så började jag försöka göra undersidor till dessa mappar med id, tog mig dock en stund för att komma fram till det och har fortfarande inte fått det att fungera då jag inte har lyckats spara category_id i sessions än (tror det är det som krävs), alltså har jag mestadels brottats med slim denna lektionen.
* 26 mars: Har fortfarande inte lyckats spara category_id i sessions då den loopar igenom hela och avslutar på sista id:t som sedan sparas. Har omarbetat strukturen och läsbarheten av koden samt experimenterar runt för att få undermappen att fungera utan större lycka. Går inte att lägga till saker till undermappen (recept) pga avsaknaden av category_id.
* 16 april: Lyckades få undermapparna att fungera så att man både kan gå in på rätt undermapp samt lägga till recept i undermappen som visas i korrekt mapp. Har alltså lyckats spara session_id så att den kan visa sig i rubriken osv. Grundfunktionerna är färdiga (logga in/registrera sig, nya mappar, nya undermappar som visas korrekt osv.). Det som är kvar är att kunna ta bort eller ändra mappar/undermappar samt inkorporera någon form av många till många-relation.
* 23 april: Mitt projekt gick försvunnet då min dator lämnades in på reparation och då jag inte hade pushat mina commits, så stressade mest denna lektionen.
* 30 april: Speedrunnade projektet under helgen och veckan. Gjorde en webshop där man som admin kan lägga till, edita och ta bort items, och där man som användare kan kolla på alla items och lägga in x antal i shoppingkorgen. Shoppingkorgen visas inte rätt ännu då jag inte har hämtat den informationen många-till-många relationen refererar till. 
* 7 maj: Började fixa vissa post-routes så att de hänvisar till funktioner i en annan fil istället för att ta upp rader i app.rb. Fixade shoppingkorgen så att den hämtar informationen från det itemet som ligger där. 
* 20 maj: Fixat säkerhet, before-block, YARDOC och MVC. Är mestadels färdig (dock hade jag velat css:a mer) 