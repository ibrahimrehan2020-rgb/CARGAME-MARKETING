REDLINE — Principles of Marketing (BSMK1102)

Files
- index.html: supplied REDLINE game updated to render every leaderboard row.
- questions.js: replacement question bank with 105 scenario-based questions (15 per chapter) and 7 chapter metadata records.

Leaderboard fix
The original renderLeaderboard(rows) used rows.slice(0,10).forEach(...), which discarded every sorted row after position 10. The updated function uses rows.forEach(...). refreshLeaderboard() already sorts the complete Firebase snapshot by best distance before calling renderLeaderboard(rows), so all returned entries now render in descending score order.

Validation
- window.QUESTION_BANK has 105 records.
- Each chapter 1–7 has exactly 15 records.
- IDs are unique and sequential (C1-001 through C7-015).
- Every question has the requested fields, four options, a valid answer index, and an allowed difficulty.
- window.CHAPTERS has exactly 7 records.

Keep index.html and questions.js in the same directory when deploying the game.
