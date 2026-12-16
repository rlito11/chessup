CHESSUP — GITHUB PAGES EDITION

This is a static, mobile-first chess site. GitHub Pages can host it free from a public repository. Netlify is not required.

UPLOAD TO GITHUB
1. Create a public repository named chessup.
2. Extract this ZIP on your computer.
3. Upload the CONTENTS of the extracted folder to the repository root. Do not upload the outer folder as a nested folder.
4. Confirm index.html, chessup_assets/, README.txt, and STOCKFISH_SETUP.txt are visible at the top level.
5. In GitHub, open Settings → Pages.
6. Under Build and deployment, set Source to “Deploy from a branch”.
7. Select Branch “main” and folder “/(root)”, then press Save.
8. GitHub will publish the site at https://YOUR-USERNAME.github.io/chessup/ . The first publication can take a short while.

UPDATING THE SITE
Upload changed files to the same repository paths and commit them to main. GitHub Pages republishes the site automatically.

WHAT IS INCLUDED
- Dark, mobile-first chess dashboard inspired by the supplied app references.
- Character-based bot picker with 16 opponents: 400, 500, 600, 700, 800, 900, 1000, 1100, 1200, 1300, 1400, 1500, 1800, 2200, 2600, and 3000.
- Original portrait artwork for every opponent.
- Distinct opponent playstyles and human-like think delays. The bot’s clock runs while it is thinking.
- Lessons split into Openings, Checkmates, and Endgames.
- Italian Game, Queen’s Gambit, Sicilian Defense, French Defense, and Ruy Lopez move sequences. The app plays Black’s book replies while you make the White moves.
- Mate-pattern and endgame exercises.
- Game screen, clocks, move navigation, captured pieces, hints, and local profile.

STOCKFISH
The website does not bundle the Stockfish engine binary. To use local Stockfish, add a browser-compatible, single-thread Stockfish.js worker named stockfish.js and the exact matching WASM binary referenced by that worker beside index.html in the repository root. Both must come from the same release. Do not mix builds or use a Node-only package. Commit both files, wait for GitHub Pages to update, then use the game’s Setup → Check for engine files again.

Without those engine files the site remains playable using the built-in, style-aware fallback. That fallback is not Stockfish, and the opponent ratings are practice targets rather than official measured Elo ratings.

NOTES
- The site loads the chess.js browser library from its CDN, so an internet connection is needed for legal move handling, games, and lessons.
- Profile and game history are stored in the browser on the device. Clearing site data can erase them.
- GitHub Pages is static hosting: it does not run a backend or automatically install engine binaries.
