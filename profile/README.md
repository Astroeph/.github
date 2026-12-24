<p align="center">
  <a href="https://astroeph.com"><img src="https://astroeph.com/favicon.svg" width="88" alt="AstroEph logo"></a>
</p>

<h1 align="center">AstroEph</h1>

<p align="center">
  <b>Planet positions from NASA JPL data, for any app.</b><br>
  One engine in safe Rust, the same answers in every language.
</p>

<p align="center">
  <a href="https://astroeph.com">Website</a> ·
  <a href="https://astroeph.com/docs/">Docs</a> ·
  <a href="https://astroeph.com/accuracy/">Accuracy</a> ·
  <a href="https://astroeph.com/licence/">Licences</a> ·
  <a href="https://github.com/Astroeph/astroeph">Source</a>
</p>

---

AstroEph computes where the Sun, Moon, planets, asteroids and stars are, and
what follows from it: houses, sidereal zodiacs, rising and setting, Moon phases
and eclipses.

- **Accurate.** Within 0.06 milliarcseconds of JPL's DE441, seen from the Earth, checked on every day from 13,200 BC to AD 17,191.
- **Offline.** The data for 1850 to 2149 are built into every package. Nothing to download, no server to call.
- **Small.** Those 300 years take 0.44 MB. The browser version is 0.65 MB compressed.
- **Fast.** A chart of 10 bodies takes about 10 microseconds in Rust, once its data are unpacked.

## Pick your language

| Language | Repository |
|---|---|
| Rust, and the command line tool `aeph` | [astroeph](https://github.com/Astroeph/astroeph) |
| TypeScript and JavaScript, Node.js | [astroeph-node](https://github.com/Astroeph/astroeph-node) |
| TypeScript and JavaScript, browsers | [astroeph-wasm](https://github.com/Astroeph/astroeph-wasm) |
| Python | [astroeph-python](https://github.com/Astroeph/astroeph-python) |
| PHP | [astroeph-php](https://github.com/Astroeph/astroeph-php) |
| Java, Kotlin and Android | [astroeph-java](https://github.com/Astroeph/astroeph-java) |
| Dart and Flutter | [astroeph-dart](https://github.com/Astroeph/astroeph-dart) |
| Swift, for iOS, macOS and Linux | [astroeph-swift](https://github.com/Astroeph/astroeph-swift) |
| C, and anything that can call C | [astroeph-c](https://github.com/Astroeph/astroeph-c) |
| Data files for 13,200 BC to AD 17,191, and 456 more asteroids | [astroeph-data](https://github.com/Astroeph/astroeph-data) |

Version 0.1.0 is published:

| Language | Add it with |
|---|---|
| Rust | `cargo add astroeph --features embedded` |
| Node.js | `npm install astroeph-node` |
| Browsers | `npm install astroeph-wasm` |
| Python | `pip install astroeph` |
| PHP | `composer require astroeph/astroeph` |
| Java, Kotlin | `implementation("com.astroeph:astroeph:0.1.0")` |
| Android | `implementation("com.astroeph:astroeph-android:0.1.0")` |
| Dart, Flutter | `dart pub add astroeph` |
| Swift | `.package(url: "https://github.com/Astroeph/astroeph-swift", from: "0.1.0")` |

C is built from source.

## What it looks like

```python
from astroeph import Ayanamsha, Body, Engine, HouseSystem, Place, Time

eph = Engine.load_built_in()
kathmandu = Place(latitude_deg=27.7172, longitude_deg=85.324)
t = Time.local(1990, 7, 4, 18, 45, utc_offset_hours=5.75)

moon = eph.position(Body.MOON, t, sidereal=Ayanamsha.LAHIRI)
print(f"{moon.longitude_deg:.4f}")     # 219.4480

houses = eph.houses(kathmandu, t, HouseSystem.PLACIDUS)
print(f"{houses.ascendant_deg:.4f}")   # 278.8428
```

## What it covers

| | |
|---|---|
| **Positions** | Sun, Moon, Mercury to Pluto; seen from the Earth's centre or any place on it |
| **Zodiacs and houses** | Tropical, or sidereal with 42 ayanamshas or your own; 22 house systems |
| **Rising and setting** | Any body, any place; three kinds of twilight |
| **Events** | Sign changes, stations, aspects, Moon phases, equinoxes and solstices, returns |
| **Eclipses** | Solar and lunar, worldwide and for one place; occultations; transits of Mercury and Venus |
| **Stars and asteroids** | 1,935 stars and 19 minor planets built in, 456 more asteroids in an optional file |
| **Visibility** | Magnitudes, the new crescent, heliacal risings and settings |

How each figure was measured, and what the library cannot do, is in the
[engine's README](https://github.com/Astroeph/astroeph#accuracy-measured).

## Licence

Free under the [GNU AGPL v3](https://github.com/Astroeph/astroeph/blob/main/LICENSE).
Closed-source products need a
[commercial licence](https://github.com/Astroeph/astroeph/blob/main/COMMERCIAL.md):
[ask for one here](https://astroeph.com/licence/).

<sub>Planetary data: NASA JPL DE440 and DE441 (Park et al. 2021). NASA/JPL does not endorse AstroEph.</sub>
