# QuestForge — Installable PWA Package

Deploy this folder in under 2 minutes so testers can install **QuestForge** on iOS or Android.

## Files Included
- `index.html` — Complete mobile-first D&D app with embedded artwork
- `manifest.json` — Standalone web app manifest
- `sw.js` — Service worker for faster reloads and offline app shell caching
- `icon-192.png` & `icon-512.png` — Home screen app icons

## Quick Deploy
1. Extract this ZIP.
2. Drag and drop the extracted folder onto **Netlify Drop** (`https://app.netlify.com/drop`), **Cloudflare Pages**, **Vercel**, or push to **GitHub Pages**.
3. Open the generated `https://` link on your phone:
   - **iPhone (Safari):** Tap **Share → Add to Home Screen**
   - **Android (Chrome):** Tap **Menu (⋮) → Install app / Add to Home Screen**

## Default DM Credentials
- **Default DM PIN:** `1234` (unlocks DM screen, Quest Editor, Shop Manager, Monster/NPC Designers, and roll overrides).

## QA Test Checklist
- [ ] Login screen displays Room Code (`QF-XXXX`) and swaps **DM** vs **Journal** tab by role.
- [ ] Players cannot access **DM**, **Edit Quest**, **Shop editing**, or **Map Wall/Fog** controls.
- [ ] Custom hero creation works (**Standard Array** & **Roll 4d6**), and **Passive Perception / Investigation / Insight** update automatically.
- [ ] **Bag & Shop** tracks per-hero gold, transfers GP between heroes, filters by category tab, and deducts limited shop stock.
- [ ] **DM** can edit **Quest** nodes, flip **Group Check** results, arm **Next d20 Override**, and spawn custom monsters/NPCs onto the **Play** grid.
- [ ] **Journal** tab saves/filters/deletes per-hero interactions for Player role.

## Note on Multiplayer Sync
All state saves locally in `localStorage` on each device. Use the **Room Sync Code** (copy/paste) to move campaign state between devices, or connect Supabase Realtime / Firebase Firestore for live real-time multiplayer.
