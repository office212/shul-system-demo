<!-- Shul System · interactive demo · README
     Screenshots and the drawer recording live in .github/readme/ -->

<div align="center">

<a href="https://office212.github.io/shul-system-demo/"><img src="img/icon.svg" width="76" alt="Shul System logo: a white arch with a gold inner arch on navy"></a>

<h1>Shul System</h1>

<h3>Your whole shul, in one system</h3>

<p>
Software for the gabbaim who run a shul: the screen on the wall, davening times,<br>
the Shabbat bulletin, donations, nedarim and every member's account.<br>
<b>The gabbai updates it once, and everything else follows.</b>
</p>

<p>
<a href="https://office212.github.io/shul-system-demo/"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Open%20the%20live%20demo-f2bc3d?style=for-the-badge" width="300" alt="Open the live demo"></a>
</p>

<p>
<sub>No sign-up · runs in your browser · Hebrew and English · fictional data, nothing is charged or sent</sub><br>
<sub>Want it in your shul's name? <a href="https://office212.github.io/shul-system-demo/#/proposal">Request a personal demo</a></sub>
</p>

<a href="https://office212.github.io/shul-system-demo/#/gabbai">
<img src=".github/readme/demo-dashboard.webp" width="100%" alt="The gabbai dashboard of a fictional shul: join and yahrzeit requests waiting, money collected this month, open balances, shortcuts to payments, nedarim and davening times, a live preview of the shul screen, and the week's ledger">
</a>

<sub>The gabbai dashboard, as it runs in the demo. This repository is that demo: the real screens of the system, on a fictional shul.</sub>

</div>

<details>
<summary><b>עברית</b> · תקציר</summary>
<br>
<div dir="rtl" align="right">

<b>Shul System: כל בית הכנסת, במערכת אחת.</b>

מערכת לגבאים: המסך באולם, זמני התפילה, דף השבת, התרומות, הנדרים והחשבון של כל מתפלל. הגבאי מעדכן פעם אחת, וכל השאר מתעדכן לבד.

המאגר הזה הוא ההדגמה הפתוחה של המערכת: המסכים של המערכת עצמה, עם קהילה ונתונים בדויים. אין בה תשלומים, אימיילים או התראות אמיתיים, והכל נשמר בדפדפן שלכם בלבד.

<a href="https://office212.github.io/shul-system-demo/">לפתוח את ההדגמה החיה</a> · <a href="https://office212.github.io/shul-system-demo/#/proposal">בקשת הדגמה אישית</a>

</div>
</details>

<br>

## A drawer is not a system

Most shuls run on slips of paper, envelopes, a nedarim notebook and whatever the gabbai keeps in his head.
Every change has to be made several times, and when the gabbai changes, the knowledge leaves with him.

Shul System keeps it in one place, so one update reaches the screen, the website, the bulletin and each member's account.

- **Mincha moves.** Today you fix the board at the door, the bulletin and the website, one by one. With the system you change it once.
- **Dues and balances.** Today it is envelopes, cheques and a list of who has paid. With the system every member pays by card from their own account, and the payment records itself.
- **Shabbat nedarim.** Today it is a notebook, and on Motzei Shabbat trying to recall who pledged what. With the system it is one table and one save.
- **Announcements.** Today you print a flyer and hope everyone saw it. With the system you post it once, and it shows on the screen on the dates you choose.
- **Yahrzeits.** Today it is a card of dates that someone has to remember. With the system the family asks, the gabbai approves, and the screen shows it in its week every year.
- **A new gabbai.** Today it is all in the old gabbai's head, and in his drawer. With the system there is access per gabbai, a log of every action and a full backup every night.

<br>

## Six parts that work together

### 1 · A screen that runs itself, on Shabbat too

An always-on board for the TV in the shul: zmanim, davening times with the next minyan marked, a community board and a donation QR code.
At candle lighting it switches to Shabbat mode on its own and stays there until Shabbat ends. Nobody touches it.

