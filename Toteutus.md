# Työn toteutus

Työn toteutusta helpotti huomattavasti samaan aikaan käyty kurssi android ohjelmoinnista. Sen avulla sain sovelluksen tehtyä aika nopeasti ilman suurta tutkimusta. Ainoa ongelma oli tuo mqtt:n saaminen toimivaksi. 

Tosiaan sovellus näyttää tältä:

<img src="https://github.com/K1516/RobotCar1/blob/master/image/Toteutussivu.jpg" width="400" height="600"/>

Eli aika pelkistetyn näköinen. Tuossakin oikeastaan turhaa on nuo start ja stop, koska ohjelma yhdistää käynnistäessä suoraan raspberryyn itsensä, eikä tuo start nappi toimi muuten oikein, eli se yhdistää vain kerran, mutta jos painat stoppia niin ei yhdistä enää uudestaan, vaan pitää käynnistää sovellus kokonaan uudestaan (mahdollisesti korjaus tulossa). Stop puolestaan toimii, eli sitä painaessa sulkee yhteyden eikä sovelluksella pysty ohjaamaan auto sen jälkeen. 