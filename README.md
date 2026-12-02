# Filatár – közös nyomtatási beállítások

Ez a tárhely a **Filatár** (helyi filamentkészlet- és nyomtatásnapló-program) felhasználóinak közös nyomtatási
beállításait gyűjti: melyik filament melyik gépen milyen beállítással nyomtatott jól.

*English summary below.*

## Hogyan kerül ide adat?

- A Filatárban egy saját, **bevált** beállításnál (a „Jól sikerült” jelöléssel vagy kézzel megjelölve) a
  **„Beküldés a közös tárba”** gombbal. Előzetes jóváhagyás nincs.
- Ha a beküldött beállítás egy meglévővel **egyezik** (ugyanaz a filament, gép és fúvóka, az értékek tűrésen belül:
  hő ±5 °C, ventilátor ±10 %, flow ±0,02, PA ±0,01, max. térfogatáram ±2 mm³/s, visszahúzás ±0,2 mm), nem lesz új
  változat: a beküldés **„nekem is bevált”** szavazatnak számít.
- A Filatárban a közös beállítások mellett is van „Nekem is bevált” gomb.
- A beküldést egy kis függvény (`api/submit.js`) fogadja, ellenőrzi, és egy commitban írja ide – a változások
  története így a commitokban visszakövethető.

## Rangsor

Filamentenként a beállítás-változatok a **pozitív visszajelzések** szerint rendeződnek: a különböző telepítésekről
jött „bevált” szavazatok száma, döntetlennél a jelentett sikeres nyomtatások, majd a frissesség. A Filatár alapból a
felhasználó gépére vonatkozó **top 3**-at mutatja, a többi a „Neked nem vált be? Nézd meg, mi vált be másoknak”
alatt látszik.

## Szerkezet

| Fájl | Mi van benne |
|---|---|
| `index.json` | Az összes filament és beállítás (ezt tölti le a Filatár). |
| `filaments/<gyártó>/<termék>.json` | Ugyanez filamentenként, rangsorban – emberi olvasásra. |
| `api/submit.js` | A beküldést fogadó függvény (generált fájl, forrása a Filatárban: `hub-src/`). |

A filament kulcsa: `gyártó/termék` (pl. `kingroon/petg`), a felülettel (pl. `elegoo/pla-matt`) és a nem 1,75 mm-es
átmérővel (pl. `prusament/petg-2.85`). A **szín nem része**: egy termékcsalád beállítása közös.

Egy beállítás-változat mezői: `printer` (gép), `nozzle` (fúvóka, mm), `settings` (az értékek `<kulcs>_min` /
`<kulcs>_max` párokban: `nozzle_temp_c`, `bed_temp_c`, `chamber_temp_c`, `fan_pct`, `flow_ratio`, `pressure_advance`,
`max_volumetric_speed`, `retraction_mm`), `slicer`, `slicerProfile` (a szeletelő filamentprofilja), `notes`,
`by` (az első beküldő beceneve), `createdAt`, `updatedAt`, `votes` (szavazatok).

## Adatvédelem

Ide csak a **becenév** (ha a beküldő megadott), a filament neve, a gép, a beállítás értékei, egy rövid megjegyzés és
a dátum kerül. A megjegyzésből a hivatkozások, e-mail-címek és telefonszámok kimaradnak. A szavazatok kettőzése ellen
a Filatár-telepítés véletlen azonosítójának **kivonata** (`h`) tárolódik – maga az azonosító, IP-cím vagy más
személyes adat nem. Ha a beküldésed törlését kéred, nyiss egy hibajegyet (issue) a változat azonosítójával.

## Licenc

**CC0 1.0 (közkincs).** A beküldött beállítások szabadon felhasználhatók, forrásmegjelölés nélkül is. Aki beküld, ezzel
hozzájárul, hogy a beküldése CC0 alatt közzétehető.

---

## English summary

Shared print settings from users of **Filatár** (a local filament inventory app): which filament printed well on which
printer with which settings. Anyone can submit from the app (no prior approval); a submission that matches an existing
variant (same filament, printer and nozzle, values within tolerance) counts as a “worked for me” vote instead of a new
variant. Variants are ranked by positive feedback; the app shows the top 3 for the user's printer. Data: `index.json`
(everything) and `filaments/<maker>/<product>.json` (per filament, human-readable). Only an optional nickname, the
filament, printer, values, a short note and dates are stored; votes are de-duplicated with a hash of a random install
ID. License: **CC0 1.0**.
