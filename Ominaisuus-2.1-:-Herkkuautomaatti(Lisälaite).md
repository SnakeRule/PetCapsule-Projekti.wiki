# Ominaisuus (Herkkuautomaatti)Lisälaite

* Ominaisuuden vastuuhenkilö: Jere Valtanen
* Status (Hyväksytty)

### Kuvaus

Herkkuautomaatti on lisälaite, jonka käyttäjä voi ostaa antaakseen lemmikilleen herkkuja etänä. Automaattia ohjataan puhelinapplikaation tai verkkosivujen herkkulisälaite -välilehdeltä. Automaatti tarkastaa herkkujen määrän ja ilmoittaa sen käyttäjälle ennen kuin käyttäjä voi antaa herkun.


### Käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 2.1 : Petcapsule sovelluksen herkkulisälaite välilehden käyttö](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-2.1-:-Petcapsule-sovelluksen-herkkulis%C3%A4laite--v%C3%A4lilehden-k%C3%A4ytt%C3%B6)


### Alustavat käyttäjätarinat (User Storys)

* 1. Käyttäjänä haluan, että lisälaite -välilehti on helposti löydettävissä
* 2. Käyttäjänä haluan tietää kuinka paljon herkkuja lisälaitteessa on
* 3. Käyttäjänä haluan määrittää kuinka paljon herkkuja annan lemmikilleni

### Käyttöliittymänäkymä/mock

![](http://imgur.com/RL5OEdS.png)
![](http://imgur.com/ygpgL9G.png)
![](http://imgur.com/hobn3BC.png)

[Interaktiivinen Moockup](https://ninjamock.com/s/ZBDMS)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* 1. Lisälaite tulee olla liitettynä OBUun.
* 2. Lisälaitetta voi ohjata puhelinapplikaatiolla tai verkkoselaimella.
* 3. Herkkulisälaitteen tulee pystyä määrittämään herkkujen määrä.
* 4. Herkkulisälaitteen tulee ilmoittaa käyttäjälle herkkujen määrä.
* 5. Herkkulisälaitteen tulee ilmoittaa käyttäjälle tilansa (Toiminnassa/Ei toiminnassa)
* 6. Annettavien herkkujen määrä tulee pystyä määrittämään.

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* 1. Yhteyden muodostaminen lisälaitteeseen saa kestää < 10s.
* 2. Herkkujen määrä tulee pystyä määrittämään 5g tarkkuudella.

### Ominaisuuteen liittyvät rajaukset

* 1. Käyttäjällä tulee olla herkkuautomaatti -lisälaite.
* 2. Käyttäjän tulee olla kirjautuneena PetCapsule palveluun mobiiliapplikaation tai verkkosivujen kautta.

### Testauksessa huomioitavaa:

* 1. Lisälaite on tehtävä lemmikille turvalliseksi
* 2. Lisälaitetta ei saa olla mahdollista ylitäyttää
* [Testitapaus 2.1 : Herkkulisälaite Herkkujen määrän tarkastus](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Testitapaus-2.1-:-Herkkulis%C3%A4laite---Herkkujen-m%C3%A4%C3%A4r%C3%A4n-tarkastus)
* [Testitapaus 2.2 : Herkkulisälaitteen toimintatilan ilmoitus](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Testitapaus-2.2-:-Herkkulis%C3%A4laitteen-toimintatilan-ilmoitus)

