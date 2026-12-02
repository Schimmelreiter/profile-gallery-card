# Profile Gallery Card

## Deutsch

Eine Lovelace-Karte für Home Assistant, die **Profile, Kontakte und Kalendertermine mit Bildern** zeigt – als **Liste**, als **Raster** oder **einzeln zum Durchblättern** (Pfeile, Wischen, Zähler „3/23“, Sprungliste und Suche). Ein Klick auf ein Bild öffnet alle Bilder des Eintrags im Vollbild. Ein Stern (☆) macht ein Bild zum Favoriten: Es wird ab dann zuerst gezeigt, gespeichert je Home-Assistant-Benutzer, also auf jedem Gerät.

![Adressbuch zum Durchblättern, als Liste und als Raster](docs/address-book.png)

*Alle Namen und Bilder im Screenshot sind erfunden.*

Die Karte hängt von keiner Integration ab: Sie liest eine Liste aus einem Attribut, einen Eintrag je Entität, die Termine eines Kalenders oder das JSON-Ergebnis eines Templates und ordnet die Felder über ein Preset oder eine eigene Zuordnung zu.

### Installation

**HACS:** ⋮ → *Benutzerdefinierte Repositories* → `https://github.com/Schimmelreiter/profile-gallery-card`, Typ *Dashboard*. Installieren, dann den Browser neu laden.

**Von Hand:** `profile-gallery-card.js` nach `<config>/www/` kopieren und unter *Einstellungen → Dashboards → ⋮ → Ressourcen* die Ressource `/local/profile-gallery-card.js` (Typ *JavaScript-Modul*) hinzufügen.

Dann die Karte in der Kartenauswahl hinzufügen (*Profile Gallery Card*) und im visuellen Editor einrichten, oder YAML verwenden.

### Optionen

| Option | Bedeutung |
|---|---|
| `title` | Überschrift (mit der Anzahl der Einträge) |
| `source` | woher die Einträge kommen, siehe unten (Pflicht) |
| `preset` | Feldzuordnung für bekannte Daten: `google_contacts`, `calendar`, `swinger_companion`, `p6_companion`, `none` |
| `fields` | eigene Feldzuordnung, überschreibt das Preset (siehe unten) |
| `mode` | `list` (Standard), `grid` oder `browse` |
| `search` | Suchfeld über den Einträgen |
| `jump` | Sprungliste im Modus `browse` (Standard `true`) |
| `columns` | Spalten im Modus `grid` (Standard 3, auf Telefonen 2) |
| `image_height` | Bildhöhe in px: im Modus `browse` (Standard 280) und, wenn gesetzt, für die Kacheln im Modus `grid` |
| `image_fit` | `contain` (ganzes Bild, Standard mit `image_height`) oder `cover` (Kachel füllen, abgeschnitten) |
| `filter` | nur Einträge, deren Felder diese Werte haben: `{ pfad: wert }` oder `{ pfad: [wert1, wert2] }` |
| `collapse` | Einträge ausblenden, deren Feld `when` den Wert (oder einen der Werte) `is` hat: `{ when, is, more, less }`. Statt ihrer steht ein Eintrag `more` (`{n}` = Anzahl, Standard „+ {n} hidden“); ein Klick zeigt sie am Ende, der Eintrag heißt dann `less`. Ein zweiter Klick oder ein Seitenwechsel blendet sie wieder aus |
| `sort` | Feld oder Pfad, nach dem sortiert wird, oder `{ by: …, desc: true }` |
| `limit` | höchstens so viele Einträge |
| `show_text` | den Text im Modus `list` zeigen (Standard `true`) |
| `join` | Feld mit einer Entitäts-ID; deren Attribute ergänzen den Eintrag (nicht leere Felder des Eintrags haben Vorrang) |
| `controls` | Entitäten als Bedienelemente über der Galerie: Liste von Zeilen; eine Zelle ist eine Entitäts-ID, `{ entity, name }`, `{ gap: true }` oder `{ toggle: entity }` (runder Ein/Aus-Knopf) |
| `controls_from` | dieselben Zeilen aus einem Attribut: `{ entity, attribute }` |
| `controls_position` | im Modus `grid` sind die Bedienelemente die erste Kachel; `top` setzt sie über die Galerie |
| `controls_icons` | `true` behält die Entitätssymbole in den Bedienelementen (Standard: ausgeblendet, braucht card-mod) |
| `actions` | Knöpfe an jedem Eintrag, die eine in einem Feld genannte Entität umschalten: `[{ field, icon, icon_on, name }]` |
| `date` | Datumsfeld an jedem Eintrag für eine in einem Feld genannte `date`-Entität: `{ field, when }` (`when`: nur, solange dieser Schalter an ist) |
| `details` | ⓘ-Knopf, der ein Fenster mit HTML aus Feldern öffnet: `{ head, body }`, dazu alle Bilder, Aktionen und die Notiz |
| `selects` | Auswahlfelder im Detailfenster für `select`-Entitäten aus einem Feld: `[{ field, name }]` (z. B. „Gleiche Nutte wie“) |
| `note` | bearbeitbare Notiz im Detailfenster: `{ field, name, service, data }`; in `data` ist `{value}` der Text und `{pfad}` ein Feld des Eintrags |
| `styles` | zusätzliches CSS für die Karte und das Detailfenster, z. B. für Klassen in `html` (`.tabu { color: red; }`); Presets mit HTML bringen eigenes mit |
| `empty_text` | Text, wenn es keine Einträge gibt |

