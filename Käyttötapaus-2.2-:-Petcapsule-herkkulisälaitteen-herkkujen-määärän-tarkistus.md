![Use Case 2](https://www.lucidchart.com/publicSegments/view/b8bf6d32-c7a0-43c7-a085-97df72465d72/image.png)
![Sekvenssikaavio](https://www.lucidchart.com/publicSegments/view/5503b93e-ce12-4303-9056-1ebab1d6051e/image.png)

**Laatija Jere Valtanen.**

10.2 / Versio 1
Prosessin kuvaus
Petcapsule herkkulisälaitteen herkkujen määärän tarkistus

rooli 1 Käyttäjä (Profiili1)
rooli 2 Observation unit (OBU)

**Esitiedot/ehdot**
Kuvataan käyttötapauksen esiehdot
Käyttäjä on luonut tunnukset PetCapsule -palveluun, ostanut oman PetCapsule yksikkönsä ja asentanut siihen herkkuautomaatti -lisälaitteen. Käyttäjä on kirjautunut PetCapsule palveluun verkkosivuilta tai mobiililaitteesta. Käyttäjä on PetCapsule sovelluksen herkkulisälaite -välilehdessä.

**Käytön kuvaus**

1. Käyttäjä on herkkulisälaite -välilehdellä
2. Palvelin lähettää OBUlle kyselyn herkkujen määrästä
3. OBU saa herkkujen määrän painona herkkusäiliöstä
4. OBU ilmoittaa herkkujen määrän käyttäjälle

**Poikkeukset**
_P1_
Herkkulisälaitteen säiliöstä ovat loppuneet herkut.


**Lopputulos**
Käyttäjä näkee kuinka paljon herkkuja lisälaitteen säiliössä on jäljellä.

**Käyttötiheys**
Herkkujen määrä tarkastetaan 0-10 kertaa päivässä