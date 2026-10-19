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

gbs-anywhere connects to the grinder, not the other way round: it needs the
grinder's address, and the grinder needs nothing from the computer.

The address is in the grinder's own WiFi settings, e.g. `192.168.1.30`. Give
the grinder a DHCP reservation in your router so it keeps that address. If
you also set the address on the grinder, use the same one in both places.
Then either:

- in the app, open **Status → Settings → Grinder IP address** and enter it,
  or
- start gbs-anywhere with it: `-e GRINDER_HOST=192.168.1.30` before the image
  name in Docker, or `--grinder 192.168.1.30` from source.

<img src="https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/grinder-address.webp" width="390" alt="Open Status, change Grinder IP address, and enter the E65 or E80 grinder address.">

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
   gbs-anywhere on the grinder and shows a pairing code, on the Start tab
   and in the grinder card under Status.
5. On the grinder, in the same **Machine To Machine** menu, open **Generic
   WiFi → Configuration** and tap **Start Pairing**. If you enabled Generic
   WiFi after starting gbs-anywhere, give it up to a minute to notice.
6. Within a few seconds **gbs-anywhere** shows up under **Available
   devices**, with the same code as the app: tap **Accept Pairing**. If the
   grinder's pairing times out first, tap **Start Pairing** again. The code
   may change; the app always shows the current one.
7. The Generic WiFi entry is now called **gbs-anywhere**, and the app shows
   the grinder as **Ready** under Status. On the grinder, its **Diagnosis**
   shows the activity status as on and group 1 as idle.

