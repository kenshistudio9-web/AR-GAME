AR WARS BETA — 1v1 ONLINE BUILD

FILES
- index.html: main menu and existing room/lobby flow.
- multiplayer.html: 1v1 battle screen, rear-camera display, hidden front-camera WebRTC stream, face detection, weapons, ammo, hit/damage and score UI.
- solo.html: original solo game file, preserved from the previous package.
- supabase-config.js: browser-safe Supabase URL and publishable key.
- 1v1-database.sql: REQUIRED database additions for match health, weapon ammo, damage and score.

INSTALL
1. Open the Supabase project SQL Editor.
2. Paste the complete contents of 1v1-database.sql and run it once.
3. Upload/replace all files from this ZIP in the root of the existing GitHub Pages repository. Keep the filenames and folder structure.
4. Open the GitHub Pages URL over HTTPS.
5. Create a 1v1 room on one device and join its six-character code on the second device.
6. The room owner presses MAÇI BAŞLAT. Both players press KAMERALARI AÇ and grant camera permission.

CAMERAS
- Rear camera uses facingMode=environment and is displayed as the full-screen background.
- Front camera uses facingMode=user, remains hidden locally, and is sent to the opponent through WebRTC.
- Some phones/browser builds cannot keep both cameras active at once. In that case the game reports the camera error; this is a hardware/browser limitation, not something the website can override.
- Opponent video is peer-to-peer. STUN is configured; some mobile networks require a TURN server.

1v1 GAMEPLAY IN THIS BUILD
- Pistol: 12 rounds, 20 damage, 450 ms fire interval.
- Rifle: 30 rounds, 12 damage, 140 ms fire interval.
- Sniper: 5 rounds, 50 damage, 1100 ms fire interval.
- Reload refills the selected weapon's magazine.
- Face detector checks whether the centre reticle falls inside the detected face box. Damage, ammo and score updates are committed by Supabase RPC functions.
- First to 5 eliminations wins. Eliminated players respawn at 100 HP.

IMPORTANT LIMITATIONS
- This is a playable 1v1 beta implementation, not a certified finished commercial release. Test with two real phones before public use.
- The browser reports the face-hit result to the backend; a modified client could spoof hit reports. Damage/ammo/score transactions are server-side, but anti-cheat-grade hit validation needs a trusted video/vision server.
- This is camera-video gameplay, not ARCore world tracking or world-anchored 3D objects. The existing solo game is preserved separately.
- 2v2 and 4v4 are intentionally unavailable in this build.
- Front-camera video is transmitted live to the opponent. Tell both players clearly and obtain their consent before starting. No video recording is implemented.
