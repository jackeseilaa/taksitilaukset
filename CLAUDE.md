# Kuljetuskirja – projektiohje

Kommunikoi suomeksi. Rahasummat aina euroina (€). Älä koskaan syötä salasanoja tai tunnuksia.

HUOM: repo on julkinen (GitHub Pages). Älä kirjoita tänne taulukon/Driven tunnisteita, henkilötietoja tai salaisuuksia. Ne ovat käyttäjän muistissa / Apps Script -projektissa.

## Yleiskuva
- PWA: `index.html` (versiotunniste `<div class="v-tag">V38.xx | Päivitetty: pp.kk.2026</div>`, nyt V38.59). Tausta Firestore.
- Syöttää Google Sheetin "Taksi_palkat_2026_v11" container-bound Apps Scriptin (web-app) kautta. doPost ajaa DEPLOYATTUA versiota: uusi versio pitää ottaa käyttöön (Ota käyttöön → Hallinnoi käyttöönottoja → kynä → Uusi versio → Ota käyttöön). Nyt versio 62.
- Taulukon kuukausivälilehdet (esim. MARRAS): otsikkorivi 5, data riviltä 6; KASSA-vuororivi (Selite sarakkeessa G); N=Aloitus km, O=Lopetus km, P=Ajettu km (kaava).
- Käyttäjä: taksinkuljettaja, AJarmo Oy / Taksipalvelu Simonen Oy. Kuljetuspalvelut vain AJarmo Oy:n kautta; purjehdus, vakuutus ja ajotoiminta pidetään erillään.

## Taulukkosynkka
- Tulevat ajot (V38.52: ajon päivä huomenna tai myöhemmin; saman päivän ajot menevät heti) eivät mene taulukkoon: `queueSheet` siirtää ne listaan `kk_sheet_deferred` (localStorage) ja lähettää soft-deleten; `syncDeferredRides` (datan latautuessa + 60 s välein) lähettää upsertin, kun ajon pvm+klo on ohi. Vapautus vaatii, että sovellus on auki.
- Varmistus (V38.49): `syncDeferredRides` lähettää lisäksi kaikki eilisen ja tämän päivän jo alkaneet ajot taulukkoon, jos laite ei ole niitä vielä lähettänyt tai ne ovat muuttuneet (`kk_sheet_synced`: id → hash). Näin ajo ei jää pois, vaikka odotus olisi ollut toisen laitteen muistissa. Upsert on idempotentti (id).
- V38.58: `flushSheetQueue` hakee jokaisen jonoalkion tiedot lähetyshetkellä Firestoren nykytilasta (`freshItem`): poistettu ajo lähtee soft-deletenä, tuleva ajo soft-deletenä, muuten upsert uusimmilla tiedoilla (`sheetOrder`, mitätöity → hinta 0). Jono tiivistetään (`compactQueue`, viimeisin per id), lähetyksellä 30 s aikakatkaisu, ja jonoa puretaan vasta kun Firestore-data on ladattu (`logsLoaded`). Syy: toisen laitteen tai vanhan jonon alkiot palauttivat poistettuja rivejä ja kumosivat uudempia muokkauksia. Älä kirjoita ajorivejä taulukkoon käsin ilman Tilaus-ID:tä (sarake W), koska synkka ei tunnista niitä ja niistä tulee tuplia.


## Vuodenvaihde (31.12.2026)
- Apps Script v62: `TABS` sisältää vuodet 2026 ("TAMMI"…) ja 2027 ("TAMMI 2027"…), indeksi = (vuosi − YEAR) × 12 + kuukausi − 1. Käytä aina `tabAt_(vuosi, kuukausi)` / `thisTab_()`, ei `TABS[kk - 1]`. Vuodeksi 2028: luo välilehdet "TAMMI 2028"… ja lisää 2028 listaan `[2027]`. `findById_` lukee uusimmasta kuukaudesta taaksepäin (`lastTabIx_`). `vuorotMerkitse_` vertaa myös vuotta.
- V38.59: `prices`-kutsu lähettää myös vuoden; viestin päivämäärä ilman vuotta tulkitaan lähimmäksi (`guessYear`); laskuliitteen oletusväli alkaa tammi–maaliskuussa edellisen vuoden marraskuusta.

