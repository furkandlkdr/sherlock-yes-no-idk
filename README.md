# Evet - Hayır - Alakasız | Detective Board 🕵️‍♂️

A responsive, single-page web application designed for managers/narrators to run "Yes - No - Irrelevant" (similar to Lateral Thinking Puzzles or Black Stories) detective games.

Optimized for **TV/Projector projection** to show players the clues, while providing full control for the game manager via desktop keyboard hotkeys or mobile/tablet touch screens.

---

## 🛠️ Tech Stack
* **HTML5** (Semantic structure)
* **Tailwind CSS** (Noir dashboard aesthetics, glassmorphism, responsive grid)
* **Alpine.js** (Lightweight reactive DOM state & LocalStorage persistence)
* **Web Audio API & Web Speech API** (Synthetic mechanical sounds and Turkish text-to-speech engine)

---

## 🌟 Key Features

### 🖥️ Display Modes
* **Desktop View**: 3 columns representing **HAYIR (No)**, **ALAKASIZ (Irrelevant)**, and **EVET (Yes)**.
* **Mobile/Tablet View**: Clean, vertical chronological timeline feed of clues. Hide folders and titles to prevent screen clutter.

### ⏱️ Real-time Nixie Timer Control
* Beautiful vintage Nixie-tube countdown timer.
* Clicking the timer display opens the **Timer Control Panel** modal where you can play/pause, adjust minutes (`-5`, `-1`, `+1`, `+5`), reset, or type a custom countdown time.

### 📢 Clue Presentation Overlay
* Submitting a question instantly displays it as a giant typewriter card on a fullscreen polaroid overlay.
* Narration can be classified using:
  * **Hotkeys**: `1`/`←` for Hayır, `2`/`↓` for Alakasız, `3`/`→` for Evet. `↑` to undo.
  * **Touch UI**: Huge, finger-friendly buttons inside the overlay.
* Automatically triggers directional slide animations (sliding left for No, down for Irrelevant, right for Yes).
* Accompanied by sound triggers, border flashing, and a **Turkish TTS announcer** read-out.

### 📱 Keyboard & Focus Optimization
* The mobile virtual keyboard collapses synchronously upon question entry to avoid obscuring the viewport.
* Auto-focus is automatically disabled on touch devices to prevent the keyboard from repeatedly popping up.

---

## 📂 Project Directory
```
.
├── docs/
│   ├── sorular.md      # Game questions (Turkish)
│   └── cevaplar.md     # Game answers/solutions (Turkish)
├── index.html          # Main application file
├── README.md           # Project documentation (English)
└── README.tr.md        # Project documentation (Turkish)
```

---

## 🚀 How to Run
1. Clone this repository or download `index.html`.
2. Open `index.html` directly in any web browser, or host it on **GitHub Pages**.
3. No build step or installation required!
