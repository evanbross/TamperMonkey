# Tampermonkey Userscripts

Small [Tampermonkey](https://www.tampermonkey.net/) userscripts that automate chores
I'd otherwise do by hand in the browser: clipping every digital coupon at the grocery
stores I use, sending pages to my own apps, and cleaning up cluttered sites.

Each script is a single self-contained `.user.js` file. Each one's `@updateURL` /
`@downloadURL` points at this repo, so Tampermonkey picks up new versions on its own.

---

## Scripts

### Clip all coupons

Each of these finds every *Clip* button on the store's digital-coupon page, loads the
rest of the list (scrolling, or pressing *Show More*), and clicks the buttons one at a
time with short pauses.

| Script | Site |
|---|---|
| [kroger.user.js](kroger.user.js) | Kroger and Harris Teeter (also tidies Kroger pages) |
| [publix-digital-coupons.user.js](publix-digital-coupons.user.js) | Publix |
| [FoodLion.user.js](FoodLion.user.js) | Food Lion |
| [LowesFoods.user.js](LowesFoods.user.js) | Lowes Foods |
| [Wegmans.user.js](Wegmans.user.js) | Wegmans |
| [CarlieCs.user.js](CarlieCs.user.js) | Carlie C's, including its embedded AppCard frames |
| [bjs.user.js](bjs.user.js) | BJ's Wholesale Club (adapted from a script by *sleevetrick*) |

### Send pages to my apps

| Script | What it does |
|---|---|
| [Manual HTML to Job Hunt App.user.js](Manual%20HTML%20to%20Job%20Hunt%20App.user.js) | Adds a button to job pages on a dozen job boards that sends the page's HTML to my local [Job Hunt Assistant](https://github.com/evanbross/Job-hunt-assistant) for import |
| [Recipe Page to Recipe App.user.js](Recipe%20Page%20to%20Recipe%20App.user.js) | Adds a button to recipe sites that sends the page to my local [Recipe Organizer](https://github.com/evanbross/Recipe-Book) for capture |

Both use `GM_xmlhttpRequest` to post to `localhost`. That gets around the sites'
cross-origin rules without needing a full browser extension.

### Site cleanup and tools

| Script | What it does |
|---|---|
| [Nextdoor.user.js](Nextdoor.user.js) | Hides promoted posts and sponsored ads (including ads inside comment threads), and adds a *Hide* button that mutes a post. The post only disappears after Nextdoor confirms the mute, so hidden posts stay hidden after a refresh. |
| [claude-chat-exporter.user.js](claude-chat-exporter.user.js) | Adds an *Export* button next to *Share* on claude.ai that saves the conversation as Markdown |

### `unknown/`

Older scripts collected from elsewhere (for Amazon, YouTube, LinkedIn, Stack Exchange
and others), kept for reference. Their original authors aren't recorded. They are not
my work and are not maintained.

---

## Installing

1. Install the Tampermonkey extension for your browser.
2. Open a script's **raw** file URL from this repo, for example
   `https://gitlab.com/EvanRoss/tampermonkey/-/raw/main/FoodLion.user.js`.
3. Tampermonkey shows its install page. Click **Install**.
4. Open the matching site. The coupon scripts start on their own, and the others add
   their buttons to the page.

The "send to my apps" scripts expect those apps running locally. Edit the endpoint
near the top of each script if yours is somewhere else.

## Development

Formatting uses Prettier (`.prettierrc`: no semicolons, single quotes, two-space
indent). When you change a script, bump its `@version`, which is a date, so installed
copies update.

---

## License

The scripts I wrote are source-available under the
[PolyForm Strict License 1.0.0](LICENSE), copyright © 2026 ZombieTech LLC. Scripts in
`unknown/` and the original BJ's script belong to their authors. These scripts are not
affiliated with any of the sites they run on.
