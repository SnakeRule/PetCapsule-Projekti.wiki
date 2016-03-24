### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Jere Valtanen
  * Testitapauksen hyväksyjä: Tiia Aarnio
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - Jere Valtanen - testitapaus luotu

### Testin kuvaus

Tarkista että herkkujen tarkastettu ja ilmoitettu määrä on oikein viiden gramman tarkkuudella

### Testin tavoite

Tarkistetaan, että ohjelmisto osaa määrittää lisättyjen herkkujen määrän oikein. Herkkujen määrä testataan tyhjänä, 25% täynnä, puolitäytenä, 75% täynnä ja täynnä. Tarkastetaan käyttäjärajapinnasta

### Linkit

  * Vaatimus: [Herkkulisälaitteen tulee ilmoittaa käyttäjälle herkkujen määrä.](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-1-Herkkuautomaatti(Lis%C3%A4laite))
   
  * Käyttötapaus: [Petcapsule herkkulisälaitteen herkkujen määärän tarkistus](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/K%C3%A4ytt%C3%B6tapaus-2.2-:-Petcapsule-herkkulis%C3%A4laitteen-herkkujen-m%C3%A4%C3%A4%C3%A4r%C3%A4n-tarkistus)
  * Ominaisuus: [Ominaisuus 1 Herkkuautomaatti(Lisälaite)](https://github.com/SnakeRule/PetCapsule-Projekti/wiki/Ominaisuus-1-Herkkuautomaatti(Lis%C3%A4laite))

### Alkutilanne (Pre-state): 

PetCapsule -yksikkö asennettuna ja toimintavalmiina, Herkkulisälaite asennettuna, PetCapsule palveluun luotu kirjautumistunnukset ja palveluun on kirjauduttu.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet herkkumäärillä 0%, 25%, 50%, 75% ja 100%
 1. Siirry herkkulisälaite -välilehteen
 2. Tarkasta herkkujen ilmoitettu painoarvo (Sallittu heittu +- 5 grammaa)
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