<table>
<tr>
<td width="50%"><a href="https://office212.github.io/shul-system-demo/#/tv"><img src=".github/readme/demo-screen-weekday.webp" alt="The shul screen on a weekday morning: davening times with Mincha marked as next, a welcome message on the community board, the day's zmanim and a donation QR code"></a></td>
<td width="50%"><img src=".github/readme/demo-screen-shabbat.webp" alt="The same screen on Shabbat: Shabbat davening times, dedications and hazkarot, candle lighting and Motzei Shabbat times, and no donation code"></td>
</tr>
<tr>
<td align="center"><sub><b>A weekday.</b> The next minyan is marked and the donation code is on screen.</sub></td>
<td align="center"><sub><b>Shabbat.</b> Shabbat times and dedications. The donation code is gone.</sub></td>
</tr>
</table>

### 2 · Change a time once and it updates everywhere

Mincha moved by five minutes? Edit it in one place and the screen, the website and the Shabbat bulletin show the new time.
The editor keeps separate times for weekdays, Erev Shabbat, Shabbat or a single day of the week, with a live preview of the screen beside it.

<img src=".github/readme/demo-times-editor.webp" width="100%" alt="The davening times editor: weekday times such as Shacharit 6:15 AM and Mincha 4:15 PM with edit buttons, an Erev Shabbat group, a live preview of the shul screen and an editor for the screen's Hebrew and English texts">

### 3 · All of Shabbat's nedarim in one table

On Motzei Shabbat the gabbai enters every aliyah in one table and saves once. Each neder becomes a charge on that member's account.
Finance also covers payments and charges with undo, who owes what, receipts, tax letters, an annual report and recurring charges.

<img src=".github/readme/demo-nedarim.webp" width="100%" alt="The Shabbat nedarim table: one row per aliyah, from Petichat Haheichal to Shevi'i, each with a member picker and an amount in dollars">

### 4 · Every member has an account on their phone

Members see their balance, every charge and every payment, and pay by card from the account. Nobody chases balances.
From the same account a family requests a yahrzeit, and once the gabbai approves it the screen shows it every year.

<table>
<tr>
<td width="33%"><img src=".github/readme/demo-phone-account.webp" alt="A member's account on a phone: a balance due of 360 dollars, a Pay by card button and a list of charges and payments"></td>
<td width="33%"><img src=".github/readme/demo-phone-website.webp" alt="The shul's website on a phone: a welcome headline, buttons for davening times, donating and directions, and this Shabbat's parasha"></td>
<td width="33%"><img src=".github/readme/demo-phone-finance.webp" alt="The gabbai's finance screen on a phone: card payments waiting to be recorded, a member search and large buttons for recording a payment, Shabbat nedarim and who owes"></td>
</tr>
<tr>
<td align="center"><sub><b>The member</b> sees a balance and pays it.</sub></td>
<td align="center"><sub><b>A visitor</b> finds times and directions.</sub></td>
<td align="center"><sub><b>The gabbai</b> records a payment from the phone.</sub></td>
</tr>
</table>

### 5 · A website for the shul, with online donations

A home page with this Shabbat's times, directions and contact, and a donation form for card, Apple Pay and Google Pay with an option to cover the fee.
New families send a join request and the gabbai approves it. Every text on the site is editable in Hebrew and English.

<table>
<tr>
<td width="50%"><img src=".github/readme/demo-website.webp" alt="The sample shul website: a welcome headline, this coming Shabbat's candle lighting at 4:15 PM, and links to the screen, davening times, donations and joining the community"></td>
<td width="50%"><img src=".github/readme/demo-donate.webp" alt="The donation form: amounts of 18, 36 and 100 dollars, a checkbox to cover the processing fee, Apple Pay and Google Pay buttons and card fields"></td>
</tr>
</table>

### 6 · The gabbai changes, and nothing gets lost

Each gabbai gets their own access: finances, content and times, or both. A member sees only their own account.
Every action is written to an activity log, and a backup can be downloaded at any time.

