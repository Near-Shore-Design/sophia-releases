# Sophia System: Install Guide

This is the release channel for the **Sophia System** procedural trainer (Medulate).
It holds **compiled installers only**, with no source code.

**On the computer that will run the rig you need ONE file:** `Sophia_Installer-x.y.z.exe`.
Do **not** install Python, Node, Unity, git or any drivers yourself. The installer
contains all of them and installs whatever is missing.

---

## What you need before you start

| | |
|---|---|
| Computer | Windows 10 or 11, 64-bit, a GPU with DirectX 11 or 12, about 3 GB of free disk space |
| Account | A Windows **administrator** account (the installer asks once, through UAC) |
| Internet | Needed to **sign in** to Sophia and to sync results. The install itself works offline from a USB stick. |
| Sophia login | An **administrator** Medulate account (institution or platform admin). Calibration only opens for admins. |
| Hardware | Polhemus Patriot tracker (with the ultrasound probe sensor and the needle sensor), the control box / sensor board, the webcam, and their USB cables |
| The installer | From [Releases](https://github.com/Near-Shore-Design/sophia-releases/releases/latest). **This repository is private**, so sign in to GitHub with an account that has access first, or bring the installer on a USB stick. |

---

## Step 1: Install (one double-click)

1. Double-click `Sophia_Installer-x.y.z.exe`.
2. Windows SmartScreen says **"Windows protected your PC"**, because the installer
   is not code-signed. Click **More info**, then **Run anyway**.
3. Click **Yes** at the administrator (UAC) prompt.
4. Click **Next** / **Install**. If Windows asks whether to install device driver
   software (Polhemus or Silicon Labs), click **Install**.
5. Click **Finish**. Sophia can launch straight away.

What the installer does by itself, with no extra steps from you:

| Installed automatically | What it is for |
|---|---|
| Microsoft Visual C++ 2015-2022 x64 runtime (only if missing) | native libraries used by the tracker |
| Polhemus Patriot USB driver | the tracker's USB driver |
| Polhemus Developer Toolkit, `C:\Polhemus\PDI\PDI_140\...\PDI.dll` (only if missing) | needle/probe tracking |
| Silicon Labs CP210x driver | USB connection of the V2 sensor board |
| Windows Firewall rule "Sophia System" (local only) | stops the firewall pop-up on first launch |
| Scheduled task "Sophia Auto Update" | installs new versions automatically |
| Sophia launcher, Unity player, web UI, Hardware Check, camera tools | the app itself, in `C:\Program Files\Sophia System` |

Optional, for IT or imaging (no clicks): from an administrator command prompt run

```
Sophia_Installer-x.y.z.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG=C:\sophia-install.log
```

To check the download is intact, compare the result of this command with the
`.sha256` file published next to the installer:

```powershell
(Get-FileHash .\Sophia_Installer-x.y.z.exe -Algorithm SHA256).Hash.ToLower()
```

---

## Step 2: Connect the hardware

1. Plug the Polhemus Patriot in over USB and **turn it on**. Plug in both of its
   sensors: the **ultrasound probe** and the **needle**. Keep them away from metal.
2. Plug in the control box / sensor board over USB. Its COM port is found automatically.
3. Plug in the webcam that looks down on the skin pad.
4. Start menu → **Sophia Hardware Check**. The tracker, the control box and the
   sensors must all show **OK** before you go on.

---

## Step 3: FIRST, calibrate the two tracking sensors (before anything else)

> **Do this before anyone trains on the rig.** The installer cannot know where the
> tracker sits on this table. Until both sensors are calibrated, the needle and probe
> positions are wrong. Calibrate again whenever the Patriot transmitter or the pad is moved.

Calibration happens in the front end, on the app's settings screen
**Calibration & System Check**. There are two ways to reach it on a new install. Both
end on the same screen.

**A. The app sends you there (the first time you sign in after installing).**
Every time Sophia opens, right after sign-in, the dashboard shows a **sensor check**:

- *"Set the ultrasound probe flat on the centre of the skin pad"*, then **Done, it's on the centre**.
- *"Touch the needle tip to the centre of the skin pad"*, then **Done, it's on the centre**.

On a freshly installed rig this check **fails**, because nothing has been calibrated
yet. Click **Recalibrate (staff)**. That opens Calibration & System Check. Continue at
step 3 below.

**B. Go there directly, before anyone signs in (recommended for the install day).**

1. Start **Sophia System** from the Start menu or the desktop.
2. On the sign-in page, click **Technician: Calibration & System Check** at the bottom.
   If you are already signed in, use the **Calibration & System Check** button on the dashboard.

**Then, on the Calibration & System Check screen:**

3. Sign in with an **administrator** Medulate account.
4. Under **Patriot Calibration**, click **Start calibration** and confirm. The wizard
   walks you through it on screen:
   - **Needle swirl (about 25 s):** pin the needle tip in one spot and swirl it in a
     wide cone while spinning it, until the coverage bar is full.
   - **4 pad corners:** touch each of the 4 skin-pad corners with the **probe**,
     then the same 4 corners, in the same order, with the **needle**.
5. Read the result. If it is marked poor, click **Repeat step**. When it is good,
   the new values are saved on this computer
   (`C:\ProgramData\Sophia\calibration_override.json`) and tracking resumes with
   them straight away. "Last calibrated" shows the new date and time.
6. Still on that screen, run the **Go / No-Go System Test** and check that every
   item passes.
7. Click **Exit**, sign in, and do the **sensor check** (probe on the pad centre, then
   needle tip on the pad centre). It must now say **"All set. The sensors look good."**
   If it still fails, calibrate again. If it keeps failing, see *When you have to
   rebuild* below.

Calibration is kept through restarts and through updates. You do not have to
reinstall anything after a normal calibration.

### When you have to rebuild

Normally calibrating is enough. A **rebuild of the installer is needed only** when the
tracking itself is mirrored on this rig. That happens when the transmitter sits in a
different orientation from the one the software was built for, because the hemisphere
and axis settings are compiled into the app and calibration cannot change them. Signs:

- In the 4-corner step, the probe and needle disagree by **about 6 inches** at every
  corner (a good calibration is **under 1 inch**), and repeating the step doesn't help.
- After calibrating, the needle moves the **opposite way** to your hand, or "folds"
  back in the middle of a sweep.

If you see this, stop and contact Medulate engineering. Engineering then does the
following on the build machine (see `RELEASING.md` and `CALIBRATION.md` in
`sophia-remake`):

1. With the rig attached to a source checkout, run `tests\check_hemisphere.py` and set
   the new values in `src/patriot_lib.py` (`STATION_HEMISPHERES`) and the axis map in
   `src/core/data_processor.py` plus `src/tests/calibration_math.py`.
2. Bump `VERSION`, push, and build and publish a new installer with
   `tools\build_release.ps1 -Publish`.
3. Install the new installer on the rig (Step 1). Your settings are kept.
4. **Calibrate both sensors again (Step 3).** The old calibration is not valid after this change.

---

## Step 4: The other one-time setup on a new rig

**Guidewire / catheter light sensors** (control box): from a command prompt, with the
guidewire and catheter at hand, run

```
"C:\Program Files\Sophia System\Sophia_Launcher.exe" --calibrate-light
```

A console window walks you through: empty channel → guidewire at the entrance →
guidewire deep → catheter, once in low room light and once in bright room light.
The thresholds are written to the board and read back to confirm.

**Scalpel/dilator camera:** with Sophia **closed**, go to Start menu → **Sophia Camera Calibration**.

1. Keep hands out of view until the skin pad gets a purple outline.
2. Press `1` and click the red scalpel, then `2` and click the blue dilator, then `3`
   and click the catheter (`4` = gloves, if worn).
3. Press `s` to save, then close the window.

To test it without running a case, use Start menu → **Sophia Camera Order Check**.

---

## Step 5: Ready to train

Start **Sophia System**. Trainees sign in, or self-register with their
institution's registration code. Every time Sophia opens (and again after it has been
open for a day), the sensor check from Step 3 runs. If a tool reads off-centre, the
check offers **Recalibrate (staff)**, and staff redo Step 3.

---

## Updates

On each start the launcher looks here for a newer release, offers **Install now?**,
checks the SHA-256, upgrades in place and keeps calibration and settings.
**While this repository is private, rigs cannot see new releases.** Until it is made
public, update by running the new installer by hand (Step 1). It upgrades in place.

## If something goes wrong

| Problem | Where to look |
|---|---|
| The install failed | run the installer again with `/LOG=C:\sophia-install.log` and send that file |
| Launcher or update problems | `C:\ProgramData\Sophia\launcher_logs\sophia_launcher.log` |
| Calibration problems | `C:\ProgramData\Sophia\calibration_console.log` |
| White screen or Unity problems | `%USERPROFILE%\AppData\LocalLow\Medulate\Sophia\Player.log` |
| Tracker or sensors offline | **Sophia Hardware Check**; check the USB cables and power |
| "Sophia is already running" | close it, or end `Sophia.exe` in Task Manager |

For remote help: **Calibration & System Check** → **Send Diagnostics** → **Collect &
send diagnostics**, and give Medulate the reference number it shows. If the rig is
offline, use **Save to Desktop** and email the file.

**Uninstall:** Settings → Apps → Sophia System → Uninstall. The Polhemus toolkit and
the drivers stay installed.
