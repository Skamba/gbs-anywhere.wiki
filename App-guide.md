The Start, Status and History tabs put everyday controls on your phone.
Open `http://<computer's IP>/` on the same network as gbs-anywhere, for
example `http://192.168.1.20/`.

These recordings follow `main` (the redesigned app in `nightly` until the
next release; see [Which version](Installation#which-version)). They show
the real app at **390 × 844 px**, with captions below the app and a green tap
indicator. Grinder traffic and shot readings are simulated. No real
account or device details are used. Each GIF loops and has a still image
link; the written steps contain the same instructions.

Set up your [E64 WS](E64-WS) or [E65/E80 GbS](E65-and-E80-GbS) first.
Typing a shot by hand needs no integration.

## Send a shot

1. Grind with a GbS recipe. On an E64 WS, press the grinder's rotary knob
   and start the shot on the machine right away. An E65/E80 GbS starts
   waiting after the grind, with no knob press.
2. Time from pump start, weigh the coffee in the cup, and enter your
   measured **Shot time** and **Weight** on Start.
3. Tap **Send**. Wait for step 3 to finish, then open it to review the
   result. The grinder adjusts for the next shot.

<img src="https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/enter-shot.gif" width="390" alt="Enter a measured shot time and cup weight, tap Send, wait, and open step 3 to review the result.">

[View a still image](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/enter-shot.png).

The recording shows an E64 WS and uses **28 s / 36 g** as an example.
The large app timer is time since the knob press or grind; enter the
shot time you actually measured. Leaving Weight empty uses the recipe
weight. The grinder ignores shots of 10 s or less and over 80 s.

## Abort a shot

1. While the app waits for a shot, tap **Abort shot**.
2. In the confirmation, tap **Abort shot** again.
3. The grinder skips this shot and keeps its grind setting. Grind again
   when you are ready for the next one.

<img src="https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/abort-shot.gif" width="390" alt="Tap Abort shot, confirm the action, and see the shot marked aborted.">

[View a still image](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/abort-shot.png).

## Review shot history

1. Open **History** to see recent shots, newest first, with time, weight
   and outcome. Recipe targets appear when available.
2. Tap an outcome chip to hide that kind of shot; tap it again to show it.
   Filtering does not delete shots.

<img src="https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/history.gif" width="390" alt="Open History and toggle the Aborted filter to hide and show aborted shots.">

[View a still image](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/history.png).

The last 200 shots are kept. With a settings file (the Docker image has
one in `/data`), history is kept across restarts.

## Change the shot window

1. Open **Status → Settings → Time to pull the shot**.
2. Use **− / +** to change it by 15 seconds, or tap the value and type a
   time such as **4:00**. Press Enter or leave the field to save.
3. The new window takes effect immediately, including for an open shot.

<img src="https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/shot-window.gif" width="390" alt="Open Status, increase the shot window by 15 seconds, type 4:00, and press Enter to save.">

[View a still image](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/shot-window.png).

The default is 3 minutes; the app offers 0:30 to 10:00. It is the time
allowed after the knob press (E64 WS) or grind (E65/E80) for the shot to
be reported. A timeout tells the grinder to skip it. With a settings file,
changes survive a restart and take precedence over the startup flag.

## Change appearance

Under **Status → Settings → Appearance**, choose **System**, **Light** or
**Dark**. System follows your device. This choice stays on this device;
it does not change the appearance on someone else's phone.

<img src="https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/appearance.gif" width="390" alt="Switch from System to Dark, then Light, and back to System in Appearance.">

[View a still image](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/appearance.png).

[See the dark appearance](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/appearance-dark.png).

## Set the grinder address

For an **E65/E80 GbS**, open **Status → Settings → Grinder IP address →
Change**, enter its address and tap **Save**. Then accept pairing on the
grinder. Follow the [address walkthrough and pairing checklist](E65-and-E80-GbS#give-gbs-anywhere-the-grinders-address).

For an **E64 WS**, leave this field empty. Enter the computer's address
in the grinder's Xenia configuration instead.

## Add an optional integration

Under **Status → Machine integrations**, tap the green **+** and choose:

- [La Marzocco cloud](La-Marzocco-cloud#open-and-fill-in-the-setup-form) for a connected machine's coffee log.
- [Half Decent Scale](Half-Decent-Scale#add-the-scale-on-your-phone) for time from first drops and weight over WiFi.

Each page has a setup GIF. Those recordings stop before **Add** and use
example details. On your setup, add your own details and wait for the
integration card to say **Ready**. If an integration is not working, or has
not reported the shot a minute after it should have ended, the app shows
the fields to enter it yourself. Whichever report arrives first wins, also
when several integrations run at once.

To update an integration added in the app, open its card's ⋮ menu →
**Edit**, change the fields and tap **Save**. Leaving Password empty keeps
the saved password. **Delete** removes the integration and its saved
settings. An integration from startup flags may first offer to move its
settings into the app; read that confirmation before continuing.

## Open the log

1. Open **Status**, scroll to **Log**, and tap its heading.
2. Use **Warnings only** to narrow the list; tap it again to show all
   activity. **Follow** keeps new lines in view.
3. Use **Copy the last 60 minutes** or **Download the complete log** when
   you need a copy. Review it for device addresses and other personal
   details before posting it in a public issue.

<img src="https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/view-log.gif" width="390" alt="Open Log on Status, review recent activity, toggle Warnings only, and restore all lines in dark mode.">

[View a still image](https://raw.githubusercontent.com/wiki/Skamba/gbs-anywhere/images/view-log.png).

The log holds the last 1,000 lines at INFO level and above. This recording
contains only local demo activity.