## Ajopäiväkirja (index.html)
- Funktiot: `printLogbook(perRide, opts)`, `saveLogbookPdf`, `saveLogbooksFromModal` (#printDate, #printCar, #printMsg), `scriptCall`, `fetchDayShifts`, km-toiminto `openKmModal`/`saveKm`/`kmLoadDay`.
- Säännöt: `isAutoon=/autoon/i`; "Maksu autoon" -ajot eivät kuulu Laskuliitteeseen (tarkoituksella). Numeroautot/SMB: 5 riviä/lehti Driveen tallennuksessa; käsin painettu "oma lehti jokaiselle ajolle" (`ownSheet`) tekee aina yhden lehden per ajo kaikille autoille, ja siinä autoon maksetuista ajoista ei tule lehteä lainkaan (V38.57; Driveen tallennus ennallaan); tekstiautot (Ix3, Veho C, i7…): yksi lehti per ajo + yksi yhteenvetolehti autoon-ajoille.
- Kuukausitallennus (V38.50): `saveMonthLogbooksFromModal` (Tulosta-modaalin nappi) tallentaa valitun kuukauden 1. päivästä tähän päivään kaikki ajopäiväkirjat Driveen päivä kerrallaan (`logbookCarsForDay` + `printLogbook(save)`); samanniminen PDF korvataan.
- Lehdelle tulostuvat ajon kentät: Klo, Hinta, Lähtö→Meno, Matkustaja, Puhelin, Tilaaja, Lasku/Maksaja, Tavarakuljetus sekä Poikkeamat ("Poikkeama: …") ja Huomio ("Huom: …").
- Auton km syötetään käsin (taksamittarin km ≠ auton mittari).
- PDF Driveen: html2pdf.js 0.10.1 piilotetussa iframessa (kuvapohjainen). Nimet `Ajopäiväkirja_YYYY-MM-DD_<auto>.pdf`, samanniminen korvataan.
- Lomake: ei harmaata, ei lihavointia, kentät "Huomautettavaa toimistolle" ja "Auton kunto" poistettu; ajoriveillä ohut fontti.

## Vuororaportti (index.html)
- Kaksi vaihetta palvelimella: `shiftReport` (preview: kuva Driveen nimellä vuororaportti.jpg + OCR) ja `shiftReportCommit` (rivi Vuororaportit-välilehdelle, kuvan nimeäminen, ajopäiväkirjan PDF).
- V38.56: jos OCR-tarkistus on OK, `vrCommit(true)` tallentaa rivin automaattisesti. Muuten lomake vieritetään näkyviin ja tallennusnappi on sticky alareunassa. Kesken jäänyt raportti muistetaan (`kk_vr_pending`, localStorage), ja siitä varoitetaan seuraavalla avauksella. Syy: käyttäjä jäi useasti ensimmäiseen vaiheeseen, jolloin kuva meni Driveen mutta rivi puuttui.

## Viestinjäsennin (index.html `parseMessage`)
- Yksi kyyti per viesti. Tunnistaa: päivämäärä (pp.kk.vvvv, pp.kk., tänään/huomenna), `klo hh.mm`, hinta (`€`), `Lähtö`/`Meno` (V38.51: osoite voi olla samalla rivillä kaksoispisteen tai viivan jälkeen, esim. `Lähtö: osoite`, tai seuraavalla rivillä), `Kyytiin:`/`Nimi:`, `Tilaaja:`, `Huomio:`.

## Työtavat
- Julkaisu: push → GitHub Pages (1–3 min). Tarkista no-cache fetchillä (`?nc=<ts>`) ja versiotunnisteen regexillä ennen testausta.
- Syntaksitarkistus: poimi `<script type="module">` sisältö tiedostoon ja aja `node --check`.
- Älä käytä yksittäisiä lainausmerkkejä fonttilistoissa (rikkoo JS-merkkijonon).
- Bumppaa versio aina muutoksessa; commit-viestit suomeksi tai lyhyesti.

## Tulostus (ratkaistu)
- HP Envy 4500 (mustesuihku) tulosti ajopäiväkirjan sumeana; laser (testattu 15.–20.11.2026) tulostaa sovelluksen PDF:n erinomaisesti. Vika oli siis tulostimessa, ei sovelluksessa eikä PDF:ssä. Vektoriversiota ei tarvita.
- Pienet arvokentät (ID, pvm, klo, matkamittari, kassa) ovat 17 px (V38.38): 11 px:llä numerot 2 ja 7 menivät rikki mustesuihkulla.
- Varalle: `tools/vektoripdf/build.py` rakentaa vektori-PDF:n sivujen datasta (data.json) → `google-chrome --headless=new --no-sandbox --no-pdf-header-footer --print-to-pdf=out.pdf out.html`. TrueType-fontti (Carlito) pakollinen; OTF/CFF-fontit (Inter) päätyvät Type 3 -fonteiksi.
- Jos mustesuihkulla tulostetaan: laatu "Normaali" + "vain musta muste" voi auttaa.

## Avoimet asiat
1. 4.11. ja 5.11. ajopäiväkirjoista puuttuu auton km (käyttäjä täyttää km-toiminnolla, sitten uusinta).
2. Ix3/ix3-nimeämisen yhtenäistäminen (valinnainen).
3. 4.11. Kone Oy -ajon 5 € korjaus (80→75 €) tämän viikon laskulla.
