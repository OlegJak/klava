# Klava: learn English by typing

**🔗 Open: https://olegjak.github.io/klava/**

A typing trainer for learning English: you type English words and phrases and see their translation right away. It also has flashcards, a learn mode, tests and spaced repetition. The interface is in Russian, because the app is made for Russian speakers learning English.

## Features

- Home page with folders and recent modules, a folder page, and a module page with the list of cards and a "Type" button. Every screen has its own address (`#/`, `#/folder/…`, `#/module/…`, `#/module/…/type`, `#/custom`), so Back and bookmarks work
- Your own folders and modules: create, rename, move, delete. In the module editor cards save automatically: term, definition (filled with the translation if left empty), example with translation, explanation; cards can be reordered and deleted. Built-in modules are read-only
- "My words" is a regular module of your own in the "Own" folder: you can edit it, add to it by import, and move cards to your other modules ("Move to module" in the card editor). It cannot be deleted
- A built-in module can be hidden (it goes to a collapsed "Hidden modules" block at the bottom of the folder, where you can restore it) or copied to your own modules so you can edit the copy; the original stays unchanged
- **Flashcards** mode: direction English → Russian or Russian → English, shuffle, flip by click, Space or tap (the back shows the example and explanation), "Know / Don't know" with buttons or the ← → keys, the term read aloud, and at the end a summary and "Repeat unknown"
- **Learn** mode: rounds of up to 7 cards. First a choice of 4 options (keys 1–4), then typing the answer; a card is mastered after two correct typed answers in a row, and a mistake sends it back to the choice step. The check ignores case, punctuation, extra spaces and "ё"; any variant separated by a comma, ";" or "/" is accepted, and text in brackets is optional; one typo counts as "almost". After the answer you see the example and explanation, and "I was right" accepts the answer
- Spaced repetition (Leitner boxes): every answer in every mode is recorded for its direction (Flashcards and Learn use the selected one; typing, dictation and translation into English count as Russian → English). A correct answer on time moves the card to the next box, with reviews after 1, 3, 7, 14 and 30 days; a correct answer before it is due keeps the box; a wrong answer moves the card to box 1 and schedules it for tomorrow. A word is learned when both directions are in box 3 or higher. The module page shows "learned X%", "due for review" and a status dot on each card
- **Test** mode: number of questions, direction and question types (multiple choice, true / false, typed answer), all questions on one page, and at the end a score and a review with mistakes first. Typed answers are checked as leniently as in Learn; answers feed the spaced repetition
- **Match**: up to 6 pairs of terms and translations against the clock, each mistake adds a second, a personal record per module; works with a mouse and touch, and correct pairs feed the spaced repetition
- Home page stats: 🔥 streak of days in a row, answers today, words learned; a "learned" bar on module tiles. Cards can be swiped: right for "know", left for "don't know". Confetti for a good result, toast notifications for actions
- "Review today": the home page shows how many words from all modules are due; the #/today screen lists them (most overdue first, hidden modules excluded) and lets you pick a mode: flashcards, learn or typing. Folders and modules show "due: N"
- On phones and tablets without a mouse the typing modes are hidden, and cards are easy to flip through with one hand
- Import: paste a Quizlet export, columns from a spreadsheet or any list, choose separators (Tab, comma, semicolon, dash or your own), check the preview with duplicates and unparsed lines, and save to a new module or one of your own. Empty definitions are filled with the translation
- Under a phrase there is a "why it is like this" explanation: type of conditional, choice of tense, used to / be used to, prepositions, meanings of phrasal verbs (can be turned off in settings). Explanations live in `NOTES` in `data.js`, and the third element of a lesson phrase is a key from `NOTES` or ready text
- Lessons in the menu, by group: words at three levels (one word per line) and irregular verbs; phrases by level (A1, B1, B2); grammar (Conditionals, Present Perfect, Passive Voice, Reported Speech, Modal verbs, Used to / be used to, "Which tense to choose"); phrasal verbs (dictionary; get; take and put; look, come, go; mixed); situations (airport and plane, train station, café, hotel, shop, doctor, city); Make / Do (expressions, sentences, phrasal verbs); expressions (break, change, turn, draw, cut; adverbial expressions); "My words" and "Own text"
- **Own text** mode: paste any English text and type it
- Translation of the current phrase or word, text-to-speech (Ctrl+Space)
- Ctrl selects the word under the cursor and shows a sentence with it and the sentence's translation; Ctrl again saves the word to "My words" with its translation and an example, the phrase where it appeared. Examples come from the lesson phrases, or from the Tatoeba database if there are none; words that are not in the lessons are translated with Google Translate (needs internet)
- A separate input line above the sample, so the typed text does not overlap the text to type
- A virtual keyboard with finger zones; it can be hidden (Ctrl+K)
- Hover over a word or select a word or phrase to get a panel: 🔊 pronounce, "+ To dictionary" (to "My words", with translation and example), "More phrases" (up to 5 sentences with this word and their translation)
- **Dictation** mode: the phrase is only spoken; type it by ear and press Enter. The correct line appears below, with missing parts highlighted and extra ones struck through (case and punctuation are ignored)
- **Translate into English** mode: only the Russian phrase is shown; type it in English and press Enter, checked the same way as dictation
- In dictation and in "Don't fix mistakes" mode the cursor can be moved with ←/→, Home/End or a mouse click in the input field; a typed letter goes where the cursor is
- At the end of a line, Space or Enter moves to the next one
- **Hardcore** mode: Backspace or Delete erases the whole line, and you have to type it again
- "Don't fix mistakes automatically" option: a wrong letter stays in the line and the cursor moves on; you can fix it with Backspace, but the mistake still counts
- Speed (characters per minute), accuracy, mistakes, personal record
- Light and dark theme
- A warning when the Russian keyboard layout is on
- Sign in with Google to keep modules and progress in the cloud (Supabase) and use them on a phone and a computer; without signing in, everything is stored in the browser. The site can be added to the home screen as an app

## Run

No build needed: open `index.html` in a browser. To check Google sign-in locally, run `node scripts/serve.js` and open http://localhost:8765/.

## Structure

- `index.html`: markup
- `style.css`: styles
- `core.js`: the learning core: module catalog from lessons, "My words", settings, text normalization and the dictation check. It does not touch the page and gets its storage from outside
- `cloud.js`: core storage in Supabase, with the same keys as in the browser ([ADR 0001](docs/adr/0001-supabase-key-value-storage.md))
- `app.js`: the trainer page; takes lessons, "My words" and settings from the core
- `data.js`: lessons (words and phrases with translations); add new lessons here
- `icons.js`: interface icons
- `supabase/schema.sql`: table and access rules; setup steps are in [docs/supabase-setup.md](docs/supabase-setup.md)
- `scripts/`: local server and home-screen icon generator
- `tests/`: core tests

## Tests

Only Node.js is needed, no packages to install:

```
node --test
```
