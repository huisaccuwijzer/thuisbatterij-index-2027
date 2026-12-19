# Thuisbatterij Index Nederland (2027) — Open Dataset & Rekenformule

Onafhankelijke, openbaar controleerbare dataset met prijzen, specificaties en 2027-rekenregels voor thuisbatterijen en stekkerbatterijen in Nederland, samengesteld door **[HuisAccuWijzer.nl](https://huisaccuwijzer.nl/)**.

> **English summary:** Open Dutch residential battery comparison dataset (plug-in & fixed 3-phase systems) and transparent 2027 post-net-metering (*salderingsregeling*) payback formula, maintained by [HuisAccuWijzer.nl](https://huisaccuwijzer.nl/). Licensed under **CC-BY-4.0**.

## Kerncijfers (bijgewerkt: 2026-12-19)
- **Aantal geverifieerde modellen:** 11 (7 stekkerbatterijen, 4 vaste systemen)
- **Mediane richtprijs per kWh (stekkerbatterijen):** € 440/kWh
- **Mediane richtprijs per kWh (vaste systemen incl. montage):** € 815/kWh
- **Interactieve 2027-calculator:** [huisaccuwijzer.nl/terugverdientijd-calculator-2027/](https://huisaccuwijzer.nl/terugverdientijd-calculator-2027/)
- **Volledige rekenmethode & ACM-weging:** [huisaccuwijzer.nl/onze-methode/](https://huisaccuwijzer.nl/onze-methode/)

## Openbare bestanden
- [`data/batteries-nl-2027.csv`](data/batteries-nl-2027.csv) — Volledige specificatie- en prijstabel (UTF-8 CSV)
- [`data/batteries-nl-2027.json`](data/batteries-nl-2027.json) — Gestructureerde JSON-dataset met kernstatistieken
- [`data/payback-formula-2027.json`](data/payback-formula-2027.json) — Machine-leesbare specificatie van de 2027-terugverdientijdformule

## Transparante 2027-rekenregels (Nederland)
- **Einde salderingsregeling:** definitief per **1 januari 2027** (geen afbouwpad).
- **Conservatieve praktijkparameters:** **215** effectieve solar-cycli per jaar, **88%** round-trip rendement (12% omzettingsverlies), **90%** DoD en **30%** direct eigen verbruik zonder batterij.
- **Netto waarde per verschoven kWh:** `(0,88 × inkoopprijs) - max(0, terugleververgoeding - terugleverkosten)`.
- **Fiscaal:** **€ 0 ISDE-subsidie** voor particulieren; standaard **21% btw** (teruggave alleen bij actief handelen met dynamisch contract buiten de KOR).
- **Veiligheid & verzekeraars (sinds dec 2026):** **IEC 62619** verplicht bij grote verzekeraars (o.a. Interpolis, Centraal Beheer, FBTO, InShared); boven **800 W** terugleververmogen is een eigen eindgroep volgens **NEN 1010** verplicht.

## Overzicht modellen (11)

| Merk & Model | Categorie | Capaciteit (kWh) | Richtprijs (EUR) | EUR/kWh | Max W (stopc. / groep) | Garantie | IEC 62619 | Review |
|---|---|---:|---:|---:|---:|---:|---|---|
| **HomeWizard Plug-In Battery** | Stekker | 2.7–10.8 | € 1.195 | € 443 | 800 / 800 W | 2 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/homewizard-plug-in-battery/) |
| **Marstek Venus E 3.0** | Stekker | 5.12–15.36 | € 2.000–€ 2.500 | € 440 | 800 / 2500 W | 10 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/marstek-venus-e-3/) |
| **AlphaESS VitaPower 3600 AC** | Stekker | 4.0–16.0 | € 999–€ 3.996 | € 250 | 800 / 3680 W | 10 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/alphaess-vitapower-3600-ac/) |
| **EcoFlow STREAM AC 5000** | Stekker | 5.02–15.07 | € 1.399–€ 3.698 | € 279 | 800 / 3000 W | 10 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/ecoflow-stream-ac/) |
| **Zendure SolarFlow 2400 AC** | Stekker | 2.88–17.28 | € 969–€ 4.125 | € 336 | 800 / 2400 W | 10 jr | Opvragen | [Review](https://huisaccuwijzer.nl/modellen/zendure-solarflow-2400-ac/) |
| **Zendure SolarFlow Hyper 2000** | Stekker | 1.92–7.68 | € 1.350–€ 2.900 | € 560 | 800 / 1200 W | 10 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/zendure-solarflow-hyper/) |
| **Anker SOLIX Solarbank 2 AC / Pro** | Stekker | 1.6–9.6 | € 1.200–€ 2.800 | € 620 | 800 / 1200 W | 10 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/anker-solix-solarbank-2/) |
| **Sigenergy SigenStor (5-in-1)** | Vast | 6.0–54.0 | € 4.700–€ 12.500 | € 850 | Vast (10000 W) | 10 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/sigenergy-sigenstor/) |
| **Tesla Powerwall 3** | Vast | 13.5–94.5 | € 9.000–€ 13.500 | € 780 | Vast (11040 W) | 10 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/tesla-powerwall-3/) |
| **Enphase IQ Battery 5P** | Vast | 5.0–20.0 | € 5.000–€ 11.000 | € 980 | Vast (3840 W) | 15 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/enphase-iq-battery-5p/) |
| **Zonneplan Nexus Thuisbatterij** | Vast | 10.0–20.0 | € 5.800–€ 9.500 | € 580 | Vast (5000 W) | 10 jr | Ja | [Review](https://huisaccuwijzer.nl/modellen/zonneplan-nexus/) |

## Verdieping op HuisAccuWijzer.nl
- [Beste stekkerbatterijen 2027 (800 W & IEC 62619)](https://huisaccuwijzer.nl/stekkerbatterij/)
- [Vaste 3-fase thuisbatterijen](https://huisaccuwijzer.nl/vaste-thuisbatterij/)
- [Thuisbatterij kosten 2026–2027](https://huisaccuwijzer.nl/thuisbatterij-kosten/)
- [Salderingsregeling 2027 & dubbele energiebelasting](https://huisaccuwijzer.nl/salderingsregeling-2027/)
- [Subsidie, ISDE & 21% btw terugvragen](https://huisaccuwijzer.nl/thuisbatterij-subsidie-btw/)
- [1-op-1 vergelijkingen (o.a. HomeWizard vs. Marstek)](https://huisaccuwijzer.nl/vergelijken/)

## Licentie & bronvermelding
Deze dataset is vrij te gebruiken voor onderzoek, artikelen, video's en Home Assistant-analyses onder **CC-BY-4.0**, mits je als bron vermeldt: **HuisAccuWijzer.nl (https://huisaccuwijzer.nl/)**.

Correctie of nieuwe datasheet melden? Open een issue of mail `contact@huisaccuwijzer.nl`.
