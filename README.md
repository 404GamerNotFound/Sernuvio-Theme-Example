# Fjord – Beispiel-Theme für Sernuvio

Ein Theme für das Hosting-Panel [Sernuvio](https://sernuvio.de), zugleich die Vorlage für eigene. ([English](#english))

| Hell | Dunkel |
|---|---|
| ![Übersicht in hell](hell.jpg) | ![Übersicht in dunkel](dunkel.jpg) |

## Benutzen

Ab Sernuvio 0.20.0 steht Fjord schon unter **Einstellungen → Themes**. Auf **Benutzen** klicken, fertig.

## Eigenes Theme bauen

1. Oben auf **Use this template** klicken und ein öffentliches Repository anlegen.
2. In `theme.json` Namen und Farben ändern.
3. Den Link des Repositorys im Panel unter **Einstellungen → Themes** eintragen.

Änderungen auf GitHub kommen erst ins Panel, wenn dort jemand auf **Aktualisieren** klickt.

Liegen mehrere Themes in einem Repository, geht auch der Link zu einem Ordner: `https://github.com/name/repository/tree/main/mein-theme`.

## Was in theme.json steht

| Angabe | Bedeutung |
|---|---|
| `name` | Pflicht, höchstens 60 Zeichen |
| `description`, `author`, `version` | freiwillig |
| `radius` | Rundung der Ecken in Pixeln, 0 bis 24 |
| `font` | `system`, `rounded`, `humanist`, `serif` oder `mono` |
| `light`, `dark` | Farben für hell und dunkel, mindestens eins davon |

Farben haben die Form `#0f6b6f`. Was fehlt, übernimmt das Panel aus seinem eigenen Aussehen.

| Farbe | Wo sie vorkommt |
|---|---|
| `primary`, `primary_hover` | Knöpfe, auch mit der Maus darüber |
| `link` | Links |
| `background`, `surface` | Seite und Karten |
| `text`, `muted`, `border` | Schrift, Nebentexte, Linien |
| `sidebar`, `sidebar_active` | Seitenleiste und der gewählte Punkt darin |
| `sidebar_text`, `sidebar_strong` | Schrift in der Seitenleiste, normal und hervorgehoben |
| `sidebar_accent` | Symbol des gewählten Punkts |

Das Panel lehnt ein Theme ab, wenn Text darin kaum lesbar wäre, und nennt die beiden Farben. Eigenes CSS, Bilder und Skripte sind nicht möglich: Ein Theme soll das Panel umfärben, aber nichts verstecken oder ausführen können.

## English

An example theme for the [Sernuvio](https://sernuvio.de) hosting panel, and a template for your own.

**Use it:** from Sernuvio 0.20.0, Fjord is already listed under **Settings → Themes**.

**Build your own:** select **Use this template**, create a public repository, edit `theme.json`, then add the repository link under **Settings → Themes**. Changes on GitHub reach the panel only when someone selects **Update** there.

`theme.json` needs a `name` and colours for `light`, `dark` or both, written like `#0f6b6f`. Optional: `description`, `author`, `version`, `radius` (0 to 24) and `font` (`system`, `rounded`, `humanist`, `serif`, `mono`). Missing colours fall back to the panel's own. The panel rejects themes with unreadable text. Custom CSS, images and scripts are not supported.

## Lizenz

MIT, siehe [LICENSE](LICENSE). Kopieren und verändern ist ausdrücklich erwünscht.
