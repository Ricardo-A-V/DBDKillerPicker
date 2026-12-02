# Dead by Daylight: The Entity's Selection

A single-page web application designed to mathematically ensure fair Killer rotation in _Dead by Daylight_ custom matches. It utilizes a memory-based elimination system to prevent role repetition and structural game fatigue during consecutive matches.

## Core Features

- **Sequential Elimination:** The selected player is dynamically removed from the active pool, and the visual roulette recalculates sector weights in real-time.
- **Visual Extraction Engine:** Features a custom DOM-to-Canvas physics interpolation system where a hook physically extracts the chosen sector from the wheel.
- **Custom Player-to-Image Mapping:** Supports an optional custom list (`custom_killers.js`) that maps specific player names to custom Killer portraits, with automatic fallback to the default pool for unmapped players.
- **Dynamic Resource Pool:** Default Killer images are randomly assigned from a closed pool without immediate repetition, auto-replenishing when exhausted to prevent rendering errors.
- **Viewport Lock:** Forced single-screen layout (`100vh` with `overflow: hidden`) to simulate a native application environment and prevent layout breakage.

## Strict Setup Structure

This application operates strictly locally via your web browser. No server configuration is required, but **the directory structure is non-negotiable**. Failure to strictly follow this exact file hierarchy will result in broken graphic links and application failure.

Ensure your files are structured as follows:

```text
/ (Your Project Folder)
├── DBDKillerPicker.html
├── custom_killers.example.js
├── custom_killers.js          (Optional - copy from custom_killers.example.js)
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

1.  Open `DBDKillerPicker.html` in any modern web browser (Chrome, Firefox, Edge, Safari).
2.  Input the names of the participating players in the left-side text area. **You must input exactly one name per line.** Blank lines are automatically filtered.
3.  Click **"Select Killer"**.
4.  The application will run the physical animation, declare the Killer, and automatically remove the selected player from the text area for the next spin.
5.  When only one player remains in the list, the system skips the roulette and forces their selection automatically.

## Custom Images List (`custom_killers.js`)

You can assign specific Killer portraits to individual players instead of using random images from the default pool:

1.  Copy `custom_killers.example.js` and rename the copy to `custom_killers.js` in the same folder as `DBDKillerPicker.html`.
2.  Place your custom `.png` portraits inside the `img/` folder.
3.  Edit `custom_killers.js` and map each player name to its corresponding image path inside the `CUSTOM_KILLERS` object:

```javascript
const CUSTOM_KILLERS = {
    'Player 1': 'img/killer1.png',
    'Example Name': 'img/custom_portrait.png'
};
```

### How It Works
- **Case & Accent Insensitive Matching:** Player names are normalized (trimmed, lowercased, and stripped of diacritics/accents), so typing `raul` or `RAÚL` in the text area will still match `'Raúl'` in `CUSTOM_KILLERS`.
- **Automatic Fallback:** If a selected player is not listed in `CUSTOM_KILLERS`—or if `custom_killers.js` does not exist—the application safely falls back to the random default pool (`killer1.png`–`killer5.png`) without errors.
- **Privacy & Local Execution:** `custom_killers.js` is listed in `.gitignore` so personal player names stay private and out of version control. It is loaded via a standard `<script>` tag to avoid CORS restrictions when opening `DBDKillerPicker.html` directly via `file://`.

## Technical Configuration & Limitations

- **Color Palette:** The roulette sectors use a predefined hexadecimal array optimized for contrast against the dark background. To modify these colors, edit the `colores` constant inside the `<script>` tag.
- **Expanding the Killer Pool:** The application defaults to 5 killer images. If you wish to expand this pool, you must drop the new `.png` files into the `img/` folder and manually update the `baseImagenes` array within the JavaScript logic to include the new file names.
- **Image Formats:** It is strictly recommended to use transparent `.png` files for the assets (`hook.png`, `generator.png`, and the killers) to maintain the integrity of the user interface.
