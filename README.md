# Söwda depderi – APK ýasamak

Bu papkada Capacitor taslamasy bar. Telefon üçin APK ýasamagyň iki ýoly:

## A ýoly: Kompýuterde hiç zat guramazdan (GitHub Actions)

1. https://github.com saýtynda mugt hasap açyň we täze repository dörediň (mysal: soda-depderi).
2. Bu ZIP-iň içindäki **ähli faýllary we papkalary** repository-e ýükläň (Add file > Upload files).
   `.github` papkasy gizlin papkadyr; ony sürüp taşlaň. Bolmasa "Create new file" bilen
   `.github/workflows/android.yml` ady bilen täze faýl açyp, mazmunyny göçürip ýapyşdyryň.
3. Repository-niň **Actions** goýbermesine giriň, "APK ýasamak" iş akymyny saýlap **Run workflow** basyň.
4. 5-10 minutdan soň tamamlanan işe giriň, aşakdaky **Artifacts** bölüminden `soda-depderi-apk` ýükläň (ZIP, içinde app-debug.apk).
5. APK-ny telefona geçirip açyň. Android "näbelli çeşmeden gurnama" rugsadyny soraýar; rugsat beriň.

## B ýoly: Öz kompýuteriňizde

Gerek: Node.js 22, Android Studio (JDK 21 bilen gelýär).

    npm install
    npx cap add android
    npx cap sync android
    npx cap open android

Android Studio-da: Build > Build APK(s). APK `android/app/build/outputs/apk/debug/` içinde bolar.

## Logo goýmak

1. Logoňyzy **1024x1024 piksel, PNG** görnüşinde taýýarlaň (kwadrat, mümkin bolsa fony doly dolduran).
2. Ady `icon-only.png` bolsun we `assets` papkasyna goýuň (`assets/icon-only.png`).
3. A ýolunda: faýly GitHub-daky `assets` papkasyna ýükläň, soň Run workflow basyň. Simge awtomatik ýasalýar.
   B ýolunda: `npx cap add android` we `npx capacitor-assets generate --android` buýruklaryny ýerine ýetiriň, soň `npx cap sync android`.
4. Telefonda täze APK-ny gurnaň. Köne simge görünse, telefony täzeden açyň ýa-da ilki köne programmany pozman üstünden gurnaň.

Bellik: Android simgäni tegelek, ýumurtga ýa-da gabat gelýän şekilde kesip biler. Logony merkezde, gyralardan 15-20% boşluk goýup ýasaň.

## Haryt suraty

Harytlar bölüminde täze haryt goşanyňyzda "Surat" saýlap bilersiňiz; öňki harytlarda 📷 düwmesi bar.
Surat telefonda kiçeldilip (240 px) saklanýar. Surat Excel-e geçmeýär, ýöne nusga (JSON) faýlyna girýär.
Kamera rugsady workflow tarapyndan awtomatik goşulýar (B ýolunda `npx cap add android` soň
`android/app/src/main/AndroidManifest.xml` faýlynda `<application` setirinden öň
`<uses-permission android:name="android.permission.CAMERA" />` goşuň).

## Maglumatlary geçirmek

Brauzerdäki köne depderiňiz bar bolsa: ol ýerde Sazlama > "Nusgany ýükle (indir)" ýapyň,
JSON faýlyny telefona iberiň, APK-da Sazlama > "Nusgadan dikelt" ulanyň.

## Bellikler

- Bu "debug" APK: öz telefonyňyz we tanyşlaryňyz üçin ýeterlik. Google Play üçin imzalanan (release) APK we Google Play hasaby gerek.
- Programmany telefondan pozsaňyz ähli ýazgylar ýitýär. Ätiýaçlyk nusgany yzygiderli alyň.
- Programmany täzelemek üçin `www/index.html` faýlyny çalşyp, APK-ny gaýtadan ýasaň (A ýolunda Run workflow). Täze APK-ny köneniň üstüne gurnasaňyz maglumatlar saklanýar.
