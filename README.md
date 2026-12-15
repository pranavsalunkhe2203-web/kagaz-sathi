# Kagaz Saathi (कागज़ साथी)

A free, lightweight guide that tells you **which documents you need, what it costs, how long it takes, and the step-by-step process** for government, bank and certificate work. It works on any phone and can be installed on the home screen like a normal app (PWA).

Live app: https://pranavsalunkhe2203-web.github.io/kagaz-saathi/

## Features

- Chat-style search: type "PAN card", "passport", "income certificate" and more
- Country selector with built-in document lists
- State selector for India
- 4 languages: Hinglish, English, Hindi and Marathi
- Works offline after the first visit

## Countries and documents

| Country | Examples |
|---------|----------|
| India | Aadhaar, PAN, Passport, Driving licence, Voter ID, Income / Caste / Domicile certificate, Birth and Marriage certificate, Bank account, Ration card, Udyam |
| USA | Passport, Social Security number, Driver license, Bank account, Tourist visa |
| UK | Passport, Provisional licence, National Insurance number, Bank account, Visitor visa |
| UAE | Emirates ID, Residence visa, Driving licence, Bank account |
| Canada | Passport, SIN, Study permit, Bank account |
| Australia | Passport, Tax File Number, Visitor visa, Driver licence |
| Germany | Anmeldung, Tax ID, Schengen visa, Bank account |
| Singapore | Passport, Employment Pass, Bank account |
| Saudi Arabia | Iqama, Tourist visa |

## Languages

Hinglish and English cover all countries. Hindi and Marathi currently cover all India documents in full. Other countries show English content in those languages.

## Deploy on GitHub Pages

1. Upload all files to the root of this repository.
2. Go to **Settings, then Pages**.
3. Under **Source** choose **Deploy from a branch**, branch `main`, folder `/ (root)`.

## Project files

| File | Purpose |
|------|---------|
| `index.html` | The whole app (UI, data, logic) |
| `manifest.json` | Makes the app installable |
| `sw.js` | Offline support (service worker) |
| `icon-192.png`, `icon-512.png` | App icons |

## Editing the data

Open `index.html`. Indian documents are in the `D` list, other countries are in the `SETS` object, and translations are in the `TR` object.

## Disclaimer

Fees, timelines and rules are approximate and change often. Always confirm on the official website or at your nearest service centre before you apply.

## License

MIT License. Free to use and modify.
