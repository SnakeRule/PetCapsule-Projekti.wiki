### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Tiia Aarnio
  * Testitapauksen hyväksyjä: Lauri Moilanen
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Tiia Aarnio - testitapaus luotu

### Testin kuvaus

Tarkista, että facebookilla rekisteröityminen toimii moitteettomasti.

### Testin tavoite

Tarkistetaan, että facebookilla rekisteröitymisen linkki ohjaa facebookin login-sovellukseen ja päästää tätä kautta luomaan PetCapsule-tunnuksen.

### Linkit

  * Vaatimus: [Facebookilla rekisteröityminen](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-4-Rekister%C3%B6ityminen) Rekisteröityminen on mahdollista pelkällä facebook-tilillä
  * Käyttötapaus: [Rekisteröityminen puhelimella](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-1.2:-Rekister%C3%B6ityminen-puhelinsovelluksessa)
  * Ominaisuus: [Rekisteröityminen](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-4-Rekister%C3%B6ityminen)

### Alkutilanne (Pre-state): 

Palvelut saavutettavissa, facebook-tili käytössä.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet 
 1. Paina rekisteröidy facebookilla -linkkiä.
 2. Varmista, että linkki ohjaa facebookin login-sovellukseen.
 3. Varmista, että tunnuksen luonti onnistui.
 4. Kirjaudu sisään palveluun.
 5. Kirjaudu ulos palvelusta.

### Huomioitava testin aikana

 * *Huomioi:* Rekisteröitymislinkki vie suoraan facebookin login-ruutuun.
 * *Huomioi:* Facebookkiin kirjautumisen jälkeen sovellus palaa PetCapsulen login ruutuun ja tunnus on valmis käytettäväksi.

### Testin lopputilanne (End-State)

 - Jokainen facebookilla rekisteröityminen onnistui halutulla tavalla.
 - Jokainen facebookilla rekisteröity tunnus oli heti valmis käytettäväksi.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

 - PASS Facebookilla rekisteröity tunnus toimi normaalisti.
 - FAIL Facebookilla rekisteröidyllä tunnuksella ei pääse kirjautumaan PetCapsuleen.