REDLINE — PRINCIPLES OF MARKETING BUILD + HOST DATA MANAGEMENT

FILES
- index.html: updated game, full leaderboard rendering, and Host data-management controls.
- questions.js: 105 Principles of Marketing questions (15 per chapter) and 7 chapter metadata records.
- FIREBASE-RULES-ADDON.txt: Firebase Realtime Database rules additions required for cross-device local-profile reset markers.

HOST DATA MANAGEMENT
1. Sign in through HOST LOGIN using the existing Host process.
2. Open LEADERBOARD.
3. DELETE DATA beside a listed player removes that player's Firebase leaderboard entry and disabled flag. It also writes a private reset marker for that player's Firebase UID. When the same player next starts REDLINE on that device, the local profile (name, question history, totals, best distance, coins and chapter counts) is cleared.
4. RESET ALL GAME DATA requires a two-step confirmation. It clears the leaderboard, disabled-player flags and old individual reset markers, then writes one global reset marker. The current browser's local profile is cleared immediately; other players' local profiles clear the next time they start REDLINE.

IMPORTANT LIMITATIONS
- REDLINE's detailed profile is stored in browser localStorage, not centrally in Firebase. A host cannot directly erase an offline browser's storage. Reset markers make the game clear that local profile the next time it reconnects and starts a run. A device that never reconnects cannot be remotely wiped by a web page.
- Only players with a cloud leaderboard entry appear in the individual-delete list. The game does not currently maintain a separate central directory of every player who has opened it.
- The global reset removes the player data paths used by this code (leaderboard and disabled) and preserves game settings such as meta/leaderboardOpen.
- Add the rules from FIREBASE-RULES-ADDON.txt to the existing Firebase rules before relying on cross-device reset markers. Merge the rules; do not replace the full ruleset.
- Individual deletion and global reset are available only when the permanent Firebase Host identity is authenticated. The in-game Host password by itself does not grant database write access. Configure the existing HOST_FIREBASE_PASSWORD placeholder securely before deployment; never commit a real password to a public repository.

INSTALL
Keep index.html and questions.js in the same folder. Upload both to the same hosting location, then confirm the Firebase rules are updated. The questions.js data format remains compatible with the existing REDLINE loader.
