# Dead by Daylight: The Entity's Selection

A single-page web application designed to mathematically ensure fair Killer rotation in _Dead by Daylight_ custom matches. It utilizes a memory-based elimination system to prevent role repetition and structural game fatigue during consecutive matches.

## Core Features

- **Sequential Elimination:** The selected player is dynamically removed from the active pool, and the visual roulette recalculates sector weights in real-time.
- **Visual Extraction Engine:** Features a custom DOM-to-Canvas physics interpolation system where a hook physically extracts the chosen sector from the wheel.
- **Dynamic Resource Pool:** Killer images are randomly assigned from a closed pool without immediate repetition, auto-replenishing when exhausted to prevent rendering errors.
- **Viewport Lock:** Forced single-screen layout (`100vh` with `overflow: hidden`) to simulate a native application environment and prevent layout breakage.

## Strict Setup Structure

This application operates strictly locally via your web browser. No server configuration is required, but **the directory structure is non-negotiable**. Failure to strictly follow this exact file hierarchy will result in broken graphic links and application failure.

Ensure your files are structured exactly as follows:

```text
/ (Your Project Folder)
├── ruleta_dbd.html
└── img/
    ├── swamp.png
    ├── generator.png
    ├── hook.png
    ├── killer1.png
    ├── killer2.png
    ├── killer3.png
    ├── killer4.png
    └── killer5.png
```

## Usage Instructions

1.  Open `ruleta_dbd.html` in any modern web browser (Chrome, Firefox, Edge, Safari).
2.  Input the names of the participating players in the left-side text area. **You must input exactly one name per line.** Blank lines are automatically filtered.
3.  Click **"Select Killer"**.
4.  The application will run the physical animation, declare the Killer, and automatically remove the selected player from the text area for the next spin.
5.  When only one player remains in the list, the system skips the roulette and forces their selection automatically.

## Technical Configuration & Limitations

- **Color Palette:** The roulette sectors use a predefined hexadecimal array optimized for contrast against the dark background. To modify these colors, edit the `colores` constant inside the `<script>` tag.
- **Expanding the Killer Pool:** The application defaults to 5 killer images. If you wish to expand this pool, you must drop the new `.png` files into the `img/` folder and manually update the `baseImagenes` array within the JavaScript logic to include the new file names.
- **Image Formats:** It is strictly recommended to use transparent `.png` files for the assets (`hook.png`, `generator.png`, and the killers) to maintain the integrity of the user interface.
