gbs-anywhere gives a Mahlkönig Grind-by-Sync (GbS) grinder the espresso
machine it expects. You pull the shot on your own machine, enter its time
and weight on your phone (or let an integration report them), and the
grinder adjusts its grind setting as it would with a connected machine.

> Not affiliated with Mahlkönig or Hemro.

## Pick your grinder

| grinder | how it connects | page |
|---|---|---|
| E64 WS | the grinder polls gbs-anywhere as its "Xenia" | [E64 WS](E64-WS) |
| E65W, E65T, E80W, E80T GbS | gbs-anywhere pairs with the grinder's "Generic WiFi" | [E65 and E80 GbS](E65-and-E80-GbS) |

Tested with the E64 WS and the E65W GbS. The other E65/E80 GbS models offer
the same "Generic WiFi" option and are set up the same way.

## Optional: report shots without typing

Typing the time and weight on your phone is the default and needs no setup.
An integration can report the shot instead:

| integration | reads | page |
|---|---|---|
| La Marzocco cloud | time and weight from a connected La Marzocco's coffee log | [La Marzocco cloud](La-Marzocco-cloud) |
| Half Decent Scale | time from the first drops, and weight, over WiFi | [Half Decent Scale](Half-Decent-Scale) |

Integrations work the same with every grinder. If one has not reported the
shot a minute after it should have ended, or it is not working, the app
shows the fields to enter the shot yourself. Whichever comes first wins,
also when several integrations run at once.

## Install

On any computer on the same network as the grinder (PC, NAS, Raspberry Pi),
with Docker:

```sh
docker run -d --name gbs-anywhere --restart unless-stopped \
  -p 80:80 -v gbs-anywhere:/data ghcr.io/skamba/gbs-anywhere
```

- Give the computer a fixed IP or a DHCP reservation in your router, e.g.
  `192.168.1.20`. The grinder and your phone both need that address.
- Port 80 must be free and allowed in the firewall.
- Keep the `/data` volume: it holds the integrations and settings you set
  up in the app, the shot history and the E65/E80 pairing.
- Open `http://<computer's IP>/` on your phone, e.g. `http://192.168.1.20/`.
  The app shows its version at the bottom of the page.

The full list of flags and the JSON API are in the
[README](https://github.com/Skamba/gbs-anywhere#readme).

## Which version

This wiki follows `main`. Some of what it describes is not in a release yet:

- **`latest`** is the newest release (0.2.1). It supports the E64 WS only.
- **`nightly`** is built each night from `main`. It adds the E65/E80 GbS,
  the redesigned app (Start, Status and History tabs) and the settings in
  the app. Use `ghcr.io/skamba/gbs-anywhere:nightly` for those until the
  next release.

What changed in each version is in
[CHANGELOG.md](https://github.com/Skamba/gbs-anywhere/blob/main/CHANGELOG.md).

## Questions and problems

Each grinder and integration page ends with what to check when something
doesn't work. If that doesn't help, open an
[issue](https://github.com/Skamba/gbs-anywhere/issues) with your grinder
model, the gbs-anywhere version and what the app shows.
