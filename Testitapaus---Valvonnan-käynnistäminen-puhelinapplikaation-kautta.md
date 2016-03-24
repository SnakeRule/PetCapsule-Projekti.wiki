### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Lauri Moilanen
  * Testitapauksen hyväksyjä: Jere Valtanen
  * Luontipvm : 24.03.2016

### Päivityshistoria

* Versio 0.1 - 24.03.2016 - Lauri Moilanen - testitapaus luotu

### Testin kuvaus

Testataan onnistuuko valvonnan käynnistäminen ja valvonta puhelinapplikaation kautta.

### Testin tavoite

Tarkistetaan puhelinapplikaation ja OBU:n välinen toiminta. 

### Linkit

  * Vaatimus: [Valvonnan voi käynnistää puhelimella](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-7-Valvonnan-k%C3%A4ynnist%C3%A4minen-et%C3%A4n%C3%A4)sekuntia   
  * Käyttötapaus: [Use Case](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-3.1-Valvonnan-k%C3%A4ynnist%C3%A4minen)
  * Ominaisuus: [Valvonnan käynnistäminen etänä](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-7-Valvonnan-k%C3%A4ynnist%C3%A4minen-et%C3%A4n%C3%A4)

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjaantumiseen kuluva aika
 3. Kirjaudu ulos palvelusta

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia