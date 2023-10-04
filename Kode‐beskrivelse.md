## Load
    **Brugernavn Inputfelt:** Opret et inputfelt for brugernavnet med attributten name sat til "Brugernavn" og 
    id sat til "userInput".
    **Password Inputfelt:** Opret et inputfelt for adgangskoden med attributten name sat til "Password" og id 
    sat til "passInput".
    **Login Knap: **Opret en knap med teksten "Log ind".
    **Placering:** Alle de ovenstående elementer skal anbringes centralt under hinanden på webstedet.
    Hændelseshåndtering: Når brugeren trykker på "Log ind" knappen, skal validateUser()-funktionen kaldes.

## validateUser()
    **Handling:** Ved tryk på "Log ind" knappen, vil denne funktion foretage en forespørgsel til et API for at 
    validere brugeroplysningerne.
    **Validering af Brugernavn:** Hvis brugernavnet i userInput er gyldigt, kaldes funktionen passCheck().
    **Fejl i Brugernavn:** Hvis brugernavnet ikke er gyldigt, kaldes userFeedback() for at give feedback til brugeren.

## passCheck()
    **Handling:** Denne funktion tjekker, om det indtastede adgangskodeværdi i passInput findes i et array af 
    gyldige adgangskoder.
    **Validering af Adgangskode: **Hvis adgangskoden er gyldig, kaldes funktionen showAllUsers().
    **Fejl i Adgangskode: **Hvis adgangskoden ikke er gyldig, kaldes passFeedback() for at give feedback til 
    brugeren.

## userFeedback()
    **Handling: **Hvis brugernavnet er ugyldigt, vil denne funktion markere userInput-feltet med en rød farve 
    og vise en rød fejltekst under "Log ind" knappen for at beskrive problemet.

## passFeedback()
    **Handling: **Hvis adgangskoden er ugyldig, vil denne funktion markere passInput-feltet med en rød farve 
    og vise en rød fejltekst under "Log ind" knappen for at beskrive problemet.
 