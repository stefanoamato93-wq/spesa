# Spesa

Shared grocery list. Firebase Realtime Database, project `groceries-d6616`, node `lists/casa`.

- Repo: `stefanoamato93-wq/spesa` (GitHub Pages)
- Data: `lists/casa/cats/{catId}` = `{ name, order, collapsed, items: { {itemId}: { name, order, need } } }`

## Siri Shortcut "Aggiungi spesa"
1. Richiedi input ("Cosa compro?").
2. URL action: `https://groceries-d6616-default-rtdb.europe-west1.firebasedatabase.app/lists/casa/inbox.json`
3. Ottieni contenuti dell'URL: POST, JSON body `name` = Richiedi input, `source` = `siri`.

The app reads `lists/casa/inbox` when open. Each entry is claimed once with a transaction, then deleted.
"latte, uova e pane" becomes 3 items. Without commas ("acqua pomodori patate", Siri often drops them) `splitSpoken` reads word by word, longest known item first (up to 3 words), skips articles ("il", "le", "poi"...), and keeps neighbouring unknown words together as one new item. A name that matches an existing item (case, accents and the last vowel ignored, so "pomodoro" = "Pomodori") ticks it as "da comprare". Anything else is added, ticked, to the category "Altro" (created if missing).
Entries wait in the inbox until a device opens the app.

## Look
Dark theme copied from the Patagonia app (same `:root` colours, cards, chips, header gradient).
Icons are line SVGs in one `IC` map (24x24, stroke 1.7, no emoji). Each category gets a colour from `PALETTE` (by `order`).

## Moving items (drag and drop)
Every item has a grip (6 dots) on the right. Hold it and drag:
- onto another item: it goes there (same or other category);
- onto a category header: open category = top of it, closed category = end of it;
- onto the "Trascina qui gli articoli" box of an empty (new) category.
Near the top/bottom edge the page scrolls by itself. `moveItem` writes the new `order` values (and moves the item node
between categories) in one multi-path update, then shows an Annulla toast. While a drag runs, `render()` waits.
Tip for a new category: "Comprimi tutte", open only the source category, then drag items onto the new one.

## Moving categories
Each category header has its own grip (6 dots) on the right. Hold it: all categories shrink to bars, drag the bar up
or down, let go. `moveCat` writes every category's `order` in one update, with an Annulla toast. Each category keeps its
colour: the palette index is saved once as `cats/{catId}/color` (old data without it falls back to `order`).

## Folding
The chevron-up button at the end of each category (next to +) closes it from the bottom, so you don't scroll back up.

## Version
`APP_VER` in `index.html`, shown small next to the title. Bump it on every push (V1 -> V2 -> V3).

## Changelog
- V3 (8 Dec 2026): drag categories to change their order (grip on the header); colours stay with the category.
- V2 (7 Dec 2026): dark Patagonia style + line icons; drag and drop items (reorder, move to another or a new category); fold button at the bottom of each category; undo toast at the top.
- V1 (1 Nov 2026): version label next to the title; Siri inbox + spoken lists.
- 1 Nov 2026: Siri inbox (`processInbox`).
- 1 Nov 2026: Siri lists without commas (`splitSpoken`).
