# How to use KrabbzDev-SnapMaker Manager

One Windows app for Snapmaker U1 printers on your home network:

- **Announcer:** Alexa tells you when a print finishes, or fails or is cancelled.
- **Monitor:** a live dashboard showing every printer's progress, model preview, temperatures,
  filament and recent prints, on this PC or any phone or computer on your network.

![The KrabbzDev-SnapMaker Manager dashboard](images/dashboard.png)

> **Alexa announcements use [Sinric Pro](https://sinric.pro/)**, a third-party service and Alexa
> skill (not part of this app), plus a small helper that the app runs for you. You'll need a free
> Sinric Pro account; the installer includes everything else. The dashboard works without any of it.
> Alexa says a short fixed phrase (you choose it), so it can't name the printer. The Windows
> notification still shows the printer, the print and how long it took.

---

## ⚠️ Before you start: two things this app needs

### 1. Give each printer a fixed (static) IP address (an "IP reservation")

> **Best practice: set a static IP for every printer.** It's the single most useful thing you can do to
> keep the dashboard and the announcements working week after week.

The app finds your printers by their local IP address (for example `192.168.1.50`). By default,
your router can hand a printer a different address after a restart, and the app loses track of it
until you update the address in Settings.

To prevent that, set up a **DHCP reservation** (also called a *static IP reservation* or *static
lease*) for each printer in your router or firewall. That locks each printer to the same IP permanently.

1. Find each printer's IP address on its touchscreen (its network or Wi-Fi settings).
2. Sign in to your router or firewall's admin page and look for **DHCP reservation**, **Address
   reservation**, **Static lease** or **LAN → DHCP**. The wording varies by brand.
3. Pick the printer from the list of connected devices (or enter its MAC address) and reserve its
   current IP address. Save.
4. Restart the printer and check it comes back with the same address.

Not sure how? Search for your router's model plus "DHCP reservation".

### 2. Set up Sinric Pro for Alexa

Alexa can't be told to say a custom sentence, so the app uses a trick: it "rings" a virtual doorbell,
and an Alexa routine you set up says a short phrase when that doorbell rings. You need **two
doorbells**, one for finished prints and one for failed or cancelled prints. Sinric Pro's free plan
allows three devices.

**You'll need:** a free account at [sinric.pro](https://sinric.pro), and the Alexa app and an Echo.

**a) Make the two doorbells**

1. Log in to Sinric Pro and open **Devices → Add Device**.
2. Name the first one **Print Finished** and set the type to **Doorbell**. Save.
3. Add a second one named **Print Failed**, also type **Doorbell**.
4. Copy each device's 24-character **ID** from the Devices page.
5. Open **Credentials** and copy your **App Key** and **App Secret**. Treat these like passwords: never
   paste them into a chat, an email or a screenshot.

**b) Link Sinric Pro to Alexa**

1. In the **Alexa app**, go to **More → Skills & Games**, search for **Sinric Pro** and tap **Enable to use**.
2. Sign in with your Sinric Pro login.
3. Say "Alexa, discover devices" and wait about 45 seconds. Both doorbells should now be under
   **Devices → All Devices**. If you created them after linking, say it again.

**c) Put the keys in the app**

A Sinric Pro doorbell only counts as online while something on your side stays connected to it. The app
runs a small helper that does that for you, so there's nothing to start and no file to edit. The installer includes everything the helper needs.

Install the app first (see **Install** below), then:

1. Open **Settings → Alexa** and switch on **Announce on Alexa**.
2. Enter your Sinric **App Key**, **App Secret** and the two **doorbell IDs**, then click **Save**.
   Saving starts the helper.
3. In Sinric Pro, both doorbells should turn from a red dot to green. If they stay red, check the App Key
   and App Secret.

**d) Build the two Alexa routines** (with the app running, so the doorbells show as online)

1. In the **Alexa app**, go to **More → Routines → +**.
2. Under **When**, choose **Smart Home**, pick the doorbell (for example **Print Finished**) and
   choose the doorbell press as the trigger.
3. Under **Action**, choose **Alexa Says → Announcement**, type your phrase and choose your Echo.
   For example: "A print has finished." and "A print failed or was cancelled."
