### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Lauri Moilanen
  * Testitapauksen hyväksyjä: Jere Valtanen
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Lauri Moilanen - testitapaus luotu

### Testin kuvaus

Asetetaan valvonnan asetukset puhelinapplikaatiolla

### Testin tavoite

Asetukset asettuvat käyttäjän tekemien päätösten mukaan

### Linkit

  * Vaatimus: [Käyttäjällä täytyy olla mahdollisuus määritellä asetuksia](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-7-Valvonnan-k%C3%A4ynnist%C3%A4minen-et%C3%A4n%C3%A4) 
  * Käyttötapaus: [Use Case](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-3.1-Valvonnan-k%C3%A4ynnist%C3%A4minen)
  * Ominaisuus: [Valvonnan käynnistäminen](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-7-Valvonnan-k%C3%A4ynnist%C3%A4minen-et%C3%A4n%C3%A4)

### Alkutilanne (Pre-state): 

Käyttäjä on kirjautunut PetCapsule-palveluun ja on yhteydessä internetiin.

### Testiaskeleet (Test Steps)

 1. Käyttäjä menee "Valvonnan asetukset" osioon PetCapsule-applikaatiossa
 2. Käyttäjä asettaa asetukset haluamallaan tavalla
 3. Käyttäjä tallentaa asetukset

### Huomioitava testin aikana

 * *Huomioi:* Asetusten välittäminen OBU:lle
 * *Huomioi:* OBU:n lähettämät viestit

### Testin lopputilanne (End-State)

Käyttäjän asettamat asetukset menivät OBU:lle, ja se toimii niiden mukaisesti valvonnan käynnistyessä.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS OBU lähettää käyttäjältä viestejä asetusten mukaisesti
* FAIL OBU ei lähetä viestejä asetusten mukaisesti