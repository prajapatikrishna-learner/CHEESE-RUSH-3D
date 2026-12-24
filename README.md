**A 3D Garden Maze Chase Game**

**First Launch Release (v1.0)**

1. OVERVIEW
--------------------------------------------------------------------------------
Cheese Rush 3D is a standalone single-file 3D browser game built with Three.js.
Guide a white mouse through 100 progressively larger garden mazes (11x11 up to
21x21), collect every cheese checkpoint, grab the Big Cheese, and escape
through the glowing Home Portal while dodging straight-line cat ambushes.

No installation, sign-up, or server backend is required.

Notice: This is the FIRST LAUNCH of Cheese Rush 3D. Major updates are currently
underway to expand and improve the game — see Section 11 for details.


2. INCLUDED FILES
--------------------------------------------------------------------------------
- cheese_rush_3d.html   Main game file (HTML, CSS, 3D rendering, audio, logic)
- cheese_rush_3d.jpg    Cover art image used on the title screen (recommended)
- cheese_rush_3d.png    Higher-size PNG copy of the cover art (optional)
- README.txt            This guide

Tip: Keep cheese_rush_3d.jpg in the same folder as cheese_rush_3d.html so the
cover art appears on the start screen. If the image is missing, the game still
runs cleanly with a text-only title card.


3. HOW TO OPEN / RUN
--------------------------------------------------------------------------------
Option A - Direct Open:
  Double-click cheese_rush_3d.html to open it in any modern web browser.

Option B - Local Web Server (recommended for testing across devices on Wi-Fi):
  Using Python:
    python -m http.server 8765
  Then open:
    http://localhost:8765/cheese_rush_3d.html

Important:
  - An active internet connection is required on load to fetch Three.js (r128)
    from cdnjs.cloudflare.com. Once offline without cache, the game displays an
    "engine unavailable" notice.
  - WebGL must be enabled in your browser.


4. HOW TO PLAY
--------------------------------------------------------------------------------
Goal for every level (1 to 100):
  1. Collect all small cheese wedges (4 to 12 depending on level).
     Each collected cheese acts as a checkpoint: if a cat catches you, you
     respawn at the last cheese you saved (or the start tile).
  2. Once all small cheese are collected, the BIG CHEESE spawns roughly
     10 steps away with a glowing golden ring.
  3. After grabbing the Big Cheese, the HOME PORTAL opens roughly 10 steps
     away. Enter the glowing blue portal to clear the level!

Follow the golden/blue compass ring and arrow around your mouse — it always
points toward your nearest remaining small cheese, the Big Cheese, or the Home
Portal.

Cat Ambushes:
  - Orange cats ambush along straight corridors that have a perpendicular escape
    turn nearby.
  - A pulsing red chevron lane and "!" marker telegraph the cat's exact path
    before it charges. Turn sideways into an intersecting lane to dodge!
  - Cats crash into walls ("bonk") with spinning stars and clear away.
  - If caught, you flash briefly with short invulnerability and return to your
    last saved checkpoint.

Level Progression & Hazards:
  - Levels  1 - 30  : Morning  (bright sunlit garden, gentle pacing)
  - Levels 31 - 70  : Twilight (starry dusk sky, glowing corner lanterns)
  - Levels 71 - 100 : Midnight (dark moonlit night, lanterns, mouse lantern,
                                and floating fireflies)
  - Level 50+       : Fake/decoy orange wobbling cheese traps appear; touching
                      one immediately triggers a cat ambush.
  - Level 80+       : Cat ambushes can spawn two cats at once.

Deterministic Mazes:
  Each level number always generates the same maze layout (seeded PRNG), so
  restarting or replaying a level lets you practice and beat your best time.


5. CONTROLS
--------------------------------------------------------------------------------
Desktop Keyboard:
  - W / A / S / D or Arrow Keys : Move (hold for smooth step repeat)
  - C                           : Cycle camera view (TAIL / TILTED / TOP)
  - M                           : Expand / close the full-screen map
  - R                           : Restart current level (or replay on win screen)
  - Escape                      : Close the expanded map
  - Enter / Space               : Start game (title screen) or Next Level
                                  (win screen)

Camera Modes:
  - TAIL   : Third-person view behind the mouse (movement is relative to the
             direction the mouse faces).
  - TILTED : Elevated angled view of the entire maze (cardinal movement:
             Up = North, Down = South, Left = West, Right = East).
  - TOP    : Straight top-down view of the entire maze (cardinal movement).

Mouse / Touch / Mobile:
  - On-screen D-pad (bottom-right): Tap or hold direction buttons.
  - Swipe gestures anywhere on the canvas to step in that direction.
  - Tap/click the minimap (bottom-left) to expand or collapse the full map.
    The expanded map includes a legend and live cat ambush markers.

HUD Buttons (top bar):
  - Level selector dropdown : Jump to any level (cleared levels show a tick)
  - CAM button              : Cycle camera view
  - Speaker icon            : Mute / unmute synthesized sound effects
  - Restart icon            : Restart the current level
  - Home icon               : Return to the cover / title screen


6. SAVED DATA & RESETTING PROGRESS
--------------------------------------------------------------------------------
All game progress is stored locally in your browser's localStorage under the
key:
  cheese_rush_3d_save_v1