4. Save. Repeat for the other doorbell.

**Turn off Alexa's own doorbell announcement.** Alexa adds its own line when a doorbell rings, such as
"Someone is at Print Finished", right after your phrase. To hear only your phrase, do this for **each**
doorbell:

1. In the Alexa app, go to **Devices → All Devices** and open the doorbell (for example **Print Finished**).
2. Tap the **gear icon** for its settings.
3. Turn off the doorbell announcement setting. It's usually called **Doorbell Press Announcements** or
   **Notifications**; the name varies a little between Alexa app versions.

Your routine still runs, so you still hear your phrase. If you still hear a chime, look for a separate
chime or sound option on the same screen.

The app has to be running for alerts to work (it starts with Windows). Finished prints ring **Print
Finished**; failed and cancelled prints ring **Print Failed**; pauses don't send an alert.

---

## Install

1. Download **U1-Announcer1-Installer.exe** from the
   [latest release](https://github.com/krabbzdev/KrabbzDev-SnapMaker-U1-Announcer/releases/latest) and run it. (Ignore the other `.exe`, `SnapMaker-Announcer-and-Monitor.exe`: the app uses it to update itself.)
   If Windows shows "Windows protected your PC", click **More info → Run anyway**.
2. Click through the installer. It needs no administrator rights and installs the app for your Windows
   account, then starts it. Two checkboxes, both ticked by default, put an **icon on the desktop** and
   **start the app whenever Windows starts**.
3. Look for the app's icon near the clock (the tray). Click it, or the desktop icon, to open the dashboard.
4. When Windows Firewall asks about network access, click **Allow**, so phones and other PCs can
   open the dashboard.

The app installs to `%LOCALAPPDATA%\Programs\U1-Announcer`. Your settings are kept separately in
`%APPDATA%\U1-Announcer`, so updating, reinstalling or uninstalling never erases them.

**Updating:** the app checks for a new version shortly after it starts and then once a day, and installs it
by itself, keeping your settings. You can also right-click the tray icon → **Check for updates**.

**Upgrading from the old download (the loose `.exe`)?** Run **U1-Announcer1-Installer.exe**. The first time the new
version runs it **copies** your `settings.json` from `C:\Apps\U1-Alerts` (or, from older still,
`C:\Users\Public\Apps\KrabbzDev-U1-Monitor1`) into the new settings folder and leaves the old file as a
backup. Once everything works you can delete the old `C:\Apps\U1-Alerts` folder.

**Uninstalling:** Windows **Settings → Apps → U1 Announcer**. Your settings folder is left behind on purpose;
delete `%APPDATA%\U1-Announcer` too for a clean slate.

## Set up the app

The **Settings** window opens the first time you run the app. You can open it again any time from
the tray icon (right-click → **Settings**) or from the dashboard (the blue **Settings** button).

1. **Alexa:** switch on **Announce on Alexa**, enter your Sinric **App Key**, **App Secret** and the two
   **doorbell IDs**, and click **Save**. Then click **Send test**. Your Echo should say the
   "finished" phrase. (Leave **Alert helper address** as it is unless something else on the PC already uses
   that port.)
2. **Printers:** add each printer's name (what Alexa will call it) and its IP address, then click
   **Check printers**. Each one should show its status.
3. **Alerts:** choose which events alert you. Alexa says the fixed phrase from its routine. The
   wording here is the Windows notification, and you can use `{printer}`, `{name}` (the print),
   `{time}` (how long it ran) and `{filament}` (about how much it used).
4. Click **Save**.

**Start with Windows** is on by default, so the app runs whenever the PC starts. Keep that PC
awake and signed in, and run the app on **one PC only**, or every announcement plays twice.

## Everyday use

- **Dashboard:** double-click the tray icon or choose **Open dashboard** to open it in your web browser. It
  uses this PC's network (IP) address when that answers, and `localhost` otherwise. It stays closed when the app
  starts unless you switch on **Settings → Dashboard → Open the dashboard when the app starts**. To view it on a
  phone, use the address shown in **Settings → Dashboard**.
- **App window:** right-click the tray icon → **Open** for the **Overview**: each printer's state, progress,
  time and filament, plus the dashboard and Alexa status. **Settings** is the button at the bottom of its sidebar.

  ![The Overview](images/app-overview.png)
- **Tray icon colour:** blue = printing, green = idle, red = error, grey = printer offline.
  Hover over it for each printer's status.
- **Reports:** the **Reports** button shows how much you printed in the past 7 days, the past 30 days, or **all time** (everything the printers still have on record): prints, printing time and estimated filament, per printer and as a chart. Switch period with the buttons at the top of the report.
- **Recordings:** the **Recordings** button lists the timelapse videos saved on your printers, grouped by printer, and plays them in the page. They stream straight from the printer, so nothing is copied to the PC, and you can skip around or download them. The printers don't offer a live camera feed.
- **Chamber light:** the **lightbulb** on each printer's card (amber when the light is on, an outline when it's off) switches the chamber LED. Anyone who can open the dashboard can use it. Turning the light off during a print leaves timelapse frames dark. To remove the button, set `"AllowLightControl": false` in `settings.json`.
- **Print controls:** on a printer's card, **Pause** and **Resume** appear while a print is running or paused. **Cancel** sits next to them, asks you to confirm first, and is **off by default** because a cancelled print can't be resumed.
- **Filament and firmware:** each toolhead tile shows the loaded filament type (hover for vendor and sub-type), and the firmware version is at the bottom of each printer's card. The printers don't report how much filament is left on a spool.
- **Estimated cost:** the green box under each print works out what its filament costs from the weight in the sliced file, against a 1000 g roll. Set your cost per roll in **Settings → Dashboard → Estimated cost** (it starts at $20), and the box's name shows it. It also shows the cost so far.
- **Filament used:** next to the cost, a spool that empties as the print goes, the grams used out of the file's total, a percentage bar, the length, and how much is left. A file sliced without a weight shows meters only.
- **Edit roll:** click a toolhead tile to tell the printer what filament is on it: type, brand, variant and colour. It is saved on the printer, the same as editing the roll on its screen, and the printer resets that toolhead's flow calibration value. It isn't offered while a print is running or paused, on an empty toolhead, or for a roll the printer identified itself. Names can use letters, numbers and + . _ - only (no spaces).
- **Your printers:** **Settings → Printers** lists each printer's name, IP address and MAC address. Click the pencil
  (or the name) to rename one. The app remembers each printer by its MAC address and also keeps its name on the
  printer itself, so **Scan network** on any PC recognises a printer you already have. A scan never adds a printer
  twice, and it removes copies of a printer that is listed more than once.
