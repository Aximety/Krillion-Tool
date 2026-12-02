# Krillion DeepCut Assistant

A Manifest V3 Chrome extension for [krillion.io](https://krillion.io).

It watches the live prompt card on the daily dive and on unlimited (`/unlimited/classic`), then shows a small in-game HUD with rarer answer ideas, an estimated tier, and one-click copy or paste. It is built to be usable inside the 25-second timer.

Suggestions are estimates, not Krillion’s official answer sheet. You still submit the answer yourself.

## What it does

- Detects the active prompt as the card changes
- Works on the daily dive and on unlimited
- Suggests deeper cuts first (roughly Rare, Deep Cut, One in a Krillion)
- Copy, or paste into the game’s input
- Optional auto-fill of the top suggestion
- Offline catalog for known prompts, including the current daily set and the free endless dive
- Optional Gemini, OpenAI, or Grok key for prompts the catalog does not know
- The API key stays in the extension. The page never sees it

## Install

1. Download or clone this repo.
2. Open `chrome://extensions`.
3. Turn on **Developer mode**.
4. Click **Load unpacked**.
5. Select the folder that contains `manifest.json`. Do not select the zip, and do not select `manifest.json` by itself.
6. Open [krillion.io](https://krillion.io) or [unlimited](https://krillion.io/unlimited/classic) and refresh the tab.

After an update, click the reload icon on the extension card, then refresh the game tab.

## Use

The HUD sits in the corner once a prompt is on screen.

- **Copy** puts the answer on the clipboard
- **Paste** fills Krillion’s answer box. You still hit Dive
- **Refresh** shows the next cuts for the same prompt
- **–** minimizes the panel. **×** hides it until the next prompt

Open the extension popup to set the corner, how many suggestions to show, auto-paste, and an optional model key.

## API key

Leave the key blank to use the offline catalog.

For a prompt the catalog does not know:

1. Open the popup.
2. Pick Gemini, OpenAI, or Grok.
3. Paste a key. It is stored only in `chrome.storage.local` on this browser.
4. Leave the model blank to use the provider default, or type one.

## Tiers

Points follow Krillion’s scale. The extension only estimates them.

| Tier | Points |
|---|---|
| Plankton | 10 |
| Too Clever | 15 |
| Schooler | 30 |
| Rare | 60 |
| Deep Cut | 85 |
| One in a Krillion | 100 |

## Files

| File | Role |
|---|---|
| `manifest.json` | Manifest V3 |
| `content.js` | Finds the live prompt and draws the HUD |
| `content.css` | HUD styles |
| `background.js` | Storage, catalog, and model calls |
| `solver-core.js` | Offline banks and rarity estimates |
| `popup.html` / `popup.js` | Settings |

If Krillion changes its markup, update the prompt and input selectors at the top of `content.js`. The live card is `.ds-card .prompt`.

## Limits

- Known prompts are answered from the offline catalog, with no key and no network call to a model.
- Unlimited includes the free endless dive. A later unlimited prompt that is not in the catalog needs an API key.
- Estimates can be wrong. A rare-looking answer can still score as plankton.

## License

Use it for your own dives. It is not affiliated with Krillion.
