## Load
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

