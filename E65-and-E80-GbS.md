The E65W, E65T, E80W and E80T GbS grinders are set up the same way. They
don't poll a machine: with their **Generic WiFi** option, a machine pairs
with the grinder and answers its request after every Grind-by-Sync grind.
gbs-anywhere does that once it knows the grinder's address. It talks to the
grinder on port 30001 over HTTPS.

Tested with the E65W GbS; the other models offer the same option.

> **Needs the `nightly` image** (`ghcr.io/skamba/gbs-anywhere:nightly`)
> until the next release. Release 0.2.1 and earlier support the E64 WS only.

Install it first: see [Installation](Installation).

## Give gbs-anywhere the grinder's address

The address is in the grinder's own WiFi settings, e.g. `192.168.1.30`. Give
the grinder a DHCP reservation in your router so it keeps that address.
Then either:

- in the app, open **Status → Settings → Grinder IP address** and enter it,
  or
- start gbs-anywhere with it: `-e GRINDER_HOST=192.168.1.30` before the image
  name in Docker, or `--grinder 192.168.1.30` from source.

<img src="https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/grinder-address.gif" width="390" alt="Open Status, change Grinder IP address, and enter the E65 or E80 grinder address.">

[View a still image](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/grinder-address.png).

The example `192.168.1.30` must be replaced with your grinder's address.
The recording stops before **Save**. On your own setup, tap **Save**, then
follow the pairing steps below. E64 WS owners leave this field empty.

An address set in the app is saved and wins over `GRINDER_HOST` from then
on. A new address takes effect at once and keeps the pairing. Removing it
stops gbs-anywhere from talking to the grinder.

## Pair the grinder

1. Put the grinder on the same network as the computer running
   gbs-anywhere.
2. On the grinder, open **Settings → Connectivity → Machine To Machine** and
   enable **Generic WiFi**. Leave the other machines off.
3. Set **Grouphead Selection** to **Grouphead 1** (or **All**). Grind-by-Sync
   only learns from shots of the selected group, and gbs-anywhere is a
   one-group machine.
4. Enter the grinder's address (see above). The app now says to accept
   gbs-anywhere on the grinder and shows a pairing code.
5. On the grinder, in the same **Machine To Machine** menu, open **Generic
   WiFi → Configuration** and tap **Start Pairing**. If you enabled Generic
   WiFi after starting gbs-anywhere, give it up to a minute to notice.
6. Within a few seconds **gbs-anywhere** shows up under **Available
   devices**, with the same code as the app. Select it and tap **Accept
   Pairing**. If the grinder's pairing times out first, tap **Start
   Pairing** again. The code may change; the app always shows the current
   one.
7. The Generic WiFi entry is now called **gbs-anywhere**, and the app shows
   the grinder as **Ready** under Status.

![Pairing checklist: enable Generic WiFi and select Grouphead 1, save the grinder address in the app, start pairing on the grinder, match the code, accept pairing, and check Ready in the app.](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/e65-pairing.svg)

*Pairing checklist; the code shown by your own app is the one to match on
your grinder. This is a diagram, not a recording of the grinder display.*

The pairing is saved next to the settings file (`grinder-pairing.json` in
`/data`), so a restart needs no new pairing, and neither does a new address
for the grinder.

## Make a recipe use Grind-by-Sync

Turn on **Enable GbS** in the recipe and set **Brew Time** (target time),
**Brew Weight** (target weight in the cup) and **GbS start DD** (the grind
setting to start from).

## Pull a shot

There is no knob press: the Grind-by-Sync grind itself tells gbs-anywhere a
shot is coming.

1. Open `http://<computer's IP>/` on your phone.
2. Grind with a GbS recipe. The app notices the grind by itself and starts
   its timer.
3. Pull the shot. Time it from pump start (always use the same timer),
   weigh the cup, and enter both in the app. Tap **Send**. Or let an
   [integration](App-guide#add-an-optional-integration) report it.
4. The grinder adjusts its grind setting for the next shot.

The [shot-entry GIF](App-guide#send-a-shot) shows the same time, weight and
**Send** controls. It uses an E64 WS: skip its knob-press step on the
E65/E80 GbS. Your app timer starts after the grind instead.

Things to know:

- **The shot window.** The grinder waits for the shot for up to 3 minutes
  after the grind, unless changed under **Status → Settings → Time to pull
  the shot** (or with `--brew-timeout-s`). After that gbs-anywhere tells the
  grinder the shot was cancelled.
- **Grinding again first** cancels the shot the grinder was waiting for: the
  newer grind is the next shot.
- **Shots of 10 s or less, or over 80 s, are ignored** by the grinder, as is
  an aborted shot. Leaving the weight empty sends the recipe weight.
- **A short WiFi drop loses no shot.** A shot that cannot reach the grinder
  right away is retried for two minutes.
- The **History** tab keeps the last 200 shots, with time, weight, target and
  how each one ended.

## If pairing doesn't work

**The grinder restarts right after you accept.** The E65W with firmware
V01.36 does: the screen freezes and the light pulses red, then white. Leave
gbs-anywhere running. It sends the grinder nothing for 3 minutes, because a
request while the grinder starts up can make it lose the new pairing; the
app shows that the grinder does not answer, and why. The same pause follows
if the grinder goes to standby while the pairing code shows. Then open
**Generic WiFi → Configuration** on the grinder:

- **A Pairing ID next to gbs-anywhere:** the pairing is made, but
  gbs-anywhere missed its ID. Type it into the app and tap **Use this
  pairing ID**; gbs-anywhere checks it with the grinder first. The ID is
  also under **Diagnosis**, after the serial number. `GRINDER_PAIRING_ID`
  (`--grinder-pairing-id`) sets it from the command line, unchecked.
- **Start Pairing and no gbs-anywhere entry:** the pairing was lost. Switch
  Generic WiFi on again if needed, then pair once more.

**Start over.** Tap **Clear Pairing** on the grinder, which also switches
Generic WiFi off, and switch it on again. After about a minute gbs-anywhere
asks to pair again by itself.

**gbs-anywhere never shows up under Available devices.** Check the address
under Status → Grinder in the app, and that Generic WiFi is enabled on the
grinder. The app says when the grinder does not answer at all.

## If shots don't arrive

**The app says "The grinder does not answer".** The grinder is off, in
standby or gone from the network. gbs-anywhere reconnects by itself as soon
as it can reach it. If the grinder got a new IP address, enter it under
Status → Settings.

**The app says "The grinder no longer knows this gbs-anywhere".** The
pairing was cleared on the grinder. Pair again as above.

**The grind does not start a shot in the app.** Check that the recipe uses
GbS, that Generic WiFi is the only machine enabled, and that **Grouphead
Selection** is **Grouphead 1** or **All**.

**"Timeout: no shot within …".** The numbers came after the shot window.
Raise **Time to pull the shot** under Status → Settings if you need longer.

## On an ESP32-S3 instead of a computer

[gbs-anywhere-esp32](https://github.com/zpmdd/gbs-anywhere-esp32) is a
separate, experimental firmware that does the same job on an ESP32-S3
board, with shots reported by La Marzocco cloud. You pair the grinder with
gbs-anywhere once, then move the pairing to the board. It is a community
project and not part of this repository; please report its issues there.
