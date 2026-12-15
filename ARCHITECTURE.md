# Arhitektura aplikacije

## Sestava

- `src/app/` — zasloni Expo Router
- `src/db/` — inicializacija in dostop do lokalne SQLite baze
- `src/services/` — Open Food Facts in Open-Meteo storitve
- `src/utils/` — izračuni dnevnih ciljev

## Tok podatkov

`UI komponenta -> storitveni sloj -> expo-sqlite / zunanji API`

Vsi podatki o profilu in vnosih ostajajo lokalni. Zunanji klici se izvajajo samo za podrobnosti črtne kode oziroma vremensko temperaturo in odgovore shranjujejo v `api_cache`.

## Relacijski model

- `user_profile`: uporabniške nastavitve in izračunani dnevni cilj
- `beverages`: pripravljena, skenirana in ročno dodana katalog pijač
- `intake_logs`: dnevnik pijač, povezan z uporabnikom in pijačo
- `api_cache`: predpomnilnik Open Food Facts in Open-Meteo
