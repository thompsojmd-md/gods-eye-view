# Tutorial: ride a live flight in the cockpit and listen to its radio

**Who this is for:** hobbyists who are new to flight tracking. You need to be
able to install a desktop app or paste a few commands into a terminal. You do
not need to write any code.

**What you will have at the end:**

1. A 3D cockpit view of a real aircraft, with live speed, altitude, heading
   and route instruments, in God's Eye View (GEV).
2. The air traffic control (ATC) radio for that same flight, playing beside
   it. You will either use a free internet stream (no hardware) or receive
   the radio yourself with a USB SDR dongle.

| Part                    | Tools and data sources                                                    | Cost            |
| ----------------------- | ------------------------------------------------------------------------- | --------------- |
| Cockpit view            | GEV, OpenSky Network (adsb.lol as fallback), adsbdb for aircraft and route | Free, no keys   |
| Radio, option A         | [LiveATC.net](https://www.liveatc.net) streams in a second browser tab     | Free            |
| Radio, option B         | RTL-SDR dongle, [SDR++](https://www.sdrpp.org), an airband antenna         | About $30–$60   |

> **Check the law first.** In the US, Canada, Australia and most of the EU,
> anyone may listen to aviation radio. In some countries, including the UK,
> listening to ATC without a licence is not permitted. Everywhere,
> recording or rebroadcasting what you hear may be restricted. Check your
> local rules before you start Part 2.

---

## Part 1 — The cockpit view

### Step 1. Install and start GEV

Pick one of the two routes from the [README](../README.md#-quick-start).

**No terminal:** install [Pinokio](https://desktop.pinokio.co/) 8.2 or
later, open God's Eye View in it, click **Install**, then **Start**.

**Terminal:** install Node.js 24 (24.14.0 or later), then run:

```bash
git clone https://github.com/bilawalsidhu/gods-eye-view.git
```

```bash
cd gods-eye-view
```

```bash
npm ci
```

```bash
npm run doctor
```

```bash
npm run dev
```

Open `http://localhost:4173` in Chrome or Edge.

You need no API keys. The default map is Esri satellite imagery over real
terrain. For photorealistic 3D buildings, add a Cesium ion token or a Google
Maps key later in the **POWER UP** panel. This is optional.

### Step 2. Turn on live flights

On the first-run panel, choose **Live Contacts**. If you closed that panel,
open **Layers** and turn on **Flights**.

Thousands of aircraft appear. Their positions come from the
[OpenSky Network](https://opensky-network.org). If OpenSky is unavailable,
GEV uses [adsb.lol](https://adsb.lol) for the area around your camera. The
**Flights** row in **Layers** shows which source is in use.

> **Tip:** pick a flight near a big airport for your first try. You will
> hear far more radio traffic near an airport than at cruise altitude.
> Search for an airport such as `KJFK` or `EGLL`, zoom in, and choose an
> aircraft that is climbing out or lining up to land.

### Step 3. Track one aircraft

Click an aircraft. The camera locks onto it, a trail draws behind it, and a
telemetry card opens. Write down two things from the card:

- the **callsign**, such as `UAL123` (you need it in Part 2);
- the **origin and destination airports**, when GEV can find them.

### Step 4. Enter the cockpit

Click **COCKPIT** on the card, or press `C`. The camera moves into the
aircraft and holds the real terrain beneath it.

### Step 5. Read the instruments

| Instrument                 | What it shows                                                             |
| -------------------------- | ------------------------------------------------------------------------- |
| Callsign                   | Callsign, or registration or ICAO hex code when no callsign is broadcast   |
| Speed tape (left)          | Ground speed in knots                                                     |
| Altitude tape (right)      | Altitude in feet                                                          |
| Compass tape (top)         | Heading in degrees and compass points                                     |
| Route                      | Origin and destination, with an arrow for the estimated direction         |
| Position and clock         | Latitude, longitude and current time                                      |
| Feed status                | `LIVE TRACK`, `STALE FEED` (no recent update) or `SURFACE FALLBACK`       |
| Emergency line             | Shown only for squawk 7500, 7600 or 7700, or an ADS-B emergency status     |

Other cockpit controls:

- Press `1`–`6` to change the view: Normal, CRT, NVG (night vision), FLIR
  (thermal), Anime or Noir.
- Turn on **WX** to draw clouds based on the real current weather at the
  aircraft (from Open-Meteo).
- Open **Contacts** to list aircraft within 250 km and jump into another
  cockpit.
- Press `Esc` to leave the cockpit.

**Check:** the speed and altitude values change every few seconds, and the
feed status reads `LIVE TRACK`. Your cockpit view is working.

> **Know the delay:** the public Flights layer shows each aircraft about 30
> seconds in the past, so that it can move smoothly between position
> updates. Remember this in Part 2.

---

## Part 2 — Listening to the pilot radio

Pilots and controllers talk on AM voice radio between 118 and 137 MHz,
called the **airband**. GEV's built-in **Radio** layer plays internet
broadcast stations, and its USB SDR card only tunes FM broadcast radio
(88–108 MHz) and 1090 MHz ADS-B. Neither one plays ATC. So you will run the
radio next to GEV, in a second window.

Choose one option:

- **Option A, LiveATC:** no hardware and works anywhere a volunteer runs a
  feed. The audio is delayed by a few seconds to about 30 seconds.
- **Option B, your own SDR:** live audio with no delay, but only for aircraft
  within radio range of you (about 50–150 km when the aircraft is high up).

### Step 6. Work out which controller the flight is talking to

An aircraft talks to one controller at a time. The cockpit altitude tells you
which one:

| What the cockpit shows                        | Controller to listen to                       |
| --------------------------------------------- | --------------------------------------------- |
| On the ground, slow speed                     | **Ground** (or Clearance Delivery)            |
| On the runway, or below about 3,000 ft near it | **Tower**                                     |
| Climbing or descending, within ~60 km of airport | **Departure** or **Approach**              |
| Cruising at high altitude                     | **Center** (US) or **Area Control** (elsewhere) |

Use the origin airport while the aircraft is leaving and the destination
airport while it is arriving.

### Step 7. Learn how the callsign sounds

Controllers do not read out `UAL123`. They use the airline's radio name and
say the digits one at a time.

| Shown in the cockpit | Spoken on the radio        |
| -------------------- | -------------------------- |
| `UAL123`             | "United one two three"     |
| `AAL45`              | "American four five"       |
| `BAW217`             | "Speedbird two one seven"  |
| `DLH400`             | "Lufthansa four zero zero" |
| `N123AB` (private)   | "November one two three alpha bravo" |

To find the radio name for any airline code, search for the three-letter code
followed by "ICAO telephony", or see Wikipedia's *List of airline codes*.

---

### Option A — LiveATC streams (no hardware)

#### Step A1. Find a feed

1. Go to [liveatc.net](https://www.liveatc.net).
2. Type the airport's four-letter ICAO code (for example `KJFK`) into the
   search box.
3. Choose the feed that matches Step 6, such as "KJFK Tower". Many feeds
   combine several frequencies into one stream. For a cruising aircraft,
   search the Center or Area Control name (for example "New York Center").

#### Step A2. Play it beside the cockpit

1. Open the feed in a new browser window, using the website player or the
   `.pls` link in a media player such as VLC.
2. Place that window next to GEV, or keep it in the background with the
   sound on.
3. Listen for the callsign from Step 7. When the flight reaches a new phase
   (for example, Tower hands it to Departure), switch feeds.

**Check:** you hear the controller say your flight's callsign, and the
instruction matches what you see. For example, "climb and maintain one zero
thousand" should be followed by the altitude tape climbing towards 10,000
ft.

**Matching the timing:** GEV is about 30 seconds behind, and LiveATC is also
delayed. Usually the two are close, but a radio call can come before or after
the aircraft responds on screen.

**Missed it?** LiveATC keeps 30-minute recordings of each feed for about 30
days, labelled in UTC time. Use the archive page for the feed. Use these
recordings for personal listening only. LiveATC's terms do not allow you to
rebroadcast them.

---

### Option B — Your own SDR receiver

#### Step B1. Get the hardware

- **An RTL-SDR dongle.** The RTL-SDR Blog V3 or V4 works well.
- **An airband antenna.** The small antennas sold with dongles work poorly
  at 120 MHz. Use either:
  - a dipole with each arm about 60 cm long (a quarter wavelength at
    127 MHz), or
  - an airband antenna you buy ready-made.
  Put the antenna as high as you can, near a window or outdoors.

> **One dongle can do one job.** If GEV's **Local RTL-SDR** card (in the
> Radio panel) or a dump1090 decoder is using your dongle for ADS-B, it cannot
> receive airband at the same time. Use a second dongle, or stay with the
> public Flights layer from Part 1. See [LOCAL-RECEIVERS.md](LOCAL-RECEIVERS.md).

#### Step B2. Install the driver and SDR++

**Windows:**

1. Plug in the dongle.
2. Download [Zadig](https://zadig.akeo.ie). In Zadig, choose **Options →
   List All Devices**, then select **Bulk-In, Interface (Interface 0)**, then
   select **WinUSB**, then click **Replace Driver**.
3. Install SDR++ from [sdrpp.org](https://www.sdrpp.org).

**macOS and Linux:** install SDR++ from the same site. On Linux you may also
need the `rtl-sdr` package from your distribution.

**Note:** after the Zadig step, Chrome can still open the dongle through
WebUSB for GEV's built-in ADS-B card. You can swap the dongle between the two
programs. Close one program before you open the other.

#### Step B3. Tune to the controller

1. In SDR++, set **Source** to **RTL-SDR** and press **Play** (▶).
2. Set the **Radio** mode to **AM**, with a bandwidth of about 8–10 kHz.
3. Find the frequency for the controller from Step 6:
   - **US:** look up the airport on [airnav.com](https://www.airnav.com/airports/)
     ("Airport Communications").
   - **Anywhere:** open the airport on [skyvector.com](https://skyvector.com),
     or check your country's official Aeronautical Information Publication
     (AIP).
4. Type the frequency, for example `119.100` MHz. In Europe, some frequencies
   are spaced 8.33 kHz apart, so the full value shown, such as `132.130`,
   matters.
5. Turn **Squelch** on and raise it until the background hiss stops. Speech
   will then break through on its own.
6. Raise the **Gain** until you can hear transmissions, and stop if the noise
   floor rises sharply.

**Check:** you hear a transmission with your flight's callsign. On the
spectrum display, a short spike appears at your frequency each time someone
talks.

**Matching the timing:** SDR audio is live, but GEV's public Flights layer is
about 30 seconds behind. Expect the aircraft on screen to respond about half
a minute after you hear the instruction. If you also run a second dongle as a
Local ADS-B receiver, that layer shows aircraft with almost no delay. Its
magenta markers draw ahead of the public ones.

---

## Troubleshooting

| Problem                                         | Fix                                                                                         |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------- |
| No aircraft on the globe                        | Make sure **Flights** is on in **Layers**, and check the source status in that row.          |
| Cockpit shows `STALE FEED`                      | The aircraft has stopped sending updates. It may be out of range. Pick another one in **Contacts**. |
| Route shows `ROUTE DATA UNAVAILABLE`            | adsbdb does not know this callsign. Use a flight-tracking website to look up the route.      |
| You never hear the callsign on LiveATC          | The flight is probably talking to a different controller. Check Step 6 again, or try a combined feed. |
| SDR++ shows nothing at airband frequencies      | Check the antenna, raise the gain, and confirm the mode is **AM**, not FM.                    |
| SDR++ cannot open the dongle                    | Another program (GEV's Local RTL-SDR card or dump1090) is using it. Close that program.      |

## Where to go next

- Try the **Final approach** idea in the [README](../README.md): track an
  airliner lining up for a runway, listen to the Tower, and ride the
  aircraft down.
- Set up your own ADS-B receiver so the flight you watch is the flight you
  hear, with no delay. See [LOCAL-RECEIVERS.md](LOCAL-RECEIVERS.md).
