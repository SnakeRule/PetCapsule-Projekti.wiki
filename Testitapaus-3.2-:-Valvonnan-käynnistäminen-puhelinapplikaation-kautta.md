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

  * Vaatimus: [Valvonnan voi käynnistää puhelimella](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-7-Valvonnan-k%C3%A4ynnist%C3%A4minen-et%C3%A4n%C3%A4)
  * Käyttötapaus: [Use Case](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-3.1-Valvonnan-k%C3%A4ynnist%C3%A4minen)
  * Ominaisuus: [Valvonnan käynnistäminen etänä](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-7-Valvonnan-k%C3%A4ynnist%C3%A4minen-et%C3%A4n%C3%A4)

### Alkutilanne (Pre-state): 

Käyttäjä on kirjautunut PetCapsule-palveluun ja on yhteydessä internetiin. Käyttäjä on myös asettanut valvonta-asetukset.

### Testiaskeleet (Test Steps)

 1. Käyttäjä menee "Valvonta" osioon PetCapsule-applikaatiossa
 2. Käyttäjä painaa "Aloita Valvonta"
 3. Käyttäjä saa ilmoituksia OBU:lta säätämiensä asetusten mukaisesti

### Huomioitava testin aikana

 * *Huomioi:* Käyttäjän valitsemat asetukset
 * *Huomioi:* OBU:n ja puhelimen internet-yhteydet

### Testin lopputilanne (End-State)

- Valvonta käynnistyi käyttäjän asettamien asetusten mukaisesti

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS Valvonta käynnistyi oikeilla asetuksilla
* FAIL Valvonta ei käynnisty oikeilla asetuksilla


