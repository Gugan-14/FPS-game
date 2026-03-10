# WARZONE BROWSER — FPS Game

A fully client-side, browser-based 3D First Person Shooter inspired by Call of Duty Mobile.  
Built with **Three.js**, **Web Audio API**, and vanilla JavaScript. No server or Node.js required.

---

## 🎮 Controls

| Key / Input | Action |
|---|---|
| `W A S D` | Move |
| `MOUSE` | Aim |
| `LEFT CLICK` | Shoot |
| `R` | Reload |
| `SPACE` | Jump |
| `SHIFT` | Sprint |
| `1 / 2 / 3` | Switch weapon (AK-47 / MP5 / DEAGLE) |
| `G` | Throw grenade |
| `ESC` | Pause |

**Mobile:** Virtual joystick (bottom-left), swipe right side to aim, tap 🔫 to shoot.

---

## 🕹 Features

- True first-person camera with head-bob, recoil & weapon sway
- 3 weapons: AK-47, MP5, Desert Eagle (switch with 1/2/3)
- Bullet object pool (60 bullets max) — no GC spikes
- 8 enemy AI bots: patrol → detect → chase → shoot
- Enemy health bars, hit flash, death animation, auto-respawn
- Grenade throwing (`G` key) with splash damage
- Player health, death screen, auto-respawn
- Procedural Web Audio sound effects (no audio files needed)
- Mini-map with enemy positions
- Kill feed and score
- Day/night urban arena with shadows and fog
- Mobile touch controls with virtual joystick

---

## 📁 Project Structure

```
fps-web-game/
├── index.html          ← Entry point
├── style.css           ← All styles + HUD
├── main.js             ← Boot / menu wiring
├── js/
│   ├── audio.js        ← Web Audio procedural SFX
│   ├── controls.js     ← Keyboard + pointer lock + mobile touch
│   ├── bullet.js       ← Object-pooled bullet system
│   ├── weapon.js       ← Weapon configs + first-person mesh
│   ├── enemy.js        ← Enemy AI state machine
│   ├── player.js       ← FPS movement + health
│   ├── ui.js           ← HUD + minimap
│   ├── map.js          ← Three.js geometry builder
│   └── game.js         ← Main game loop orchestrator
└── maps/
    └── map1.js         ← Arena layout data
```

---

## 🚀 Run Locally

Just open `index.html` in any modern browser:

```bash
# Option 1 — Direct open
# Double-click index.html  (works in most browsers)

# Option 2 — Local server (recommended for full feature support)
npx serve .
# or
python3 -m http.server 8080
# then visit http://localhost:8080
```

> **Note:** Pointer Lock API requires a real origin. Double-clicking may not work in Firefox.  
> Use a local server (`npx serve` / `python3 -m http.server`) for best results.

---

## ☁️ Deploy to GitHub Pages

### Step 1 — Create GitHub Repository
1. Go to [github.com](https://github.com) → **New repository**
2. Name it (e.g. `fps-game`) → **Create repository**

### Step 2 — Upload Files
**Option A — GitHub web UI:**
1. Open your new repo → **Add file → Upload files**
2. Drag the entire `fps-web-game` folder contents (all files and `js/`, `maps/` folders)
3. Commit changes

**Option B — Git CLI:**
```bash
cd fps-web-game
git init
git add .
git commit -m "Initial FPS game"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/fps-game.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages
1. In your repo: **Settings → Pages**
2. Under **Source** → select **Deploy from a branch**
3. Branch: `main` / Folder: `/ (root)` → **Save**
4. After ~1 minute, your game is live at:  
   `https://YOUR_USERNAME.github.io/fps-game/`

---

## ⚡ Performance Tips

- The game targets 60 FPS on mid-range laptops
- Bullet pool size is 80 (configurable in `bullet.js`)
- Enemy count is 8 (configurable in `maps/map1.js → enemySpawns`)
- Shadow map resolution is 1024×1024 (configurable in `map.js`)
- Pixel ratio is capped at 2× for performance

---

## 🔧 Extending the Game

**Add a new weapon:**  
Edit `js/weapon.js` → add an entry to the `WEAPONS` object.

**Change map layout:**  
Edit `maps/map1.js` → modify the `buildings` array.

**Add more enemies:**  
Edit `maps/map1.js` → add entries to `enemySpawns`.

**Change win condition:**  
Edit `js/game.js` → `this.totalKills = 20;`

---

## 📜 License

MIT — free to use, modify, and deploy.
