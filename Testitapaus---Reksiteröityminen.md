### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Tiia Aarnio
  * Testitapauksen hyväksyjä: Lauri Moilanen
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Tiia Aarnio - testitapaus luotu

### Testin kuvaus

Tarkista, että rekisteröitymisen yhteydessä lähtevä vahvistuslinkki lähtee syötettyyn sähköpostiin.

### Testin tavoite

esim: Tarkistetaan, että vahvistuslinkki lähtee haluttuun sähköpostiosoitteeseen alle 15 sekunnin sisällä.

### Linkit

  * Vaatimus: [Sähköpostin vahvistuslinkki](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-4-Rekister%C3%B6ityminen) Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [Rekisteröityminen puhelimella](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-1.2:-Rekister%C3%B6ityminen-puhelinsovelluksessa)
  * Ominaisuus: [Rekisteröityminen](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-4-Rekister%C3%B6ityminen)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, ajanmittaus mahdollista.

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Täytä testitunnukesen tiedot rekisteröitymislomakkeeseen.
 2. Mittaa sähköpostin lähetykseen/saapumiseen kuluva aika.
 3. Varmista vahvistuslinkin toimivuus.
 4. Kirjaudu sisään palveluun.
 5. Kirjaudu ulos palvelusta.

### Huomioitava testin aikana

 * *Huomioi:* Vahvistuslinkki vie suoraan login-ruutuun.
 * *Huomioi:* Vahvistuslinkki saapuu minuutin sisällä.

### Testin lopputilanne (End-State)

 - Jokainen vahvistuslinkki saapui onnistuneesti perille
 - Jokainen vahvistuslinkki toimi halutulla tavalla

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Vahvistuslinkin saapumiseen kului aikaa < 1 minuutti
FAIL Vahvistuslinkin saapumiseen kului aikaa  > 1 minuutti