- **Printer cards:** the top of each card is split: the model on the left, filling in as it prints, and the printer's
  camera on the right (the camera takes the whole width when the file has no picture). Below are the file, layer and one
  percentage. Elapsed time, time left and the finish time sit in the card's header. Chamber temperature, speed,
  flow and Z height are shown on one line to read; they aren't changed from the dashboard any more.
- **Exclude objects:** while printing, **Objects** on the card shows the plate and a list of the objects on it. Pick
  one to stop printing just that object (for example one that came loose). It asks first and can't be undone.
- **Options:** the **Options** button on a card opens the printer's print options (bed levelling, flow calibration,
  timelapse, automatic refill, tangle detection, light off at the end), **bed preheat** (up to 100 °C, only while
  idle) and the **colour to toolhead** map. The printer refuses some of these during a print, and the page says so.
- **Files:** the **Files** button lists the sliced files on each printer; you can search and sort it. **Print** and
  **Delete** appear only after you switch them on in **Settings → Dashboard → Printer controls** (both are off to
  begin with). Each asks first.
- **Maintenance:** the **Maintenance** button lists upkeep jobs per printer, counted in printing hours, plus the
  warranty end date when you enter the purchase date. Tick a job when you've done it. You get a Windows
  notification (and a phone alert, if set up) when a job comes due.
- **Phone alerts:** **Settings → Alerts → Phone alerts** sends alerts to ntfy, Telegram, Discord or a web address
  when a print starts, pauses, finishes or fails, and at the progress points you list (for example 50). It is off
  until you switch it on. Tokens and web addresses are stored encrypted on this PC. **Send a test** checks it.
