# Suspension Tuner

Suspension Tuner is a free Windows desktop tool for **MX Bikes**. It records the suspension telemetry the game sends while you ride, analyzes how the fork and the shock behave, and writes an adjusted setup file (`.stp`) that you load in the garage. Then you ride again, and the tool checks whether the change really helped.

This page explains exactly what the tool does, what it reads and writes on your PC, how it decides, and where its limits are.

---

## Contents

1. [Quick start](#quick-start)
2. [What the tool reads and writes](#what-the-tool-reads-and-writes)
3. [How a session is analyzed](#how-a-session-is-analyzed)
4. [How a change is decided](#how-a-change-is-decided)
5. [The suspension twin (simulation)](#the-suspension-twin-simulation)
6. [How changes are checked afterwards](#how-changes-are-checked-afterwards)
7. [Geometry, tires and gearing](#geometry-tires-and-gearing)
8. [The interface](#the-interface)
9. [Settings](#settings)
10. [Known limits](#known-limits)

---

## Quick start

1. Install with `SuspensionTuner_Setup.exe`, or extract the whole ZIP and run `SuspensionTuner.exe` (keep the `app` folder next to it).
2. Launch Suspension Tuner. On first launch it turns on the game's UDP telemetry plugin. If MX Bikes was already running, restart it once.
3. First time with a bike only: open the MX Bikes garage and save a setup with it (any name except `default`). The tool needs a real `.stp` file to start from.
4. Click **Start listening**, whenever you like: in the menu or already on track.
5. Ride 1–3 laps as usual, with a few jumps.
6. Click **Finish & analyze**. The tool writes `ST_<track>_<bike>.stp` into the bike's setup folder.
7. **Load that file in the garage before riding again.** MX Bikes does not reload a setup file on its own. If you ride the old setup and analyze again, changes stack on top of a setup you never tried.
8. Repeat. After a few sessions the tool stops on its own when nothing improves any more.

You can tick **How it felt** (for example "front too harsh") before analyzing. Your feel is added to the measurements: it does not replace them.

---

## What the tool reads and writes

### Read

| What | Where | Why |
|---|---|---|
| Telemetry, about 100 packets per second | UDP on `127.0.0.1`, port 30001 (local only) | Suspension travel and the other channels listed below |
| Bike and track | MX Bikes `profile.ini` | Know which bike and track you ride, without needing the game's info packets |
| Your current setup | The `.stp` in the bike's setup folder | Real starting values (not defaults) |
| Bike data for the twin | The bike's `.cfg` / `.tyre` inside its package, read in memory | Spring, damper and geometry data (see the twin section) |

**Telemetry channels recorded:**
- **Suspension travel:** fork and shock.
- **Rider inputs:** speed, throttle, front brake, rear brake, steering.
- **Chassis motion:** accelerations, pitch, roll, yaw and their rates, position and velocity.
- **Game data:** wheel speeds, the game's own suspension velocities, the ground material under each wheel (which also tells whether the wheel is in the air), and the crash flag.

Some fields of the packet are ignored, because their values are not reliable.

### Written

| File | Where | When |
|---|---|---|
| `ST_<track>_<bike>.stp` | The bike's setup folder in your MX Bikes profile | After each analysis that changes something. The same file is rewritten every time. |
| `ST_<track>_<bike>.origin` | Same folder | Once: a copy of the setup you started from. It is the "origin" reference. Your own `.stp` files are never modified. |
| `proxy_udp.ini` | MX Bikes installation folder | When you start listening, only if needed. It sets `enable = 1`, `ip = 127.0.0.1:<port>` and `info = 1`. See [The game's telemetry plugin](#the-games-telemetry-plugin). |
| Settings | `%APPDATA%\SuspensionTuner\settings.json` | When you change a setting |
| History, last screen, last session, archived sessions | `%APPDATA%\SuspensionTuner\` (`tuning_history.json`, `last_screen.json`, `raw_session.json`, `raw_channels.json`, `sessions\*.json.gz`) | After each analysis |
| List of `proxy_udp.ini` files it changed | `%APPDATA%\SuspensionTuner\plugin_changes.json` | When it changes one, so it can put it back |

**What goes into the `.stp`:**
- By default, **suspension settings only:**
  - front: spring, preload, compression, rebound, oil level;
  - rear: spring, preload, low-speed compression, high-speed compression, rebound.
- The tool refuses to write anything else. In particular, it never touches the engine mapping, the geometry, the sprockets or the gearbox ratios.
- Tire pressures and 5th gear are written only if you turn on **Apply extras** in Settings.

Each analyzed session is archived, compressed, in `sessions\`. These archives stay on your PC and are only used by the twin, as described in the twin section. You can delete the folder at any time.

### The game's telemetry plugin

MX Bikes sends its telemetry through its own UDP plugin, set in `proxy_udp.ini`. With **Configure MX Bikes automatically** on (the default), the tool sets it up when you click Start listening:
- **Backup every time.** Before each change, the file as it was is copied to `proxy_udp.ini.bak`. When the file holds the tool's own earlier setting (for example after you change the port), the existing backup is kept, so it always holds the state from before Suspension Tuner.
- **It asks before taking over.** If the plugin is already on and sends to another address (another telemetry program), nothing is changed without your OK. If you say no, listening does not start and the file is left as it is.
- **Restore.** Settings > *Restore game plugin settings* puts the file back as it was. The installer's uninstaller does the same. A file changed since by someone else is never overwritten. If the tool had created the file, it is removed.
- Turn the setting off to manage `proxy_udp.ini` yourself.

### Listening

The tool listens for the game's data on UDP port 30001 (changeable), **on this PC only** (`127.0.0.1`). Other devices on your network cannot send it data. It runs no server and opens no other port.

### Network

The tool never sends your telemetry, setups or history anywhere. It contacts the internet in three cases only:
- **Update check:** a few seconds after launch, and when you click "Check now", it reads the latest release number from the GitHub API (`api.github.com`, repository `Lilian1134/Suspension-Tuner`). It never downloads or installs anything by itself. If a newer version exists, it opens the release page in your browser.
- **Discord:** clicking the Discord link opens it in your browser.
- **Support:** clicking the Support button opens the Gumroad page in your browser. The tool is free and has no account, licence key or locked feature.

### Uninstalling

- **Installer version:** uninstall it from Windows Settings > Apps. The uninstaller puts `proxy_udp.ini` back (see above), then asks whether to delete your data in `%APPDATA%\SuspensionTuner`. The setups it wrote (`ST_*.stp`, `ST_*.origin`) stay in your MX Bikes folder: they are your setups. Delete them in the garage folder if you don't want them.
- **Zip version:** first click Settings > *Restore game plugin settings*, then delete the folder, and `%APPDATA%\SuspensionTuner` if you want.

### Licence and third-party software

Suspension Tuner is free of charge and closed source: see `LICENSE.txt` (included in the download). It is built with open-source software (Python, NumPy, Numba, llvmlite, Pillow, CustomTkinter, Tcl/Tk, OpenSSL and others), compiled with Nuitka. Their licences, with full texts, are in `THIRD_PARTY_NOTICES.txt`, next to the program. Settings > *Licence & credits* opens it.

The program files are not code-signed yet, so Windows SmartScreen and some antivirus engines may warn about them. Check the SHA-256 published with each release against your download.

---

## How a session is analyzed

### 1. Clean-up
The tool removes the following before anything is measured:
- duplicated UDP packets and restarts;
- moments when the bike is stopped (below 2 m/s);
- crashes: a speed drop of more than 9 m/s within 0.5 s, followed by a stop, with a window from 0.3 s before the impact until you ride off again.

It also checks that the channels look sane. A crash flag that is "on" more than 30 % of the time is considered broken and ignored.

### 2. Suspension travel
Travel positions are normalized from 0 (fully extended) to 1 (fully compressed).

The maximum travel is **measured while you ride**: it is the plateau where each wheel is fully extended. It needs at least 30 s of riding and real wheel movement, and it is remembered per bike. A known value, or an estimate, is used until then.

### 3. Phases
Every sample gets a label:
- **air:** both ends near full extension for at least 0.2 s;
- **landing:** the 0.4 s after touchdown;
- **braking:** brake above 15 %, or a real deceleration above 3 m/s²;
- **throttle:** throttle above 50 % with no brake;
- **neutral** and **stopped**.

Braking and throttle are also split into **straight** and **turning**. Turning means the bike is leaning more than 35° (the roll channel), at 4 m/s or more. If the roll channel is missing, the steering angle is used instead.

### 4. Measurements, per end and per phase
- **Sag:** median position. The motocross target is 12–28 % at the front and 25–42 % at the rear.
- **Bottom-outs per minute:** position above 97 %. More than 3 per minute is too many in motocross.
- **Top-outs per minute:** full extension.
- **Unused travel:** 95th and 99th percentiles.
- **Harsh hits:** fast compressions (above about 1.5 m/s at the fork) that add almost no travel.
- **Rebound behaviour after each impact:**
  - return time;
  - **packing:** the suspension stays down and does not come back before the next hit;
  - **kick-back:** it overshoots past sag, then compresses again.
- **Landings:** depth, and the share that bottom out.
- **Braking dive, squat under throttle, rear unloading under braking, front lifting under power.**
- **Speed regime:** share of time at low, mid and high suspension speed.

A session must last at least 45 s and use a minimum range of travel. Otherwise it is reported as "Not enough data", with the likely reason: port in use, no packets, too short, and so on.

### 5. Discipline profiles
Motocross, Supermoto and Enduro change the targets and the weights. For example:
- Supermoto aims for less sag and tolerates fewer bottom-outs.
- Enduro tolerates more bottom-outs and is stricter on packing.

### 6. Target gap (the "setup score")
All measurements that are outside their target are added into one number per end: **0 means everything is on target**.

Terms based on few events (a handful of bottom-outs, for example) are weighted by how significant they are, so a little bad luck does not look like a real problem.

---

## How a change is decided

### The rules (always computed)
The rules work like a suspension technician:
- position first (preload, then spring if the gap is large, then oil);
- then compression;
- rebound last.

Each measurement **votes** for a setting and a direction. The votes for one setting are added up, and that setting moves only if the total passes an **evidence threshold**. Opposite votes on the same setting cancel out: the tool never gives two contradicting answers.

When braking wants a firmer front compression but bumps want a softer one, compression is left alone and oil or preload is used instead.

**Step size:** one "decision step" is the smallest move you can feel, for example 2 clicks or 2 mm of preload. Very strong evidence gives 2 steps.

**Moving away from the origin gets harder:**
- The evidence threshold grows with the distance from your origin setup (1.0 near the origin, up to 3.0 and beyond far from it).
- Moving back towards the origin always uses the lowest threshold.
- There is no hard limit, but drifting far requires a lot of evidence.

**At most 2 settings per end change in one session** ("one thing at a time"). Beyond that, nobody can tell what helped.

### Statistics before acting
Before acting on a measurement, the tool checks that it is not just chance:
- **Event rates** (bottom-outs or top-outs per minute) are compared with an exact rate test.
- **Proportions** (kick-backs, packing, harsh hits) are compared with Fisher's exact test.
- The tool acts only if the probability of pure chance is below 5 %.

### When the twin decides
For each end that the twin follows well on this session, **the twin's choice replaces the rules' choice**. The rules keep deciding the other end. The report always says who decided what: "the twin decided the front; the rules decided the rear".

---

## The suspension twin (simulation)

The twin is a deterministic physics model of the bike. It has no randomness, so the same input always gives the same result.

**The idea:** two real sessions never have the same line, speed and mistakes, so comparing them mixes the setup with riding noise. The twin re-rides **the same session** with another setup. The only difference left is the setup.

### 1. Bike data
- **Bikes in a plain zip package** (the game's own bikes and most mods): the `.cfg` and `.tyre` are read in memory and never extracted.
- **Encrypted packages, such as the MX OEM pack:** they are **never decrypted**. The stock MSM 450XF is used as a template, and only the *effect of each click* comes from it. The twin is then calibrated on your own sessions.

### 2. Events replayed
The terrain cannot be rebuilt precisely enough from telemetry: the error is about 2–3 cm, the size of the bumps. So the twin replays **events** whose input is well measured:
- **Landings:** from the measured touchdown state (speed, attitude, pitch rate), on the ground slope measured under the bike.
- **Ground stretches:** up to 75 s in total, with the loads the bike really carried.

### 3. Calibration and trust
The few things the game does not give are fitted on your session:
- the real stiffness and damping of the template;
- the tires;
- the fork's air;
- the rider's legs and position.

The twin is then judged on moments it was **not** fitted on. An end is trusted only if all three tests pass:
- held-out landing traces with R² ≥ 0.5;
- deepest-point error ≤ 12 % of the stroke;
- slow part of the ground traces with R² ≥ 0.5.

It also needs at least 6 landings and 6 ground stretches. An untrusted end always goes back to the rules.

### 4. Virtual session
For a candidate setup, the twin's travel replaces the measured travel wherever the session was replayed. The result is judged by **the same analysis and the same target gap** as a real session.

The virtual session is anchored on what was measured: with the setup you really rode, it equals your session exactly.

### 5. Search
- Every setting of a trusted end is tried 1 and 2 steps each way, then combined.
- A change must save at least 0.05 of target gap, and may not make the other end worse by more than 0.03.
- It must still help when the calibration is wrong by a plausible amount, for example springs ±10 %.
- Every setup is also judged on the **8 hardest landings this track has given** in your earlier sessions, so a calm session does not hide what the track asks for at full pace.
- A setting whose effect the twin cannot see (for example a calibration parameter stuck at its limit) is left to the rules.

### 6. Behaviour (tie-breaker only)
Once every target is met, many setups are "on target". The twin can then compare:
- **grip:** load each tire loses to the suspension's own motion;
- **composure:** how much the chassis rocks on its suspension;
- **comfort:** chassis hit on landings;
- **travel used** on the biggest landings.

The weights depend on the discipline and on what you felt. At most one change is made for this, only if it spends no safety margin, and it is shown as a matter of taste.

### 7. Progress and skip
The simulation shows real progress. You can click **Skip simulation**, and the rules then decide alone this time. This is not recommended: the rules alone are less precise. When the twin cannot judge a session, the report says why. It never fails silently.

---

## How changes are checked afterwards

Each history entry stores what was written *after* that session. The next session on the same track is therefore the test of those changes.

**Verdict:**
- **On ends the twin trusts:** the current session is re-ridden with the previous setup. "Your last change helped" means a lower target gap on the very same laps (difference above 0.05), with no riding noise.
- **On other ends:** the tool compares with the previous session using the statistical tests above.

**Revert:** a setting is undone only if **its own measurement** got worse. For example, rebound is judged on kick-backs and packing, and the spring on bottom-outs and harshness. The global score alone is not enough, because it moves with riding noise.
- A reverted direction is blocked for the next 3 sessions.
- Geometry and tire changes written by the tool are reverted the same way, once at most.

**Comparable conditions:** if the riding is too different from the previous session, or if the geometry changed, the tool shows the numbers but does not judge or revert.

**Stopping:** after 3 sessions in a row with changes and no significant improvement, tuning stops. The rest probably does not come from the suspension.

**Manual changes:** changes you made yourself in the garage are detected by reading the `.stp`, and shown separately.

**The Proof tab** shows all of this against your **origin** setup and against your **previous session**.

---

## Geometry, tires and gearing

These are **suggestions**. They are written to the file only in the case stated below.
- **Geometry:**
  - The tool explains whether the geometry (fork offset, swingarm length) explains what the suspension shows, and may suggest one step.
  - In MX Bikes the effect of fork offset is the reverse of real life.
  - Fork height and rod length are read, but never used for advice, because their effect was not verified in game.
- **Tire pressure:** this is advice from your feel only, one step at a time, and only towards lower pressure. **Low confidence:** no solid source confirms how far the game simulates tire pressure.
- **Gearing:** the tool reads full-throttle speed plateaus and may suggest a longer or shorter top (5th) gear. If that gear is already at its limit, it suggests a sprocket change instead.
- **Apply extras** (off by default) lets the tool write tire pressures and 5th gear. Nothing else outside the suspension is ever written.

---

## The interface

**Sidebar:**
- riding style (Motocross / Supermoto / Enduro);
- track (with history, rename, delete);
- bike (searchable; "Last modified setup" picks it automatically);
- **How it felt**;
- Start listening / Finish & analyze / Cancel;
- **Check channels:** live throttle, brakes and clutch, to check the telemetry;
- **Demo:** a simulated session;
- **Reset history:** confirmation required. It also restarts the origin of the selected bike.

**Report tab:**
- what to change in the garage, the setup score, the simulation result, alerts and next steps;
- **Summary / Detailed** slider: Detailed adds why each change was made, simulation details, what was held back and what is already good.

**Proof tab:**
- score cards: origin, previous and now;
- "What your changes did", Metrics, and Geometry & tires, each with a **Since origin / Last changes** slider;
- Simulation: does the twin follow your bike, had it predicted this session, and did your last change help;
- Progress over the sessions.

**Charts tab:**
- travel histogram;
- suspension speed;
- straight vs turning, per phase.

The last analysis is reloaded at startup. Cancelling a recording restores the previous screen.

---

## Settings

All settings are saved automatically per user:
- **Setups folder:** empty means the MX Bikes profile is found automatically.
- **UDP port:** 30001.
- **Configure MX Bikes automatically:** on by default (see [The game's telemetry plugin](#the-games-telemetry-plugin)).
- **Restore game plugin settings:** button.
- **Apply extras:** off by default.
- **Discord notification:** on or off.
- **Check for updates:** button.
- **Licence & credits:** opens the third-party notices.

---

## Known limits

**The setup you actually rode:**
- The game does not tell the tool reliably which setup was loaded. It is supposed to send the setup name each time you leave the pits (`info = 1` in `proxy_udp.ini`), but this has not been seen working in a real capture yet. **Loading the generated file in the garage is up to you.**
- `default.ini` in the setup folders does **not** follow the setup loaded in the garage, so the tool does not use it.

**The twin:**
- On encrypted bikes (MX OEM pack), the twin starts from a template bike and relies on calibration.
- Some sessions do not pass the trust test, often at the rear. Then the rules decide that end.
- It removes session-to-session noise and the bias of calm sessions, and it recovers mis-set springs in tests.
- It does not yet find a better *overall* setup than a good manual one on every real session.
- The target gap has dead zones, where several settings give the same score. The twin is blind there too.
- The behaviour weights are not tuned on many real sessions yet.

**Other limits:**
- **Rider feel** is a weighted hint added to the votes. It cannot prove anything.
- **Tire pressure** is low confidence (see above).
- **Statistics need data:** short or calm sessions give "nothing clear enough to change" more often. This is on purpose.
- **Windows only:** the game's paths and the plugin are Windows-specific.
