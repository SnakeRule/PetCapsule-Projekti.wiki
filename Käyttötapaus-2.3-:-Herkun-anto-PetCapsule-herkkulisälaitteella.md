![Use Case 2](https://www.lucidchart.com/publicSegments/view/b8bf6d32-c7a0-43c7-a085-97df72465d72/image.png)

**Laatija Jere Valtanen.**

10.2 / Versio 1
Prosessin kuvaus
Herkun anto PetCapsule herkkulisälaitteella

rooli 1 Käyttäjä (Profiili1)
rooli 2 Observation unit (OBU)

**Esitiedot/ehdot**
Kuvataan käyttötapauksen esiehdot
Käyttäjä on luonut tunnukset PetCapsule -palveluun, ostanut oman PetCapsule yksikkönsä ja asentanut siihen herkkuautomaatti -lisälaitteen. Käyttäjä on kirjautunut PetCapsule palveluun verkkosivuilta tai mobiililaitteesta. Käyttäjä on PetCapsule sovelluksen herkkulisälaite -välilehdessä. Herkkusäiliössä on herkkuja.

**Käytön kuvaus**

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

**Käyttötiheys**
Herkkuja annetaan 0-10 kertaa päivässä