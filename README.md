# Cosmic Bubbles — Improved Grid Build

This build fixes the bubble-grid / projectile placement problems found in the original project.

## Main fixes

- Grid geometry now derives its column count from the staggered bubble footprint so bubbles stay inside the canvas.
- Grid resizing recalculates geometry consistently.
- `pushDown()` updates each bubble's row, column, X and Y together.
- Projectile collision uses small physics sub-steps to prevent fast shots from tunnelling through bubbles.
- A landed bubble attaches only to an empty neighbour of the bubble it actually hit.
- Ceiling shots attach to the nearest available top-row cell.
- Aim preview uses the same landing rules as the real projectile.
- Local fallback landing search is limited to a few neighbouring rings instead of scanning the entire board.
- Hex neighbour / cluster / floating-bubble logic remains intact.

## Run

Open `index.html` in a modern browser.

The project is intentionally dependency-free apart from the Google Fonts loaded by the page.


## Progression & Level Saving

The game now has a Candy-Crush-style level map backed by browser `localStorage`.

- Your unlocked level is saved automatically after clearing a level.
- Completed levels remain unlocked after refreshing or closing the browser.
- Each completed level stores its best score and up to 3 stars.
- Clicking any unlocked level on the map starts that level.
- Failing a level keeps you on that exact level. **Retry Level** restarts the failed level instead of sending you back to Level 1.
- **Level Map** from the game-over or level-clear screen returns to the saved map.
- The map currently displays 50 levels; the gameplay system can still scale beyond the map if expanded later.

### Save key

Progress is stored under `cosmic-bubbles-progress-v2` in the browser's local storage. Clearing site data resets progress.
"# bubble" 
"# bubble" 
"# bubble" 
