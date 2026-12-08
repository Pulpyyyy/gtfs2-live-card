# GTFS2 Live Card

A Lovelace card for the [gtfs2](https://github.com/vingerha/gtfs2) Home Assistant integration. It shows the next departures of one or several transit lines, chains lines into journeys with their changes, and draws the lines and their live vehicles on a map.

![Trams A and B and bus 40 at Gare d'Orléans: departures board and line map](images/hero-light.png)

*Trams A and B and bus 40 at Gare d'Orléans, on the TAO network in Orléans. Real lines, real shapes, real vehicles: every screenshot is the card itself, fed a frozen snapshot of the network's open data (see [docs/CAPTURES.md](docs/CAPTURES.md)).*

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Lines and journeys](#lines-and-journeys)
- [The header](#the-header)
- [The departures board](#the-departures-board)
- [The map](#the-map)
- [Chip and badge marks](#chip-and-badge-marks)
- [Options](#options)
- [Visual editor](#visual-editor)
- [Translating](#translating)
- [Limitations](#limitations)

## Features

- **Departures board**: scheduled and realtime times from one or several gtfs2 sensors on one board, in each line's own time zone and your profile's time format, delays, day tags beyond today, arrival time and journey duration, as a list or as a timetable.
- **Journeys**: say where you go and the card finds the ways on your lines, changes included, on foot or at the same stop, and the return with them. The board shows every run you can actually take, first to leave first, and a timeline shows each change.
- **Two ways to read the header**: *Lines*, one badge per line; *Journeys*, where you are leaving from, where you can go from there and how.
- **Line map**: a vector base map that follows the Home Assistant theme, the route shapes and their stops, the realtime vehicles with their mode and heading, and the journey you picked drawn stop by stop. The view frames itself, or keeps the one you chose for each pick.
- **Vehicle tracking**: tap a vehicle to follow it, with its terminus, its next stop and its speed.
- **Honest about the feed**: a cancelled run or one not stopping stays on the board, struck through. Operator alerts sit on the runs they name. A line that runs neither today nor for days says when it is back, and a realtime source that goes quiet is flagged instead of freezing its vehicles on the map.
- **Minimal YAML**: a list of sensors is enough. The line name, its official colour, its mode, its files and its stops all come from the sensor. They are remembered, so a line out of service at night keeps its identity.
- **Visual editor** covering the whole configuration. The card and its editor speak the language of your Home Assistant profile: English, French, German, Spanish, Portuguese or Italian.

## Requirements

- Home Assistant with the [gtfs2](https://github.com/vingerha/gtfs2) integration and at least one start/stop sensor.
- **gtfs2 0.5.9.8 or later** exports each line's shape and ordered stops, which the map and the journey chaining need. The card finds these files on its own. On an older gtfs2 the map falls back on each vehicle's recent path, dashed.
- **Live vehicles** need a GTFS-RT vehicle positions feed: on [Pulpyyyy/gtfs2](https://github.com/Pulpyyyy/gtfs2/wiki/Data-sources#realtime-feeds) it is set once on the source's *Realtime feeds* screen, on a stock gtfs2 in each sensor's realtime options. Without realtime the card still shows the board, the shapes and the stops.

Some features read attributes that gtfs2 does not publish yet. They are written and proposed upstream, and run today on the `refactor/architecture` branch of [Pulpyyyy/gtfs2](https://github.com/Pulpyyyy/gtfs2/tree/refactor/architecture). On a stock gtfs2 these features simply do not show; nothing breaks.

| Feature | Stock gtfs2 | Needs `refactor/architecture` |
|---|---|---|
| Board, delays, map, shapes, stops, vehicles, tracking | ✓ | |
| Journeys chained on the timetable of the route shape | ✓ | |
| Every clock of a journey taken from the run itself, realtime included (leg file) | | ✓ |
| A change found past the ten runs a sensor lists, up to two days ahead (timetable file) | within the ten listed runs | ✓ |
| Journey duration from gtfs2 (`show_duration`, table layout) | derived from arrival times | ✓ |
| Realtime paired with its own trip, whatever the delay | within 10 min | ✓ |
| Cancelled runs and runs not stopping, struck through | | ✓ |
| Alerts on the runs they name, alert kinds (works, incident) | line alert only | ✓ |
| Resting line: "resumes tomorrow", "resumes in *n* days" | | ✓ |
| Runs that take nobody on or set nobody down at a stop | | ✓ |
| A replacement coach on a train line shown as a coach | | ✓ |
| Files named by the sensor instead of derived | derived from route and direction | ✓ |
| A train sensor gathering several stations at an end, each departure boarded at its own | | ✓ |
| One square per line on a sensor riding several lines (K8+, P8, K6+) | the lines its listed departures ride | ✓ |
| Each of those lines in its own colour | once seen on a next departure | ✓ |
| A station the drawn route shape skips, taken from the runs the sensor lists | | ✓ |
| A run ending at a connection short of the destination, or leaving from it, named on its row and cut on the map | | ✓ |

## Installation

### HACS (recommended)

[![Open your Home Assistant instance and open this repository inside HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Pulpyyyy&repository=gtfs2-live-card&category=plugin)

1. In HACS, search for **GTFS2 Live Card**, or open it with the button above.
2. Install it, and reload when prompted.

### Manual

1. Copy `dist/gtfs2-live-card.js`, **the `dist/lang/` folder and the `dist/maplibre-gl-<version>/` folder** into `config/www/`. The card loads its languages and the map library from these folders, next to itself. On an update, remove the `maplibre-gl-<version>` folder of the previous release.
2. Settings, Dashboards, **Resources**: add `/local/gtfs2-live-card.js` as a *JavaScript module*.

## Getting started

A list of gtfs2 sensors is a complete card:

```yaml
type: custom:gtfs2-live-card
title: Gare d'Orléans
lines:
  - sensor.gare_orleans_tram_a
  - sensor.halmagrand_tram_b
  - sensor.gare_orleans_bus_40
```

That is the card at the top of this page. Any entry can be an object that overrides what the card derives:

```yaml
lines:
  - entity: sensor.gare_orleans_bus_40
    line: "40"                    # badge label (default: route_short_name, else the long name's initials)
    color: "#24a472"              # line colour (default: route_color)
```

## Lines and journeys

`lines` lists the sensors you ride, each once. `trips` says where you go. The card finds the ways itself, changes included, and the return with them:

```yaml
type: custom:gtfs2-live-card
title: My trips
places:
  Gare d'Orléans: [Gare d'Orléans - Quai E, Orléans]   # the bus stop and the station, one place
  Austerlitz: [Paris Austerlitz, Gare d'Austerlitz]    # the train and the metro name it apart
lines:
  - sensor.saint_euverte_bus_40
  - sensor.gare_orleans_bus_40
  - sensor.orleans_train_paris
  - sensor.paris_train_orleans
  - sensor.austerlitz_metro_5
  - sensor.place_italie_metro_5
trips:
  - [Saint-Euverte, Paris Austerlitz]                  # the bus 40, then the train
  - [Saint-Euverte, Place d'Italie]                    # the bus, the train, the metro
  - { from: Les Aubrais, to: Paris Austerlitz, name: Paris }   # the train, boarded on its way
```

A trip goes from a place to another, both ways round. Either end may be any stop a line of the card calls at: the train boarded at Les Aubrais, a stop on its way from Orléans, is the same sensor cut where you get on. The card reads the stops of every line from the route shape gtfs2 exports, and a change can be made wherever two lines call at the same place, as `places` reads it. A change between two stops of one place is a walk, timed on the distance between them; at the same stop it is direct. Each leg is taken on its first run that leaves after the arrival plus the walk, and a change that would wait longer than `max_transfer_wait` (120 min by default) is not offered.

The ways offered are the ones a rider would take:

- none passes the same place twice, and none rides the same sensor twice;
- none gets off a vehicle that goes on to where the next one is left: staying on is the same way;
- none boards a vehicle after it went through a place the way has already been: it could have been boarded there;
- where two lines share a stretch, as metros 4 and 6 share Denfert-Rochereau and Raspail, every station of it is a change, and the board keeps, for each departure, the one that arrives first, the one with the shorter walk when they tie;
- no way has more than `max_changes` changes (5 by default).

A trip may take a `name`, the destination it belongs to in the *Journeys* header, and a `destination_color`. A card without trips still has its *Journeys* view: each sensor is a journey of its own, from its origin to its destination, and the header offers their ends. Trips are what a journey needs to change lines, to get on or off at a stop between a sensor's ends, or to take a `name` or a `destination_color`.

The board then lists the runs of all trips in one column, first to leave first, `max_departures` in all. Each row is tagged with its line and its ends. A journey with a change opens into a timeline: each leg in its line's colour, its numbered points and their clocks, the walk and the wait at each change, the arrival and the total time. The map draws the stretch of each line you ride, the walk between the two stops, and a numbered disc on every point.

The first run you can take is always shown, even when a later one would arrive sooner. With the leg files of `refactor/architecture` (see [Requirements](#requirements)), every clock is the run's own, in bold when it comes from the realtime feed. Without them, a journey is timed on the timetable exported with the route shape.

A long trip needs its later legs well ahead: a metro every four minutes lists its next forty minutes, and the train before it may arrive an hour and a half later. With the timetable files of `refactor/architecture`, the card reads a leg's runs past the sensor's list, on schedule, up to two days ahead; when no run is left in them it says when the next one is, or that none is published yet. Without them, a leg ends where its sensor's list does, and the note under the board says how far that is.

![A trip with a change from tram A to tram B, and bus 40, on one board](images/journey-light.png)

*Two trips on one board by departure time: L'Indien to Halmagrand, which the card rides on tram A then tram B, and bus 40 from the station. The change opens on its timeline, and the map numbers its points.*

## The header

The header reads the card in one of two ways, switched by the **Lines / Journeys** toggle in its bottom right corner. The card opens on *Journeys* as soon as one entry is more than a plain line, on *Lines* otherwise. The choice is then remembered per browser.

### Lines

One badge per line, in its official colour, with its mode and its state marks (see [below](#chip-and-badge-marks)). A sensor that rides several lines, such as a train sensor taking K8+, P8 and K6+ from Orléans to Paris, gets one square per line, each in that line's colour; any of them picks the whole sensor, and each departure on the board wears its own line. Tap a badge to keep that line's departures alone on the board, bring the map onto the line between its two ends, raise its shape above the others, pin those ends and keep only the vehicles running the departures on the board. Tap it again, or the chip in the departures pane's head, to go back to all lines.

In this view, the departures of a line also give their time at the stops where your trips get on it or off it on its way, Les Aubrais on a train from Orléans a trip boards there: under the row in the list, in a **Via** column in the table.

![Tram A picked from its badge](images/selected-light.png)

*Tram A picked from its badge: the board keeps its departures only, and the map comes onto it, raises its shape, pins its ends and keeps only the tram running the first of those departures.*

### Journeys

The header asks where you are going. It has two rows, marked **D** and **A** like the ends of a journey:

- **Departure**: every place your trips start from, the most used first. That one is picked until you pick another. Tap the picked departure again to see everything.
- **Arrival**: one chip per place reachable from that departure. The chips carry no time, since no journey is chosen yet; a chip only says when nothing runs from it any more. Trips that share a `name` are one arrival. An unnamed trip is named after where it ends. A place where one of the ways changes is an arrival too, with that way's runs up to there: going from Orléans to Mairie de Montrouge by way of Paris Austerlitz, Austerlitz is offered without a trip of its own.

Tap an arrival to list its **ways to leave**: *Direct* for a single sensor, *Via* the line a change starts with, or *Then* the line it ends with when every way starts on the same line. Each way shows its next departure and the alert mark that sets it apart. A way with no run says why: a line resting today, a change that would wait too long, a stop the runs do not call at. A way is also a filter of the board; tap it again to clear it.

The departure, the arrival and the way are your own choices, never the clock's, and are remembered per browser.

A **return** needs no key of its own: every trip is searched both ways round, and the return shows up under its own departure.

```yaml
type: custom:gtfs2-live-card
lines:
  - sensor.saint_euverte_bus_40
  - sensor.gare_orleans_bus_40
  - sensor.orleans_train_paris
  - sensor.paris_train_orleans
trips:
  - from: Saint-Euverte
    to: Paris Austerlitz
    name: Paris
    destination_color: "#7b3b8f"              # optional: the chip's colour
places:
  Gare d'Orléans:                             # platforms the feed keeps apart, as one place
    - Gare d'Orléans - Quai E
    - Gare d'Orléans - Quai M bis
    - Orléans
```

Places are compared on their names, without case, accents or punctuation, because a station often has one stop per platform. When the feed files the platforms under different names with nothing grouping them, `places` makes them one: each key is the name shown, its list the stops it stands for.

A chip starts with a plate per line it rides, in riding order, each with its number on the line's colour and its mode on a band at the foot; past two lines, a *+n* says how many more. `destination_color` on a trip paints its arrival's plates in that colour.

![Three departures, the arrival from one and its ways to leave](images/destinations-light.png)

*Above, trips leaving from three places: from L'Indien, the card reaches Halmagrand two ways, tram A then tram B, or tram A to the station then bus 40, and the chip carries the alert of the tram B; De Gaulle and Gare d'Orléans, where those ways change, are arrivals too; the return, by bus 40, files itself under Halmagrand. Below, a card with a single trip: Halmagrand, its colour set with `destination_color`, and De Gaulle, where its way changes.*

## The departures board

Each row gives the departure time, a realtime mark when the feed confirms it, the line and its destination, a countdown and a delay chip (*on time*, *+2 min*). A realtime time is paired with its own trip's scheduled slot, and the scheduled time shows struck through beside it when they differ. Departures beyond today carry their day.

Times are read where the line runs, in its agency's time zone (Home Assistant's when the feed names none), so a bus in Caen leaves at 16:01 wherever you look from. They are written the way your Home Assistant profile asks: 12 or 24 hours, your language's habit, or your system's. A card whose lines keep different hours, San Francisco and Paris, writes the zone after each time, in your language's words (*PST*, *UTC−8*), since its board mixes them in time order.

- `show_duration: true` adds the arrival time and the journey duration to each row ("→ 07:07 · 1 h 04").
- In the Lines view the board is a timetable: line, departure (with its realtime mark and delay), arrival, duration and destination columns, sorted by departure time, under a line giving the next departure. Each duration is coloured in three steps against the fastest run to the same destination. On a wide card the columns spread over its width; on a phone the destination wraps rather than scrolling sideways. The Journeys view is a list.
- A **From** column names the stop each run leaves from, only when the board mixes sensors leaving from different stops, as the destination column shows only when destinations differ. On a phone the stop joins the line under the run ("L'Indien → De Gaulle").
- A departure ridden by another mode than its line, a replacement coach on a train line, shows that mode's glyph beside its time.

![Departures as a timetable](images/board-light.png)

*The departures as a timetable, in the Lines view.*

### What the feed strikes out

A run the realtime feed cancels, or that will not stop at your stop, stays on the board for five minutes past its time, struck through, with *cancelled* or *not stopping here* in place of its countdown, instead of silently vanishing. On a journey's timeline, a stop the run skips today says so in place of its clock.

An operator alert that names runs carries its mark on those rows, with its sentence in the tooltip and in the strip under the board. An alert that names every run of its line on the board marks no row; the strip says it once.

![A cancelled run, one not stopping, alerts on their rows](images/struck-light.png)

*The second tram A is cancelled, the second tram B will not stop here, two alerts name the trams they concern, and on a trip with a change the stop the first tram B skips takes the place of its clock.*

### Boarding and alighting

A run that takes nobody on where you board, or sets nobody down where you get off, is not a way to make that journey. The card never offers one, and never hides a run that works:

- a stop where no run of a line takes anybody on is never where a way boards it, nor one where none sets anybody down where a way leaves it;
- a run that does not take passengers on where you board is left out, and the next run that does is offered;
- a run that does not set passengers down where you get off is listed without an arrival; on a journey with a change, its timeline says *no alighting here*;
- a run that never calls where you get off is not offered: on a trip to Orléans, a train to Tours that only stops at Les Aubrais;
- when no listed run takes anybody on there, the board says so under it.

![Runs that take nobody on or set nobody down](images/boarding-light.png)

*Above, a trip from Victor Hugo to Royale-Châtelet, part way along tram A: two runs take nobody on there and are not listed; the third sets nobody down at Royale-Châtelet and has no arrival. Below, the same boarding when no run takes anybody on.*

### Runs that end short or start part way

A gtfs2 sensor can get off at more places than its destination and get on at more than its origin (*Also get off at*, *Also board at*). A stop ticked in both is a connection, and a run may end there, short of the destination, or leave from there without calling at the origin. Each departure says where it really goes:

- in the Lines view its arrival names the stop it ends at, "20:18 Victor Hugo", and the row says *does not go to De Gaulle*. A run leaving from the connection names it beside its departure and says *does not call at L'Indien*. Its duration is compared with the runs to the same stop;
- with a line picked, the map draws the next departure's own stretch: the part of the line it does not ride is dashed and grey;
- a stop on the way that a run passes without stopping says *not served* (timetable) or *not stopping here* (realtime feed) in the Via column;
- a trip never offers a run that does not reach where it gets off, nor one that does not call where it boards.

This needs `next_departures_destination_stop_id` from gtfs2 `refactor/architecture`.

| | |
|---|---|
| ![The next run rides the whole way](images/conn-full-light.png) | ![The next run ends at the connection](images/conn-ends-light.png) |
| *The next run rides the whole way.* | *It ends at Victor Hugo: the map stops there, the rest of the line is dashed.* |
| ![The next run leaves from the connection](images/conn-starts-light.png) | ![The next run passes the connection without stopping](images/conn-skip-light.png) |
| *It leaves from Victor Hugo, without calling at L'Indien.* | *It passes Victor Hugo without stopping: the Via column says so.* |

*Tram A from L'Indien to De Gaulle, Victor Hugo ticked at both ends, tram A picked in the Lines view. Each board mixes the four kinds of run.*

## The map

A vector base map ([MapLibre](https://maplibre.org/), [VersaTiles](https://versatiles.org/) styles on OpenStreetMap data) following the Home Assistant theme, light or dark. On it, the route shapes with direction arrows, their stops in order, the origin station, and the realtime vehicles, each with its mode's glyph and a heading arrow. Stops name themselves once the view is tight enough. Hover or tap a stop to see its name and the other lines of the card that call there. Markers keep a readable size at any zoom.

- **Mouse**: drag to pan, **Ctrl + wheel** to zoom (the plain wheel keeps scrolling the page), double-click to zoom in around the pointer.
- **Touch**: two fingers to pan and pinch (one finger keeps scrolling the page).
- **Buttons**: zoom in and out, recenter after a manual move, *Overview* while tracking, and a padlock to keep a view.
- Line badges, destination chips, section heads and vehicles are keyboard operable (Tab, then Enter).

**A journey** is drawn stop by stop, the rest of its lines faint. When the run shown, the one open on the board or the next departure of the line picked, leaves past the journey's start or ends short of its end, the part it does not ride is dashed and grey (see [Runs that end short or start part way](#runs-that-end-short-or-start-part-way)).

**A view of your own**: the map frames itself on what is picked, the lines, a line or a journey. Move it by hand and a padlock appears under the buttons: tap it to keep that view. The view is kept for what is picked at that moment, so nothing picked, each line and each journey can have their own, and the map comes back to it on reload, after tracking a vehicle, and with recenter or *Overview*. Move a kept view and the padlock opens again: tap it to keep the new one. Tap a shut padlock to let the view go, and the map frames itself again. A view is kept as the ground it shows, so a phone and a wide screen show the same streets, and in your Home Assistant profile, so it follows you from one device to another. Without a view kept, the map frames itself as it always did.

**Tracking**: tap a vehicle to follow it. The map zooms onto it, the route already travelled turns dashed and grey, and a popup gives the vehicle's terminus, its next stop and its estimated speed. The view follows the vehicle at every refresh. The popup's cross, `Escape` or a tap on the map background stop tracking and leave the map where it is. *Overview* stops tracking and resets the view, and also drops the destination picked. When the vehicle leaves the feed, the map goes back to the whole view and says so.

![Tracking a tram](images/popup-light.png)

*Following tram 58 on line A: the route behind it turns dashed, and the popup names its terminus and its next stop.*

The [MapLibre](https://maplibre.org/) library ships with the card, unchanged from its npm release, with its license, in `dist/maplibre-gl-<version>/`. The browser loads the style, the tiles and the fonts itself from VersaTiles, so it needs the internet. Without WebGL or without the library, the routes and vehicles still draw on a plain background, and the map's footer says why. `map_style` sets another base map: a MapLibre style URL, or a raster `{z}/{x}/{y}` tile URL.

If the drawing and the base map ever part ways, the card can say what it does with the view: `localStorage.setItem("gtfs2-live-card:debug", "1")` in the browser console, then reload. Every move (wheel, double-click, buttons, drag, pinch, glides, actions) logs a `gtfs2-live-card map:` line with the centre, the width in km, where the base map is, and `offsetPx`, the pixels between the two; past one pixel, that line belongs in a bug report. `localStorage.removeItem("gtfs2-live-card:debug")` turns it off.

The card keeps its requests light: files are shared between cards showing the same line, polling pauses while the browser tab is hidden and slows down five times while the map pane is collapsed, and a burst of sensor updates is drawn once. A realtime source is judged fresh from its positions file's own date. A line whose file has not been rewritten for 8 minutes drops its vehicles from the map, and vehicles left over after the end of service are hidden.

## Chip and badge marks

A destination chip in the *Journeys* view is also the status display of the lines that go there. Its plates carry the lines and their modes, and three corners each have one fixed meaning, marked by a small round disc. A line badge in the *Lines* view carries the same marks, its mode at the bottom right. Every mark is also in the tooltip and is read out by screen readers. The images below are cut from the card itself, with the states produced by real data (a line with no service, a positions file that does not exist), not drawn by hand.

| Position | Marks | Meaning |
|---|---|---|
| Line plates<br><picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-pos-mode-dark.png"><img src="images/pip-pos-mode-light.png" width="236" alt="a destination chip, its line plate on the left"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-bus-dark.png"><img src="images/pip-bus-light.png" width="44" alt="bus"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-tram-dark.png"><img src="images/pip-tram-light.png" width="44" alt="tram"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-metro-dark.png"><img src="images/pip-metro-light.png" width="44" alt="metro"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-train-dark.png"><img src="images/pip-train-light.png" width="44" alt="train"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-trolleybus-dark.png"><img src="images/pip-trolleybus-light.png" width="44" alt="trolleybus"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-ferry-dark.png"><img src="images/pip-ferry-light.png" width="44" alt="ferry"></picture> | **Line and mode.** One plate per line the destination is reached by: its number on its colour, and on the band at its foot its mode, from the sensor's route type. Here bus, tram, metro, train, trolleybus and ferry; gondola, funicular, monorail, taxi, plane and a generic vehicle complete the set. `mode_icons: false` drops the band and keeps the number. |
| Top left<br><picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-pos-tl-dark.png"><img src="images/pip-pos-tl-light.png" width="236" alt="a destination chip, the quiet-source mark top left"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-mute-dark.png"><img src="images/pip-mute-light.png" width="30" alt="quiet source"></picture> | **Quiet source.** The realtime source of a line has stopped answering: the sensor is gone from Home Assistant or unavailable, or its positions file is unreachable or has not been rewritten for 8 minutes. A sensor gone or unavailable greys its line's plate, its lightness kept; a positions file gone quiet alone leaves the colour. The tooltip says which it is and since when. |
| Top right<br><picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-pos-tr-dark.png"><img src="images/pip-pos-tr-light.png" width="236" alt="a destination chip, the alert mark top right"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-alert-dark.png"><img src="images/pip-alert-light.png" width="30" alt="disruption"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-works-dark.png"><img src="images/pip-works-light.png" width="30" alt="engineering works"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-incident-dark.png"><img src="images/pip-incident-light.png" width="30" alt="incident"></picture> | **Operator alert** on a line or on one of its runs (GTFS-RT alerts): an exclamation mark for a disruption, a cone for engineering works, a bolt for an incident. The cone and the bolt need the alert's cause (see [Requirements](#requirements)); without it the generic mark shows, never a cone that would be wrong about a strike. |
| Bottom left<br><picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-pos-bl-dark.png"><img src="images/pip-pos-bl-light.png" width="236" alt="a destination chip, the rest mark bottom left"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-tomorrow-dark.png"><img src="images/pip-tomorrow-light.png" width="30" alt="resumes tomorrow"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-days-dark.png"><img src="images/pip-days-light.png" width="30" alt="resumes in n days"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="images/pip-never-dark.png"><img src="images/pip-never-light.png" width="30" alt="no service scheduled"></picture> | **Resting line.** Nothing runs there today, and the chip says in words when it is back: a dial for tomorrow, a calendar for *n* days, a cross when no service is scheduled at all. |

## Options

### Card

| Option | Default | Description |
|---|---|---|
| `lines` | *required* | The lines and journeys: see [Entries](#entries). |
| `title` | none | A title above the header. `""` hides it too. |
| `max_departures` | `4` | Rows on the board. On a board of journeys, the runs of all of them. |
| `max_transfer_wait` | `120` | Longest wait at a change, in minutes (at least 5). A run that would wait longer is not offered. |
| `trips` | none | Where you go: `[from, to]`, or `{from, to, name, destination_color}`. The card finds the ways on the lines, both ways round: see [Lines and journeys](#lines-and-journeys). |
| `max_changes` | `5` | Most changes on a way the card finds for a trip. |
| `places` | none | Stops the header treats as one place: `{shown name: [stop names]}`. |
| `show_departures` | `true` | The departures pane. `false` makes a map-only card. |
| `show_duration` | `false` | Arrival time and journey duration on each row of the list. The table always shows them. |
| `show_map` | `true` | The map pane. `false` makes a departures-only card. |
| `mode_icons` | `true` | The mode glyph on line badges and on the band of the chips' plates. `false` leaves the line's number alone. |
| `refresh` | `60` | How often the map reads the vehicle positions, in seconds (at least 15). |
| `map_style` | `auto` | `auto` follows the theme, `light` and `dark` force one, or your own base map: a MapLibre style JSON URL, or a raster `{z}/{x}/{y}` tile URL. |
| `map_aspect` | `2/1` | The map's aspect ratio, e.g. `"4/3"`. By default it switches to `4/3` under 380 px. |
| `station_color` | theme accent | The origin station marker's colour. |
| `latitude`, `longitude` | located on the route | The origin station's position, when the card cannot find it on the route. |
| `entity` | | A single sensor, the short form of a one-entry `lines`. With it, `line`, `line_color`, `positions_url` and `route_url` also work at card level. |

### Entries

An entry of `lines` is a sensor id, or an object with these keys:

| Key | Description |
|---|---|
| `entity` | The gtfs2 sensor. |
| `line` | The badge label (default: the route's short name; a feed that names the line only in full, such as TriMet's "MAX Blue Line", gets its initials, "MBL"). |
| `color` | The line's colour (default: the route's colour). |
| `positions_url` | The vehicle positions file (default: named by the sensor, or derived from its route and direction the way gtfs2 names it). |
| `route_url` | The route shape file (default: likewise). |

Explicit values always win over derived ones. The collapsed panes, the reading of the header (*Lines* or *Journeys*), the layout and the picks of the header are remembered per card and per browser. The map views kept with the padlock are remembered per card and per Home Assistant user (see [The map](#the-map)).

## Visual editor

The editor covers the whole configuration. Its sections follow the order the card reads: *General*, *Lines* (each sensor and the settings of its line, what the card derived from it shown beside them), *Trips*, *Places*, *Departures and journeys* and *Map*. Past three lines, each one is folded to a summary (its badge, where it runs from and to) and opens on a tap. Trips and places fold the same way: a trip to where it goes and how many ways the card finds for it, in red when it finds none; a place to its name and the stops it groups. A trip's ends are picked among the places and the stops of the card's lines. The *Departures* and *Map* sections open on their pane's switch and show that pane's options only while it is on. The editor never rewrites a value you did not touch, so a hand-written YAML keeps its shape.

![Visual editor](images/editor-light.png)

## Translating

The card is served exactly as it sits in `dist/`: `gtfs2-live-card.js`, plus one file per language under `dist/lang/`, each holding the strings of the card *and* of the editor. There is no build step: the language files are loaded at runtime from wherever the card was installed.

To fix a translation, edit `dist/lang/<code>.js` and reload the dashboard. Then check that nothing drifted:

```bash
python build.py --check   # every language carries exactly the keys English has
```

To add a language, copy `dist/lang/en.js`, translate the values, and add its code to `LANGS` in `dist/gtfs2-live-card.js`. CI runs the same check, so a missing or extra key fails there rather than showing raw string keys on someone's dashboard.

## Limitations

- Without the gtfs2 route export (before 0.5.9.8) there is no shape and no ordered stops, so no journey can be timed; the map shows each vehicle's recent path, dashed.
- On a gtfs2 that does not name the trip behind each realtime time, a realtime time is paired with a scheduled one only within 10 minutes, so the card never claims a wrong delay. A run later than that shows twice: once as realtime, once as scheduled.
- A cancelled run can be struck through only if the card listed it before the feed cancelled it: gtfs2 then drops it from the sensor at once and keeps only its id, so a card opened afterwards has no time to strike.
- A train sensor gathering several stations at one end reads its stops from the route shape gtfs2 exports, which is drawn from one run, the line's fullest each way. When that run skips one of the stations (the K6+ is drawn Tours to Paris by Les Aubrais, never at Orléans), the card takes the stops from the runs the sensor lists instead, if gtfs2 names every call of them in its leg file (`stops`, `refactor/architecture`). Otherwise the ways from that station by this sensor are not offered. Either way, a station that none of the listed runs calls at is not offered.
- gtfs2 exports no speed, heading or per-vehicle timestamp. The card estimates heading and speed from successive positions, so the speed needs two distinct positions, and freshness is known per file, not per vehicle.

## License

[MIT](LICENSE)
