# Työn toteutus

Työn toteutuksessa on käytetty android studiota sovelluksen tekemiseen ja Raspberry Pi:tä auton liikkuvuuden tekemiseen. Sovelluksen tekoa helpotti huomattavasti samaan aikaan käyty kurssi android ohjelmoinnista. Sen avulla sain sovelluksen tehtyä aika nopeasti ilman suurta tutkimusta. Ainoa ongelma oli tuo mqtt:n saaminen toimivaksi. 

Python oli tosiaan itselle tuolloin vielä tuntematon kieli, joten piti aluksi hieman tutkia ja opetella sitä. Loppujen lopuksihan tuo sovellus on aika yksinkertainen. Uskoisin, että ilman pythonin tuntemustakaan siitä käy helposti ilmi mitä on tehty missäkin kohdassa. Aluksi piti tietenkin lisäillä kirjastoja, kuten raspberryn pinnien käyttöön yksi, mqtt ja näppäimistön käyttö.

<img src="https://github.com/K1516/RobotCar1/blob/master/image/Python1.PNG" width="400" height="600"/>

 Ilman raspberryn kirjastoa ohjelma ei osaisi tunnistaa pinnien käyttöä, liikkuvuus on tehty niin, että tietystä kirjaimesta liikkuu, joten näppäimistölläkin pystyy autolla ajamaan halutessaan.

Aluksi piti vain luoda jokaiselle liikkeelle oma funktio ja määrittää mitä raspberryn pinnejä käytetään siinä, jonka jälkeen funktiota kutsutaan tietyn näppäimen painalluksesta. Viimeinen vaihe oli muuttaa puhelimesta tuleva viesti siihen muotoon, että raspberryllä tehty sovellus tajuaa sen näppäimen painamiseksi. Tämän osion takia jäi projekti viimeistelemättä alkuperäiselle kurssille. Silloin jäi huomaamatta tuo viestin muutos tuohon komentoon liittyväksi. 

Tosiaan sovellus näyttää tältä:

<img src="https://github.com/K1516/RobotCar1/blob/master/image/Toteutussivu.jpg" width="400" height="600"/>

Eli aika pelkistetyn näköinen. Tuossakin oikeastaan turhaa on nuo start ja stop, koska ohjelma yhdistää käynnistäessä suoraan raspberryyn itsensä, eikä tuo start nappi toimi muuten oikein, eli se yhdistää vain kerran, mutta jos painat stoppia niin ei yhdistä enää uudestaan, vaan pitää käynnistää sovellus kokonaan uudestaan (mahdollisesti korjaus tulossa). Stop puolestaan toimii, eli sitä painaessa sulkee yhteyden eikä sovelluksella pysty ohjaamaan auto sen jälkeen. 

Sovellus toimii painalluksesta, eli pidät pohjassa niin auto menee siihen suuntaan kuin halutaan, siinä on pieni aikaviive eli ei pysähdy välittömästi, kun ottaa sormen pois napista. 