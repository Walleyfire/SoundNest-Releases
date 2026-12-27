# SoundNest Windowsille

**[Lataa uusin SoundNest-asentaja](https://github.com/Walleyfire/SoundNest-Releases/releases/latest/download/SoundNest-Setup.exe)** · [Lataa portable ZIP](https://github.com/Walleyfire/SoundNest-Releases/releases/latest/download/SoundNest-portable.zip)

SoundNest on suomenkielinen Windows 10/11 x64 -sovellus YouTube- ja Spotify-linkkien käsittelyyn ja oman musiikkikirjaston järjestämiseen. Lataukset voi tallentaa FLAC-, MP3-, Opus- tai M4A-muodossa.

## Uutta versiossa 2.0.9

- **Latauksia kerralla** -valikossa on nyt kuusi vaihtoehtoa. Voit valita 1, 2, 5, 10, 15 tai 20. Oletus on edelleen **15**, ja SoundNest muistaa valintasi.
- Voit keskeyttää YouTube- tai Spotify-jonon, vaihtaa latausmäärää ja painaa **Jatka jonoa**. Sama valinta toimii myös kirjautumisvirheen jälkeen, kun olet tuonut uuden istunnon.
- Spotify-jonon edistyminen ja jäljellä olevan ajan arvio näkyvät myös silloin, kun lataat yhden kappaleen kerrallaan.

### Latausmäärän muuttaminen kesken jonon

1. Paina **Keskeytä** ja odota, että **Jatka jonoa** tulee näkyviin. Jos kirjautumisvirhe pysäytti jonon, tuo ensin uusi istunto painikkeella **Tuo istunto selaimesta**.
2. Vaihda **Latauksia kerralla** esimerkiksi arvosta 15 arvoon 5. Arvolla 1 kappaleet käsitellään yksi kerrallaan.
3. Paina **Jatka jonoa**. SoundNest säilyttää alkuperäiset linkit, lähteen, tallennuskansion, tiedostomuodon ja kansiomuodon. Valmiit kappaleet ohitetaan. Keskeneräinen kappale voi alkaa alusta.

Jonoa voi jatkaa saman käyttökerran aikana. Uuden jonon aloittaminen tai sovelluksen sulkeminen poistaa jatkettavan jonon. Valmiit tiedostot ja lataushistoria säilyvät.

## Uutta versiossa 2.0.8

- YouTube-istunnon voi tuoda selaimen ollessa auki SoundNest-lisäosan ja yhdistämiskoodin avulla.
- Firefoxin Mozillan allekirjoittaman lisäosan 1.0.3 voi asentaa pysyvästi. Chromium-lisäosa on saatavilla Opera GX:lle, Operalle, Chromelle, Edgelle, Bravelle ja Vivaldille. Molemmilla lisäosilla on SoundNest-kuvake.
- Istunnon tuonti suljetusta selaimesta on edelleen käytettävissä.
- Jo ladatut kappaleet tunnistetaan valitusta tallennuskansiosta ja sen alikansioista artistin, kappaleen nimen ja tiedostomuodon perusteella. Saman kappaleen uusi lataus ohitetaan myös eri soittolistojen välillä.

## Uutta versiossa 2.0.6

- Suurempi linkkikenttä, pitkien linkkien rivitys ja vedettävä jakaja linkkikentän ja latausjonon välissä.
- Numeroiduissa ja genren mukaan järjestetyissä kansioissa enintään 200 kappaletta kansiota kohden.
- Päivitetty yt-dlp 2026.12.12, Deno 2.9.10 ja FFmpeg / ffprobe (autobuild 2026-12-22).
- Neuvoa-antava kirjautumisvaroitus ei enää pysäytä latausjonoa. Varsinainen kirjautumisvirhe tai vanhentunut istunto pysäyttää jonon, jota voi jatkaa uuden istunnon tuonnin jälkeen.

## Asennus ja päivitykset

Avaa asennusohjelma ja seuraa ohjeita. Portable-pakettia käytettäessä pura koko ZIP samaan kansioon ja käynnistä SoundNest.exe. Säilytä `tools`-, `session-host`- ja `browser-extension`-kansiot exe-tiedoston vieressä.

Asennuksen jälkeen avaa SoundNestissa **Työkalujen päivitykset**, valitse **SoundNest** ja paina **Päivitä valitut**, kun päivitys on saatavilla. Samassa ikkunassa voit päivittää yt-dlp:n, Denon ja FFmpegin.

[Kaikki julkaisut ja julkaisutiedot](https://github.com/Walleyfire/SoundNest-Releases/releases)

## Selainlisäosan asennus

Versio 2.0.9 sisältää lisäosat asennuskansiossa. Voit ladata ne myös erikseen [julkaisusta v2.0.9](https://github.com/Walleyfire/SoundNest-Releases/releases/tag/v2.0.9).

### Firefox

1. Avaa SoundNestissa **Tuo istunto selaimesta**, valitse **Firefox** ja paina **Tuo lisäosasta**.
2. Paina **Ota lisäosayhteys käyttöön**, jotta SoundNest voi ottaa vastaan istunnon paikallisesti.
3. Paina **Avaa lisäosakansio** ja etsi **SoundNest-Firefox-1.0.3.xpi**. Voit myös [ladata Firefox-lisäosan GitHubista](https://github.com/Walleyfire/SoundNest-Releases/releases/download/v2.0.9/SoundNest-Firefox-1.0.3.xpi).
4. Avaa Firefoxin osoiteriviltä `about:addons`, valitse hammasrattaan valikosta **Asenna lisäosa tiedostosta…** ja avaa XPI-tiedosto. Hyväksy asennus.

Mozillan allekirjoittama lisäosa toimii Windowsin Firefox 140:ssä ja uudemmissa versioissa. Se pysyy asennettuna selaimen uudelleenkäynnistyksen jälkeen. Asenna uudempi XPI samalla tavalla päivittääksesi lisäosan.

### Opera GX, Opera, Chrome, Edge, Brave ja Vivaldi

1. Avaa SoundNestissa **Tuo istunto selaimesta**, valitse selain ja paina **Tuo lisäosasta**.
2. Paina **Ota lisäosayhteys käyttöön** ja **Avaa lisäosakansio**. Voit vaihtoehtoisesti [ladata Chromium-lisäosan ZIP-pakettina](https://github.com/Walleyfire/SoundNest-Releases/releases/download/v2.0.9/SoundNest-Chromium-1.0.3.zip) ja purkaa paketin pysyvään kansioon.
3. Avaa selaimesi laajennusten hallinta alla olevasta osoitteesta, ota kehittäjätila käyttöön ja valitse **Lataa pakkaamaton** (Load unpacked).
4. Valitse lisäosakansio, jossa on `manifest.json`.

| Selain | Laajennusten hallinta |
|---|---|
| Opera ja Opera GX | `opera://extensions` |
| Chrome | `chrome://extensions` |
| Edge | `edge://extensions` |
| Brave | `brave://extensions` |
| Vivaldi | `vivaldi://extensions` |

Päivitä Chromium-lisäosa korvaamalla ladatun kansion sisältö uudemman version tiedostoilla ja painamalla laajennusten hallinnassa lisäosan **Lataa uudelleen** -painiketta.

## Istunnon tuonti

### Selain auki

1. Kirjaudu YouTubeen haluamassasi selainprofiilissa ja jätä YouTube-välilehti aktiiviseksi.
2. Valitse SoundNestissa selain, paina **Tuo lisäosasta** ja kopioi yhdistämiskoodi.
3. Avaa SoundNest-lisäosa selaimen lisäosavalikosta ja liitä koodi. Hyväksy YouTube-käyttöoikeus ensimmäisellä kerralla painamalla **Salli YouTube**.
4. Tarkista tarvittaessa yhteys painikkeella **Testaa yhteys** ja käynnistä tuonti painamalla **Tuo YouTube-istunto**.
5. Odota SoundNestin ilmoitusta onnistuneesta tuonnista. Jos yhdistämiskoodi vanhenee, paina SoundNestissa **Uusi koodi**. Koodi on kertakäyttöinen ja voimassa kaksi minuuttia.

Lisäosa lukee aktiivisen YouTube-välilehden evästetilan voimassa olevat YouTube-evästeet, mukaan lukien kirjautumisevästeet, vain käyttäjän käynnistämässä tuonnissa. Evästeet siirretään paikallisen, nykyiselle Windows-käyttäjälle rajatun yhteyden kautta SoundNestiin ja tallennetaan Windowsin DPAPI-salauksella. **Testaa yhteys** ei lue evästeitä. Lisäosa ei lähetä istuntoa palvelimelle eikä tue yksityisen selausikkunan tuontia. Älä jaa kertakäyttökoodia tai evästetietoja muille.

### Selain suljettu

1. Kirjaudu YouTubeen ja tee sen pyytämä varmistus selaimessa.
2. Sulje selain, avaa SoundNestissa **Tuo istunto selaimesta** ja valitse selaimesi.
3. Valitse tarvittaessa oma profiilikansio ja paina **Tuo suljetusta selaimesta**. Tyhjä profiilikansiokenttä käyttää selaimen oletuskansiota.

Onnistuneen tuonnin jälkeen voit jatkaa pysähtynyttä latausjonoa **Jatka jonoa** -painikkeella. Istunto on käytössä molemmille latauslähteille. Jos lisäosan yhteys ei toimi, kokeile **Ota lisäosayhteys käyttöön** uudelleen ja luo tuore yhdistämiskoodi tai käytä suljetun selaimen tuontia.
