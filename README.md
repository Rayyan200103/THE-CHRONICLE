# THE CHRONICLES

### An interactive world history timeline — from Ādam AS to the present, read side by side across the world, set against the 13.8 billion years that came before

**By Chaudhry Muhammad Rayyan Shahid**

**▶ Live site: [thechronicles.live](https://thechronicles.live/)**

**🌐 In your language** — the globe at the right of every header reads the whole site in any of 248 languages, Urdu, Punjabi, Sindhi, Pashto and Balochi first. [How it works ↓](#languages)

**📱 Also an app** — installs on iPhone and Android straight from the site, opens full-screen from its own icon, reads offline, and updates itself whenever the site does. [How to install ↓](#the-app)

**📈 Live readership** — the *Engagement Tracker* in the header counts every opening of the site and the app, worldwide, by hour, day, week, month, year and country. [How it works ↓](#the-engagement-tracker)

---

> *"I wish there was a website that could showcase all the major events of history, where a curious person could understand it all by looking at that one platform."*
>
> — the conversation in Norwich, England, on the night of 5 April 2026, from which The Chronicles began

Scroll **down** and the centuries pass. Scroll **across** and you cross the world within a single moment — what was happening in Arabia alongside China, West Africa, Mesoamerica, the Nordic north, the Subcontinent and Europe. Every cell opens into a sourced entry, and where a single cell cannot carry the weight of an event, the timeline opens outward into full companion works of their own.

---

## At a glance

| | The Chronicles |
|---|---|
| **Timeline entries** | 802 sourced entries — 800 on the timeline grid, plus two deep-time overviews (Aboriginal Australia, the first peoples of the Americas) reached through Ask Rayyan |
| **Structure** | 25 sub-categories (columns) in 9 bands — 8 world regions and 1 thematic band |
| **Scale** | 13.8 billion years before Ādam AS · c. 300,000 years of *Homo sapiens* · 5,785 years from Ādam AS (in 2026; the header computes it each year) |
| **Span** | 3800 BCE to the present |
| **Calendar** | Dual — BCE/CE and AH, side by side, so no civilisation keeps time by another's reckoning |
| **Companion documents** | *Before Adam* · *Adam & Hawwa's Lineage* · *Karbala* · *Comparative Religion* · *About the Author* |
| **Search** | *Ask Rayyan* — one search across 922 entries: the 802 of the timeline and 120 sections of the companion documents |
| **Languages** | 248 languages through the header globe, in their own names and scripts; the panel itself speaks 23 of them |
| **Views** | Laptop, phone portrait and phone landscape. All three show the full timeline grid; on a phone held upright it sits beneath the phone's own masthead and search, drawn slightly larger than in landscape, and scrolls freely in both directions |
| **App** | Installable on iPhone, Android and desktop — full-screen, offline reading, automatic updates |
| **Readership** | The Engagement Tracker — live counts by hour, day, week, month, year and country, on a world map |
| **Build** | Hand-written HTML, CSS and JavaScript — no framework, no build step; one free database (Firebase, Spark plan) holds the visit counts |
| **Support** | *Help me run The Chronicles* — Patreon memberships from $3.99 a month, or a one-time gift of any amount from $3 through Gumroad, payable from any country; from Pakistan, any amount in rupees by NayaPay QR or transfer; *The Chronicles Shop* coming soon |
| **Updates** | Weekly — and every update reaches installed apps on their next open |

---

## The repository

```
THE-CHRONICLE/
├── index.html                  The Chronicles — the main timeline            (~3.1 MB)
├── before_adam.html            Before Adam — creation before humanity        (~410 KB)
├── adam_hawwa_lineage.html     Adam & Hawwa's Lineage — the first family     (~455 KB)
├── karbala.html                Karbala — the full sourced account            (~125 KB)
├── comparative_religion.html   Comparative Religion — the traditions         (~590 KB)
├── AboutMe.html                The author                                    (~1.0 MB)
├── privacy.html                Privacy policy — analytics, cookies, the visit counter
│
├── manifest.json               The app's identity — name, icon, colours, shortcuts
├── sw.js                       The service worker — offline reading and automatic updates
├── app/
│   ├── app.js                  The app layer shared by every page — install, offline, updates, visit counting
│   ├── hub.js                  The two header panels — The Chronicles App and the Engagement Tracker
│   ├── lang.js                 The language globe — 248 languages, read through Google Translate
│   ├── consent.js              Google Analytics and the cookie panel (the Measurement ID is set here)
│   ├── support.js              Help me run The Chronicles (Patreon, Gumroad, NayaPay) and The Chronicles Shop panels (the addresses are set here)
│   ├── pay-qr.png              The NayaPay QR code for payments from Pakistan
│   ├── tracker-config.js       The Engagement Tracker's settings — the database address (the only file you edit)
│   ├── cc.txt                  The country answer the Engagement Tracker reads (see _redirects)
│   ├── favicon.svg             The browser-tab icon — vector
│   ├── logo.svg                The Chronicles book — vector master
│   ├── icon-1024.png · icon-512.png · icon-192.png · icon-96.png
│   ├── maskable-512.png · maskable-192.png      Android adaptive icons (circle, squircle, …)
│   ├── apple-touch-icon.png    The iPhone home-screen icon (180 × 180)
│   ├── favicon-64.png · favicon-48.png · favicon-32.png · favicon-16.png   Browser-tab icons, pixel-fitted
│   ├── social-card.png         The preview shown when the link is shared (1200 × 630)
│   ├── card-before-adam.png · card-adam-lineage.png · card-karbala.png · card-comparative-religion.png   The previews for the companion pages
│   ├── screenshot-narrow.png · screenshot-wide.png        Shown in Android's install dialog
│   └── splash/                 14 iPhone launch screens, one per screen size
│
├── sitemap.xml                 The pages for search engines
├── robots.txt                  Crawling rules — search engines and AI services welcome
├── llms.txt                    A plain summary of the site for AI assistants
├── LICENSE                     All rights reserved
├── _redirects                  Netlify: forwards thechronicleslive.netlify.app to thechronicles.live; the country rules for the tracker; security.txt
├── _headers                    Netlify: security rules sent with every page (Content-Security-Policy and others)
├── 404.html                    The page shown for a mistyped or old address
├── security.txt                Where to report a security problem or a fake copy (served at /.well-known/security.txt)
├── .nojekyll                   Tells GitHub Pages to serve the files as-is   (empty)
└── README.md                   This file
```

Every page is a self-contained file: styles, scripts and map geometry are embedded, and the only external request is for web fonts. The app layer — `manifest.json`, `sw.js` and the `app/` folder — sits alongside the pages and adds the icon, installation, offline reading and automatic updates without changing any of their content.

---

## The main timeline — `index.html`

### How it is organised

The world is divided into **nine bands**. The first is thematic — the disciplines that cut across every region. The remaining eight are geographic.

| Band | Columns |
|---|---|
| **Divine Knowledge · International Politics · Philosophy & Discovery** | Prophets & Revelation · Islamic Caliphates & Battles · Islamic Scholarship · Christianity Scholarship & History · Jewish Scholarship & History · International Relations & Politics · Science, Philosophy & Discovery |
| **Middle East** | Arabia & Hejaz · Levant · Persia & Iran |
| **Africa** | North Africa · West & Central Africa · East & Southern Africa |
| **South Asia** | Indian & Pakistani Subcontinent · Sri Lanka, Nepal & Maldives |
| **East & Southeast Asia** | East Asia · Southeast Asia & Pacific |
| **Central Asia** | Central Asia & Steppes |
| **Europe** | Western Europe · Eastern Europe & Russia · Scandinavia & Nordic |
| **The Americas** | North America · Mesoamerica & Caribbean · South America |
| **Oceania** | Australia, New Zealand & Pacific Islands |

A fixed year spine runs down the left edge. It stands inside the same scrolling surface as the events, so the years and the rows always move as one; it is sized to its widest label, so no screen loses a character and none carries dead space. The band names (the 8 world regions and the thematic band) head the grid in a larger type, with the column names beneath them, and both stay in view as you scroll. The timeline always shows the whole of history: any period is reached by scrolling, by the search box on phones, or by asking *Ask Rayyan* (the row of era filters was retired on 7 November 2026, giving the grid that height).

### The cells

Each cell carries a type — Battle, Prophet, Revelation, Caliphate, Dynasty, Madhab/School, Empire, Discovery, Civilisation, Accord/Treaty, Independence, Institution, Geopolitics, Holy Book, Figure or City — and opens into a full entry with both calendars, the narrative, and its sources.

Three families of cells carry their own colour so they read as a set:

- **Emerald** — *★ The Prophets*, the complete prophetic register that heads the Prophets & Revelation column
- **Illuminated gold** — the hadith-compilation corpus, from the earliest written *ṣaḥīfas* to the post-canonical collections
- **Royal purple** — the four schools of Islamic law

### The prophetic register and the globe

The first cell of the timeline holds the register. On the grid it is pinned to the top of the *Prophets & Revelation* column, in the first row shown, so the timeline always opens on it; its own placement date (3800 BCE, just before Ādam AS) and its entry are unchanged. It holds:

- **All known prophets, Ādam AS → Ibrāhīm AS → Muḥammad ﷺ‎** — 44 figures in the traditional chronological sequence, in English and Arabic. The five to whom the Qur'an names a revealed book — Ibrāhīm, Mūsā, Dāwūd, ʿĪsā and Muḥammad ﷺ‎ — are marked as messengers.
- **The complete register** — 48 entries across three tables in Arabic, Hebrew, Greek and English: the 25 named in the Qur'an, 7 whose prophethood is debated, and 16 prophets of the Hebrew Bible.
- **An interactive globe** — genuine Natural Earth coastlines and borders, with terrain banded from the polar ice to the equatorial forest. It carries all 25 Qur'anic prophets as luminous points. Drag to rotate, scroll or pinch to zoom (1× to 7×), and tap a point to open its record: the people sent to, the land as it was then called, where that is today, the language of the message, when, and how the life ended — each with a note on the strength of the evidence. A row of chips flies directly to any prophet.

### The masthead

Under the title and byline, three lines state the project in numbers:

- **The scale of time** — *13.8 billion years before Adam → c. 300,000 years of Homo sapiens → 5,785 years from Adam*. The years from Adam are computed on every visit from the date the timeline gives him (3760 BCE, following the traditional Hebrew reckoning; the span to year *Y* CE is *Y* + 3760 − 1, as there is no year zero), so the figure is always current.
- **The structure** — 8 world regions + 1 thematic band · 25 sub-categories · the number of entries · the dual calendar. Columns, regions and entries are counted from the data that draws the grid.
- **The dating note** — *Some dates are tentative/approximate and are updated as the research confirms their accuracy.*

Beneath them, three links of equal size open the companion works: **Before Adam · Adam's Lineage · Comparative Religion**. On narrow phones each label sits on two lines so the three stay one size.

At the far left of the masthead sit two cells: **The Chronicles App** (how to install it, the link to share, a QR code) and **The Chronicles Engagement Tracker** (the live readership, with the running total on the cell itself). At the far right, mirroring them, sit **Help me run The Chronicles** (Patreon memberships and one-time gifts) and **The Chronicles Shop** (coming soon). On phones the four cells sit in two rows of two above the title.

The timeline stands on a deep wine ground; the column-header strip stays near-black so every region keeps its true colour.

### Moving through it

- **The overture** — the opening page: a night sky of more than a thousand stars over a dark chocolate-and-wine ground. Stars bloom where you click, and constellation lines surface as the cursor passes. *Tap for Introduction* opens the full origin story. Scrolling down through it and then once more lifts the overture away: the mouse wheel or trackpad, the keyboard (↓, Page Down, Space, Enter), or a finger — on a phone or tablet the overture follows the finger as it rises and settles back if released early. Two-finger zoom and Ctrl/⌘-zoom are always left to the browser.
- **Scroll to see the world** — a compass at the right edge of the screen, directly above *Ask Rayyan* and aligned with it, with an arrow on each side. Tap to move one screen; press and hold to glide continuously in that direction. The same in every view.
- **Go to a period** — the corner above the years opens a list of periods, from the beginning (Adam AS) to the newest entries, and takes the reader straight there. Nothing is filtered; the timeline stays whole.
- **Take hold of the timeline** — with a mouse, press on the grid and pull it in any direction; let go while moving and it glides to rest. A click on a cell still opens it. The wheel, the trackpad, a finger and the arrow keys work as before, and the keys work as soon as the opening page lifts.
- **The place is kept** — a page that is reloaded opens where the reader had reached (kept in the tab only, forgotten when it closes).
- **Escape closes the entry** — as does the ✕, a click outside it, or the back button: an open entry is one step in the browser's history, so the phone's back gesture or button (and the installed app's back) returns to the timeline rather than leaving the site.
- **Ask Rayyan** — see below.

---

## Ask Rayyan

A search assistant that reads the whole corpus at once: all 802 timeline entries and 120 sections of the five companion documents (*Before Adam* 34, *Adam & Hawwa's Lineage* 36, *Comparative Religion* 33, *Karbala* 14, About the Author 3) — 922 in total. It answers the common and the uncommon questions on the lineage too: whether the children of Adam married one another, what *Bihar al-Anwar* records, Qabil and Habil, Shith, the ten fathers to Nuh, every prophet's name in four languages.

Ask in plain words and it returns the best-matching entry, says where in the site it lives, quotes the relevant passage, and lists every other place the subject is covered. Results from the companion documents link straight to the exact chapter.

Where a question falls outside everything The Chronicles holds, it says so plainly and points to Claude and the specialist literature instead.

**How it works:** Ask Rayyan runs entirely in the reader's browser. It is a weighted keyword and synonym search over the site's own text — not a language model. No question is sent anywhere.

---

## The companion documents

*Before Adam* and *Comparative Religion* are published by **THE CHRONICLES in collaboration with Polyhistors Institute**, written by **Ahmad Maaz Ali** and **Chaudhry Muhammad Rayyan Shahid**.

### Before Adam — `before_adam.html`

*A prelude to history.* Everything that unfolded before humanity was placed on the earth: 13.8 billion years of cosmic, geological and human history, read alongside the Qur'an, Hadith and the Bible.

| Chapters | Movement |
|---|---|
| 1 – 6 | **The unseen** — Allah before all creation; the Pen and the Preserved Tablet; the Throne, the waters and the seven heavens; the angels; the jinn; Iblis |
| 7 – 10 | **The cosmos** — space, time and first matter; first light; the forging of the elements in the stars; the earth takes shape |
| 11 – 19 | **The earth prepared** — the six stages; water and first life; the four eons; from one cell to many; the great diversification; the five great extinctions; the hominin line; the threshold of mind |
| 20 – 27 | **Ādam AS** — was there mankind before Ādam; the announcement of the *khalīfah*; the clay; the breath, the names and the prostration; Ḥawwāʾ AS; the Trust, the Tree and the descent; where they landed; the lineage to Nūḥ AS |
| 28 – 32 | **The reckoning** — the two accounts side by side; where scholars genuinely differ; other traditions; the full correlated timeline; conclusion |
| — | **Evidence tiers and the full bibliography** |

### Adam & Hawwa's Lineage — `adam_hawwa_lineage.html`

*How one couple became humanity, and how the prophets descend from them.* By **Chaudhry Muhammad Rayyan Shahid**. It opens with the direct answer, then weighs every serious account, each tradition's narrations graded by that tradition's own criteria, in five evidence tiers. Opened from **Adam's Lineage** in the timeline's header.

| Part | Chapters |
|---|---|
| — | **The direct answer** — what is certain, what is not stated, the strongest case, the serious minority, what is rejected, and the question of sin |
| I · The First Pair | 1 – 5: created, not born; which garden; three readings of Hawwa AS created "from it"; the tree, the slip and the return; the descent and the first union |
| II · The Question | 6 – 8: the problem stated precisely; Account A (twins of different pregnancies, then the prohibition); Account B (wives from Paradise and the jinn) |
| III · *Bihar al-Anwar* | 9 – 11: all forty-four narrations of volume 11, chapter 5, as a filterable dossier; where they contradict; what al-Majlisi himself said |
| IV · The Verdict | 12 – 14: weighing the evidence; sin, law and the sanctity of the line; the answer, graded |
| V · Misconceptions | 15: eighteen claims, checked |
| VI · Two Books | 16 – 17: the Qur'an and Genesis theme by theme, and where they contradict |
| VII · The First Sons | 18 – 20: Qabil and Habil; Shith AS, *Hibat Allah*; the death of Adam AS |
| VIII · Ten Fathers | 21 – 24: Adam to Nuh; the lines of Shith and Qabil; how two became millions (a growth calculator); Nuh AS, the second beginning |
| IX · The Prophetic Line | 25 – 30: Nuh to Ibrahim; the sons of Ibrahim; the House of Israel; the House of Ismaʿil to the Seal; the books revealed; the prophetic era, dated |
| X · Lineage, Mind Map & Register | a vertical, filterable lineage map from Adam AS to Muhammad ﷺ and two centuries of his descendants, with a BCE/CE/AH rail; a register of every figure in English, Arabic, Urdu and Hebrew |
| — | **Evidence tiers and the full bibliography** |

### Karbala — `karbala.html`

The full sourced account of 10 Muḥarram 61 AH / 10 October 680 CE: a mind map and a note on method, then nine parts — the causes; the road to Karbala; the siege; the Day of ʿĀshūrāʾ; the captivity and Yazīd's court; the political aftermath; Shia theological significance and the Imamate; ritual practice; and the Sunni perspective — with family trees, a visual timeline and a quick-sourcing index. Opened from the Karbala cell on the timeline.

### Comparative Religion — `comparative_religion.html`

*The living traditions.* The world's religions in their own vocabulary, with graded sources, in seven parts: *The Field and the Landscape* · *The Abrahamic House — One God, Three Accounts* · *The Dharmic Traditions* · *Older, Newer, and Off the Map* · *Side by Side, and the Case Stated* · *What to Do With All of This* · *Apparatus* — followed by the bibliography.

### About the Author — `AboutMe.html`

The profile of the author.

---

## The sourcing standard

The Chronicles distinguishes what the sources say from what later tradition says about them, and says which is which.

- **Evidence is tiered.** Tier 1 is scripture and *ṣaḥīḥ* hadith; Tier 2 the classical documentary sources; Tier 3 modern critical scholarship and weaker transmitted material; Tier 4 contested claims, cited only with the caveat attached.
- **Hadith are cited with their grade**, not merely their collection — *ṣaḥīḥ*, *ḥasan*, *ḍaʿīf* or *mawḍūʿ* — because the grade belongs to the hadith, not the book.
- **Dates are given as ranges where the evidence is a range.** No scripture dates any prophet before Mūsā AS, and the timeline says so rather than inventing precision. Tentative dates are marked as such.
- **Disputes are presented as disputes.** Where Sunni and Shia readings, or Muslim and Christian ones, genuinely differ, both are stated and neither is resolved in the author's favour.

---

## Languages

A small globe sits at the bottom right of every page's header — on the timeline, *Before Adam*, *Adam & Hawwa's Lineage*, *Karbala*, *Comparative Religion* and *About the Author* — and on the opening screen. It opens a panel of **248 languages**, each shown under its own name and in its own script, searchable in any of them:

| Group | What it holds |
|---|---|
| **Languages of Pakistan** | Urdu · Punjabi (Shahmukhi) · Sindhi · Pashto · Balochi |
| **Also spoken in Pakistan** | Saraiki · Kashmiri · Hindko · Brahui · Shina · Balti · Burushaski · Wakhi · Khowar — listed honestly as *not yet in Google Translate*, with Urdu or Punjabi offered meanwhile |
| **South Asia** | Hindi, Bengali, Punjabi (Gurmukhi), Gujarati, Tamil, Telugu, Nepali, Sinhala, Dhivehi and 20 more |
| **Middle East & Central Asia** | Arabic, Persian, Dari, Turkish, Hebrew, Kurdish, Uzbek, Kazakh, Uyghur and more |
| **Europe & Russia** | Every official language of the European Union and 47 more, from Welsh, Basque and Maltese to Russian, Ukrainian, Tatar and Chechen |
| **East Asia** | Chinese (Simplified and Traditional), Cantonese, Japanese, Korean, Mongolian, Tibetan |
| **Southeast Asia & the Pacific** | Malay (and Jawi), Indonesian, Thai, Vietnamese, Filipino, Burmese, Khmer, Māori, Samoan, Tongan and more |
| **Africa** | 58 languages — Swahili, Amharic, Hausa, Yoruba, Igbo, Somali, Zulu, Xhosa, Wolof, Tamazight and more |
| **The Americas** | Portuguese (Brazil), French (Canada), Haitian Creole, Quechua, Guarani, Aymara, Yucatec Maya and more |
| **Classical** | Latin, Sanskrit, Esperanto |

**How it works.** Choosing a language opens the page through Google Translate's full-page view (`translate.goog`). From then on every page, entry, panel and link the reader opens stays in that language, because Google rewrites the site's own links as the reader moves. *English* returns to the original. The choice is remembered on the device; a returning reader is offered their language in a slim bar, in that language. Google retired its embeddable website-translator widget on 1 October 2026; the full-page view is part of Google Translate itself and needs no key, account or payment. Nothing is sent to Google unless a reader chooses a language.

**The panel speaks the reader's language.** Its own words are hand-translated into 23 languages — English, Urdu, Punjabi (Shahmukhi), Sindhi, Pashto, Arabic, Persian, Hindi, Bengali, Turkish, French, German, Spanish, Portuguese, Italian, Russian, Chinese (Simplified and Traditional), Japanese, Korean, Malay, Indonesian and Swahili — and opens in the reader's browser language.

**What is never machine-translated.** The English original remains the authoritative text, and these stay exactly as written in every language:

- scripture in its original languages — Arabic, Hebrew, Syriac, Greek and the Devanagari originals — so the Arabic of the Qur'an is never re-worded by a machine;
- the published English renderings of scripture quoted in *Before Adam*, *Adam & Hawwa's Lineage* and *Comparative Religion*, which a machine would otherwise re-translate at second hand, and the Arabic, Urdu and Hebrew names of the lineage register;
- every entry's **SOURCES** and the bibliographies, so titles of books and articles can still be found;
- the names of the project, its authors and Polyhistors Institute.

These are marked `translate="no"` in the pages' own HTML and again by `app/lang.js` as each entry opens.

**Right to left.** Urdu, Arabic, Persian, Pashto, Sindhi, Balochi, Hebrew and the other right-to-left languages are set right to left, in Nastaliq type for Urdu, Punjabi (Shahmukhi) and Balochi and Naskh for Arabic, Persian, Pashto and Sindhi, without disturbing the timeline's layout.

**In the app.** Translation needs a connection. In the installed app the translated pages open in Google's translated view; *English* returns to the app's own pages.

## The app

The Chronicles installs as an app directly from the website — no app store, no account, no password. It opens full-screen from its own icon on the home screen: the maroon-and-gold book of The Chronicles.

### Install it

The quickest way: tap **The Chronicles App** at the top of the timeline — it shows the steps for the device you are holding, a one-tap **Install** button wherever the browser offers one, the link to copy or share, and a QR code to carry the site from a laptop to a phone.

**iPhone / iPad** — in **Safari**:

1. Open [thechronicles.live](https://thechronicles.live/).
2. Tap **•••** beside the address bar, then **Share** (on older iPhones, the Share button — the square with the arrow — at the bottom of the screen).
3. Scroll down and tap **Add to Home Screen**.
4. Keep **Open as Web App** switched on, then tap **Add**.

On iOS 16.4 and later, Chrome and Edge on iPhone offer the same option from their own Share menus.

**Android** — in **Chrome**:

1. Open [thechronicles.live](https://thechronicles.live/).
2. Tap **Install** when the invitation appears — or tap the **⋮** menu → **Add to home screen** → **Install** (on some phones the menu says **Install app**).
3. The Chronicles appears on the home screen and in the app drawer.

Edge and Firefox on Android offer the same from their menus.

**Samsung phones: install from Chrome.** Samsung Internet builds its own app package from the site, and on newer Android Google Play Protect blocks that package (*Unsafe app blocked — built for an older version of Android*). Since the 3 November 2026 update the site no longer offers Samsung Internet's installer: Samsung Internet readers see **Open in Chrome**, which opens the same page in Chrome (or Chrome's Play Store page if it is missing), and Chrome installs the app normally. Anyone who saw the warning can tap **Got it**, open the site in Chrome and install from there.

**Laptop** — in Chrome or Edge, click the install icon at the right of the address bar.

The site itself invites visitors to install: after the overture, Android shows an **Install** button (Samsung Internet shows **Open in Chrome**) and iPhone shows the steps with a **Show me** button that opens the full guide. A dismissed invitation stays away for 14 days, and never appears inside the installed app.

### What the app does

- **Opens the whole Chronicles** — the timeline, all 800 cells, the globe, Ask Rayyan and all five companion documents, exactly as on the site.
- **Stays in the app.** Links between the pages — the Karbala cell, *Before Adam*, *Adam's Lineage*, *Comparative Religion*, About the Author — open inside the app rather than throwing the reader out to the browser. About the Author carries a *‹ THE CHRONICLES* button back to the timeline.
- **Reads offline.** All six pages (and the privacy page) are saved on the phone when the app is installed, so the full timeline opens with no connection.
- **Shortcuts (Android).** Long-press the icon for *Before Adam*, *Adam & Hawwa's Lineage*, *Karbala — The Full Account* and *Comparative Religion*.
- **Launch screens (iPhone).** The book appears on the dark ground while the app opens, sized for every iPhone screen from the SE to the Air and the Pro Max.

### How updates reach every phone

The app *is* the website, so there is nothing to update separately:

1. Upload the new files to this repository. Netlify deploys them automatically, usually within a minute.
2. **Every installed app gets the new version the next time it is opened.** Each page is checked against the server on every open; unchanged files are not re-downloaded, changed files come straight through.
3. **An app already open when the update lands** shows a small notice — *A new edition* — with a **Refresh** button.

No one has to reinstall, and nothing in the app files needs to change when the content does. The copies kept on the phone are only a fallback: they are used with no connection, or when the network takes more than six seconds to answer — and even then the new version is fetched in the background for the next open.

### Sharing

A link to the site shared on WhatsApp, X, LinkedIn or Facebook shows a preview card with the book, the title and the byline (`app/social-card.png`); each companion page has its own card (`app/card-*.png`).

---

## The Engagement Tracker

A live readership panel, opened from the header cell **The Chronicles Engagement Tracker**. It refreshes itself every two minutes.

**What it shows**

- **Visits this hour, in the past 24 hours, this week, this month, this year and since launch** — each tile marks how much it has grown while the panel is open.
- **Where readers are** — a dot-matrix world map in which each country lights up in gold as readers arrive from it (small states such as Singapore, Bahrain and Malta appear as markers), with the split by continent.
- **Countries** — every country readers have come from, ranked, with its total, its share, and its visits today and this week. Search by name, sort by most visits, today or A–Z, show one continent at a time, and tap a country (in the list or on the map) to see its rank and figures and to mark it on the map. The European figure carried over from before country-level counting is noted separately; visits whose country could not be read at all are counted in the totals but never listed as a "country".
- **The last 24 hours and the last 30 days** — visits per hour and per day; hover or tap a bar for the exact figure.
- **Insights** — countries reached, the busiest hour (in the reader's own time), the busiest day, the daily average, the share opened in the installed app, and the last 7 days against the 7 before.
- **What readers open, how they arrive (Google, Facebook, WhatsApp, Instagram, LinkedIn, direct…), and on what** — phone, computer or tablet; app or browser.
- **Your visit** — the reader's own opening, confirmed with the country it was counted from — and the next milestone.

**What is counted.** Every opening of any page — website or installed app, anywhere in the world, however many times the same reader returns. Search-engine crawlers and link previews are not counted. Openings made offline in the app are kept on the phone and counted, at the time they happened, once the connection returns.

**Privacy.** No cookies, no names, no identifiers, and no IP address is stored. Each opening adds one to a small set of tallies — the hour, day, week, month and year (in UTC), the country, the page, how the visit arrived, the device class, and app-or-browser. The country is read from the connection: the site's own host (Netlify) answers at `/cc` with a redirect that carries the country code (the rules are in `_redirects`), and the free GeoJS and country.is services are asked at the same moment; the first good answer wins, so an ad-blocker or a slow service never costs the answer. Only if none answers is the country taken from the device's time zone, then from its language setting.

**Where the figures live.** In the site owner's own Google Firebase Realtime Database on the free **Spark** plan — no card, no charges; if the free limits were ever reached the database pauses rather than billing. The database rules allow only one step up at a time on known keys: no one can lower, overwrite or delete a figure.

**A page added later.** The rules list each page's tally by name. *Adam & Hawwa's Lineage* sends its own tally (`p/lineage`) as a second, separate step, so every opening of it is counted in all the other tallies at once, and in its own row of *What readers open* as soon as `lineage` is added to the rules (Firebase → Realtime Database → Rules: under `"p"`, copy the line for `"about"`, change the name to `"lineage"`, and Publish).

**Carried-over figures.** Totals supplied from before live tracking began (30 September 2026) are set in `app/tracker-config.js` and each applies only to the period it describes — the month figure to September 2026, the week figure to the week of 28 September – 4 October, the year figure to 2026; the past-24-hours figure leaves the window one hour at a time over the first day. The charts, pages, arrivals and devices show live-tracked visits only, and the panel says so.

**Switching it on.** Paste the database address into `app/tracker-config.js` (the only line to edit). Until then the tracker is off and its header cell stays hidden. To confirm everything works, open **[thechronicles.live/?tracker-check](https://thechronicles.live/?tracker-check)** — a self-check that tests reading, counting and the security rules against the live database and explains any fix in plain words.

---

## Technical notes

| | Implementation |
|---|---|
| **Stack** | Vanilla HTML, CSS and JavaScript. No framework, no dependencies, no build step. |
| **Hosting** | Netlify, deployed automatically from this repository's `main` branch, served as static files at the custom domain thechronicles.live (DNS on Netlify). The old GitHub Pages address redirects every page to the same page on thechronicles.live. |
| **External requests** | Google Fonts (*Cinzel*, *EB Garamond*, *JetBrains Mono*); once the tracker is on, one small write per opening to the site's Firebase database and one country lookup per visit (the site's own `/cc`, with GeoJS and country.is asked at the same moment). |
| **Map data** | Natural Earth 1:110m land and boundaries, embedded directly — the globe works offline. |
| **Rendering** | The overture sky and the globe are drawn on `<canvas>`, with static layers cached so each frame repaints only what moves. |
| **Performance** | One small script, the *smooth-reading kit*, sits in the head of every page (`window.CHXSmooth`). While the page is being scrolled, everything decorative stands still; the skies are drawn on a single canvas, about 20 times a second and never more than a quarter of the computer's time; ornaments run only while they are on the screen; section positions are read once and kept rather than measured on every step of the scroll. If a computer still cannot keep up, the kit notices and leaves the sky still for the rest of the visit (`html.chx-lite`). The timeline is one scroller: the year spine and the column headers are held by `position: sticky`, empty places in the grid carry no elements (about 7,300 in the page instead of 25,700), and rows are grouped in blocks of sixteen with paint containment. No page uses `backdrop-filter` or animated `blur()`. Measured on a processor slowed fourfold with no graphics card: 57 to 60 frames a second while scrolling on every page. |
| **Responsive** | Three layouts — laptop, phone portrait and phone landscape. |
| **Accessibility** | Keyboard control of the introduction, header compass and globe; the timeline lanes and every wide table scroll from the keyboard; button names match their visible words; ARIA labels and states on interactive controls; `prefers-reduced-motion` respected throughout, and small labels brighten when the reader asks for more contrast (`prefers-contrast: more`). Checked with axe-core (WCAG 2.1 AA). |
| **Browsers** | Current Chrome, Edge, Safari, Samsung Internet and Firefox, on Windows, macOS, Android, iPhone and iPad. Fully supported back to the 2021 versions (Chrome and Edge 87, Safari 14.1 / iOS 14.5, Firefox 78, Samsung Internet 14); older browsers still open every page, with small spacing differences. Screens from 320 px wide. |
| **App** | A Progressive Web App: `manifest.json` for installation (standalone display, maskable icons, shortcuts, install-dialog screenshots) and Apple's home-screen tags for iOS (touch icon, title, status bar, launch screens). |
| **Service worker** | `sw.js`, scoped to the site folder. Network-first for the site's own files, revalidating with the server on every request (`cache: 'no-cache'`), with a six-second fallback to the saved copy and a styled offline screen for pages not yet saved. Google Fonts are cached for offline reading. It registers with `updateViaCache: 'none'`, so a new `sw.js` is never held back by the browser cache. |
| **Engagement Tracker** | `app/app.js` sends one atomic multi-path update per opening (and, from *Adam & Hawwa's Lineage*, a second +1 for its page tally) to the Firebase Realtime Database REST API (`{".sv": {"increment": 1}}` on each tally). `app/hub.js` reads bounded key ranges (`orderBy="$key"`), computes the periods in UTC, applies carried-over figures only to their own periods, and renders the map from Natural Earth country shapes sampled on a 2° grid. Security rules permit only +1 steps on well-formed keys. Offline openings are queued in the browser and sent once, by one tab at a time. |
| **Update notice** | `app/app.js` compares the live page's version tag (Netlify's `ETag`, or `Last-Modified` where a server sends one) with the tag it saw when the page opened — on opening, on returning to the app, on reconnecting and every 15 minutes — and offers *Refresh* when a newer edition is live. |
| **Analytics** | Google Analytics 4 through `app/consent.js`. Visitors whose device uses a European time zone are asked first and Analytics loads only on *Accept*; Google's consent defaults deny Analytics cookies for the EU, EEA, UK and Switzerland by location as a second check; everyone else is counted from the first visit. Advertising storage is always denied. *Cookie settings* in every footer reopens the panel; *Decline* deletes the `_ga` cookies. Nothing runs on the old GitHub Pages address or inside Google Translate's view. |
| **Security** | `_headers` makes Netlify send, with every page: a Content-Security-Policy that lets the browser load scripts, styles, fonts and data only from the site and the services it really uses (Google Fonts, Google Analytics after consent, the Firebase tally, the two country lookups); `X-Frame-Options` and `frame-ancestors` so no other site can show The Chronicles inside a frame; `nosniff`; a referrer policy that shares only the domain; and a permissions policy that switches off camera, microphone, location, payment and USB. HTTPS-only (HSTS) is sent by Netlify. **If a new outside service is ever added** (a font, a widget, an embedded video), its address must be added to `_headers` as well, or browsers will block it. |
| **Search and AI** | Each page carries schema.org JSON-LD (the site and its author on the timeline; an `Article` for each companion document, with its authors). `sitemap.xml` lists the pages, `robots.txt` admits search engines and AI crawlers by name, and `llms.txt` summarises the site for AI assistants. |
| **App icon** | An original vector design — a dark maroon leather binding with gold tooling in the Islamic bookbinding tradition: a sunburst medallion (*shamsa*) with pendants, openwork corner pieces, a banded spine and an eight-point compass rose. Every PNG is rendered from `app/logo.svg`. |

---

## Deploying an update

The repository is the single source. **Netlify** deploys the `main` branch to **thechronicles.live** (domain registered with GoDaddy, nameservers pointed at Netlify) — there is no build step, the files are served as they are. **GitHub Pages** stays switched on only so that old links keep working: every page at rayyan200103.github.io/THE-CHRONICLE forwards the reader to the same page, query and section on thechronicles.live before anything else loads. One upload to GitHub updates the site, the installed apps and the translated views.

**Addresses.** The Chronicles has one official address. Every other address forwards to the same page there, keeping the path, any query and the #section:

| Address | What it does |
|---|---|
| **https://thechronicles.live** | The site |
| www.thechronicles.live | Forwarded by Netlify to thechronicles.live (the primary domain) |
| thechronicleslive.netlify.app | Forwarded by `_redirects` (301, permanent) |
| rayyan200103.github.io/THE-CHRONICLE | Forwarded by the first line of every page's `<head>`, before anything else loads; nothing is counted there |
| thechronicles-live.translate.goog | Google's translated view of the site, opened from the language globe |

1. Open the repository on GitHub → **Add file → Upload files**.
2. Drop in the changed file or files, keeping the file names exactly as they are.
3. Commit to `main`.
4. Wait about a minute for **Netlify → Deploys** to show the new deploy as **Published**. If an update breaks something, open the last good deploy there and click **Publish deploy** to roll back instantly.
5. Check [thechronicles.live](https://thechronicles.live/) in a **private / incognito window** — the browser caches aggressively, and a normal refresh can keep showing the old version.

**Upload the contents, not the folder.** On your computer, open the folder that holds `index.html`, select everything inside it (Ctrl + A on Windows, ⌘ + A on a Mac) and drag that selection onto *Upload files*. Dragging the folder itself creates a second folder inside the repository, and the live site keeps showing the old files. The `app` folder is part of that selection and arrives with everything inside it.

**Files whose names start with a dot or an underscore.** GitHub's drag-and-drop upload can silently skip `.nojekyll`. If it is ever missing from the repository, recreate it with **Add file → Create new file**, name it `.nojekyll`, leave it empty and commit. `_redirects` and `_headers` must also stay in the root.

**`.nojekyll` must stay in the repository root.** It tells GitHub Pages to serve these hand-written files exactly as they are, rather than passing them through Jekyll. Without it, Pages can build the site from `README.md` instead and show this file in place of the timeline. The file is intentionally empty.

**Pages settings:** *Settings → Pages → Build and deployment* should read **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**.

**File names are links.** The pages link to one another by exact file name — `before_adam.html`, `adam_hawwa_lineage.html`, `karbala.html`, `comparative_religion.html`, `AboutMe.html`. Renaming any of them breaks the links to it.

**The app files.** `manifest.json` and `sw.js` must stay in the repository root, next to `index.html` — the service worker only covers the folder it sits in. The `app/` folder must keep its name and its `splash/` subfolder.

**Updating content never touches the app files.** Replace the pages as usual and every installed app picks up the change. Only if the caching logic or the list of saved files inside `sw.js` is ever changed should its `VERSION` line be raised (it is `'v8'` since the 6 November 2026 update, which keeps *Adam & Hawwa's Lineage* for offline reading), so phones discard the old saved copies.

**The smooth-reading kit.** The same block, headed `THE SMOOTH-READING KIT`, stands just before `</head>` in every page. If it is ever changed, change it in all six pages. A new page needs it too if it uses the shared skies or fades.

**Adding a new companion page.** Copy the block between `<!-- ═══ THE CHRONICLES APP` and `<!-- ═══ /APP ═══ -->` from any existing page into the new page's `<head>`, and add the file name to the `PRECACHE` list in `sw.js` (then raise `VERSION`) if it should be readable offline. To give it the same standing as the others (as *Adam & Hawwa's Lineage* has): a link in the header's `.hdr-ba` row of `index.html` (both the laptop and the phone masthead), its sections in the `PAGES` corpus that Ask Rayyan searches, its name in `PAGE_NAMES` (`app/hub.js`) and `pageKey2` (`app/app.js`) with the matching line in the Firebase rules, a shortcut in `manifest.json`, and a line in `sitemap.xml` and `llms.txt`.

---

## Help me run The Chronicles, and The Chronicles Shop

The site stays free; readers can help run it through **Patreon** ([patreon.com/TheChroniclesLive](https://www.patreon.com/TheChroniclesLive)) in three tiers, priced in US dollars and payable from any country:

| Tier | Price | What it gives |
|---|---|---|
| **Reader** | $3.99 a month | Name on the Founding Supporters list; the first 20 Readers are thanked by name on the website |
| **Scholar** | $5.99 a month | Everything in Reader, a monthly research note, a thank-you on The Chronicles' Instagram; the first 10 Scholars vote on the next links and research added |
| **Patron** | $12.99 a month | Everything in Scholar, early previews of new chapters, and a vote on the next topic, research and links across the whole timeline |

- **Where it appears:** two header cells on the right of the timeline's masthead, mirroring the App and Tracker cells on the left — **Help me run The Chronicles** and, beneath it, **The Chronicles Shop** (on phones they sit as a second row under the App and Tracker cells); *Help me run The Chronicles* in every footer; a small floating button on the companion pages once the reader scrolls in; and answers from Ask Rayyan.
- **How the panel is laid out:** a short note on why the site is free, then a bar that stays at the top of the panel while it scrolls, with three buttons: **1 · Monthly (Patreon)**, **2 · Once (any amount, Gumroad)** and **3 · Pakistan (rupees, NayaPay)**. Each jumps to its section, and the bar lights the section being read. Below the three sections: the Founding Supporters, the email for business collaborations, feedback and exclusive sessions, and a *Share the site* button.
- **1 · Monthly:** the three Patreon tiers above, how paying works from any country, joining free or giving a membership as a gift, and a note that Patreon is the most convenient option, with bank details in the reader's own country offered by email if a payment fails.
- **2 · Giving once:** *Prefer to give once?* offers **Any amount** first, then $3, $5 (suggested), $12 and $25, through Gumroad ([thechronicleslive.gumroad.com/l/give](https://thechronicleslive.gumroad.com/l/give)): card or PayPal, no account needed, as often as the reader likes. Each dollar amount opens Gumroad's checkout at that figure (`?wanted=true&price=N`); *Any amount* opens the page itself, where the reader types their own figure (minimum $3).
- **3 · Paying from Pakistan:** opens with *Any amount, once or every month*: the reader chooses the figure in their own banking or wallet app. Two ways to send it: the NayaPay QR code (`app/pay-qr.png`, with a *Save QR* button for scanning from a phone's gallery), and *Tap for payment details*, which shows the account name, IBAN and account number with Copy buttons only when tapped. The details are stored encoded in `app/support.js`, so the IBAN never appears in the page's code for bots to collect. (The account number is also the contact number published on the About page.) For a membership in rupees: Reader 800, Scholar 1,200, Patron 1,500 PKR a month; supporters email a screenshot with their name and tier to thechronicleslive@gmail.com to be added.
- **The Shop** opens a medium panel: *coming soon* — exclusive tickets for global talk sessions (online and in person), bookmarks and exclusive memberships.
- **Links to share:** [thechronicles.live/?support](https://thechronicles.live/?support) opens the site with the Help panel already open; [thechronicles.live/?shop](https://thechronicles.live/?shop) opens the Shop panel.
- **One gentle invitation**, at most once a week, only to readers who have opened three entries (or read a few minutes into a companion work), never over another panel.
- **Settings:** the lines under `SETTINGS` at the top of `app/support.js` — the Patreon address, the Gumroad page with its amounts (`GUMROAD`, `ONCE`, `ONCE_PICK`; keep the lowest amount equal to the minimum set on Gumroad), the Founding Supporters names (only with their permission), the Chronicles email, and `LOCAL_PAY`, the NayaPay account and rupee prices. The `TIERS` list beneath must always say exactly what the Patreon page says.

## Copyright, analytics and privacy

**Copyright.** Every page carries its notice in the footer (on the timeline, in the masthead and on the opening screen): © 2026 Chaudhry Muhammad Rayyan Shahid for the timeline, *Adam & Hawwa's Lineage*, *Karbala* and About the Author; © 2026 Ahmad Maaz Ali and Chaudhry Muhammad Rayyan Shahid for *Before Adam* and *Comparative Religion*. `LICENSE` states the terms: all rights reserved, short quotation with attribution and a link welcome. Each page also names its copyright holder and links `LICENSE` in its head and structured data, so search engines and AI services attribute it correctly; `llms.txt` gives AI assistants the same terms and the form of citation. A passage of 200 characters or more copied from any page carries its source (title, author, address and copyright line) beneath it. `security.txt` gives the address for reporting a security problem, a fake copy of the site, or anyone asking for money in its name, and the Help panel tells readers that The Chronicles never asks for money by message, call, email or social media.

**Analytics.** The Google Analytics property is *The Chronicles* (Measurement ID `G-BKRDH90677`), set on the `GA_ID` line of `app/consent.js`. With no real ID there, the file does nothing. After the first deploy, link the property to Search Console in Google Analytics (Admin → Product links → Search Console links) to see search queries beside visits.

**Privacy.** `privacy.html` describes what is collected. If anything changes (a new service, a donation platform, advertising), update that page and its date in the same upload.

---

## Credits

- **Map data** — [Natural Earth](https://www.naturalearthdata.com/), public domain; converted from the [world-atlas](https://github.com/topojson/world-atlas) TopoJSON distribution (ISC licence).
- **Typefaces** — Cinzel, EB Garamond and JetBrains Mono, with Amiri, Noto Nastaliq Urdu and Noto Serif Hebrew for the scripts of *Adam & Hawwa's Lineage*, via [Google Fonts](https://fonts.google.com/) (SIL Open Font Licence).
- **Engagement Tracker map** — country shapes from [Natural Earth](https://www.naturalearthdata.com/) 1:110m (public domain); city anchors and continents from [GeoNames](https://www.geonames.org/) (CC BY 4.0). Country lookup by [GeoJS](https://www.geojs.io/) and [country.is](https://country.is/).
- ***Before Adam* and *Comparative Religion*** — THE CHRONICLES in collaboration with Polyhistors Institute; Ahmad Maaz Ali and Chaudhry Muhammad Rayyan Shahid.
- **Sources** — the scriptural, hadith, classical and modern works cited are listed within each entry and in the bibliographies of the companion documents.

---

## Author

**Chaudhry Muhammad Rayyan Shahid**

International relations and development professional. Master of Arts (MA) in Global Development, University of East Anglia; Bachelor of Social Sciences in International Relations, Bahria University, Islamabad Campus.

[About the author](https://thechronicles.live/AboutMe.html)

---

*The Chronicles is a never-ending historical platform — to put history into perspective, and the dynamics of the contemporary world into understanding.*

© 2026 Chaudhry Muhammad Rayyan Shahid. All rights reserved. See `LICENSE`.
