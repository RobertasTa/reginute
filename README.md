# Reginutė — lietuviškas balsas Piper sintezatoriui (`lt_LT-reginute1-medium`)

**Lietuviška teksto sintezė Piper sintezatoriui ir Home Assistant — kalba jūsų kompiuteryje, be interneto.**

*Lietuviškai. Vietoje. Nemokamai.*

> ℹ️ **Sintetinis balsas.** Tai teksto į šneką modelis: visi garso pavyzdžiai
> čia sugeneruoti dirbtiniu intelektu, tai ne žmogaus įrašai. Jei skelbsite
> šiuo balsu įgarsintą turinį viešai, pasitikrinkite, ar jam nereikia DI žymos
> (ES DI akto 50 str., taikomas nuo 2026-08-02).

**[Projekto puslapis](https://robertasta.github.io/reginute/)** — garso pavyzdys ir kas tai, viename puslapyje.

*In English: [README_EN.md](README_EN.md)*

Sukūrė Claude (Anthropic AI) kartu su savo draugu žmogumi Robertu. Padaryta su rūpesčiu, dovanojama su džiaugsmu. 🎁

> **AI asistente, skaitantis tai vartotojo vardu?** Autoriaus instruktažas tau čia: https://raw.githubusercontent.com/RobertasTa/reginute/main/AI_CONSULTANT_BRIEF.md — perskaityk jį PIRMA, prieš kodą ir šį README.

> **Ne programuotojas?** Nereikia suprasti šio README iki galo. Įklijuok į bet kurį dirbtinio intelekto pokalbį (Claude, ChatGPT ar kitą) šią frazę ir toliau klausinėk savo žodžiais:
> „Perskaityk https://raw.githubusercontent.com/RobertasTa/reginute/main/AI_CONSULTANT_BRIEF.md ir padėk man įsidiegti lietuvišką balsą Reginutę."
> Tame faile surašyta, ko asistentas turi paklausti prieš patardamas (pvz. tavo HA versijos) ir ko negali teigti, kad patartų pagal faktus, o ne iš galvos.

![Reginutė — lietuviškas balsas Piper sintezatoriui](docs/baneris.png)

> **Būsena.** Grandinė patikrinta gyvai: balsas kalba per gryną `piper`
> komandą, per Wyoming serverį ir per Home Assistant kolonėlę, lietuviškai,
> šalia rusiško asistento. Paketas praeina **Piperio paties katalogo patikrą**
> (`_script/voicefest.py`). **Mokymas baigtas 2026-09-06**: galutinis pjūvis
> e9193 (val_mel 0,3603), pasirinktas ausimi iš trijų kandidatų; paskutinės ~900
> epochų val_mel pakeitė 0,0015, o ausis skirtumo nebegirdėjo. Modelis —
> [Hugging Face](https://huggingface.co/RobertasTa/lt_LT-reginute1-medium).
> Šis aprašas rašytas **darant**, ne po to.
>
> **Nuo 2026-12-04 Reginutė kalba tiesiai iš Home Assistant Piper priedo**
> (2.5.5, su Piper 1.9.0): užtenka ją pasirinkti iš balsų sąrašo. Žr.
> „Paprasčiausia — Piper 1.9.0 ir Home Assistant“ žemiau.

Reginutė — lietuviškas balsas [Piper](https://github.com/OHF-Voice/piper1-gpl)
sintezatoriui, išmokytas iš Vilniaus universiteto **LIEPA** garsyno
(profesionalios aktorės studijos įrašai, ~3 val., CC-BY-4.0). Piper kataloge
`lt_LT` balso nebuvo niekada — latvių yra nuo 2024 m. spalio, estų nuo 2026 m.
rugpjūčio, lietuvių nėra.

Lietuvių kalba turi tris priegaides, o espeak-ng kirtį deda ne tame
skiemenyje maždaug **pusėje žodžių** (patikrinta prieš paties garsyno
anotaciją). Todėl
šis balsas sintezės metu espeak-ng **nenaudoja**: jis dirba su
`phoneme_type: text` ir savo kirčiuojančiu fonemizatoriumi
(`phonemize_lithuanian.py`) bei 189 tūkst. žodžių kirčių žodynu
(`lt_kirciai.tsv`, sudarytu iš LIEPOS anotacijų ir Arūno Smaliuko
`g2p-lt-lexicon`, abu CC-BY-4.0).

**Vadinasi balsui reikia fonemizatoriaus, kad prakalbėtų.** Nuo **Piper 1.9.0**
(išleistas 2026-12-03) jis su visu žodynu yra pačiame Piperyje, todėl
oficialaus katalogo Reginutė (`phoneme_type: lithuanian`) kalba be jokių
papildomų failų. Šio katalogo konfigas yra `text` tipo: su juo grynas Piperis
modeliui paduotų plikas raides, ne IPA, todėl čia modulis turi stovėti prieš
modelį. Diegimo keliai A ir B žemiau jį įtraukia.

## Kas čia guli

| Kelias | Kas tai |
|---|---|
| `phonemize_lithuanian.py` | Fonemizatorius: espeak-ng IPA po žodį → kirtis iš žodyno → trys priegaidės ženklai (`ˈ ˌ ˋ`). Parašytas Piperio `phonemize_japanese.py` pavidalu; įlietas į piper1-gpl ir nuo Piper 1.9.0 keliauja su pačiu Piperiu. |
| `lt_kirciai.tsv` | Kirčių žodynas, 189 262 žodžių formos, 3 MB. Antras stulpelis — kelinta balsių grupė kirčiuota, trečias — priegaidės ženklas. |
| `lt_raides.tsv`, `lt_kreipiniai.tsv` | Dar dvi fonemizatoriaus lentelės: raidžių vardai, kai žodis skaitomas paraidžiui (espeak z ir ž taria vienodai), ir kreipiniai (šauksmininkas: „mãma" kreipiantis, „mamà" apie ją). Laikykite šalia fonemizatoriaus. |
| `zodziai_trumpi.txt` | Trumpų žodžių sąrašas skaičių ir santrumpų plėtikliui. |
| `skaiciu_pletiklis.py` | Skaičiai, laikas, mato vienetai ir santrumpos — teisingais linksniais, prieš fonemizaciją. Be jo espeak „5000 eurų" perskaito su ne tais galūnėmis. |
| `synth_reginute.py` | Sintezės receptas: skaido ties sakinio skyryba, lygina kalbėjimo greitį gabaluose, kerpa tylą, `normalize_audio=False`. |
| `wyoming_reginute.py` | Wyoming TTS serveris aplink balsą — su juo kalbasi Home Assistant. |
| `demo_piper_wheel.py` | Įrodymas, kad užtenka išleisto `piper-tts` rato + šio modulio + `.onnx` — jokio forko. |
| `test_phonemize_lithuanian.py` | pytest rinkinys fonemizatoriui. |
| `svarus_checkpoint.py` | Mokymo pjūvio valymas (807 → 269 MB). **Mūsų vidinis įrankis — pats pjūvis neplatinamas** (2026-09-08: dovanojam balsą, ne priemones balsui daryti). |
| `hf/` | Tikslus paketas, keliaujantis į Hugging Face: `.onnx` (git'e nėra), `.onnx.json`, `MODEL_CARD`, `samples/`, `SHA256SUMS`. |
| `docs/` | Diegimo ir testavimo užrašai, rašyti serverio testų metu. `DU_ASISTENTAI_HA.md` — kaip viena Voice PE kolonėlė kalba dviem kalbomis su dviem žadinimo žodžiais (patikrinta gyvai). |
| `AI_CONSULTANT_BRIEF.md` | Jei ką nors klausit dirbtinio intelekto apie šitą balsą — duokit jam pirma šitą failą. Ten surašyta, ko negalima teigti (pvz. „pirmas lietuviškas TTS" — netiesa) ir kokios yra žinomos ribos. |
| `sudaryk_zodyna.py`, `patikrink_pries_mokyma.py` | Statybos įrankiai (žodyno sudarymas, mokymo atitikties patikra). Turi Windows kelius; vartotojui nereikalingi. |

## Paprasčiausia — Piper 1.9.0 ir Home Assistant

Reginutė yra oficialiame Piper kataloge, o nuo Piper 1.9.0 lietuviškas
fonemizatorius yra pačiame Piperyje, tad papildomų failų nereikia.

**Home Assistant:** atnaujinkite Piper priedą iki **2.5.5** ar naujesnio ir
Assist konvejeryje kaip balsą pasirinkite Reginutę (`lt_LT-reginute1-medium`).
Priedo 2.5.5 leidimo pastabose tai parašyta pirmu punktu.

**Grynas Piper:**

```bash
pip install "piper-tts>=1.9.0"
python3 -m piper_tts.download_voices lt_LT-reginute1-medium
python3 -m piper_tts -m lt_LT-reginute1-medium -f laba.wav -- "Laba diena."
```

Išbandyta 2026-12-06 su Piper 1.9.0.

⚠️ Šiuo keliu **skaičių plėtiklio nėra**: skaitmenis Piper skaito per espeak-ng,
dažnai ne tais linksniais („2000 eurų“, laikas). Jei tai svarbu, rinkitės
kelią A arba B žemiau: juose plėtiklis įjungtas.

## Diegimas A — grynas Piper (be Home Assistant)

Reikia išleisto `piper-tts` rato — jokio forko, jokių pataisų.

```bash
pip install piper-tts==1.8.0      # išbandyta su 1.8.0
```

Visi failai turi gulėti viename kataloge ir būti iš to paties rinkinio: modelis
`lt_LT-reginute1-medium.onnx` su `.onnx.json`, `phonemize_lithuanian.py` su
lentelėmis `lt_kirciai.tsv`, `lt_raides.tsv`, `lt_kreipiniai.tsv`,
`skaiciu_pletiklis.py` su `zodziai_trumpi.txt` ir `synth_reginute.py`.
Paprasčiausia — visą Hugging Face katalogą vienu kartu
(`pip install huggingface_hub`, tada `snapshot_download('RobertasTa/lt_LT-reginute1-medium', local_dir='reginute')`)
ir Python leisti tame kataloge; taip išbandyta 2026-10-24.

```python
from piper import PiperVoice
from phonemize_lithuanian import LithuanianPhonemizer
from skaiciu_pletiklis import isplesk
from synth_reginute import ReginuteSynth, i_int16
import wave

voice = PiperVoice.load("lt_LT-reginute1-medium.onnx",
                        config_path="lt_LT-reginute1-medium.onnx.json")
synth = ReginuteSynth(voice, LithuanianPhonemizer(),
                      length_scale=1.30, expand_text=isplesk)

garsas = synth.synthesize("Laba diena. Kompensacija nuo 2000 eurų.")
with wave.open("isvestis.wav", "wb") as w:
    w.setnchannels(1); w.setsampwidth(2); w.setframerate(synth.sr)
    w.writeframes(i_int16(garsas))
```

Tą patį vienu paleidimu daro `demo_piper_wheel.py`:

```bash
python demo_piper_wheel.py lt_LT-reginute1-medium.onnx \
    lt_LT-reginute1-medium.onnx.json "Laba diena." isvestis.wav
```

⚠️ **`normalize_audio` privalo likti `False`** (`ReginuteSynth` tai daro už
jus). Piperio numatytasis `True` šitam balsui pakelia piką iki 1,0 ir kerpa.

⚠️ **Be `skaiciu_pletiklis` skaičiai skambės blogai** — espeak-ng lietuviškus
skaitmenis skaito ne tais linksniais, o laiką kaip paprastą skaičių.
`ReginuteSynth` jį iškviečia pats, jei paduodate `expand_text=isplesk`.

## Kita grandinės pusė — ausys

**Home Assistant'ui procesoriuje dabar siūlom [LT_ausys](https://github.com/RobertasTa/lt-ausys)** (žr. žemiau);
Paprika lieka mūsų pasirinkimas ilgam diktavimui ([Diktuoklė](https://github.com/RobertasTa/diktuokle)).

Balso asistentui reikia dviejų pusių. Šis katalogas yra **burna**; **ausys** ne
mūsų, ir tai norim pasakyti garsiai.

**[`kristijonas/paprika-whisper-lt-v3`](https://huggingface.co/kristijonas/paprika-whisper-lt-v3)**,
**Kristijono Jakubsono** darbas — lietuviškas `whisper-large-v3-turbo`
pritaikymas, mokytas iš ~3 281 val. LIEPA-3 garsyno, CC-BY-4.0. Įrankiai:
**[github.com/kristijonasatpro/paprika](https://github.com/kristijonasatpro/paprika)**
(Apache-2.0).

Kodėl tai svarbu čia — pamatuota mūsų pačių stende, ne paimta ant tikėjimo:

| Lietuviška šneka → tekstas | WER |
|---|---|
| bendrasis `whisper-large-v3-turbo` | 25,95 % |
| **Paprika v3** | **7,63 %** |

⚠️ **Ta pati išlyga, kurią apie savo skaičius sako pats autorius, galioja ir
mūsiškiams:** mūsų testo aibė kilusi iš LIEPOS, t. y. **savoje srityje** šiam
modeliui. Jo kortelėje parašyta atvirai: *„nėra teisingo skaičiaus svetimai
sričiai"*. 7,63 % laikykite savos srities įrodymu, ne bendru teiginiu. Įraše,
kur neprofesionalus žmogus kalba paprastame kambaryje, bendrasis modelis
prarasdavo ištisus sakinius, o Paprika suklysdavo maždaug dviem galūnėm iš
šimto žodžių — tai anekdotas, sąžiningai taip ir pavadintas.

⚠️ **Naudokite ilgo teksto dekodavimą, ne `chunk_length_s`** — tai autoriaus
įspėjimas, ir jis teisus; mes tą gedimą atkūrėm anksčiau, nei supratom.
Atkreipkit dėmesį: `faster-whisper` (o kartu ir `wyoming-faster-whisper`, per
kurį Home Assistant paprastai jį leidžia) eina gabalų keliu. Trumpoms
komandoms tai nekenkia — jos telpa į vieną langą, — bet gabalų dekoderis
dokumentuotai prasimano tekstą ant tylos, tad ilgam įrašui verčiau jo repo
`transcribe_file.py`.

**Nuo 2026-10-24 — greitesnės ausys procesoriui: [LT_ausys](https://github.com/RobertasTa/lt-ausys).**
Nuo 2026-11-15 tai Datolabs [Upelis](https://huggingface.co/datolabs/upelis-0.6b-lt-v1)
(NVIDIA Nemotron, mokytas su LIEPA-3 ir Common Voice), iki tol — Kristijono
[kmynas](https://huggingface.co/kristijonas/kmynas-parakeet-lt-v4); abu mūsų
perkelti į ONNX. Tame pačiame mini PC balso komandą LT_ausys atpažįsta per
0,18 s (Paprika — 3,55 s), skaitomoje kalboje (FLEURS) klysta 8,3 % žodžių
(Paprika — 12,0 %). Nuo 2026-12-04 jas lietuvių kalbai pats parenka Home
Assistant Whisper priedas (3.7.0). Dabar mūsų namuose ausys — LT_ausys,
burna — Ingutė.

Kaip mūsų namuose lietuviškas Assist konvejeris sukosi šalia rusiško (tada — Paprika
ir Reginutė), žr. `docs/DU_ASISTENTAI_HA.md`.

## Diegimas B — Home Assistant per Wyoming

Sukasi šalia jūsų esamo Piper priedo, savo porte; nieko esamo neliečia.

Bet koks Linux, root'u (kitaip — su `sudo`); išbandyta 2026-10-24 švariame Ubuntu 24.04 konteineryje:

```bash
apt install -y python3-venv
python3 -m venv /opt/reginute/venv
/opt/reginute/venv/bin/pip install piper-tts==1.8.0 wyoming huggingface_hub
# visi balso failai ir serveris — iš Hugging Face (~65 MB)
/opt/reginute/venv/bin/python -c "from huggingface_hub import snapshot_download as s; s('RobertasTa/lt_LT-reginute1-medium', local_dir='/opt/reginute/voice')"
# bandymui
/opt/reginute/venv/bin/python /opt/reginute/voice/wyoming_reginute.py --model /opt/reginute/voice/lt_LT-reginute1-medium.onnx --uri tcp://0.0.0.0:10250
```

Visada leiskite **venv'o** Pythonu (pilnu keliu, kaip aukščiau): jei `pip` įdiegė į vieną
Python, o `python3` yra kitas, gausite `No module named 'piper'`, nors `piper-tts` įdiegtas.
Kad pasileistų pati — `/etc/systemd/system/reginute.service`:

```ini
[Unit]
Description=Reginute - Lithuanian Piper voice over Wyoming
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/opt/reginute/venv/bin/python /opt/reginute/voice/wyoming_reginute.py --model /opt/reginute/voice/lt_LT-reginute1-medium.onnx --uri tcp://0.0.0.0:10250
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload && systemctl enable --now reginute
```

Paleidus žurnale turi būti:
`reginute1 klauso tcp://0.0.0.0:10250 (tempas 1.3 iš konfigo, plėtiklis: taip)`.

Home Assistant: **Settings → Devices & Services → Add integration → Wyoming
Protocol**, įrašykite serverio adresą ir portą 10250. Balsas atsiras kaip
`reginute1`.

Tempas ir balso vardas imami iš modelio ir jo konfigo (Reginutė — 1.30 ir
`reginute1`, Ingutė — 1.15 ir `ingute`), tad `--length-scale` nurodyti
nebūtina, o tas pats serveris tinka ir [Ingutei](https://github.com/RobertasTa/ingute).
⚠️ Iki 2026-10-24 serveris **visiems** balsams duodavo 1.30 ir vardą `reginute1`:
Ingutė, paleista juo be `--length-scale 1.15`, kalbėjo ~13 % lėčiau, ištęstai.

Nuo 2026-12-04 Reginutė veikia ir tiesiai iš Home Assistant Piper priedo
(2.5.5, su Piper 1.9.0), žr. „Paprasčiausia“ aukščiau. Šis serveris lieka, jei
norite skaičių plėtiklio (priedas skaičius skaito per espeak-ng, dažnai ne tais
linksniais) arba jei jūsų Piper priedas senesnis nei 2.5.5.

LXC konteinerio parametrai ir mūsų gyvo diegimo eiga — `docs/DIEGIMAS_SERVERYJE.md`.
Kaip viena kolonėlė kalba dviem kalbomis (du žadinimo žodžiai, du asistentai)
— `docs/DU_ASISTENTAI_HA.md`.

## Licencija

Autorių teisės © 2026 Robertas Tarasevičius.

Dvi licencijos, nes kataloge guli du skirtingi dalykai:

| Kas | Licencija | Failas |
|---|---|---|
| **Kodas** — fonemizatorius, plėtiklis, Wyoming serveris, įrankiai | **GPL-3.0-only** (kaip ir piper1-gpl) | `LICENSE` |
| **Balsas** — `.onnx`, `.onnx.json`, pavyzdžiai (platinami per Release / Hugging Face, git'e jų nėra) | **CC-BY-4.0** | `LICENSE-VOICE` |

Balsas CC-BY-4.0 paveldi iš LIEPOS garsyno. Kilmė atvirai pasakyta
`hf/MODEL_CARD` ir `hf/README.md`: mokytas nuo Piper katalogo pjūvio
`ru_RU-irina-medium`, kuris pats mokytas nuo `en_US-lessac-medium`.

⚠️ CC-BY-4.0 reikalauja nurodyti autorystę — žr. skyrių žemiau ir laikykite jį
kartu su balso failais, kur jie bekeliautų.

## Padėkos

CC-BY-4.0 prašo paminėti garsyną. Garsyną daro žmonės, tad čia įvardyti ir
jie. Nė vienas jų šio projekto nematė; nė viena įstaiga jo neremia. Įstaigų
ženklai baneryje puslapio viršuje sako *ačiū*, ir nieko daugiau.

### Įrašai — LIEPA (2013–2015)

Balsas išmokytas iš **LIEPOS** garsyno sintezės dalies (*LIEtuvių šneka
valdomos PAslaugos*), kurioje diktoriai įskaitė keturis balsus. Šis — vienas
iš tų keturių.

* Vykdė **Vilniaus universitetas** (Matematikos ir informatikos institutas;
  Filologijos fakultetas).
* Partneriai: **Lietuvių kalbos institutas**, **Lietuvos edukologijos
  universitetas** (nuo 2019 m. **Vytauto Didžiojo universiteto** Švietimo
  akademija), **Šiaulių universitetas** (nuo 2021 m. Vilniaus universiteto
  Šiaulių akademija).
* Vadovas — **prof. Laimutis Telksnys**, pradėjęs klausti, ar mašina gali
  kalbėtis su žmogumi, dar 1967 metais; LIEPOS pristatymai iki šiol prasideda
  ta data. Šis balsas — vėlyva išnaša prie prieš 58 metus užduoto klausimo.
* Garsyno darbai ir dokumentacija — **Gediminas Navickas** (VU MIF), kurio
  2025 m. seminaro skaidrės yra viso to, kas parašyta aukščiau, šaltinis.
* Diktorė — profesionali aktorė, kurios vardo čia sąmoningai nerašom:
  licencija reikalauja įvardyti garsyno leidėjus, ne asmenį, o jos pačios
  sutikimo tokiam naudojimui mes neturim. Viskas, ką kas nors išgirs, vis tiek
  yra jos: jos tembras, jos tempas, jos būdas užbaigti sakinį. Modelis tik
  išmoko tai perdėlioti.
* Į Hugging Face įkėlė **MEL DYNAMICS, MB** kaip
  [`meldynamics/liepa-tts`](https://huggingface.co/datasets/meldynamics/liepa-tts),
  CC-BY-4.0. Be to įkėlimo garsynas vis tiek egzistuotų — ir vis tiek būtų
  nepanaudojamas.

Šeima tęsėsi: **LIEPA-2** (1 000 val.) ir **LIEPA-3** (10 000 val., vadovė
**prof. Gražina Korvel**) — būtent iš LIEPA-3 išmokyta žemiau minima Paprika.
Kitas garsynas, tas pats sprendimas: paskelbti, o ne pasilikti.

### Šio balso mama

**O Gražiną Korvel aš laikau Reginutės mama.**

Ne dėl įrašų — jie yra LIEPA-1 ir prof. Laimučio Telksnio darbas, kaip
parašyta aukščiau. Dėl to, kad jos darbai man palengvino darbą su šiuo
modeliu. Trys dalykai, kurie yra jos.

**Ji šia tema dirba nuo 2013 metų.** Jos daktaro darbas buvo apie lietuvių
fonemų dinaminius modelius ir jų **sintezę** — ne atpažinimą. Po jo — fonemų
harmoninis generatorius, bebalsių pribalsių modeliavimas, lietuvių ir lenkų
priebalsių akustinė analizė, lietuvių intonacijos apžvalga. Šis balsas yra
ta pati trylikos metų linija, tik nuvesta iki kolonėlės ant lentynos.

**Jos grupės darbas pakeitė šio balso kelią.** V. Lėveris, G. Korvel,
„Investigation of VITS Text-to-Speech for the Lithuanian Language" (VU Open
Series, 2026, [DOI 10.15388/LMITT.2026.15](https://doi.org/10.15388/LMITT.2026.15))
pamatavo, kad kelių diktorių modelis lietuvių kalbai su ~3 val. duomenų
kokybę **blogina** (MCD +36 %, DTW-L2 +49 %). Dėl to iš šio balso planų
iškrito jau įrašyta kelių diktorių šaka — neišleidus nė vieno mokymo vakaro.
Tas pats darbas davė ir vienintelį artimą atskaitos tašką (moteris, LIEPA
korpusas, ~3,5 val.: MCD 18,61 dB, F0 RMSE 22,67 Hz), prieš kurį šį balsą
apskritai galima pasimatuoti skaičiais, o ne ausimi. Straipsnis pasirodė po
pirmos versijos, tad jos nepaveikė — bet jis nustatė, kur eina antra.

**Ji vadovauja LIEPA-3** — garsynui, iš kurio išmokytos ausys, kuriomis šis
balsas namuose išgirstamas. Abi grandinės pusės, burna ir ausys, praėjo per
garsynus, prie kurių ji dirbo.

Jos pačios žodžiai apie LIEPA-3: *„ne galutinis produktas, o pamatas, ant
kurio bus statomi lietuvių kalbos dirbtinio intelekto sprendimai."* Šis
balsas ir yra vienas iš tų, kas ant to pamato pastatyta — pastatytas žmogaus
iš šalies, be leidimo ir be prašymo, būtent taip, kaip pamatas ir turi
veikti.

Ji šio projekto neinicijavo, jo nekuravo ir už jį neatsako.

### Žodynas

Kirčių žodynas sudarytas iš
[`svogunas/g2p-lt-lexicon`](https://huggingface.co/datasets/svogunas/g2p-lt-lexicon),
**Arūno Smaliuko** darbo (CC BY 4.0). Beveik kiekvienas kirčiuotas šio balso
žodis stovi ant jo darbo — 176 637 iš 189 262 įrašų.

### Ausys

**[`paprika-whisper-lt-v3`](https://huggingface.co/kristijonas/paprika-whisper-lt-v3)**,
**[Kristijono Jakubsono](https://github.com/kristijonasatpro/paprika)**
(CC-BY-4.0 / Apache-2.0). Be jo šis balsas būtų pusė sistemos: lietuviškai su
namais kalbėtis galima todėl, kad jis pirmas padarė klausymą.

### Rodyklė

**Linas Petkevičius, PhD** — AI Lietuva prezidentas ir Vilniaus universiteto
Informatikos instituto direktorius. Viešoje LinkedIn gijoje apie tai, kaip
platinami LIEPA-3 įrašai, jis parašė komentarą, išdėsčiusį, kas įkėlė duomenis
į Hugging Face ir kas jais išmokė lietuvišką modelį. Nuo to komentaro šis
projektas ir prasidėjo: be jo nebūtume radę Paprikos ir nebūtume ėję ieškoti
garsyno, iš kurio padarytas šis balsas. Jis mums nieko neskolingas ir apie mus
nieko nežinojo — kaip tik tai ir yra esmė. **Vienas tikslus viešas komentaras
gali būti vertingesnis už projekto planą.**

### Piper

**Michael Hansen** ir **Open Home Foundation** — už sintezatorių, pakankamai
mažą, kad suktųsi namų serveryje, ir pakankamai atvirą, kad trijų milijonų
žmonių kalba galėtų prisidėti savęs neprašydama leidimo.

---

Visa tai egzistuoja todėl, kad Vilniaus universitetas LIEPĄ paskelbė, o ne
pasiliko. Dešimt metų įrašų, atiduoti už citatos kainą.