The E65W may freeze and restart right after **Accept Pairing**. Leave it and
gbs-anywhere alone for 3 minutes, then see
[The grinder restarts right after you accept](#if-pairing-doesnt-work).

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

Two more settings on the grinder are worth a look:

- **GbS Brew Time Tolerance** (on the E65W under **Settings**: Off, Small,
  Medium or Large): how close to the target time a shot must be for the
  grinder to count it as correct.
- **Disc Distance lower limit**, if your grinder offers it: the finest
  setting the grinder may choose. A limit just below your usual setting
  keeps one odd shot from making the next one choke. Change it when you
  change beans.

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

The [shot-entry animation](App-guide#send-a-shot) shows the same time, weight and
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
the grinder and gbs-anywhere alone. gbs-anywhere sends the grinder nothing
for 3 minutes, because a request while the grinder starts up can make it
lose the new pairing. Meanwhile the app says **No grinder connected**, with
the reason under **Last error**: "if you have just accepted the pairing, it
is restarting, so nothing is sent for 3 min". The same pause follows if the
grinder goes to standby while the pairing code shows. Then open **Generic
WiFi → Configuration** on the grinder:

- **A Pairing ID next to gbs-anywhere, and nothing left to accept:** the
  pairing is made, but gbs-anywhere missed its ID. The app asks for it:
  type it in and tap **Use this pairing ID**. gbs-anywhere checks it with
  the grinder first, and the grinder card then shows **Ready**. The ID is
  also under **Diagnosis**, after the serial number. `GRINDER_PAIRING_ID`
  (`--grinder-pairing-id`) sets it from the command line, unchecked.
- **Start Pairing and no gbs-anywhere entry:** the pairing was lost.
  Switch the grinder off and on, also when it has just restarted by
  itself. If Generic WiFi is off again (**Settings → Connectivity →
  Machine To Machine**), switch it on. Then start pairing and accept once
  more.

Lost every time? Switch the grinder off and on right before you start
pairing. If it is still lost, copy the lines around the accept from the
log (**Log ›** in System status opens it; Copy replaces IP addresses) and
open an issue with them; see [Still stuck](Installation#still-stuck).

**The app asks for a pairing ID.** The grinder has gbs-anywhere paired, but
gbs-anywhere does not know the ID: after the restart above, or when the
data volume was lost. On the grinder, the **Pairing ID** is the first line
of **Generic WiFi → Configuration**, and also under **Diagnosis** after the
serial number. Type it into the app and tap **Use this pairing ID**.

**gbs-anywhere never shows up under Available devices, or pairing times
out.**

- Check that the app shows a pairing code. If it does not, the grinder
  address is missing or wrong: check **Status → Settings → Grinder IP
  address**. The app says when the grinder does not answer at all.
- Check that Generic WiFi is enabled on the grinder.
- The computer and grinder must be on the same network. Guest networks and
  separated VLANs block the connection on port 30001.
- If you enabled Generic WiFi after starting gbs-anywhere, give it up to a
  minute, then tap **Start Pairing** again.
- If the grinder was in standby or switched off while the pairing code
  showed, gbs-anywhere leaves it alone for up to 3 minutes before it shows
  up again.

**The grinder has no "Xenia" option.** That option is the E64 WS's. Use
**Generic WiFi**, as above.

**The grinder's Diagnosis shows the activity status as off, or group 1 as
unknown.** gbs-anywhere is not reaching the grinder. Check that it runs
(the app opens), that the grinder address under Status is right, and the
log for "not reachable".

**Start over.** Tap **Clear Pairing** on the grinder, which also switches
Generic WiFi off, and switch it on again under **Settings → Connectivity →
Machine To Machine**. After about a minute gbs-anywhere asks to pair again
by itself; accept it on the grinder as above.

## If shots don't arrive

**The app says "The grinder does not answer".** The grinder is off, in
standby (for example on a schedule or a smart plug) or gone from the
network. Nothing to do: gbs-anywhere reconnects by itself as soon as it can
reach it. The log says once that the grinder is not reachable, and again
when it is back. If the grinder is on and the app still says so, check the
address under **Status → Settings → Grinder IP address**. If the grinder got
a new IP address, enter it there; the pairing is kept. Give the grinder a
DHCP reservation so it does not happen again.

**The app says "The grinder answers, but the connection is not working
right now", or System status is yellow with "Grinder problem".** The
grinder is reachable but refuses or does not understand the requests. When
System status is yellow, only the last request failed, and shots can still
be made. The last error is shown below the message; **Log ›** next to it
opens the details. gbs-anywhere keeps trying. If it does not clear up
within a few minutes, restart the grinder. If that does not help either,
see [Still stuck](Installation#still-stuck).

**The app says "The grinder no longer knows this gbs-anywhere".** The
pairing was cleared on the grinder, which also switches Generic WiFi off.
Switch it on again and accept the new pairing, as in **Start over** above.

**The grind does not start a shot in the app.** Check that the recipe uses
GbS, that Generic WiFi is the only machine enabled, and that **Grouphead
Selection** is **Grouphead 1** or **All**.

**"Timeout: no shot within …".** The numbers came after the shot window, so
the grinder was told to skip the shot. Raise **Time to pull the shot** under
Status → Settings if you need longer. With an integration, the window also
has to cover the few seconds it needs to report.

## If the grinder doesn't adjust as expected

**The shot was reported, but the grinder did not change its setting.**

- Is **Grouphead Selection** on the grinder **Grouphead 1** or **All**?
- Is GbS on in the recipe (**Enable GbS**)?
- Was the shot close to the target? The grinder may count it as correct
  (**GbS Brew Time Tolerance**) and change little or nothing.
- Shots of 10 s or less and over 80 s are ignored, as are aborted and
  cancelled ones. The History tab shows how each shot ended, and the log
  shows "grinder: sent …" for every shot that reached the grinder.

**The grinder adjusts too much: one shot is too fast, the next one
chokes.** GbS can change the setting noticeably after a single shot, and the
change only shows fully once the coffee left inside the grinder is used up,
often after two or three doses.

- Set the **Disc Distance lower limit** just below your usual setting, so a
  jump can never go far enough to choke the shot.
- Try a **GbS Brew Time Tolerance** (for example **Medium**), so the grinder
  counts shots close to the target as correct.
- Avoid changing the grind setting by hand while GbS learns. If you do,
  purge a little coffee afterwards, so the next shot is ground at the new
  setting.
- Judge a change after one or two shots, not on the first.

## On an ESP32-S3 instead of a computer

[gbs-anywhere-esp32](https://github.com/zpmdd/gbs-anywhere-esp32) is a
separate, experimental firmware that does the same job on an ESP32-S3
board, with shots reported by La Marzocco cloud. You pair the grinder with
gbs-anywhere once, then move the pairing to the board. It is a community
project and not part of this repository; please report its issues there.
