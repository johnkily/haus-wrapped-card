# Haus-Wrapped Card – your home's monthly “Wrapped”

[![Open in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=johnkily&repository=haus-wrapped-card&category=plugin)

<p align="center"><img src="images/wrapped_demo.gif" alt="Haus-Wrapped card building up, then browsing back one month with the arrow" width="100%"></p>

Spotify shows you what you listened to at the end of the year. This card does it every month for your home: a big colourful month, the highlight of the month and one tile per sensor – PV yield, grid import, battery, temperatures … with comparison to last month, highest and lowest day, daily bars and a source bar (sun / battery / grid).

**Everything comes from Home Assistant's long-term statistics.** No integration, no script, no helper sensor. Browse through the months with ◀ ▶.

<p align="center"><img src="images/wrapped_karte_desktop.png" alt="Haus-Wrapped card on a desktop dashboard" width="68%"> <img src="images/wrapped_karte_handy.png" alt="Haus-Wrapped card on a phone" width="26%"></p>

*Featured on [mobiFlip.de](https://www.mobiflip.de/home-assistant-bekommt-ein-spotify-wrapped-fuers-haus/) (German, December 16, 2026).*

*[Deutsch weiter unten](#deutsch)*

⭐ *Like it? A star on GitHub helps other people find the card.*

## Installation

### Marketplace (formerly HACS)

[![Open in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=johnkily&repository=haus-wrapped-card&category=plugin)

Or by hand: search for **Haus-Wrapped Card** in the Marketplace – it's in the default list since 28 November 2026. Download it and reload the browser or app.

### Manual

1. Download [`haus-wrapped-card.js`](haus-wrapped-card.js) and copy it to `/config/www/`.
2. *Settings → Dashboards → ⋮ → Resources → Add resource*: `/local/haus-wrapped-card.js?v=1`, type **JavaScript module**.
3. Reload the browser or app.

## Setup

Best on its own dashboard page with view type **Panel**. *Add card → Manual*:

```yaml
type: custom:haus-wrapped-card
motto: The sun delivered
tiles:
  - entity: sensor.pv_yield
    title: Harvested on the roof
    icon: mdi:solar-power
    color: "#ffca28"
    text: Enough sun for {km} km in an EV
    chart: true
  - entity: sensor.grid_import
    title: From the grid
    icon: mdi:transmission-tower
  - entity: sensor.living_room_temperature
    title: Living room
    icon: mdi:sofa
  - title: Self-sufficient
    icon: mdi:home-lightning-bolt
    parts:
      - { entity: sensor.pv_self_consumption, name: Sun, color: "#ffca28", own: true }
      - { entity: sensor.battery_discharge, name: Battery, color: "#b388ff", own: true }
      - { entity: sensor.grid_import, name: Grid, color: "#64b5f6" }
```

| Option | Meaning |
|---|---|
| `tiles` | the tiles, in this order |
| `entity` | a sensor with long-term statistics (anything with a `state_class`) |
| `title`, `icon`, `color` | heading, icon, colour of the tile (colour is automatic otherwise) |
| `text` | a sentence below the number, placeholders `{value}`, `{unit}`, `{km}` (value ÷ `ev_consumption` × 100, default 18 kWh/100 km), `{last_month}` |
| `chart: true` | daily bars for the month |
| `parts` | instead of `entity`: several meters as a source bar; the big number is the sum of the parts with `own: true` |
| `highlight: true` | use this tile as the highlight; otherwise the one with the biggest change |
| `type: sum` / `type: mean` | only if the card mixes up meter (sum) and measurement (mean) – German: `art: summe` / `art: mittel` |
| `title`, `motto` (card level) | text instead of “HOME WRAPPED” / below the month |

**How it calculates:** meters (kWh, m³, € – `total_increasing`) show the monthly sum, compared in percent; measurements (°C, %) show the average with max/min, compared as a difference.

**Gaps in the data:** the card counts the days with statistics. If last month is missing more than 10 % of its days (sensor added mid-month, integration down), it shows “Last month: only 6 of 31 days recorded” instead of a percentage, and that tile can't become the highlight. Where the statistics have hourly values, days with fewer than 20 hours of data are hatched in the daily bars and never count as lowest day; a note shows how many days were fully recorded. Imported statistics with one value per day count as complete (since 1.1.1). One limit: a sensor that keeps reporting the same value during an outage looks like a real zero in the statistics.

**Get a message on the 1st:** the blueprint [Monthly review](https://github.com/johnkily/ha-blueprints/blob/main/docs/en/monatsrueckblick.md) sends last month's numbers to your phone – set this card's page as its dashboard path and a tap opens the whole review.

## Not working?

| Problem | Solution |
|---|---|
| “Custom element doesn't exist” | Resource added / card downloaded? Reload the browser or app. |
| A tile is missing | Does the sensor have long-term statistics, and values in that month? |
| Values look too high | Meters that reset need `state_class: total_increasing`. |
| “only 6 of 31 days recorded” | The sensor had no statistics for part of that month – nothing to fix, the comparison comes back next month. |

## More from our house

This card is part of our own Home Assistant setup. There is more from it:

- **[Ticket Board Card](https://github.com/johnkily/ticket-board-card)** – a Kanban board for everything that needs doing around the house, stored in a normal to-do list.
- **[Blueprints](https://github.com/johnkily/ha-blueprints)** – doorbell, waste bins, washing machine, alarm clock and more, imported with one click. Guides in English.
- **[Kily's World in English](https://kilysworld.com/in-english/)** – all cards and blueprints on one page, with pictures from our dashboard.

If the card saves you time, you can [buy me a coffee or tea](https://ko-fi.com/johnkily) ☕

---

## Deutsch

Ein Monatsrückblick wie bei Spotify, nur fürs Haus. Die Karte rechnet alles selbst aus der Langzeitstatistik von Home Assistant, ohne Skript und ohne Hilfssensor. Installation: Im Marketplace (früher HACS) einfach nach „Haus-Wrapped Card“ suchen, seit dem 28.11.2026 ist sie in der Standardliste. Oder über den Knopf oben bzw. von Hand. Die Optionen gehen auch auf Deutsch (`kacheln`, `titel`, `farbe`, `satz`, `verlauf`, `anteile` mit `eigen: true`, `art: summe/mittel`). Lücken in der Statistik erkennt die Karte: Fehlen dem Vormonat mehr als 10 % der Tage, steht dort „Vormonat nur 6 von 31 Tagen erfasst“ statt Prozent. Wo die Statistik Stundenwerte hat, sind Tage mit weniger als 20 Stunden Daten schraffiert und zählen nie als niedrigster Tag. Importierte Statistiken mit einem Wert pro Tag gelten als vollständig (seit 1.1.1).

**Ausführliche Anleitung auf Deutsch** mit Blueprint für die Nachricht am 1.: [Monatsrückblick – dein Haus-Wrapped](https://github.com/johnkily/ha-blueprints/blob/main/docs/monatsrueckblick.md). Wie unser eigenes Haus-Wrapped aussieht, steht im Blog [Kily's World](https://kilysworld.com).

---

MIT License · made by [Kily's World](https://kilysworld.com) · if it helps you, a ⭐ helps others find it.