- **Electricity and Full Spectrum:** the cost box adds electricity when you enter a price per kWh in
  **Settings → Dashboard**, shows grams per toolhead, and a print sliced for Full Spectrum gets a badge.
- **Alexa on/off:** **Settings → Alexa → Announce on Alexa** switches spoken alerts off and
  on without losing your settings.
- **Updates** install themselves (checked once a day). If you turned automatic updates off, or an update fails, the app
  tells you when it's out of date: a notification, **Update now** in the tray menu and a note in
  the dashboard's lower right. The **Check for updates** button in the dashboard looks for a newer
  version from any device; installing is only offered on the PC running the app. After an update,
  click the notification to see what's new.
- **Settings** (the blue button, dashboard top right) opens the Settings window on the PC running the app.

## Settings reference

Open **Settings** from the tray icon (right-click → **Settings**) or the dashboard's blue **Settings** button
button. It has five tabs. Nothing changes until you click **Save**, which applies your changes at once and returns to Overview. If you leave Settings or close the window with unsaved changes, it asks **Save now?** first. **Cancel** throws your edits away.

### Printers tab

![The Printers tab](images/settings-printers.png)

| Setting | What it does |
|---|---|
| **Name** | What the app, the notifications and the tray tooltip call the printer. |
| **IP address** | The printer's address on your network. **Best to set a static IP for every printer** (a DHCP reservation in your router, see the top of this guide) so this address never changes. |
| **Add printer / Remove selected** | Add printer puts the cursor in the empty bottom row. Remove selected deletes the row you last clicked. |
| **Check printers** | Tries every printer in the list and shows each one's status, so you can spot a wrong address right away. |
| **Scan network** | Looks for printers on your network and lists the ones that answer. Add them from the list, or use it when a printer shows Offline because its IP address changed: the app remembers each printer's MAC address and offers to move it to its new address. Afterwards it asks **Save now?**. The app also runs this by itself: when a printer it knows goes offline, it looks for it once and then every 4 hours, and updates the address if the printer turns up somewhere else. If it isn't found (it's probably switched off) nothing is shown. |
| **Check every (seconds)** | How often the app asks each printer for its status (10 to 600, default 30). Lower is more up to date but busier. |

### Alerts tab

| Setting | What it does |
|---|---|
| **Finishes / Fails / Is cancelled** | Which outcomes alert you. Switching one off stops both the Alexa doorbell and the Windows notification for it. |
| **Show a Windows notification** | Pops up a Windows notification for each alert, as well as Alexa. |
| **Wording** | The text of the Windows notification for each outcome. It does not change what Alexa says (that's set in its routine). You can use `{printer}`, `{name}` (the print's file name), `{time}` (how long it ran) and `{filament}` (about how much it used). |

### Alexa tab

![The Alexa tab](images/settings-alexa.png)

| Setting | What it does |
|---|---|
| **Announce on Alexa** | Master switch for spoken alerts. Off keeps all your keys and IDs but stops Alexa, and also stops the alert helper from running. Windows notifications are separate. |
| **Send test** | Rings the Finished doorbell using your saved settings. If it fails, switch on **Announce on Alexa** and click **Save** first. |
| **App Key** and **App Secret** | Your Sinric Pro login for the app (Sinric Pro → **Credentials**). Treat them like passwords. **Show the key and secret** reveals what you typed. The secret is stored encrypted, for your Windows account on this PC only. |
| **Finished doorbell ID** | The 24-character ID of the doorbell rung when a print finishes (Sinric Pro → **Devices**). |
| **Failed doorbell ID** | The doorbell rung when a print fails or is cancelled. Pauses never ring a doorbell. |
| **Alert helper address** | Where the app's small background helper listens, normally `http://127.0.0.1:8801`. Change it only if another program on the PC already uses that port. |

### Dashboard tab

![The Dashboard tab](images/settings-dashboard.png)

| Setting | What it does |
|---|---|
| **Addresses** | The links open the dashboard. Use the IP address one on phones and other computers. |
| **Open the dashboard when the app starts** | Off by default. On opens the dashboard in your browser each time the app launches. |
| **Pause and resume** | The **Pause** and **Resume** buttons. |
| **Cancel print** | Off by default. Asks you to confirm first, and a cancelled print can't be resumed. |
| **Chamber light** | The lightbulb button that switches the chamber LED. |
| **Exclude objects** | The **Objects** button that stops printing one object on the plate. |
| **Print options** | The switches in the **Options** popup and the colour to toolhead map. |
| **Bed preheat** | Heating the bed from the **Options** popup while the printer is idle. |
| **Start prints** | Off by default. The **Print** button in **Files**. |
| **Delete files** | Off by default. The **Delete** button in **Files**. |
| **Show the printer camera** | The live picture on each card. |
| **Electricity price / Printer watts** | Adds electricity to the estimated cost. Leave the price at 0 to leave it out. |
| **Edit filament rolls** | Click a toolhead on the dashboard to set its roll's type, brand and colour. Not while printing. |
| **Cost per roll ($)** | The price of a 1000 g roll (default $20). The dashboard multiplies it by the weight in the sliced file to show what each print's filament cost. |

**Printer controls** are the buttons on the dashboard that change a printer. Anyone who can open the
dashboard can use them, so switch off what you don't want. A switched-off control disappears from the
dashboard and the app refuses it.

### General tab

| Setting | What it does |
|---|---|
| **Start with Windows** | Starts the app when you sign in to Windows. On by default. |
| **Install updates automatically** | Checks once a day and installs new versions by itself, keeping your settings. Off means the app only tells you an update is available. |
| **Back up settings… / Restore settings…** | Saves everything to a file, or loads it back (see below). The backup contains your Sinric App Secret. |
| **Setup checklist** | Re-opens the first-run checklist. |
| **Open log** | Opens the log file in Notepad. It's the first place to look when something doesn't work. |
| **How to use / What's new / Send feedback** | Links to this guide, the release notes and the feedback form. |

## Back up your settings

**Settings → General → Back up settings…** saves your Sinric keys, printers and messages to a
file. Use **Restore settings…** to load it on a new PC or after a reinstall. The backup contains your
Sinric App Secret, so keep it somewhere private.

## Troubleshooting

| Problem | Try this |
|---|---|
| An Echo doesn't speak | Check that **Announce on Alexa** is ticked, that both doorbells are green in Sinric Pro, that each doorbell has its Alexa routine (see step 2 above) with the right Echo chosen, and that Do Not Disturb is off and the volume is up. |
| The app says "Getting Node.js for Alexa alerts", Node.js wasn't found, or it couldn't reach the alert helper | The installer includes Node.js. If a copy doesn't have it, the app downloads the official Node.js from nodejs.org by itself (about 30 MB, checked against nodejs.org's published checksum) and then starts the alert helper. That happens once and needs an internet connection. If the download fails, the message says why; run **U1-Announcer1-Installer.exe** once to fix it. If there's no Node.js message at all, **Announce on Alexa** is probably off or the keys and IDs are blank. Tick it, fill them in and click **Save**: saving starts the helper. The log (**Settings → App → Open log**) has lines starting "Alert helper:" that say what went wrong. |
| The doorbells stay red in Sinric Pro | The helper isn't running or can't sign in. Check the App Key, App Secret and doorbell IDs in **Settings → Alexa**, click **Save**, and look at the "Alert helper:" lines in the log. |
| A printer shows **Offline** | Its IP address probably changed. Open **Settings → Printers**, click **Scan network**, accept the new address and answer **Save now?** with Yes. The app also looks for a moved printer by itself when it goes offline and every 4 hours after. Then set up an IP reservation so it doesn't happen again. |
| Dashboard won't load on a phone | Use the IP address from **Settings → Dashboard**, and make sure the PC allowed the app through Windows Firewall. |
| Microsoft Defender blocks the download | Defender sometimes flags new, unsigned apps by mistake. Report it at [microsoft.com/wdsi/filesubmission](https://www.microsoft.com/wdsi/filesubmission) as "Incorrectly detected". On a work PC, check with your IT team first. |
| Something else | Right-click the tray icon → **Settings** → **General** → **Open log** to see what the app saw, or **Send feedback** to report it. |