<img src=".github/readme/demo-permissions.webp" width="100%" alt="The gabbaim and permissions screen: a list of users with a role selector for each, such as finance gabbai, content gabbai or member, and a form for sending a message to everyone">

<br>

## See it in action

**The gabbai's drawer.** The demo also tells the story with a drawer of seven things every gabbai knows.
Pick one up and the running system shows what replaces it. Here, a slip of paper moves Mincha by five minutes.

<div align="center">
<a href="https://office212.github.io/shul-system-demo/#/drawer">
<img src=".github/readme/demo-drawer.gif" width="92%" alt="A recording of the gabbai's drawer: the drawer opens, the slip with the new Mincha time is picked up, and the system moves Mincha by five minutes while the shul screen beside it follows">
</a>
</div>

**It looks like your shul.** The design is a separate layer over the same system. The demo ships fourteen example designs, and each one restyles the screen, the website, the member account and the gabbai system.

<table>
<tr>
<td width="50%" align="center"><img src=".github/readme/demo-design-heichal.webp" alt="The shul screen in the Heichal design: black with gold lettering"><br><sub><b>Heichal</b></sub></td>
<td width="50%" align="center"><img src=".github/readme/demo-design-techelet.webp" alt="The shul screen in the Techelet design: white with sky blue"><br><sub><b>Techelet</b></sub></td>
</tr>
<tr>
<td align="center"><img src=".github/readme/demo-design-warm.webp" alt="The shul screen in the Warm design: sand and clay with rounded shapes"><br><sub><b>Warm</b></sub></td>
<td align="center"><img src=".github/readme/demo-design-parochet.webp" alt="The shul screen in the Parochet design: wine red with gold"><br><sub><b>Parochet</b></sub></td>
</tr>
</table>

**The bulletin writes itself.** The Shabbat bulletin is built from the zmanim and the davening times, ready to print or show on the screen.

<img src=".github/readme/demo-bulletin.webp" width="100%" alt="The Shabbat bulletin editor: Hebrew and English titles, the Erev Shabbat and Shabbat times taken from the zmanim, and a print preview of the finished bulletin">

<br>

## How it works

```mermaid
flowchart LR
    G(["The gabbai changes Mincha, once"]) --> S["Shul System"]
    S --> T["The screen in the shul"]
    S --> W["The shul website"]
    S --> B["The Shabbat bulletin"]
```

1. **The gabbai enters it once.** A davening time, a neder, an announcement, a payment.
2. **The system carries it everywhere it belongs.** The screen, the website, the bulletin and the member's account.
3. **Members see their own part on their phone.** Their balance, their yahrzeits and the shul's announcements.

<br>

## Try it in two minutes

