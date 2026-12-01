# CLS 10 Days of Giving — flip-card calendar

An embeddable advent calendar for campuslifeservices.ucsf.edu. Each card unlocks on its day (Pacific time) and flips to show that day's offer.

## Files

| File | What it is |
|---|---|
| `index.html` | The app. The only part you might change is the **SETTINGS** block near the bottom. |
| `cards.csv` | The card text, one row per day. **This is the file you edit.** |
| `README.md` | This guide. |

## Editing the card text

`cards.csv` has these columns:

| Column | Example | Notes |
|---|---|---|
| `date` | `2026-12-07` | The day the card unlocks. `12/7/2026` also works. |
| `department` | `Family Services` | The heading on the back of the card. |
| `overview` | `20% off…` | The description. Line breaks are kept. |
| `link_text` | `See the offer` | The link label. Describe where it goes (better than "click here"). |
| `link_url` | `https://…` | Full address starting with `https://`. Leave blank to hide the link. |

- **To add or remove a card,** add or delete a row. The grid adjusts automatically, and the order comes from the date.
- **Blank overview:** if a day opens before you have its text, the card shows "Details coming soon." You can change that message in SETTINGS (`BLANK_TEXT`).
- **Edit on GitHub:** open `cards.csv` in the repo, click the pencil icon, edit, then click **Commit changes**. The live page updates within about 10 minutes (GitHub Pages caching).
- Opening the CSV in Excel works too. Save it as **CSV UTF-8** so apostrophes and accents come through correctly.

### Option: control it from a Google Sheet instead

This is easiest if several people will update the text.

1. Make a Google Sheet with the same 5 column headers in row 1. You can import `cards.csv` to start.
2. **File → Share → Publish to web**, choose the sheet tab and **Comma-separated values (.csv)**, then click **Publish**.
3. Copy the link, then paste it into `SHEET_CSV_URL` in index.html's SETTINGS.

After that, edits in the Sheet show up on the site within about 5 minutes, with no GitHub step. Note that anyone with the published link can read the sheet.

## Hosting on GitHub Pages

1. Create a repo (e.g. `cls-days-of-giving`) and upload all three files.
2. Go to **Settings → Pages → Deploy from a branch → main / root**.
3. Your URL will be `https://<your-account>.github.io/cls-days-of-giving/`.

## Embedding in Drupal

Paste this into a block or body field that uses the **Full HTML** text format, or ask your Drupal admin if scripts and iframes are filtered out:

```html
<iframe id="cls-giving" src="https://<your-account>.github.io/cls-days-of-giving/"
  title="CLS 10 Days of Giving calendar" style="width:100%;border:0;height:1400px" loading="lazy"></iframe>
<script>
  window.addEventListener('message', function (e) {
    if (e.data && e.data.type === 'cls-giving-height') {
      document.getElementById('cls-giving').style.height = e.data.height + 'px';
    }
  });
</script>
```

The small script resizes the iframe to fit the cards exactly, so there's no inner scrollbar. If Drupal strips the `<script>`, the iframe still works at the fixed 1400px height. In that case, raise it to about 2700px for phones, or ask the web team to allow the script.

Links on the cards open in the full page, not inside the iframe. To open them in a new tab instead, set `LINK_TARGET: "_blank"` in SETTINGS.

## Testing before December 7

Add `?test=1` to the GitHub URL:

```
https://<your-account>.github.io/cls-days-of-giving/?test=1
```

A test bar appears where you can pick any "today" date: the day before launch, mid-campaign, or the last day. Locked cards stay gray and won't flip. **Unflip all** resets remembered flips.

You can also link straight to a date, e.g. `?date=2026-12-09`. This is handy for sending to stakeholders.

**Before launch, set `ALLOW_TEST_MODE: false` in SETTINGS**, so visitors can't use `?date=` to peek ahead. Even then, anyone who opens `cards.csv` directly can read all the text. If an offer must stay secret until its day, leave its overview blank until that morning.

## How unlocking works

- A card unlocks at **12:00 a.m. Pacific** on its date, for every viewer in every time zone.
- The check uses the visitor's device clock. Someone who sets their computer's date forward could unlock early. That's fine for a promotion, but don't use this for anything truly confidential.
- After December 16, all cards stay open.
- Flipped cards are remembered on that visitor's browser. Turn this off with `REMEMBER_FLIPS: false`.
