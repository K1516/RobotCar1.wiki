# Työn toteutus

Työn toteutuksessa on käytetty android studiota sovelluksen tekemiseen ja Raspberry Pi:tä auton liikkuvuuden tekemiseen. Sovelluksen tekoa helpotti huomattavasti samaan aikaan käyty kurssi android ohjelmoinnista. Sen avulla sain sovelluksen tehtyä aika nopeasti ilman suurta tutkimusta. Ainoa ongelma oli tuo mqtt:n saaminen toimivaksi. 


Python oli tosiaan itselle tuolloin vielä tuntematon kieli, joten piti aluksi hieman tutkia ja opetella sitä. Loppujen lopuksihan tuo sovellus on aika yksinkertainen. Uskoisin, että ilman pythonin tuntemustakaan siitä käy helposti ilmi mitä on tehty missäkin kohdassa. Aluksi piti tietenkin lisäillä kirjastoja, kuten raspberryn pinnien käyttöön, mqtt ja näppäimistön käyttö. Ilman raspberryn kirjastoa ohjelma ei osaisi tunnistaa pinnien käyttöä, liikkuvuus on tehty niin, että tietystä kirjaimesta liikkuu, joten näppäimistölle piti myös hakea kirjasto. Alla kuvassa kaikki kirjastot.

<img src="https://github.com/K1516/RobotCar1/blob/master/image/Python1.PNG" width="300" height="150"/>



Aluksi piti vain luoda jokaiselle liikkeelle oma funktio ja määrittää mitä raspberryn pinnejä käytetään siinä, sekä tietenkin määrittää mitä raspberryn pinnejä ylipäätänsä käytetään (Netistä löytyy määrityksen raspberryn jokaiselle pinnille, josta käy ilmi mikä kyseisen pinnin toimintatarkoitus on, jossakin virta ja jokin ohjelmoitava). Alla ensimäinen kuva raspberryn pinnien käyttöön. Itse käytin siis neljää pinniä juuri sen takia, jotta voi myöhemmin lisätä kaksi moottoria autoon. 

<img src="https://github.com/K1516/RobotCar1/blob/master/image/Python2.PNG" width="300" height="150"/>


Jokaisen liikeen funktiot alla olevassa kuvassa. Piti siis vain määritellä mistä pinnistä tulee virtaa ja mistä ei ja nämä tietenkin piti kytkeä oikein.

<img src="https://github.com/K1516/RobotCar1/blob/master/image/python5.PNG" width="300" height="450"/>


Nyt kun pinnit ja liikkuvuus on määritelty, pitää kertoa milloin kutsutaan mitäkin funktiota. Tähän tosiaan aluksi käytetään näppäimistöä, eli tietyn kirjaimen painalluksesta liikkuu siihen suuntaan. Määritin itse perus kirjaimet w, a, s ja d:n. Silloin kun painat esim w:tä, se tulostuu raspberryn terminaaliin ja siitä tunnistaa mitä liikettä pitäisi tehdä. Tämä on myös mobiilisovelluksessa tehtynä niin, että viestinä tulee raspberryyn w, a, s tai d, joka määrritellään oikeaan muotoon pythonille eli tuo rivi teksti= str(msg.payload) msg.payload on se, minkä raspberry saa sovelluksesta ja teksti kertoo viestin sisällön raspberylle, josta se sitten valitsee toiminnon, jota käyttää 

<img src="https://github.com/K1516/RobotCar1/blob/master/image/python4.PNG" width="300" height="150"/>


Yhteyden muodostaminen ja siihen tarvittava topicin määrittäminen tapahtuu seuraavasti alla olevassa kuvassa. 

<img src="https://github.com/K1516/RobotCar1/blob/master/image/python3.PNG" width="300" height="150"/>

Viimeinen vaihe oli muuttaa puhelimesta tuleva viesti siihen muotoon, että raspberryllä tehty sovellus tajuaa sen näppäimen painamiseksi. Tämän osion takia jäi projekti viimeistelemättä alkuperäiselle kurssille. Silloin jäi huomaamatta tuo viestin muutos tuohon komentoon liittyväksi. 

Tosiaan sovellus näyttää tältä:

<img src="https://github.com/K1516/RobotCar1/blob/master/image/Toteutussivu.jpg" width="400" height="600"/>

Eli aika pelkistetyn näköinen. Tuossakin oikeastaan turhaa on nuo start ja stop, koska ohjelma yhdistää käynnistäessä suoraan raspberryyn itsensä, eikä tuo start nappi toimi muuten oikein, eli se yhdistää vain kerran, mutta jos painat stoppia niin ei yhdistä enää uudestaan, vaan pitää käynnistää sovellus kokonaan uudestaan (mahdollisesti korjaus tulossa). Stop puolestaan toimii, eli sitä painaessa sulkee yhteyden eikä sovelluksella pysty ohjaamaan auto sen jälkeen. 

Sovellus toimii painalluksesta, eli pidät pohjassa niin auto menee siihen suuntaan kuin halutaan, siinä on pieni aikaviive eli ei pysähdy välittömästi, kun ottaa sormen pois napista. 