1. **[Open the live demo](https://office212.github.io/shul-system-demo/).** There is nothing to install and no account to create.
2. **Press "What to try?"** in the bar at the bottom. It offers five guided tasks, each opening the right screen in the right role:
   record a payment, change a davening time, enter Shabbat nedarim, see it as a member, post to the screen.
3. **Switch "Viewing as"** to see the same shul as a visitor, a member, a finance gabbai, a content gabbai, the administrator or a new applicant.

You can press anything. **Reset** in the same bar restores the fictional data.

To run it on your own machine, serve the repository root with any static server:

```bash
git clone https://github.com/office212/shul-system-demo.git
cd shul-system-demo
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. The only requirements are Python 3, or any other static file server, and a browser.

<br>

## What is real here, and what is not

This repository is a **sales demo**, not the product's source code. Read it with that in mind.

- **The screens are the system's.** [`FEATURE-MAP.md`](FEATURE-MAP.md) maps every capability shown here to its place in the production repository, which is separate and not part of this one.
- **Nothing is charged or sent.** The donation form and the wallet buttons are simulated, and notifications only appear on screen. "Request a demo" prepares an email in your own email app. The site itself sends nothing.
- **The data is fictional and stays in your browser.** The shul is "Kehillat Nachalat HaEmek". Everything is kept in `localStorage`, with no backend and no keys.
- **The zmanim are fixed.** They are realistic values for one demo week, not a live calendar.
- **Three parts of the real system are not simulated here:** the gabbai app for Android phones, printing on the shul's printer from anywhere, and remote control of the screen.
- **The demo needs a network connection for its fonts,** which are served from Google Fonts.

<br>

## Questions

<details>
<summary><b>What does it cost?</b></summary>
<br>

The system is offered as a monthly subscription. There is no price list in this repository: the proposal depends on what your shul needs, so it comes together with a personal demo. [Asking for one](https://office212.github.io/shul-system-demo/#/proposal) commits you to nothing.

</details>

<details>
<summary><b>Is the demo the real system?</b></summary>
<br>

It shows the system's own screens on a fictional congregation. It is a browser-only reproduction with no server behind it, so payments, emails and notifications are simulated. See [what is real here](#what-is-real-here-and-what-is-not).

</details>

<details>
<summary><b>What happens to the screen on Shabbat?</b></summary>
<br>

At candle lighting the screen switches to Shabbat mode on its own and stays that way until Shabbat ends. Announcements leave it, and the Shabbat times show from Thursday noon.

</details>

<details>
<summary><b>Can it be fitted to our shul?</b></summary>
<br>

The logo, colors, fonts, language and every word on the website, the screen and the bulletin are set in your shul's identity, and so are the charge and neder types and the gabbaim's permissions. The scope is agreed before work begins. Developing entirely new capabilities is not automatically included.

</details>

<details>
<summary><b>Who can see the financial data?</b></summary>
<br>

Only those given access. In the real system sign-in is with a Google account, and the administrator decides what each gabbai can open: finances, content and times, or both. A member sees only their own account.

</details>

<details>
<summary><b>Is it in Hebrew or English?</b></summary>
<br>

Both. Every screen, the website, the shul screen and the Shabbat bulletin are available in Hebrew, right to left, and in English. The demo opens in Hebrew, and the language switch is in the top bar.

</details>

<details>
<summary><b>Can I use or reuse this code?</b></summary>
<br>

The repository has no license file, so no permission to copy, modify or redistribute the code is granted. You are welcome to use the hosted demo. For anything else, ask through the [demo request page](https://office212.github.io/shul-system-demo/#/proposal).

</details>

<details>
<summary><b>Can I contribute?</b></summary>
<br>

The repository defines no contribution process. If something in the demo is broken, [open an issue](https://github.com/office212/shul-system-demo/issues).

</details>

<br>

## Under the hood

Plain HTML, CSS and JavaScript, with no build step, no backend and no package manifest. It is hosted on GitHub Pages from the repository root.

<details>
<summary><b>Every address in the demo</b></summary>
<br>

**Experience pages**

| Address | What |
|---|---|
| `#/` | The home page: the offer, the six parts of the system running live (the screen, davening times and bulletin, finance and nedarim, the member account, website and donations, permissions and backup), today versus with the system, getting started, make it yours, try it, questions, contact |
| `#/drawer` | The gabbai's drawer: seven objects (davening times, dues, Shabbat nedarim, a flyer, yahrzeits, the screen, the keys to roles and backup); each one, picked up, opens the live system that replaces it; what else is included; try it; make it yours (the shul's name and a design, live); contact |
| `#/proposal` | Personalized demo and proposal request |

**Screens**

