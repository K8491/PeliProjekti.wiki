Suurin osa on vielä paperilla.....

# Lyhyesti
realiaikainen peli missä pelaaja voi liikkua, ampua ja tulla ammutuksi.
Käytetään WPF:stä hyödyksi databindingia ja eventtejä.

((riippuen ajasta ja jaksamisesta tarkoitus olisi luoda peli missä pelaaja voidaan tallettaa ja peliä voidaan jatkaa.
jos tämä ei toteudu niin ainakin highscore tyyppinen tiedosto osoittamaan että jotain sentää saa toimimaan.))
***

## Olioita
*  - Pelaaja olio
*  - Viholliset
*  - Seinät
*  - Ammukset

## Yhteneväisyyksiä
*  - ID
*  - Koko
*  - Sijainti tiedot (x,y)
*  - Nimi

## //pelaajalla ja vihollisilla
*  - liike()
*  - ampuu() (ainakin pelaaja ja vihollinen ampuu)
*  - lataa (jos pystyy ampua)

## Huomioitavia ominaisuuksia
* Kimpoaminen
* törmääminen
* olioiden generoiminen (ei kovakoodattu).

Mahdollisesti mukaan tulee tiedostoista lukemista ja oloopiden välittämistä tietokantaan, riippuen resurssien käytön tehokkuudesta (tai suomeksi jaksaako sitä tehdä (ノ°Д°）ノ︵ ┻━┻)