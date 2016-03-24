# Ominaisuus (Herkkuautomaatti)Lisälaite

* Ominaisuuden vastuuhenkilö: Jere Valtanen
* Status (Hyväksytty)

### Kuvaus

Herkkuautomaatti on lisälaite, jonka käyttäjä voi ostaa antaakseen lemmikilleen herkkuja etänä. Automaattia ohjataan puhelinapplikaation tai verkkosivujen herkkulisälaite -välilehdeltä. Automaatti tarkastaa herkkujen määrän ja ilmoittaa sen käyttäjälle ennen kuin käyttäjä voi antaa herkun.


### Käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 2.1 : Petcapsule sovelluksen herkkulisälaite välilehden käyttö](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-2.1-:-Petcapsule-sovelluksen-herkkulis%C3%A4laite--v%C3%A4lilehden-k%C3%A4ytt%C3%B6)


### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan, että lisälaite -välilehti on helposti löydettävissä
* Käyttäjänä haluan tietää kuinka paljon herkkuja lisälaitteessa on
* Käyttäjänä haluan määrittää kuinka paljon herkkuja annan lemmikilleni

### Käyttöliittymänäkymä/mock

![](http://imgur.com/RL5OEdS.png)
![](http://imgur.com/ygpgL9G.png)
![](http://imgur.com/hobn3BC.png)

[Kaikki mockit](http://imgur.com/a/0TaIb)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

[ID 1] * Lisälaite tulee olla liitettynä OBUun.
[ID 2] * Lisälaitetta voi ohjata puhelinapplikaatiolla tai verkkoselaimella.
* Herkkulisälaitteen tulee pystyä määrittämään herkkujen määrä.
* Herkkulisälaitteen tulee ilmoittaa käyttäjälle herkkujen määrä.
* Herkkulisälaitteen tulee ilmoittaa käyttäjälle tilansa (Toiminnassa/Ei toiminnassa)
* Annettavien herkkujen määrä tulee pystyä määrittämään.

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Yhteyden muodostaminen lisälaitteeseen saa kestää < 10s.
* Herkkujen määrä tulee pystyä määrittämään 10g tarkkuudella.

### Ominaisuuteen liittyvät rajaukset

* Käyttäjällä tulee olla herkkuautomaatti -lisälaite.
* Käyttäjän tulee olla kirjautuneena PetCapsule palveluun mobiiliapplikaation tai verkkosivujen kautta.

### Testauksessa huomioitavaa:

* Lisälaite on tehtävä lemmikille turvalliseksi
* Lisälaitetta ei saa olla mahdollista ylitäyttää


### Aikataulu/Roadmap

