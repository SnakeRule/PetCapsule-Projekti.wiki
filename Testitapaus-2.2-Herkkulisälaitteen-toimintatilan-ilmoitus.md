### Testitapaus ID  : TCID4321

  * Testitapauksen suunnittelija: Jere Valtanen
  * Testitapauksen hyväksyjä: Lauri Moilanen
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.0 - 24.03.2016 - Lauri Moilanen - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - Jere Valtanen - testitapaus luotu

### Testin kuvaus

Tarkista että käyttäjä saa lisälaite välilehdellä ilmoituksen herkkuautomaatin toimintavalmiudesta

### Testin tavoite

Tarkistetaan, että ohjelmisto osaa tarkastaa herkkuautomaatin kytkennän OBUun ja ilmoittaa käyttäjälle onko herkkuautomaatti toiminnassa.

### Linkit

  * Vaatimus: [Herkkulisälaitteen tulee ilmoittaa käyttäjälle tilansa (Toiminnassa/Ei toiminnassa)](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-1-Herkkuautomaatti(Lis%C3%A4laite))  
  * Käyttötapaus: [Petcapsule herkkulisälaitteen herkkujen määärän tarkistus](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-2.2-:-Petcapsule-herkkulis%C3%A4laitteen-herkkujen-m%C3%A4%C3%A4%C3%A4r%C3%A4n-tarkistus)
  * Ominaisuus: [Ominaisuus 1 Herkkuautomaatti(Lisälaite)](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-1-Herkkuautomaatti(Lis%C3%A4laite))

### Alkutilanne (Pre-state): 

PetCapsule -yksikkö asennettuna ja toimintavalmiina, Herkkulisälaite asennettuna, PetCapsule palveluun luotu kirjautumistunnukset ja palveluun on kirjauduttu.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet herkkumäärillä 0%, 25%, 50%, 75% ja 100%
 1. Kytke herkkulisälaite OBUun
 2. Kirjaudu PetCapsule-palveluun
 3. Siirry Lisälaite-välilehdelle
 4. Tarkasta ilmoittaako lisälaite olevansa toimintavalmis
 5. Kirjaudu ulos palvelusta
 6. Kytke herkkulisälaite irti OBUsta
 7. Kirjaudu PetCapsule-palveluun
 8. Siirry Lisälaite-välilehdelle
 9. Tarkasta ilmoittaako lisälaite olevansa ei toimintavalmis
 10. Kirjaudu ulos palvelusta

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Herkkulisälaite -välilehti ilmoittaa onko lisälaite kytkettynä
 * *Huomioi:* esim. Lisälaitteen toimintatilan määritys ei saa kestää > 5s

### Testin lopputilanne (End-State)

 - Herkkulisälaite ilmoitti toimintatilansa oikein jokaisella testikerralla

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Herkkulisälaite ilmoittaa toimintatilansa oikein
FAIL Herkkulisälaite ilmoittaa toimintatilansa väärin