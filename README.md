<div align="center">

# RaptorSense

**A free, open-source alternative to PredatorSense and NitroSense for Acer Predator and Nitro laptops.**<br>
Up to 147 keyboard lighting effects, your own animations, lighting that follows your music and your typing,<br>
plus fan and power control. No account, no telemetry.

[![Latest release](https://img.shields.io/github/v/release/aaronparayil/RaptorSense?label=release&color=a78bfa)](https://github.com/aaronparayil/RaptorSense/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/aaronparayil/RaptorSense/total?color=38bdf8)](https://github.com/aaronparayil/RaptorSense/releases)
[![Licence: GPL v3 or later](https://img.shields.io/badge/licence-GPL--3.0--or--later-a78bfa)](LICENSE)
![Runs on Windows](https://img.shields.io/badge/runs%20on-Windows-38bdf8)

[**Download**](https://github.com/aaronparayil/RaptorSense/releases/latest) ·
[Website](https://aaronkp.tech/RaptorSense/) ·
[Shared animations](https://aaronkp.tech/RaptorSense/animations.html) ·
[Where it stands](#where-it-stands) ·
[Will it work on my laptop?](#will-it-work-on-my-laptop) ·
[Report your laptop](https://github.com/aaronparayil/RaptorSense/issues/new?template=laptop-report.yml) ·
[Install](#install) ·
[Features](#features) ·
[Privacy](#privacy) ·
[Build from source](#build-from-source)

<img src="docs/gallery.png" alt="The effect gallery: fourteen pattern effects, each playing on its own little keyboard, with the collections listed along the top" width="920">

</div>

> Unofficial. Not affiliated with or endorsed by Acer. "Predator", "Nitro", "PredatorSense" and "NitroSense" are
> Acer trademarks, used here only to describe compatibility.

Created by [aaronparayil](https://github.com/aaronparayil). Free and open source, forever. Built with the help of
[Claude Code](https://claude.com/claude-code), and tested on real laptops.

**New in 1.9.1:** the Helios Neo 16 PHN16-71's keyboard [passed an owner's test](https://github.com/aaronparayil/RaptorSense/issues/4),
so it lights without one.

**New in 1.9:** [more keyboards to try](#will-it-work-on-my-laptop), untested by us, and it can run
[beside PreySense](#beside-preysense).

**Before you download:** the app isn't code-signed, so Windows may warn "Windows protected your PC" the first time
(choose **More info**, then **Run anyway**). Each release lists the zip's SHA-256 so you can check it, and the code is
all here to read or [build yourself](#build-from-source). Tested on the **Predator Helios 16 PH16-71** and the
**Nitro 5 AN515-57**; on another model, please [tell us how it went](https://github.com/aaronparayil/RaptorSense/issues/new?template=laptop-report.yml).

## Where it stands

The current release is **1.9.1**, for Windows. One download works on both tested laptops: the app reads the laptop's
model when it starts and shows what works on it.

| | Predator Helios 16 PH16-71 | Nitro 5 AN515-57 |
|---|---|---|
| Keyboard lighting | Every key on its own, 60 fps, no admin rights | Four zones, about ten changes a second; needs fan control installed |
| Effects | 96, plus 14 music and 23 typing effects, and the keyboard's 13 built-in ones, all in a gallery of live previews | 27 made for four zones (4 follow music, 5 react to typing), and the keyboard's 5 built-in ones |
| Static colour, painting, your own animations | Works, key by key | Works, zone by zone: each zone shows the average of its keys |
| Fans (Auto, Max, Custom) and temperatures | Works | Works |
| Power modes | Works | Not offered yet: not checked on this model |
| Rear light bar | Works | The laptop has none |
| PREDATOR key and Fn brightness keys | Works | Not supported yet |

**On other Acer laptops:** per-key lighting works only if the keyboard is one of the known ones. Since 1.9, some more
4-zone keyboards can be tried, untested by us. Fans and power are read-only until the model has been checked. See [Will it work on my laptop?](#will-it-work-on-my-laptop)

**Linux:** a [preview to test](https://github.com/aaronparayil/RaptorSense/releases/tag/linux-preview-2), now at 1.8.8, is up, separate from the
Windows download. It lights the Helios's per-key keyboard, but that has **not driven a real keyboard yet**, so testers
are wanted: if you run Linux on a Predator with keyboard `04F2:0117`, `011A` or `0119`, please try it and
[send a report](https://github.com/aaronparayil/RaptorSense/issues/new?template=linux-test.yml), whether it worked or not.
Music and typing effects, fans, power and automations are still to come on Linux. See [Linux](#linux).

## What you get

- **One download for every laptop it knows.** A Helios 16 with a per-key keyboard, a Nitro 5 with a 4-zone one, and since
  1.9 more 4-zone keyboards to try, each seeing its own controls.
- **Room for PreySense.** While PreySense runs, RaptorSense does lighting only and leaves it the fans and power modes.
- **Lighting that follows the real keys.** 147 effects: 96 animated and static ones, 14 that move to your music, 23 that
  react to typing and the keyboard's own 13, all drawn on a live preview of your keyboard at 60 fps. Paint single keys by hand, pick two colours or
  let it run a rainbow.
- **Your own animations.** Paint frames, set how long each one stays and fades, and play the loop on the keyboard.
  Start from a ready-made one, undo freely, and share animations as files. An animation can follow your music too:
  step on the beat, speed up when it gets loud, or pulse with the bass.
- **Fans and power.** Power profiles, fan speeds (Auto, Max or your own), live temperatures, the rear light bar,
  and battery cycles and health.
- **The keyboard's own keys.** The PREDATOR key opens RaptorSense, and Fn+F11 / Fn+F12 dim and brighten the keys.
- **Automations.** Rules such as "while this game is open, use my gaming profile, Turbo and Max fans", "while
  sound is playing, use my music profile" or "lights off after five minutes untouched", which put everything back
  when they end.
- **Light on the laptop.** No admin rights for lighting, no accounts, no telemetry. It sits in the tray and stops
  drawing its window while that is closed. It doesn't use the graphics card, and needs about 35 MB of memory when
  it starts in the tray (about 70 MB once the window has been opened).

## See it in action

![The effect gallery on the screen of a Predator Helios 16 while its real keyboard changes with each effect picked: a rainbow wave, cyan, pink, blue, green](docs/demo.gif)

Filmed on a Predator Helios 16 with RaptorSense 1.8.8, sped up twice: the gallery plays every effect at once, and a click puts one on the real keyboard.

<img src="docs/screenshot.png" alt="The Lighting tab: a rainbow wave on the keyboard preview, with colours, speed, profiles and the list of effects around it" width="920">

## Will it work on my laptop?

Check yours on the [website](https://aaronkp.tech/RaptorSense/#laptops), or here:

| | Models | What works |
|---|---|---|
| **Tested by us** | Helios 16 PH16-71, Nitro 5 AN515-57 | See [Where it stands](#where-it-stands) |
| **Should be found by itself, not tried by us** | Helios Neo 16S PHN16S-71, Helios Neo 16 PHN16-73, Nitro V 16S ANV16S-41, Nitro 16S AN16S-61 | Lighting in four zones; fans and power read-only |
| **Tested by an owner** | Helios Neo 16 PHN16-71 | Lighting in four zones, no test needed; needs fan control installed. Fans and power read-only |
| **Keyboard test, not tried by us** | Helios Neo PHN14-51, PHN16-72, PHN18-71; Helios 300 PH315-52 to -55, PH317-53; Nitro 5 AN515-45, -55, -56, -58, AN517-41 | Lighting in four zones if the test shows the right colours; fans and power read-only |
| **We need a report** | Helios 16 PH16-72 and PH16-73, Helios 18, anything else | Per-key lighting only if its keyboard is a known one; fans and power read-only |

Tested on two machines so far: **Predator Helios 16 PH16-71** (BIOS V1.18, per-key keyboard `04F2:0117`) and
**Nitro 5 AN515-57** (BIOS V1.22, 4-zone keyboard). One download works on both: the app reads the laptop's model
when it starts and shows what works on it. Windows only for now; [Linux](#linux) is in progress.

- **4-zone keyboards with an ENE controller** (`ENEK5130`, USB id `0CF2:5130`), such as the **Helios Neo 16S PHN16S-71**, are
  new and **untested by us**: they follow what other projects found out on those laptops. The app asks the keyboard what it
  is before sending anything, needs no admin rights for it, and leaves fans and power read-only. If you have one, please
  [tell us how it went](https://github.com/aaronparayil/RaptorSense/issues/new?template=laptop-report.yml).
- **Other 4-zone keyboards, by test.** On the Helios Neo PHN14-51, PHN16-72 and PHN18-71, the Helios 300 PH315-52 to
  -55 and PH317-53, and the Nitro 5 AN515-45, -55, -56, -58 and AN517-41, owners lit the keyboard on Linux the way
  RaptorSense lights the Nitro below. **We haven't tried them**, so a **Keyboard test** tab lets you: it shows four colours,
  asks what you see, and only then uses the keyboard. It changes nothing but the keyboard's colours and needs the helper.
- **Helios Neo 16 PHN16-71:** an owner ran the test and saw the right colours, so since 1.9.1 the app uses that keyboard
  without asking for the test. It still changes only the keyboard's colours there; fans and power stay read-only.
- **Per-key lighting** looks for keyboards `04F2:0117`, `011A` and `0119`. If yours isn't one of these and isn't a
  4-zone keyboard listed here, the app says "Keyboard not found" and does nothing. A similar keyboard may have its keys
  mapped differently.
- **Fans, power modes and the light bar** use Acer's gaming firmware interface, and RaptorSense only changes them
  on models where they have been tested: all three on the PH16-71, the fans on the AN515-57. Firmware differs between
  laptops, so on any other model it shows temperatures and fan speeds but changes nothing, until that model has been
  checked. The readings may be off there too.
- **Nitro 5 AN515-57** (BIOS V1.22): its keyboard lights in four zones through the same firmware interface, and the
  same app drives it. It picks the laptop by its model: the Lighting tab says **Currently on Nitro** (or **Currently on
  Helios**) and draws that keyboard. The Nitro has its own list of 16 effects made for four zones, among them colour
  drift, scanner, lava lamp, ocean swell, music zones and typing speed; the Helios's per-key effects are not offered
  there. Static colour, painting and your own animations work on both, with each zone showing the average of its
  keys, up to about ten times a second. A **Keyboard zones** tab sets a colour per zone or one of the keyboard's own
  effects. All of this goes through the helper, so on the Nitro lighting needs fan control installed. Fan control (Auto, Max, Custom, with the same safety rules) was checked on it too; power modes haven't
  been, so they aren't shown there. The Nitro has no light bar, so there is no Light bar tab.

RaptorSense comes with no warranty (see the [licence](LICENSE)). If you try it on another model, please
[fill in a laptop report](https://github.com/aaronparayil/RaptorSense/issues/new?template=laptop-report.yml) and say how it went, whether it worked or not.
The [probe](#other-laptops) helps add new models.

## Install

1. Download the zip from [Releases](https://github.com/aaronparayil/RaptorSense/releases/latest). You don't need to install .NET.
2. Extract it to a folder you'll keep, such as `Documents\RaptorSense`.
3. Run `RaptorSense.exe`. Close PredatorSense first, because both try to drive the keyboard. ([PreySense](#beside-preysense) can stay open.)

The download isn't code-signed, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**.
If you'd rather not trust a download, [build it yourself](#build-from-source).

**For fan and power control**, open the **Performance** tab, press **Install fan control** under Fans and accept
the administrator prompt. (Double-clicking `Install fan control.cmd` does the same.) On the Helios, lighting works
without this. On the Nitro the keyboard is lit through it, so install it there first.
See [Fans and power modes](#fans-and-power-modes) for what it installs.

**To update:** quit RaptorSense from the tray, then extract the new zip over your old folder. Your profiles,
animations and rules are kept. If the Performance tab then shows **Update fan control**, press it: the new version
changed the helper too.

**To uninstall:**

1. If you installed fan control, double-click `Remove fan control.cmd`.
2. Turn off **Start with Windows** in the app if you turned it on.
3. Quit from the tray and delete the folder. Your profiles are in `%APPDATA%\RaptorSense`; delete that too if you don't want them.
4. So `raptorsense://` links no longer look for it, run `reg delete HKCU\Software\Classes\raptorsense /f`.

## Features

| Feature | State |
|---|---|
| Per-key RGB at 60 fps, no admin rights | Works |
| 96 lighting effects using real key positions, in collections: Animated, Ambient (candlelight, tide, fireflies, lava lamp), Patterns (plasma, kaleidoscope, tunnel, moiré), Nature (ocean waves, waterfall, rainstorm, coral reef), Space (warp speed, galaxy, black hole, eclipse), Retro (Game of Life, falling blocks, paddle rally, snake hunt, sorting), Sci-fi (circuit board, hologram, DNA helix, terminal), Celebrations (fireworks, festive lights, diyas, colour festival) and Handy (clock, gaming keys, typing guide, focus timer, night light) | Works |
| 14 music effects: spectrum, bass pulse, VU meter, spectrogram, beat rings, music fire, disco floor, mood colour and more (listens to your PC's audio output, never the microphone) | Works |
| 23 typing effects: reactive keys, ripple, lightning, comet, rainbow keys, light trail, key fireworks, frost keys, paint as you type, electric arc, chain reaction and more | Works |
| Effect gallery: every effect playing at once on its own little keyboard, by collection, with search, favourites and **Play them all**, a showcase that plays each one on the keyboard in turn | Works |
| Typing overlay: layer a typing effect over another effect, such as lightning on key presses over Aurora | Works |
| The keyboard's 13 built-in effects, which keep running when RaptorSense is closed | Works |
| Key painting: click or drag keys in the preview, right-click to erase | Works |
| Animation builder: paint frames, set how long each stays and fades, and play your own key animations. Starter animations, undo, and import/export to share them | Works |
| Animations that follow the music: one frame per beat, faster when it's louder, or brighter with the bass | Works |
| Colour wheel with saved swatches and an eyedropper | Works |
| Profiles: save, load, delete; the app restores your last setup | Works |
| Live preview of the real key layout | Works |
| A choice of nine background colours for the window | Works |
| Tray icon: runs in the background, with profiles, pause and quit | Works |
| Start with Windows (no admin needed), starts hidden with your last setup | Works |
| Start-up light show: a few seconds of rainbow, strobes and flashes when RaptorSense starts | Works on both keyboards. **Off unless you switch it on** (Lighting tab), because it flashes |
| Nitro 5 AN515-57: 4-zone keyboard with a colour per zone, the keyboard's own effects, 16 zone effects, and fans | Works; needs fan control installed. At most ten changes a second, so it is less smooth than per-key |
| 4-zone keyboards on an `ENEK5130` chip, with the same zone effects, up to 15 changes a second, no admin rights | New in 1.9; not tried by us |
| Keyboard test for 13 more 4-zone models | New in 1.9; not tried by us. Needs the helper, changes only colours |
| Helios Neo 16 PHN16-71: 4-zone keyboard with the same zone effects | New in 1.9.1, after an owner's test; not tried by us. Needs the helper |
| Lighting only, beside PreySense | New in 1.9; not tried with PreySense itself yet |
| Power profiles, fans (Auto / Max / Custom) and live temperatures | Works; needs fan control installed (a button on the Performance tab). Changes nothing on models that haven't been tested |
| Rear light bar: a colour per zone, brightness, and its 6 built-in animations | Works; needs fan control installed. No live effects or music sync on it yet |
| Battery: charge cycles and health, from Windows' battery driver | Works |
| Automations: when an app is open, on battery or plugged in, while sound is playing, after some minutes untouched, or while the screen is off, switch the lighting profile, power mode and fans, then put them back | Works; power mode and fans need fan control installed. The screen-off rule has not been tried on a real screen yet |
| PREDATOR key opens the window; Fn+F11 / Fn+F12 change the brightness | Works |
| The window in English, Deutsch, Español, Français, Português (Brasil) or हिन्दी, following Windows' language or picked in the app | Works; the translations have not been checked by native speakers yet |
| Linux | A preview to test: it builds, starts and passes its tests on Linux. Keyboard lighting is written but not yet tried on a real keyboard, and testers are wanted; see [Linux](#linux) |

## Lighting

The **Lighting** tab is the one in the picture at the top. The keyboard in the middle shows what the real one is
doing, and the name of the effect is above it.

- Pick an effect from the list on the right, grouped by collection, or search it by name. A ♪ marks the ones that
  follow your music, a ⌨ the ones that react to typing. Effects you star in the gallery are listed first.
- **Colours** has two colours, a wheel, saved swatches and an eyedropper that takes a colour from any key in the preview.
  Colour 1 is also the paint brush: click or drag over keys to paint them, right-click to erase.
- **Adjust** has speed, brightness and the typing overlay, which draws a typing effect on top of any other effect.
- **Profiles** save the effect, colours, speed, brightness and light bar under a name. The app also restores your
  last setup when it starts.

### Gallery

The **Gallery** tab shows every effect at once, each playing on its own little keyboard as it would on yours, in
your colours. Pick a collection along the top or search by name, and click any of them to play it on the keyboard.
The star adds it to your favourites, at the top of the Lighting tab's list. The previews of music and typing effects
use a pretend beat and pretend typing, so they move even when nothing is playing.

**Play them all** plays every effect in view on the real keyboard, one after another, for 5 to 30 seconds each:
**Keep this one** stops on the effect you like, **Stop** goes back to what was playing before. During the showcase,
typing effects get pretend typing and music effects follow the demo beat while your computer is quiet.

None of the effects flash: each is checked against the screen flash rule (no more than three flashes a second) at
normal and double speed. The previews move only while the Gallery tab is in sight, slow down when another window is
in front, and are let go of when the window closes.

The round **i** button at the top right opens a small panel with the keyboard connection, the frame rates, a choice
of background colours for the window, the language and the version. RaptorSense shows itself in Windows' language
when it has it (English, Deutsch, Español, Français, Português do Brasil or हिन्दी), and **Language** picks another;
**Restart now** switches straight away. The translations are new and have not been checked by native speakers yet,
so if something reads oddly in yours, please [open an issue](https://github.com/aaronparayil/RaptorSense/issues). It also has a **Drawing** switch. RaptorSense draws its
window on the processor, which keeps memory low and leaves the graphics card alone; while the window is open with
an effect playing, that takes about 40% of one processor core on the Helios 16. Switching it on draws the window
with the graphics card: lighter on the processor and smoother on a very large screen, for about 100 MB more
memory. It changes the next time RaptorSense starts.

**Keys on the keyboard.** The **PREDATOR key** opens RaptorSense in front of whatever you're doing; pressed again
with the window in front, it puts it back in the tray. **Fn+F11** and **Fn+F12** make the keys dimmer and brighter
in the keyboard's own five steps, and the brightness slider follows. If PredatorSense is installed, the PREDATOR
key opens that as well.

Profiles are readable JSON files in
`%APPDATA%\RaptorSense\profiles`. Painted keys are stored by name (`"W": "FF0000"`), so profiles can be shared and
edited by hand.

Acer's lighting service, PredatorSense and Razer Chroma can also drive the keyboard. RaptorSense re-sends its
frame every second, so it wins, but close PredatorSense while you use it.

## Animations

<img src="docs/animations.png" alt="The Animations tab: a band of colour sweeping across the keyboard, with the row of frames below and the frame and brush controls on the right" width="920">

The **Animations** tab builds your own key animations. An animation is a row of frames: paint each one on the
keyboard, then set how long it stays and how long it takes to fade into the next. The last frame fades back into
the first, so it loops.

- While you edit, the keyboard shows the frame you're painting. **Play on the keyboard** runs the whole loop.
- **With music** makes the animation follow whatever the laptop is playing. **Step on the beat** moves one frame on
  every beat of the bass, so "Stays for" isn't used and "Then fades" is how long each change takes. **Faster when
  louder** plays the loop slowly when it's quiet and speeds it up with the music. **Pulse with the bass** keeps the
  animation's own times and makes it brighter with the bass. The choice is saved in the animation, so it travels
  with an exported file. RaptorSense listens to your PC's audio output, never the microphone, and only while a
  music effect or such an animation is in use.
- The arrow buttons copy the frame moved one key left, right, up or down. Paint a column once and press ▶ a few
  times to make it slide across the keyboard.
- **From a starter** gives you a ready-made animation in the brush colour (sweep, pulse, ripple, waterfall or
  rainbow drift) to change into your own. **Use the keyboard's current lighting** copies what the keyboard shows
  right now into the frame.
- **Undo** and **Redo** (Ctrl+Z, Ctrl+Y) step back through your changes. A whole drag of the brush is one step.
- **Export** saves an animation as a file to share, and **Import** adds files other people shared. An import never
  replaces an animation you already have: one with the same name gets a number.
- Every change saves by itself. Pick **Your animation** on the Lighting tab to use one any time; the speed and
  brightness there apply to it, a typing overlay plays on top, and a saved profile remembers which animation it uses.
- Playing costs about as much as a painted layout: one blend of 128 colours per frame, and nothing is sent to the
  keyboard while a frame holds still.

Animations are readable JSON files in `%APPDATA%\RaptorSense\animations`, with keys stored by name like profiles.
They hold only colours and times (plus one word, `beat`, `speed` or `pulse`, if the animation follows the music),
never code, so a shared animation can't do anything else. On import, anything
RaptorSense doesn't recognise is dropped.

**Shared animations:** the [animations page](https://aaronparayil.github.io/RaptorSense/animations.html) plays
animations other people made, right in the browser. **Add to RaptorSense** under one opens the app and adds it, playing,
in one click; **Shared by others** in the Animations tab lists the same ones with an **Add** button each. To put yours
there, export it and fill in the [share form](https://github.com/aaronparayil/RaptorSense/issues/new?template=share-animation.yml).
It's checked automatically, the way the app checks an import (and it must not flash more than three times a second),
and goes up with your name on it within a few minutes. Up to three a day per person; a name with a link or a rude word
in it waits for a person to look first.

## Automations

The **Automations** tab holds rules such as "while VALORANT is open, use my gaming profile, Turbo and Max fans" or
"on battery, use Eco and a dim profile".

A rule can start when:

- **An app is open**, **On battery** or **Plugged in**.
- **Sound is playing.** Pair it with a profile that uses a music effect, and the keyboard dances while something
  plays and goes back to your usual lighting when it stops. Sound counts as playing after three seconds of it, so
  a notification chime doesn't count, and as stopped after fifteen seconds of silence, so the gap between two songs
  doesn't end it. The volume setting makes no difference.
- **Nothing is touched for** a number of minutes: no key, mouse or touchpad use. A film you are only watching
  counts as untouched. The rule ends within a quarter of a second of you coming back.
- **The screen is off**, which follows the screen timeout you set in Windows.

Under **Lighting profile**, **Lights off** turns every key dark without you having to save a profile for it. It
leaves the brightness setting and the light bar alone; to switch the light bar off too, save a profile with the
bar off and pick that instead.

- When a rule ends, everything goes back to how it was before it started, including anything you changed by hand in between.
- If two rules set the same thing, the higher one in the list wins. Each setting is decided on its own, so a lower rule can still set what the higher one leaves alone.
- An app counts as open from when it is running until it closes, so switching to another window doesn't end the rule.
- Quitting RaptorSense also ends the rules and puts the power mode and fans back. If it crashes, or Windows shuts down before that finishes, they can stay as the rule set them.
- The fan safety rules still apply: everything goes through the helper.

Rules are saved in `%APPDATA%\RaptorSense\automations.json`.

## Fans and power modes

Windows lets only administrators change fans, power profiles and the rear light bar, so these go through a small
helper service, `RaptorSense.Helper`. The app itself runs without admin rights and talks to the helper over a local pipe.
The helper accepts only a fixed set of commands (read sensors, set a power profile, set the fan mode, set the light bar,
set the Nitro's keyboard zones), never arbitrary firmware calls.

The service runs as SYSTEM and starts with Windows. Installing it copies it to `C:\Program Files\RaptorSense\Helper`,
where only administrators can change it. Install again to update it to a newer version.

Safety rules, enforced by the helper (tests in `tests/RaptorSense.Tests`):

- It changes fans, power profiles and the light bar only on tested models (the lists in
  `src/RaptorSense.Core/Thermal/LaptopModels.cs`, matched against the model Windows reports): all of them on the
  PH16-71; the fans and the keyboard zones, but not power profiles, on the AN515-57. On any other laptop it only
  reads, and every change is refused before it reaches the firmware. The one exception is the keyboard test: on the
  models listed for it, its owner may change the keyboard's colours, and nothing else.
- Custom fan speeds are at least 25 %.
- At 90 °C in custom mode the fans go to Max until everything is below 80 °C.
- If the sensors can't be read in custom mode, the fans go to Max.
- When the helper stops, the fans go back to Auto. After a crash, it resets leftover custom speeds on its next start.
- Power profiles are limited to the ones the firmware reports, and every change is read back.

### Beside PreySense

[PreySense](https://github.com/hammadzaigham/PreySense) controls fans, power limits and more on Predator laptops. The two
can run together if one of them has the fans. While PreySense runs, RaptorSense does **lighting only**: it leaves the fans,
the power mode and the PREDATOR key alone, automations included. The Performance tab shows this and lets you choose who
has them. PreySense lights the keyboard too, so set your lighting in one app; RaptorSense's effects play over PreySense's.
You don't need RaptorSense's fan control installed for per-key lighting. If it is, note that after a restart it puts
custom fan speeds left over from before back to Auto. A PH16-71 owner has run both without our fan control; the rest of
this hasn't been tried with PreySense yet.

## Command line

The download includes `cli\raptorsense.exe`:

```
raptorsense list
raptorsense run rainbow
raptorsense run spectrum --color 00AEC7 --color2 FF0080
raptorsense builtin wave
raptorsense profile "WASD gaming"
raptorsense animations
raptorsense animation "My sweep" --speed 1.5
raptorsense battery
raptorsense thermal
raptorsense power turbo
raptorsense fans custom 60 70
raptorsense fans auto
raptorsense lightbar FF0000
raptorsense lightbar FF0000 00FF00 0000FF --brightness 60
raptorsense lightbar wave --color 00AEC7
raptorsense lightbar off
raptorsense zones FF0000
raptorsense zones FF0000 00FF00 0000FF FFFFFF
raptorsense zones wave --direction right
raptorsense zones off
```

The `thermal`, `power`, `fans`, `lightbar` and `zones` commands need fan control installed. `lightbar` takes one
colour for the whole bar or three (left, centre, right), or an animation: breathing, neon, rainbow, wave, ripple or
scanner. `zones` is for the Nitro's keyboard: one colour, or four from left to right, or one of the keyboard's own
effects (breathing, neon, wave, shifting or zoom).

## Privacy

RaptorSense has no accounts or telemetry, and sends nothing anywhere. It goes online only when you ask for an
animation someone shared: when you open **Shared by others** in the Animations tab, or press **Add to RaptorSense** on
the website. Then it fetches the website's list or that one animation file from the website's own folder, and sends
nothing but the request. See `src/RaptorSense.Core/Profiles/SharedAnimations.cs`.

So the website's button can open it, RaptorSense registers `raptorsense://` links for your Windows account each time
it starts (no administrator rights; `HKCU\Software\Classes\raptorsense`). Such a link can only name an animation on
the website; it can't point the app anywhere else.

Typing effects need a Windows keyboard hook. RaptorSense uses it only to learn **which key position** was
pressed: it reads the physical scan code, turns it into a lighting cell, and passes the key on untouched. It never
looks at characters and never records or stores anything. The hook exists only while a typing effect is selected.
See `src/RaptorSense.Core/Input/WindowsKeyHook.cs`.

The PREDATOR key and the Fn brightness keys are announced by the keyboard on a channel of their own, separate from
typing. RaptorSense listens only to that channel, which carries nothing else. See
`src/RaptorSense.Core/Input/SpecialKeys.cs`.

Music effects, and animations set to follow the music, read the audio your PC is playing to measure its loudness
per frequency. Nothing is recorded, and it stops listening when no such effect is in use.

Automations that name an app need to know which program is in front. RaptorSense reads only the program's name, compares
it with your rules and forgets it. It doesn't read window titles, or keep a list of what you run. This watching exists only
while such a rule is switched on. See `src/RaptorSense.Core/Automation/ForegroundAppWatcher.cs`.

A "Sound is playing" rule reads one number twice a second: how loud the PC's sound output is, from the meter Windows
keeps for its volume mixer. It doesn't listen to the sound, and can't tell what is playing or which app plays it.
A "Nothing is touched" rule asks Windows how long ago a key or the mouse was last used; it doesn't see which key,
and nothing is hooked. Both exist only while such a rule is switched on. See
`src/RaptorSense.Core/Audio/OutputMeter.cs` and `src/RaptorSense.Core/Automation/InputIdle.cs`.

## Build from source

Needs the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```
dotnet build RaptorSense.slnx
dotnet run --project src/RaptorSense.App
dotnet test --project tests/RaptorSense.Tests
```

To use fan control from a source build, run this from an **administrator** terminal:

```
src\RaptorSense.Helper\bin\Debug\net10.0-windows\RaptorSense.Helper.exe install
```

`RaptorSense.Helper.exe uninstall` removes it. To try the helper without installing, run `RaptorSense.Helper.exe` in an
administrator terminal and keep it open.

To build the download zip: `powershell -ExecutionPolicy Bypass -File scripts\package.ps1`

| Path | What |
|---|---|
| `src/RaptorSense.Core` | Keyboard protocol, HID transport, key map, effects engine, audio analysis, fan safety rules |
| `src/RaptorSense.App` | Avalonia desktop app |
| `src/RaptorSense.Cli` | `raptorsense` command-line tool |
| `src/RaptorSense.Helper` | Elevated service for fans, power and the light bar |
| `tests/RaptorSense.Tests` | Effect, fan-safety and light bar protocol tests |
| `scripts/` | Packaging, and the hardware probes used to map the laptop (`probe.ps1` is read-only) |
| `docs/protocol.md` | Everything known about the hardware, with confidence levels |

## Linux

**A preview, for testing.** It is a separate download, the
[Linux preview](https://github.com/aaronparayil/RaptorSense/releases/tag/linux-preview-2), and the Windows release stays the main one.
What is true today:

- The app, the command-line tool and all the tests build and run on Linux (checked on Ubuntu 26.04).
- **Keyboard lighting** (the per-key Helios keyboard) is written for Linux but has not driven a real keyboard yet.
  It covers the same effects, painted keys, animations and profiles as on Windows.
- **Works, checked without a keyboard:** battery cycles and health, **Start when you sign in**, and starting
  RaptorSense a second time to bring its window back (for desktops that show no tray icons).
- **Not on Linux yet:** music effects, typing effects, fans and power modes, the light bar, the Nitro's 4-zone
  keyboard, automations, and the PREDATOR and brightness keys.

### Testers wanted

Everything above was checked on a Linux without the keyboard, so the first run on a real one is still to come. If you
have a Predator with keyboard `04F2:0117`, `011A` or `0119` (`lsusb | grep -i 04f2` shows it) and run Linux:

1. Download the `tar.gz` from the [Linux preview](https://github.com/aaronparayil/RaptorSense/releases/tag/linux-preview-2) and unpack it. It needs no .NET.
2. Follow `linux/FIRST-RUN.txt` in it: six short steps, about ten minutes.
3. [Send a report](https://github.com/aaronparayil/RaptorSense/issues/new?template=linux-test.yml). It asks for what the steps
   printed and what the keyboard did.

The preview only sends lighting to the keyboard, the same packets as on Windows. It cannot change fans or power: the
part that does that on Windows is not in it. Outside your own settings folder, the one thing it changes on the system
is a udev rule, described below, and only if you run the script that installs it.

### From source

To build and run it yourself:

```
dotnet run --project src/RaptorSense.App
```

`scripts/package-linux.sh` builds a `tar.gz` that needs no .NET. `linux/FIRST-RUN.txt` in it lists what to try first
on a real keyboard.

A normal user may not talk to the keyboard's lighting until a udev rule allows it. This installs the one in `linux/`:

```
linux/setup-keyboard-access.sh
```

It opens only the keyboard's lighting interface, not the ones that carry what you type. Without it, the app says the
keyboard is there but may not be opened.

## Other laptops

If you have a different Predator or Nitro model, the probe helps us add it:

```
powershell -ExecutionPolicy Bypass -File scripts\probe.ps1 -Label mymodel
```

Run it from an administrator PowerShell. It only reads from the firmware and saves a JSON report to `reports\`.
Check the report before sharing it, then attach it to a [laptop report](https://github.com/aaronparayil/RaptorSense/issues/new?template=laptop-report.yml). Until a model has been checked this way,
RaptorSense only reads its fans and power mode.

## Licence

RaptorSense is free software under the [GNU General Public License v3.0 or later](LICENSE). You may use, study,
share and change it. If you distribute it or a modified version, you must give out the full source
under the same licence and keep the author credits. That keeps RaptorSense and every fork of it open and free.

## Credits

Created by [aaronparayil](https://github.com/aaronparayil).

The keyboard protocol and key map come from [TrueSense](https://github.com/Order52/truesense) (MIT),
which mapped this keyboard on the same model and BIOS. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
and the prior-art list in [docs/protocol.md](docs/protocol.md).

Support for more keyboards builds on what these people worked out and shared:

- [hammadzaigham](https://github.com/hammadzaigham), author of [PreySense](https://github.com/hammadzaigham/PreySense) (MIT)
- [shwetankg07](https://github.com/shwetankg07), author of [kbrgb](https://github.com/shwetankg07/kbrgb) (MIT)
- [cleyton1986](https://github.com/cleyton1986), author of [predator-sense](https://github.com/cleyton1986/predator-sense) (GPL-3.0)
- [JafarAkhondali](https://github.com/JafarAkhondali), author of the [Acer Predator Linux module](https://github.com/JafarAkhondali/acer-predator-turbo-and-rgb-keyboard-linux-module) (GPL-3.0)
- [0x7375646F](https://github.com/0x7375646F), author of [Linuwu-Sense](https://github.com/0x7375646F/Linuwu-Sense) (GPL-3.0)

RaptorSense's code for these keyboards is its own, and none of these projects is affiliated with it. The download's `licenses` folder lists the
licence of every library it bundles.
