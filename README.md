# 3Dchess

GALACTIC CHESS III — Ultimate Cinematic Edition
Ubuntu: unzip, go into unzipped folder, make install.sh und play.sh executable 
than start installation with command install.sh then play with command  play.sh.

Piece-Controls: click on figure-square and target-square  or drag fom figure-square to target-squaer 

Board-Controls:wheel zoom, arrows left/right rotate, Flip-Button,
      middle tap-click to move board, right tab-click to tilt   

Buttons left side-bar: 

New = New Game, Undo = last move or multiple clicks = last moves, Pause = pause game , Save PGN =  save game.

Choose environment, hologram (only for Star-Wars-Boards not for Walnut amd Emerald), 
music-: and clips not added ,assign clip button to self assign clips to pieces by moving them  
graphics quality (fast, cinematic, ultra) and AI personality playing behaviour (Jedi, Sith, Commander, Rebell)
Capture off/on for capture animations
Camera toggles capture close-ups. 
HOME key restores board start-up position.

Analyse requests a one-second Stockfish analysis.

Assign clip opens an editor: enter UCI move (e2e4, e7e8q) and existing video path;
empty path removes assignment. Video uses ffplay. No official media included.

Graphics profiles change particle density, fog and antialiasing request; automatic
fallback after sustained low FPS. No guaranteed FPS or resolution changes.

Combat uses procedural rigid-body poses, sparks, light and camera motion, not
skeletal animation. Models are enhanced procedural approximations.

XFree86-DGA disabled by Panda3D configuration. If warning persists and game works,
it can generally be ignored. Source syntax checked; graphical runtime not tested.

Sidebar edition: the left 70% is reserved for the 3D scene; controls are on the right. Mouse picking is mapped to the board viewport.

Compact sidebar edition: blue/yellow single-column controls; Zoom + and Zoom - or mouse wheel; wider viewport and closer zoom.

English UI edition: DejaVu Sans Mono Bold is loaded explicitly from the Ubuntu font packages. Sidebar text is no longer horizontally compressed.

Large Text Edition: larger independently scaled sidebar labels, shorter English menu names, original board viewport and zoom retained.

Uniform interface edition: all sidebar controls and popup options share one font scale. Click a menu to open it; select an option, click outside, or press Escape to dismiss. Moving the pointer away does not dismiss it.

TIMED EDITION: choose Unlimited, 5 min, 15 min or 30 min at the bottom of the sidebar. Changing time starts a new game. 

TIMER DISPLAY:
R = Rebels, E = Empire; > marks the side to move. 
Clocks start automatically, stop during animations, videos and Pause. Undo restores the recorded pre-move times and pauses play. GARDE means the side-to-move queen is attacked (CHECK takes priority). Timeout stops play; New restarts. Launch with bash play.sh.

CLOCK HUD EDITION: large clocks and warning text in a dark panel anchored to the upper-left corner of the window. 
Sidebar and clock rules unchanged.

HINTS EDITION: press H or click HINTS ON/OFF to toggle green legal destination squares immediately. The selected square remains cyan; move validation is unchanged. Hints default to ON at launch and retain their setting across new games. The analysis result is now at the top of the sidebar to make room for the new button. H is ignored while the clip editor or a menu is open.

Board v (fourth sidebar menu) or B: choose Walnut or a Galactic environment.

Draw: D or OFFER DRAW. Two-player confirmation; computer uses built-in positional evaluation (including Stockfish mode). Clocks pause during confirmation. New or Undo clears draw.

Emerald: select Board v or press B, then Emerald. Green/orange squares, yellow/Egyptian blue traditional pieces, intensified green/orange squares, deep outer-space background with stars.

Uniform Knights: classic knights use unlit solid side colours on the entire model, including the horse head. Galactic models are unchanged.

Matching knights update: bevelled horse heads use the same colours and scene lighting as the other traditional pieces.

Emerald Space update: only Emerald background changed; Walnut and Galactic environments remain unchanged.

Mouse camera: middle drag pans; right drag orbits horizontally and tilts vertically; Home resets view and zoom. Start drags over the board viewport. Camera dragging is disabled during piece dragging, modal menus and animations.

Mouse input fix: left-click cancels any camera gesture and takes priority for piece selection. Middle/right camera gestures cannot start while the left button is held. Board picking uses the actual window pointer.

Compact clock edition: clock panel width reduced from .85 to .73 (14%); digit size and panel height unchanged. Draw declined notice wraps to two lines.

Final clock: narrower panel (.49), compact R/E labels, clocks wait for first committed legal move. Undo to initial position stops clocks again.

CAPTURED PIECES
White/Rebel captures line up outside the lower-right board edge; Black/Empire captures outside the upper-left edge, in capture order. A second column appears after eight captures. The display follows the 3D camera and updates on undo, new game and environment changes. Zoom out if needed.

CAPTURE SCENE TOGGLE
Emerald is the default environment at launch. CAPTURE ON/OFF in the sidebar toggles cinematic combat scenes for subsequent captures. With OFF, captures commit immediately; captured-piece displays, clocks, and optional assigned video clips continue to work. The setting starts OFF each launch.

Large Board Edition: initial camera distance and Home reset reduced from 12 to 8.5 for a larger board in all environments. Zoom out if pieces or captured-piece rows approach the viewport edges.

30 Degree Edition: startup and Home reset use 30 degrees above the board, distance 7.0 and a raised camera target to bring the near edge toward the bottom. Non-Emerald environments use a wider camera distance factor to avoid clipping. Zoom and pan remain adjustable.

Centered Edition: startup and Home use 30 degrees, distance 7/1.2 (nominal 20% magnification), and a lower centered target at z=.65. Zoom out if needed.
