Welcome to the bible wiki!
To set-up website locally/cloud/android:
1. follow video instructions in aREADME folder

To set-up contrib env:
1. clone this repo and new-testament repo
2. set up [miniforge](https://github.com/conda-forge/miniforge) for your OS if not already have (and there 

(for windows the `jupyter lab` command is launchable only from (start) -> miniforge prompt )

```cmd
mamba install -y jupyter pandas lxml openpyxl 
```

3. launch `jupyter lab` from folder above the bible and new-testament folders so that you see both at jupyter

   
4. get datasets via collab (xG_Collab) jupyter notebook

# windows uzstādīšana:
1. lejupielādē "release" uz c:\ d:\ vai kāds nu ir dziņa saknes direktoriju. Piemēram, ja c:
   - start -> raksti `cmd` -> peles labā auss uz tā cmd -> palaist kā administratoram (run as administrator) -> jā (yes)
   - tajā melnajā logā kas atveras: `cd \` -> spied `enter` (jeb citās tastatūrās tas ir ↵)
       - (vai vairāki `cd ..` un ↵ (enter) ja \ zīme nav viegli atrodama uz tastatūras
   - tad palaid lejupielādi: (kopē šo ar to kopēšanas ikonu un ielīmē klikšķinot ar labo peles ausi tajā melnajā ekrānā, tad atkal ↵ (enter) lai apstiprinātu un palaistu)
```sh
curl -LO https://github.com/ewilpeers/bible/releases/download/v1.0/bibele.zip
```
- kad atnācis, atarhivē to .zip failu ar šo komandu:
```bat
powershell -Command "Expand-Archive bibele.zip -DestinationPath ."
```
- kad atarhivēts, atver jebkuru nodaļu savā pārlūkprogrammā, piemēram:
```bat
start "" g\1_Thessalonians\5.html
```
(to pašu var sasniegt, ieejot e vai g mapju apakšmapēs (bībeles grāmatās) un atverot (nodaļas numurs).html, piem `1.html`, `2.html` utt

---

# Android uzstādīšana.

1. dabū adb tools
2. kļūsti par developer (7x uz sērijas numura par telefonu... izvēlnē iestatījumos)
3. paskaties vai esi savienojies (pēc vada iespraušanas telefonā un kompī)

```cmd
adb devices
```
skaties lai ir device nevis offline.

4. izveido mapi piemēram /sdcard/Bibele

```cmd
adb shell mkdir /sdcard/Bibele
```
5. ja kļūda ka vairākas ierīces, tad
```cmd
adb devices
```
un turpmāk ik komandā aiz adb uzreiz ierīces nosaukumu / numuru ko devices parādīja
adb `-s numurs` komanda

6. iekopē arhīvu ar .html un .mp3 failiem
```cmd
adb push .\bibele_andr.zip /sdcard/Bibele/
```

7. uzstādi ja jau nav (parasti nāk komplektā failu pārvaldniekiem, iebūvēts pārvaldniekā) - jebkuru aplikāciju, kas atarhivē (unzip) un atarhivē to .zip failu
8. android studio uzbūvē webview wrapper, un ja nepieciešams pielabo to stringu (/sdcard/ utt tiks pielikts pats zemāk, bet tieši to Bibele/utt stringu, ja Tev atzipots citādi nekā man bij)

9. vecajam Kindle kad ekrāns atslēdzas (aizmieg), mežonīgi samazinās atarhivēšanas ātrums! Tāpēc jāiestata bija aizmigšanas laiks uz kaut ko lielu, piemēram:

```sh
adb -s G0W0T8058452F5KQ shell settings put system screen_off_timeout 1800000
```

![uzKindle android](https://github.com/user-attachments/assets/1d21c05b-9ff5-4e65-811d-f389f8314212)

https://github.com/user-attachments/assets/1d21c05b-9ff5-4e65-811d-f389f8314212

---

# windows setup:
1. download release to c:\ d:\ or w/e drive root. For example for c:
   - start -> write cmd -> right click -> run as administrator -> yes
   - there `cd \` (or multiple `cd ..` if \ is not on keyboard ez to find
   - then start download: (copy here and paste in that black window by pressing right mouse button there)
```sh
curl -LO https://github.com/ewilpeers/bible/releases/download/v1.0/bibele.zip
```
- when its done unzip the folder:
```bat
powershell -Command "Expand-Archive bibele.zip -DestinationPath ."
```
- then launch any index file
```bat
start "" g\1_Thessalonians\5.html
```
