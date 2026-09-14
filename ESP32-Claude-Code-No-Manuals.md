# Plugging a $20 ESP32 Into Claude Code — No Manuals

**Source video:** [I Plugged a $20 ESP32 Into Claude Code: No Manuals](https://www.youtube.com/watch?v=Zvb01TRY6UY) — Creator Magic (Mike), 22:56

## Summary

Mike, an AI/home-automation YouTuber, tests whether Claude Code alone — with zero manuals, datasheets, or Arduino tutorials — can identify unknown ESP32 dev boards over USB and build working firmware from scratch, purely from natural-language prompts.

Across four boards bought at Micro Center he gets:

- **ESP32-C6** → a live sea-conditions dashboard (Paphos wave height/temperature) pulled from Open-Meteo, animated with a rainbow plasma sky.
- **Waveshare touchscreen board (ESP32D0WDV3)** → a Bluetooth audio spectrum analyzer that visualizes music streamed live from his iPhone.
- **Waveshare ESP32-S3 e-paper** → "Sonic Polaroid": press a button, it records 5 seconds of ambient sound + temperature/humidity, then renders a generative "print" of the moment and talks back.

For every board, Claude Code independently: reads the chip ID over serial via `esptool`, dumps and reverse-engineers the factory firmware to figure out what's currently flashed, proposes a project suited to the board's actual peripherals, backs up the original firmware before overwriting anything, compiles, flashes, and verifies end-to-end. When something looked visually wrong on the physical display, Mike couldn't diagnose it himself — he photographed the screen with his iPhone, dropped the photo into the Claude Code chat, and described the defect in plain words for Claude to fix.

The video is a proof-of-concept that "plug in a random ESP32 board and describe what you see" is now a viable way to do hardware bring-up.

## Prompts used

Setup: created a project folder and launched Claude Code with `--dangerously-skip-permissions`.

**Board 1 — ESP32-C6**
- *"Can you see it first of all? Don't do anything with it. Just tell me if you can see that it's connected."*
- *"What's flashed on it right now?"* (Claude's own suggested follow-up, accepted)
- *"Now you've figured out exactly what this is. Tell me a very cool example project that you could set up on this particular device to show the capabilities of it. Don't want to connect it to the Wi-Fi or anything like that. So a cool funky animation with like rainbows and maybe some real data from the internet like the sea temperature in Paphos or something. That would be quite cool. Do you think you can do it?"*
- Confirmed which physical board it was when Claude asked a clarifying question.
- After the display came out row-shifted: AirDropped an iPhone photo into the chat with *"Yeah, it looks like a little bit of the old image is showing underneath, and it's shifted up a little bit. So the temperature and stuff are cut off as shown in this image. Please fix and sort it out."*

**Board 2 — Waveshare touchscreen board**
- *"I've connected a brand new device via the same USB-C cable. Can you just check it out and tell me what it is and what we might be able to do with it that we couldn't do with the old device."*
- Accepted Claude's auto-suggested project (Bluetooth audio spectrum analyzer) with *"Yes, build it."*

**Board 3 — Waveshare ESP32-S3 e-paper**
- *"Okay, that was fantastic. That was awesome. Last project worked. I've now plugged a new device in. Can you just check and find out what this device is, please?"*
- When Claude asked "Want me to build something on it?": *"Uh yes, build something on it. I'll just say, before you do, give me three ideas of something really cool that we could build that uses most of the features on this board and makes a really cool visual example for my YouTube audience."*
- Picked the "Sonic Polaroid" idea from Claude's three suggestions and had it build that one.
- Another photo-in-chat correction: *"Let's drag and drop the image I've just air-dropped and say, this is the kind of response I'm getting. Does it look good? And also tell me — I think it makes a sound effect. Can you do anything more interesting like make it talk to me or say something funny when it generates the visual as well? If you can, just make sure to upload that change so I can test it out."*

**Pattern:** plain natural language, no code, no library names, no manuals. Identify the board → ask for a demo idea (sometimes with constraints, e.g. "no Wi-Fi") → approve/build → when the physical result looked wrong, drop in an iPhone photo and describe the defect in words instead of diagnosing it himself.

## Investigation / technical findings

For each board, Claude Code's workflow was consistent:
1. Detect the USB serial device and read chip ID / flash ID via `esptool`.
2. Dump the currently-flashed app image and mine it for strings to identify the factory firmware/sketch.
3. Propose a project matched to the board's actual peripherals (mic, e-paper, touchscreen, Bluetooth, etc.), discovered from the hardware probe rather than assumed.
4. Back up the existing firmware before overwriting it.
5. Compile, flash, and verify against a live boot log.

### Biggest pain points

- **Display row-offset bug (Board 1):** the flashed image came out shifted, clipping the temperature readout by 34 pixels — a "classic row-offset landing" bug. Mike had no way to diagnose a pixel-level display issue himself, so he had to photograph the screen and describe it in words for Claude to trace and fix.
- **Orientation bug:** on-screen text rendered vertically because the board was being held with the cable to the right — another visual artifact needing a fix.
- **Low-quality generative output (Board 3):** Claude's own assessment of the "Sonic Polaroid" print was that the structure was real "but it's mushier than it should be," requiring another iteration.
- **Audio/frequency-mapping bug:** while wiring up spoken voice feedback, Claude found and fixed a bug surfaced by the photo-feedback loop.
- **Slow flashing:** one flash took roughly 6–8 minutes, the main "dead time" in an otherwise fast workflow.

The recurring theme: prompting and board bring-up were nearly frictionless, but every "does this look right?" question depended on a manual photograph-and-describe loop, since Claude Code has no direct visual access to the physical hardware.

---
*Wiki page generated from a video analysis (watch-skill) on 2026-09-14.*