Stored values:
  - currentLevel : Last played level number (1-100)
  - maxUnlocked  : Highest unlocked level number (1-100)
  - camModeIndex : Preferred camera mode (0 = TAIL, 1 = TILTED, 2 = TOP)
  - muted        : Audio mute preference (true / false)
  - completed    : Cleared levels with { bestTime (seconds), bestSteps }

How to reset progress:
  Clear site data / localStorage in your browser settings, or delete the
  "cheese_rush_3d_save_v1" entry in your browser's Developer Tools console:
    localStorage.removeItem('cheese_rush_3d_save_v1');


7. DATA SECURITY & PRIVACY
--------------------------------------------------------------------------------
- No personal data collection: No names, emails, accounts, cookies, analytics,
  advertising scripts, telemetry, or backend servers exist in this game.
- No device permissions requested: No camera, microphone, location, clipboard,
  or notification access is used.
- No unsafe code patterns: The game does not use eval(), dynamic Function
  creation, document.write(), external iframes, or WebSockets.
- Single external request: Loading Three.js (r128) from:
    https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
  When your browser requests this file, Cloudflare CDN receives standard HTTP
  request metadata (such as your IP address, User-Agent, and Referer header).
- Hardening notes for public hosting:
  * Consider adding Subresource Integrity (integrity + crossorigin),
    referrerpolicy="no-referrer", and a Content-Security-Policy (CSP) header or
    meta tag if you deploy the game online.
  * For 100% offline / zero-external-request usage, you can download three.min.js
    locally and update the <script src="..."> path to point to your local copy.
  * If sharing or publishing the cover art images publicly, consider stripping
    any image metadata (EXIF) beforehand.
  * Note: Manually editing localStorage to set "completed" to null can trigger
    a script error; delete the save key to recover cleanly.


8. DEVICE & BROWSER COMPATIBILITY
--------------------------------------------------------------------------------
Supported Browsers & Devices:
  - Desktop & Laptop : Chrome, Edge, Firefox, Safari (Windows, macOS, Linux)
  - Tablets & Phones : Modern iOS Safari, Android Chrome, Samsung Internet

Current Known Mobile / Device Limitations:
  - Narrow portrait phones (around 400px wide or less): The bottom minimap,
    creator badge, and D-pad sit on the same row and may crowd or overlap.
  - Short landscape phones: The title modal does not yet have a dedicated
    short-height layout rule, so cover content may feel cramped vertically.
  - Notches / gesture bars: Safe-area CSS insets (env(safe-area-inset-*)) and
    viewport-fit=cover are not currently configured.
  - Older or low-end mobile GPUs: Soft 2048x2048 shadows and multiple point
    lights (especially in Twilight/Midnight) may lower frame rate.
  - Portrait TAIL view: Three.js uses a fixed vertical field of view (56 deg),
    so corridors appear slightly narrower horizontally on tall portrait screens.
  - WebGL failures: The fallback banner detects a missing Three.js CDN script
    but does not catch WebGL initialization failures or GPU context loss.


9. TROUBLESHOOTING
--------------------------------------------------------------------------------
- "3D Engine Unavailable" banner:
  Check your internet connection or firewall/ad-blocker rules for
  cdnjs.cloudflare.com, then reload the page.

- Black screen / lagging 3D view:
  Confirm WebGL and hardware acceleration are enabled in your browser settings.
  Close unused GPU-heavy tabs if frame rate drops on older devices.

- No sound:
  Click or tap inside the page once (browsers block audio until the first user
  gesture) and make sure the top-bar speaker button is not muted.

- Cover art missing on the start screen:
  Ensure cheese_rush_3d.jpg is in the exact same directory as
  cheese_rush_3d.html with the exact lowercase filename.

- Save data seems corrupted:
  Clear localStorage key "cheese_rush_3d_save_v1" and reload the page.


10. TECHNICAL SUMMARY
--------------------------------------------------------------------------------
- Rendering     : Three.js r128 (WebGL, PCFSoftShadowMap, ACESFilmicToneMapping)
- Performance   : THREE.InstancedMesh for walls, plinths, caps, finials, corner
                  lanterns, hedges, and outer trees; cached shared geometries
                  and materials; per-level disposal of dynamic resources.
- Textures      : Procedural HTML5 Canvas textures (grass, stone bricks, sky
                  gradients with stars, animated chevron warning lane, alert
                  marker).
- Audio         : Procedural Web Audio API synthesizer (zero external audio
                  files).
- Dependencies  : Three.js r128 only.


11. RELEASE STATUS & UPCOMING UPDATES
--------------------------------------------------------------------------------
Status: First Launch (v1.0)

This is the initial public launch of Cheese Rush 3D, and major updates are
actively underway. Because this is an early release, you may encounter minor
visual or layout quirks on certain devices (see Section 8). Future updates will
continue building on the core game, including improvements to mobile/small-screen
usability, performance, security hardening, and new gameplay content.

Tip: Progress saved in your browser (localStorage key "cheese_rush_3d_save_v1")
stays on your device, though future major updates may introduce new save data
fields or format changes.


12. CREDITS
--------------------------------------------------------------------------------
Cheese Rush 3D — Created by Krishna.
Cover art: cheese_rush_3d.jpg / cheese_rush_3d.png.
