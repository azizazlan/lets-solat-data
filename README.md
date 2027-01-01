# lets-solat-data

Prayer time CSV data (JAKIM / e-Solat) used by the Lets-Solat kiosk app.

## Files

- `data/jakim_selangor.csv` — Selangor, 2026 (used in `public/data/`)
- `data/jakim_perlis.csv` — Perlis, 2026 (used in `public/data/`)
- `data/jakim_selangor_2027.csv` — Selangor, 2027 (new export; different format, see below)

## Format notes

`jakim_selangor.csv` / `jakim_perlis.csv` (expected by the app as-is):

```
Tarikh Miladi,Tarikh Hijri,Hari,Imsak,Subuh,Syuruk,Zohor,Asar,Maghrib,Isyak
01-Jan-2026,11-Rej-1447,Khamis,5:56 am,6:06 am,7:17 am,1:19 pm,4:42 pm,7:17 pm,8:31 pm
```

`jakim_selangor_2027.csv` (e-Solat export, date column reformatted):

- UTF-8 BOM on the header line
- Dates `DD-MMM-YYYY` using English month abbreviations (`01-Jan-2027`)
- Hijri date `DD-MMM-YYYY` using JAKIM month abbreviations (`22-Rej-1448`), same as the 2026 file
- 12-hour times with am/pm (`5:54 am`, `1:19 pm`), same as the 2026 files
