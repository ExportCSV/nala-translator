# Nolo: the Nala translator

Nala is the private language Ed Naclerio and Rich Sonnenschein invented on February 16, 1965.
This folder is the whole website. It has no server, no database and no build step, so it can be
hosted anywhere for free and keep working for decades.

## Files

| File | What it does |
|---|---|
| index.html | The entire app: translator, dictionary, rules, history, corrections page |
| manifest.webmanifest, icon-*.png, apple-touch-icon.png | Let people add Nolo to their home screen like an app |
| sw.js | Makes it work offline after the first visit |

## Put it online (free, about 10 minutes)

1. Make a free GitHub account, then a new **public** repository named `nolo`.
2. Click **Add file → Upload files**, drag in everything in this folder, and commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. In a minute or two it's live at `https://YOUR-NAME.github.io/nolo/`.

The microphone, Share button and offline mode only work on a real web address like this
(not inside the Claude preview).

## Give it its own name (optional, about $12 a year)

Buy a domain such as `speaknala.com` (Cloudflare, Porkbun or Namecheap; pay for 10 years at once).
In the repository go to **Settings → Pages → Custom domain**, enter it, and follow GitHub's DNS steps.

## Make it last

- Keep a copy of this folder in Google Drive or Dropbox.
- Save the live site to the Internet Archive: paste the address into https://web.archive.org/save
- Add a second person (Peter?) as a collaborator on the GitHub repository so it never depends on one account.

## Fully offline dictionary (optional)

New words are built using the free CMU Pronouncing Dictionary, which the app downloads from
jsDelivr the first time it's needed. To host your own copy instead, download
`https://cdn.jsdelivr.net/npm/cmu-pronouncing-dictionary@3.0.0/index.js`, save it next to
index.html as `cmudict.js`, and upload it. The app checks for that file first.

## Fixing words

Corrections people save on the **Fix it** page apply on their own phone right away and can be
emailed to Will. To make a correction permanent for everyone, edit the `VOCAB` list near the top of
the first `<script>` in index.html: each entry is `['english', 'nala', 'w']`
(`w` = word swap, `s` = built from sounds, `p` = phrase). Upload the changed file to GitHub.
