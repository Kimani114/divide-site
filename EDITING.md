# Editing the Divide website

A quick guide for anyone changing dividepay.ai: designers, writers, or a developer you bring in.

The site is plain files. There is nothing to install and no build step. Whatever is saved on the `main` branch of this repo goes live on **dividepay.ai** about a minute later.

---

## 1. Get access

1. Make a free account at github.com.
2. Ask Kimani to invite you: repo **Settings → Collaborators → Add people**.
3. Accept the invite from your email or from github.com/notifications.

## 2. Make a change in the browser

1. Open the file on github.com (for example `index.html`).
2. Click the **pencil icon** (top right of the file).
3. Make your change. Use **Ctrl+F / Cmd+F** to find the text you want.
4. Click **Commit changes**, write a short note like "Update hero headline", and save.
5. Wait about a minute, then refresh dividepay.ai. If it hasn't changed yet, try a private window. Your browser may be showing an old copy.

**Want to try something before it goes public?** When you commit, pick **"Create a new branch"** instead of committing to `main`. That opens a pull request, which Kimani can review and merge when it's approved.

## 3. Where everything is

| What | Where |
|---|---|
| The homepage | `index.html` |
| Privacy policy | `privacy.html` |
| All homepage images, icons and logos | `assets/v2/` |
| The previous homepage design (backup) | `classic/index.html`, viewable at dividepay.ai/classic/ |
| Image shown when the link is shared | `assets/og.jpg` (1200 x 630) |

### Inside `index.html`

The file runs top to bottom in this order: **colors and styles**, then **page content**, then **scripts**. The fastest way to find something is to search for the words you can see on the site.

| To change | Search for |
|---|---|
| Brand colors | `:root{` (the very top of the styles) |
| Hero headline and text | `Smarter spending made easier` |
| Thought bubble questions | `class="bubble` (see note below) |
| "Pay with the right card" section | `Pay with the right card` |
| The three steps | `spots your checkout` |
| Checkout demo cards | `Pick a Checkout` |
| Checkout demo results inside the phone | `const SCEN` (see the accuracy rule below) |
| Two cards section | `Are two cards better` |
| Privacy cards | `The best advice and nothing more` |
| FAQ | `Good questions, straight answers` |
| Signup ending | `and Conquer` |
| Footer | `<footer>` |

### Sizes

Sizes in the styles are Steph's Figma pixel values, written like `calc(64*var(--u))` (64 = the size in Figma). On a large screen `--u` is exactly 1px, so the page matches the Figma 1:1. On smaller laptops it shrinks everything evenly so each section fits on one screen. To change a size, change the Figma number and leave the rest. The phone and tablet layouts are at the bottom of the styles, under `@media (max-width:1080px)` and `@media (max-width:760px)`, in normal `px`.

### Colors

Change a color once at the top and it updates everywhere it's used.

| Name in the code | Color | Used for |
|---|---|---|
| `--green` | `#176654` | Main green backgrounds and text |
| `--teal` | `#3bd6b2` | Buttons, logo, highlights |
| `--mint` | `#e9fff6` | Light section backgrounds |
| `--mint-2` | `#bfe9dc` | Number circles |
| `--green-2` | `#1f6b57` | Thought bubble text |
| `--green-deep` | `#0d3a2f` | Footer |
| `--green-night` | `#08271f` | Bottom bar |
| `--ink` | `#343434` | Button text |

The dotted and blurry-light backgrounds (`bg-dots.webp`, `bg-bokeh.webp`) have the green baked in. If `--green` changes, those two images need to be re-exported to match.

### Thought bubbles

Each bubble is one image with the words already drawn in, so the words show the same on every phone, browser and screenshot tool: `assets/v2/bubble-dining.svg`, `bubble-limit.svg` and `bubble-miles.svg`. They were exported from Steph's Figma with the text outlined.

To change a question, edit the text in Figma, then export the cloud and its text together as one SVG (with **Outline text** turned on) and upload it with the same file name. Also update the matching `alt="..."` text in `index.html` (search `class="bubble`), so screen readers read the new question.

## 4. Swapping images

Upload a new file **with the exact same name** into `assets/v2/` (**Add file → Upload files**) and it replaces the old one. Keep the same shape (width to height ratio) so the layout doesn't shift.

| File | Size now | What it is |
|---|---|---|
| `pig.webp` | 1742 x 972 | Hero piggy bank (transparent background) |
| `woman.webp` | 1788 x 1336 | Thinking woman (transparent background) |
| `step1.webp`, `step2.webp`, `step3.webp` | 710 x 446 | The three step photos |
| `card-dinner.webp`, `card-running.webp`, `card-laptop.webp` | 1194 x 571 | Checkout demo photos, with the dark fade at the bottom baked in |
| `hand-cards.webp` | 1420 x 1186 | Hand holding two cards (transparent background) |
| `bg-dots.webp`, `bg-bokeh.webp` | about 1440 wide | Section backgrounds |
| `logo.svg`, `logo-big.svg` | vector | Divide logo |
| `bubble-dining.svg`, `bubble-limit.svg`, `bubble-miles.svg` | vector | Thought bubbles, words included |
| `icon-*.svg` | vector | Privacy card icons |

Images are exported at **2x** the size they appear on screen, so they stay sharp on phones and Retina screens. Export as **WebP** if you can (PNG works too, but keep the same file name and update the name in `index.html` if the extension changes).

## 5. Please don't touch

- **`CNAME`** connects the dividepay.ai domain. Editing or deleting it takes the site offline.
- **The two Klaviyo lines** in `index.html` (search `KLAVIYO_`) power the email signup.
- **`<meta name="robots" ...>` in `classic/index.html`** keeps the backup page out of Google.

## 6. Accuracy rule

The checkout demo (scores, reasons and percentages in `const SCEN`), the FAQ, and the privacy text all describe what the Divide extension really does. **Before changing any of those facts, check with Kimani** so the site never promises something the extension doesn't do. Visual and layout changes are free to make.

## 7. Undo a mistake

Every change is saved in history, so nothing is lost.

- On github.com, open the file and click **History** to see every past version.
- To bring the old homepage back entirely, the `classic-design` branch holds it exactly as it was.
- If you're not sure how to roll something back, tell Kimani. It's a one-minute fix.

## 8. On launch day

The ending section currently has the email signup because Divide isn't in the Chrome Web Store yet. When it launches, the signup gets replaced with the Chrome Web Store badge and link (Steph's original design for that section), and the "get Divide the day it launches" buttons become "get divide now". Ask Kimani to do this when the store listing is live.

## 9. Figma

Changes made in Figma do **not** update the site automatically. Either edit the files here, or send the updated Figma to Kimani to have that part rebuilt.
