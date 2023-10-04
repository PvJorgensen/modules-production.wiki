
    Byg label med name="Brugernavn"
    Byg inputfelt til brugernavn med id userInput
    Byg label med name="Password"
    Byg inputfelt til password med id passInput
    Byg login knap med tekst log ind
    Alt skal placeres i midten under hinanden.
    validateUser() kaldes.


## vaidateUser()
    Når der trykkes på login knappen, skal der igennem det fetchede api checkes om userInput value findes.
    Hvis true kaldes passCheck()
    Hvis false kaldes userFeedback()

## passCheck()
    Skal loope igennem array og check om passInput value findes
    hvis den er true kaldes showAllUsers()
    hvis den er false kaldes passFeedback()

## userFeedback()
    Hvis brugernavn er false markeres userInput med rødt og en rød error tekst under log ind knap som beskriver problemet.

## passFeedback()
    Hvis password er false markeres passInput med rødt og en rød error tekst under log ind knap som beskriver problemet.






## Load
    Brugernavn Inputfelt: Opret et inputfelt for brugernavnet med attributten name sat til "Brugernavn" og id sat til "userInput".
    Password Inputfelt: Opret et inputfelt for adgangskoden med attributten name sat til "Password" og id sat til "passInput".
    Login Knap: Opret en knap med teksten "Log ind".
    Placering: Alle de ovenstående elementer skal anbringes centralt under hinanden på webstedet.
    Hændelseshåndtering: Når brugeren trykker på "Log ind" knappen, skal validateUser()-funktionen kaldes.

## validateUser()
    Handling: Ved tryk på "Log ind" knappen, vil denne funktion foretage en forespørgsel til et API for at validere brugeroplysningerne.
    Validering af Brugernavn: Hvis brugernavnet i userInput er gyldigt, kaldes funktionen passCheck().
    Fejl i Brugernavn: Hvis brugernavnet ikke er gyldigt, kaldes userFeedback() for at give feedback til brugeren.

## passCheck()
    Handling: Denne funktion tjekker, om det indtastede adgangskodeværdi i passInput findes i et array af gyldige adgangskoder.
    Validering af Adgangskode: Hvis adgangskoden er gyldig, kaldes funktionen showAllUsers().
    Fejl i Adgangskode: Hvis adgangskoden ikke er gyldig, kaldes passFeedback() for at give feedback til brugeren.

## userFeedback()
    Handling: Hvis brugernavnet er ugyldigt, vil denne funktion markere userInput-feltet med en rød farve og vise en rød fejltekst under "Log ind" 
    knappen for at beskrive problemet.

## passFeedback()
    Handling: Hvis adgangskoden er ugyldig, vil denne funktion markere passInput-feltet med en rød farve og vise en rød fejltekst under "Log ind" knappen 
    for at beskrive problemet.
    Denne beskrivelse giver en mere detaljeret forståelse af, hvordan koden fungerer og de specifikke handlinger, der udføres i hver funktion. Det gør 
    det lettere at forstå koden og dens formål.