#### Quellen

| `source` | Einträge |
|---|---|
| `entity` + `attribute` | die Liste in diesem Attribut (Pfade erlaubt: `data.items`) |
| `entity` allein | die Entität selbst mit ihren Attributen |
| `entities` | ein Eintrag je Entität; `*` ist erlaubt: `[sensor.m*_profil]` |
| `calendar` (+ `days`, `past_days`) | Termine der nächsten 60 Tage; eine Bildadresse in der Beschreibung wird das Bild, ein anderer Link der Link |
| `template` | ein Template, das eine JSON-Liste von Objekten liefert |

#### Felder

Jeder Eintrag wird auf dieses Format (Version 1) abgebildet: `title`, `subtitle`, `image`, `images`, `videos`, `url`, `text`, `badges`, `lines`, `notice`, `date`, `html`, `id`. `html` (vertrauenswürdiges HTML aus der eigenen Integration) ersetzt Titel und Untertitel. Ein Abzeichen kann bedingt sein: `{ text, when, is }`. `notice` ist eine Hinweiszeile oben im Eintrag, über dem Bild (gleiche Bedingungsform, `**fett**` erlaubt). Videos laufen in der Vollbildansicht nach den Bildern.

Ein Feld ist ein **Pfad** (`name`, `last_meet.club`, `profiles.0.url`, `phones.*.value` für alle Werte einer Liste) oder ein **Format** mit Pfaden in geschweiften Klammern: `"{organization} · {city}"`. Leere Teile zwischen ` · ` verschwinden. `badges` und `lines` nehmen eine Liste.

Beispiele stehen im englischen Teil unten; YAML ist in beiden Sprachen gleich. Ein Beispiel für `collapse`:

```yaml
type: custom:profile-gallery-card
source:
  entity: sensor.swinger_companion_alex_gefickt
  attribute: persons
preset: swinger_companion
mode: grid
collapse:
  when: status
  is: never
  more: "+ {n} ausgeblendete"
  less: Wieder ausblenden
```

### Lizenz

GPL-3.0

## English

A Lovelace card for Home Assistant that shows **profiles, contacts and calendar events with pictures** – as a **list**, a **grid**, or **one card at a time to browse** (arrows, swipe, counter “3/23”, jump list and search). Clicking a picture opens all pictures of the entry full screen. A star (☆) marks a picture as favourite: it is shown first from then on, saved per Home Assistant user, so on every device.

![Address book as browse, list and grid](docs/address-book.png)

*All names and pictures in the screenshot are made up.*

The card does not depend on one integration: it reads a list from an entity attribute, one entry per entity, the events of a calendar, or the JSON result of a template, and maps fields with a preset or your own mapping.

### Installation

**HACS:** ⋮ → *Custom repositories* → `https://github.com/Schimmelreiter/profile-gallery-card`, type *Dashboard*. Install, then reload the browser.

**Manually:** copy `profile-gallery-card.js` to `<config>/www/` and add the resource `/local/profile-gallery-card.js` (type *JavaScript module*) under *Settings → Dashboards → ⋮ → Resources*.

Then add the card from the card picker (*Profile Gallery Card*) and set it up in the visual editor, or use YAML.

### Options

