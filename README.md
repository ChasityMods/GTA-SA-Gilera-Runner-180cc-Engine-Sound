# Gilera Runner 180cc 2-Stroke Sound (GTA: San Andreas & SA-MP)

A MoonLoader Lua script by **Chasity** that brings authentic 180cc two-stroke engine audio to the **Pizzaboy** scooter (ID `448`) in singleplayer and SA-MP.

🔗 **Official Page:** [Download & Video Preview on LibertyCity](https://libertycity.net/files/251477-gilera-runner-180cc-2-stroke-engine.html)

## ✨ Highlights
* **Multi-Layer 2-Stroke Audio:** Combines dyno-recorded samples across idle, low/mid RPM, powerband, and smooth coast-down using dynamic BASS pitch blending.
* **Burnout Revs & Smart Muting:** Supports burnout revving (`Space` + `W` or `S` + `W`) and automatically mutes audio when pausing, exiting vehicles, or typing in SA-MP chat.
* **Aerox 70cc Compatible:** Uses its own audio folder so it runs cleanly alongside the Yamaha Aerox 70cc mod (which covers the Faggio `462`).

## 📦 Installation
1. Ensure **MoonLoader** (with `BASS.dll`) and **ModLoader** are installed on GTA: San Andreas `1.0 US`.
2. Copy `runner180_sound.lua` and the `runner180_sound` folder into `moonloader\`, and place the mute pack folder into `modloader\`.
3. *(Optional)* If using the Aerox 70cc mod simultaneously, comment out `[448] = true,` in `moonloader\scooter_sound.lua`.

## 👏 Credits
* **Author:** Chasity (Do not reupload or sell without permission).
