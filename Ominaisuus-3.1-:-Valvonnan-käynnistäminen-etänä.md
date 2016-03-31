# Ominaisuus Valvonnan käynnistäminen etänä

* Ominaisuuden vastuuhenkilö: Lauri Moilanen
* Status: Ehdotus

### Kuvaus

Käyttäjä voi käynnistää valvonnan etänä, puhelimella tai verkkosivun kautta.

### Käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-3.1-Valvonnan-k%C3%A4ynnist%C3%A4minen)


### Alustavat käyttäjätarinat (User Storys)

* _Käyttäjänä haluan päästä valvomaan lemmikkiäni missä ja milloin vain ja että se tapahtuu helposti!_
* _Ylläpitäjänä haluan, että kirjautuminen on tietoturvallista_


### Käyttöliittymänäkymä/mock

![](http://i.imgur.com/fWHJtkL.png)

[FluidUI](https://www.fluidui.com/editor/live/preview/p_NtPBLyXR0pfSX5GJZ2ffqZRIRtRyXFBZ.1457610359037)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* PetCapsulen täytyy olla yhteydessä Internettiin
* Valvonnan voi käynnistää puhelimella
* Valvonnan voi käynnistää nettisivun kautta
* OBU:ssa olevan kameran täytyy näyttää videokuvaa
* Käyttäjällä täytyy olla mahdollisuus määritellä asetuksia
* OBU:n täytyy lähettää käyttäjälle viestejä käyttäjän asettamien asetusten mukaisesti

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Yhteyden muodostaminen saa kestää <5s
* Viestien lähettäminen täytyy tapahtua välittömästi

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Käyttäjällä täytyy olla internet-yhteys
* Käyttäjällä täytyy olla puhelinapplikaatio tai pääsy nettisivulle

### Testauksessa huomioitavaa:

* Tietoturva
* Stabiilius
* [Testitapaus 3.1 : Valvonnan asetusten määrittäminen](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Testitapaus-3.1-:-Valvonnan-asetusten-m%C3%A4%C3%A4ritt%C3%A4minen)
* [Testitapaus 3.2 : Valvonnan käynnistäminen puhelinapplikaation kautta](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Testitapaus-3.2-:-Valvonnan-k%C3%A4ynnist%C3%A4minen-puhelinapplikaation-kautta)