| Option | Meaning |
|---|---|
| `title` | heading (with the number of entries) |
| `source` | where the entries come from, see below (required) |
| `preset` | field mapping for known data: `google_contacts`, `calendar`, `swinger_companion`, `p6_companion`, `none` |
| `fields` | your own field mapping, overrides the preset (see below) |
| `mode` | `list` (default), `grid` or `browse` |
| `search` | search field above the entries |
| `jump` | jump list in `browse` mode (default `true`) |
| `columns` | columns in `grid` mode (default 3, on phones 2) |
| `image_height` | picture height in px: in `browse` mode (default 280) and, if set, for the tiles in `grid` mode |
| `image_fit` | `contain` (whole picture, default with `image_height`) or `cover` (fill the tile, cut off) |
| `filter` | only entries whose fields have these values: `{ path: value }` or `{ path: [value1, value2] }` |
| `collapse` | hide entries whose field `when` has the value (or one of the values) `is`: `{ when, is, more, less }`. One entry `more` stands for them (`{n}` = number, default “+ {n} hidden”); a click shows them at the end and the entry reads `less`. A second click or leaving the page hides them again |
| `sort` | field or path to sort by, or `{ by: …, desc: true }` |
| `limit` | at most this many entries |
| `show_text` | show the text in `list` mode (default `true`) |
| `join` | field holding an entity id; that entity's attributes complete the entry (non-empty fields of the entry win) |
| `controls` | entities shown as controls above the gallery: list of rows; a cell is an entity id, `{ entity, name }`, `{ gap: true }` or `{ toggle: entity }` (round on/off button) |
| `controls_from` | the same rows read from an attribute: `{ entity, attribute }` |
| `controls_position` | in `grid` mode the controls are the first tile; `top` puts them above the gallery |
| `controls_icons` | `true` keeps the entity icons in the controls (default: hidden, needs card-mod) |
| `actions` | buttons on each entry that toggle an entity named in a field: `[{ field, icon, icon_on, name }]` |
| `date` | date input on each entry for a `date` entity named in a field: `{ field, when }` (`when`: only while that switch is on) |
| `details` | ⓘ button opening a window with HTML from fields: `{ head, body }`, plus all pictures, actions and the note |
| `selects` | choice fields in the detail window for `select` entities named in a field: `[{ field, name }]` |
| `note` | editable note in the detail window: `{ field, name, service, data }`; in `data`, `{value}` is the text and `{path}` a field of the entry |
| `styles` | extra CSS for the card and the detail window, e.g. for classes in `html` (`.tabu { color: red; }`); presets with HTML bring their own |
| `empty_text` | text when there are no entries |

#### Sources

| `source` | Entries |
|---|---|
| `entity` + `attribute` | the list in this attribute (paths allowed: `data.items`) |
| `entity` alone | the entity itself, with its attributes |
| `entities` | one entry per entity; `*` is allowed: `[sensor.m*_profil]` |
| `calendar` (+ `days`, `past_days`) | events of the next 60 days; a picture address in the description becomes the picture, another link the link |
| `template` | a template that returns a JSON list of objects |

#### Fields

Each entry is mapped to this format (version 1): `title`, `subtitle`, `image`, `images`, `videos`, `url`, `text`, `badges`, `lines`, `notice`, `date`, `html`, `id`. `html` (trusted HTML from your own integration) replaces title and subtitle. A badge can be conditional: `{ text, when, is }`. `notice` is a hint line at the top of the entry, above the picture (same condition form, `**bold**` allowed). Videos are played in the full-screen view after the pictures.

A field is a **path** (`name`, `last_meet.club`, `profiles.0.url`, `phones.*.value` for all values of a list) or a **format** with paths in braces: `"{organization} · {city}"`. Parts between ` · ` that are empty disappear. `badges` and `lines` take a list.

```yaml
fields:
  title: name
  subtitle: "{organization} · {city}"
  image: image
  images: gallery            # list of picture addresses
  badges: [groups.*]
  lines: [phones.*.value, emails.*.value]
  url: url
```

### Examples

#### Address book (Google Contacts)

With the [Google Contacts integration](https://github.com/Schimmelreiter/ha-google-contacts):

```yaml
type: custom:profile-gallery-card
title: Address book
source:
  entity: sensor.google_contacts_alex_example_org_contacts
  attribute: contacts
preset: google_contacts
mode: browse
search: true
```

Only one label, as a grid:

```yaml
type: custom:profile-gallery-card
title: Friends
source:
  entity: sensor.google_contacts_alex_example_org_contacts
  attribute: contacts
preset: google_contacts
mode: grid
filter:
  groups.0: Friends
```

#### Upcoming birthdays

```yaml
type: custom:profile-gallery-card
title: Birthdays
source:
  calendar: calendar.google_contacts_alex_example_org_birthdays
  days: 30
preset: calendar
mode: list
```

#### Events with pictures

Any calendar whose events carry a picture address in the description:

```yaml
type: custom:profile-gallery-card
title: Parties
source:
  calendar: calendar.my_events
  days: 90
mode: browse
```

#### Anything with a template

```yaml
type: custom:profile-gallery-card
title: Who is home
source:
  template: >
    {{ states.person | map(attribute='attributes') | list | to_json }}
fields:
  title: friendly_name
  image: entity_picture
mode: grid
```

### Item format

The card works on this format internally (`v: 1`). Integrations can deliver it directly; then no mapping is needed (`preset: none`, `fields` with the same names).

| Field | Meaning |
|---|---|
| `id` | stable ID |
| `title`, `subtitle` | name and second line |
| `image`, `images[]` | main picture and all pictures |
| `videos[]` | video addresses (shown after the pictures) |
| `url` | link of the title |
| `text` | longer text |
| `badges[]`, `lines[]` | small labels and extra lines |
| `date` | date (`YYYY-MM-DD`, `--MM-DD`, ISO date-time) |

### License

GPL-3.0
