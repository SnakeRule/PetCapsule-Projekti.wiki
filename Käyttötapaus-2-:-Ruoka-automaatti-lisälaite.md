![Use Case 2](https://www.lucidchart.com/publicSegments/view/d47ae7cb-39b9-4a66-bc1c-141eb84a3c7c/image.png)

**Laatija Jere Valtanen.**

10.2 / Versio 1
Prosessin kuvaus
Petcapsule sovelluksen herkkulisälaite -välilehden käyttö

rooli 1 Käyttäjä (Profiili1)
rooli 2 Observation unit (OBU)

**Esitiedot/ehdot**
Käyttäjä on luonut tunnukset PetCapsule -palveluun, ostanut oman PetCapsule yksikkönsä ja asentanut siihen herkkuautomaatti -lisälaitteen. Käyttäjä on kirjautunut PetCapsule palveluun verkkosivuilta tai mobiililaitteesta

1. Käyttäjä valitsee sovelluksesta herkkulisälaite -välilehden
2. Käyttäjä saa eteensä näytön, josta löytyy herkkujen määrä sekä herkun antonäppäin

**Poikkeukset**
_P1_
Käyttäjä valitsee väärän välilehden ja joutuu palaamaan taaksepäin.


**Lopputulos**
Käyttäjä pääsee sovelluksessa herkkulisälaite -välilehdelle

**Käyttötiheys **
Välilehdellä käydään 0-10 kertaa päivässä

===================================================================================================

**Laatija Jere Valtanen.**

10.2 / Versio 1
Prosessin kuvaus
Petcapsule herkkulisälaitteen herkkujen määärän tarkistus

rooli 1 Käyttäjä (Profiili1)
rooli 2 Observation unit (OBU)

**Esitiedot/ehdot**
Kuvataan käyttötapauksen esiehdot
Käyttäjä on luonut tunnukset PetCapsule -palveluun, ostanut oman PetCapsule yksikkönsä ja asentanut siihen herkkuautomaatti -lisälaitteen. Käyttäjä on kirjautunut PetCapsule palveluun verkkosivuilta tai mobiililaitteesta. Käyttäjä on PetCapsule sovelluksen herkkulisälaite -välilehdessä.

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

===================================================================================================

**Laatija Jere Valtanen.**

10.2 / Versio 1
Prosessin kuvaus
Herkun anto PetCapsule herkkulisälaitteella

rooli 1 Käyttäjä (Profiili1)
rooli 2 Observation unit (OBU)

**Esitiedot/ehdot**
Kuvataan käyttötapauksen esiehdot
Käyttäjä on luonut tunnukset PetCapsule -palveluun, ostanut oman PetCapsule yksikkönsä ja asentanut siihen herkkuautomaatti -lisälaitteen. Käyttäjä on kirjautunut PetCapsule palveluun verkkosivuilta tai mobiililaitteesta. Käyttäjä on PetCapsule sovelluksen herkkulisälaite -välilehdessä. Herkkusäiliössä on herkkuja.

1. Käyttäjä valitsee sovelluksesta "Anna herkku" painikkeen
2. Palvelin avaa ikkunan jossa määritetään annettavien herkkujen määrä
3. Käyttäjä määrittää annettujen herkkujen määrän
4. Palvelin lähettää OBUlle komennon antaa herkku
5. OBU käskee herkkulisälaitetta antamaan herkun

**Poikkeukset**
_P1_
Herkkulisälaitteen säiliöstä ovat loppuneet herkut.
_P2_
Herkkusäilien suuaukko tukkeutuu.
_P3_
Käyttäjä määrittää epähuomiossa liian suuren määrän annettavia herkkuja

**Lopputulos**
Herkkulisälaite antaa lemmikille herkkuja määritellyn määrän

**Käyttötiheys **
Herkkuja annetaan 0-10 kertaa päivässä