| Address | Who | What |
|---|---|---|
| `#/site` | Everyone | Shul website: welcome, this Shabbat's times, quick links, about, contact, directions |
| `#/tv` | Everyone | Always-on TV screen: zmanim, davening times, community board, Shabbat mode, Netz countdown, parasha line, brightness, remote refresh |
| `#/times` | Everyone | Daily zmanim, davening times, Shabbat times, candle lighting, Shabbat ends, Rabbeinu Tam, the week grid |
| `#/donate` | Everyone | Donation form: card, Apple Pay, Google Pay, dedication note, cover-the-fee option, tax receipt note |
| `#/thanks` | Everyone | Thank-you page with the emailed receipt |
| `#/join` | Signed in, not a member | Join request, pending, declined (send again), welcome |
| `#/me` | Congregant | My balance, pay by card, payments and charges, family yahrzeits, announcements (the statement and CSV are on the gabbai's member card, `#/finance/m/<id>`) |
| `#/gabbai` | Gabbaim | Gabbai home: tiles by role, alerts, live TV preview, recent actions |
| `#/gabbai/tv` | Content gabbai, super admin | Davening times editor, TV texts, brightness and remote refresh (super admin) |
| `#/gabbai/content` | Content gabbai, super admin | Announcements, mazal tov, flyers, dedications, hazkarot, yahrzeits, member yahrzeit requests, weekday and Shabbat preview |
| `#/gabbai/shabbat` | Content gabbai, super admin | Printable Shabbat bulletin, show on screen, Shabbat Shalom to the community (super admin) |
| `#/finance/...` | Finance gabbai, super admin | Home, payment and charge, Shabbat nedarim, who owes, members and join requests, member card, card payments inbox, tax letters, annual report, recurring charges |
| `#/backup` | Finance gabbai, super admin | Backup status, download, restore dry run (super admin) |
| `#/admin` | Super admin | Users and roles, broadcast notification |
| `#/gabbai/activity` | Super admin | Activity log |
| `#/gabbai/landing` | Super admin | Landing page texts editor |
| `#/gabbai/settings` | Gabbaim | Settings |

Older addresses (`#/tour`, `#/screen`, `#/showcase/*`) lead to the matching place in the drawer.

</details>

<details>
<summary><b>The gabbai's drawer, object by object</b></summary>
<br>

The site opens on the marketing home page (`#/`). The drawer tells the same story another way at `#/drawer`: a walnut desk and an open drawer, seen from above, holding what a gabbai carries around. When the drawer is empty, it closes.

| | In the drawer | What replaces it |
|:-:|:--|:--|
| 1 | A slip with the new Mincha time | **Davening times.** *Mincha moved? Change it once.* |
| 2 | An envelope of membership dues | **Balances and payments.** *Nobody chases balances.* |
| 3 | The nedarim notebook | **Shabbat nedarim.** *Motzei Shabbat: one table, one save.* |
| 4 | A Melave Malka flyer | **Announcements and flyers.** *Post it once. Everyone sees it.* |
| 5 | The yahrzeit card | **Yahrzeits.** *The family asks, you approve. The screen remembers every year.* |
| 6 | The screen's remote | **The screen in the shul.** *The screen runs itself. On Shabbat too.* |
| 7 | The keys | **Gabbaim and permissions.** *A new gabbai? Nothing gets lost.* |

- The drawer starts ajar. The visitor's first click pulls it open with the sound of a wooden drawer. Picking things up rustles paper, jingles keys or taps the remote. If nobody clicks, the drawer opens quietly after a few seconds.
- The drawer sound is a real recording (`audio/drawer-open.mp3`, `audio/drawer-close.mp3`), cut from a Pixabay sound effect that is free to use under the Pixabay Content License. The paper, keys and remote sounds are made in the browser with Web Audio (`js/sound.js`). A speaker button in the top bar turns them off.
- Below the drawer come what else is included, three ways to try the system yourself, and "make it yours". In "make it yours" you type the shul's name and pick a design, and the live website and member account change in front of you. The page ends with the contact details on a business card.
- There is one path through the demo. The drawer tells the story, **Enter the system** opens the real product with the demo bar, and **Request a demo** opens the proposal.

</details>

<details>
<summary><b>The demo bar and the contact points</b></summary>
<br>

The demo bar at the bottom of every page holds the demo controls. On phones it collapses into a "Demo controls" button. These controls change how the product is presented, **never the product itself**.

| Control | What it does |
|:--|:--|
| **Viewing as** | Switch between website visitor, member, finance gabbai, content gabbai, administrator or a new applicant |
| **Design** | Fourteen example designs: Jerusalem, Clear, Warm, Royal, and a collection of ten for Orthodox shuls (Heichal, Parochet, Emerald, Platinum, Techelet, Kotel, Sefer, Marble, Argaman, Erez). The shul's name and the design can also be tried on the home page |
| **What to try?** | Five guided tasks, each opening the right screen in the right role: record a payment, change a davening time, enter Shabbat nedarim, see it as a member, post to the screen |
| **Language** | Hebrew or English |
| **Reset** | Restores the fictional data, the name, the design and the time |
| **Request a demo** | Prepares the request and opens it in the visitor's own email app, addressed to the sales contact. The page also shows the email and phone for direct contact. The demo itself sends nothing |

The demo bar is hidden on the home page, the drawer and the proposal page. The screen's moments of the week are on the drawer's remote.

- **Request a demo** sits in the top bar of the drawer and of the product (the shul website, the member pages and the administration). On phones it becomes a compact "Demo" button.
- A slim contact bar at the bottom of the product pages offers Request a demo, email and phone. It does not appear on the screen itself (`#/tv`).
- The drawer ends with a business card on the desk, and the proposal page shows the card beside the form.

</details>

<details>
<summary><b>Files, releases and credits</b></summary>
<br>

```text
index.html                 the shell
css/
  app.css                  site styles and the first four example designs (tokens)
  themes.css               the collection: ten more example designs, each a set of tokens and a family
  product.css              the modern base for every product screen and each design's personality
  tv.css                   the TV board
  home.css                 the marketing home page and the demo request
  refine.css               finishing touches for every product screen, the demo bar and each example design
  drawer.css               the gabbai's drawer
  paper.css                the paper-and-ink look of the demo bar and the contact strip
                           (the product screens keep their example designs)
  experience.css           frames, admin shell and portal styles
js/
  core.js                  language, store, demo week, zmanim, money, roles
  seed.js                  the fictional data
  ui.js                    router and layouts (site, admin shell, experience, TV), header,
                           modals, toasts, simulated push, bell
  presenter.js             the presentation dock
  home.js                  the marketing home page (#/) and the demo request (#/proposal)
  drawer.js                the gabbai's drawer (#/drawer)
  sound.js                 paper, keys and remote sounds (Web Audio)
  experience.js            shared live-frame helpers, the shul-name and design control,
                           and older addresses
  tv.js, sheet.js          the TV screen and the Shabbat bulletin
  views-*.js               public pages, congregant, finance, gabbai and admin screens
  vendor/qrcode.js         QR code generator by Kazuhiko Arase (MIT license),
                           for the screen's donation code
img/                       drawer.jpg (the drawer, pictured on the home page) · desk.jpg, oak.jpg, liner.jpg, grain.png: the drawer's generated
                           wood and paper textures · icon.svg · og.png (link preview)
audio/                     drawer-open.mp3, drawer-close.mp3 (Pixabay Content License)
.github/readme/            the screenshots and the recording on this page
```

**Releasing.** On every release, raise the `?v=` number on the stylesheets and scripts in `index.html` together with `ASSET_V` in `js/ui.js`, so browsers fetch the new files instead of mixing them with cached ones. On GitHub Pages, serve the repository root.

**Credits.**

- **Drawer sound:** cut from a Pixabay sound effect, free to use under the Pixabay Content License.
- **QR codes:** QR code generator by Kazuhiko Arase, MIT license (`js/vendor/qrcode.js`).
- **Fonts:** served from Google Fonts.

</details>

<br>

---

<div align="center">

<img src="img/icon.svg" width="44" alt="">

<h3>Your whole shul, in one system</h3>

<a href="https://office212.github.io/shul-system-demo/"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Open%20the%20live%20demo-f2bc3d?style=for-the-badge" width="300" alt="Open the live demo"></a>

<sub><b>Shul System</b> · Software for running a shul · מערכת לניהול בית הכנסת<br>
A demo with fictional data. No real payments, emails or notifications.</sub>

</div>
