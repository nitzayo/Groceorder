# Groceorder: spec

A personal app that asks me a few quick questions each week and builds a grocery list I can paste into Rami Levi's online **"shop from list"** feature.

## 1. Goal

- Building the weekly order should take under 2 minutes.
- Things I buy every week should need almost no thought: I approve them, I don't retype them.
- Things I buy only sometimes should be asked about one at a time, so I don't forget them and don't buy what I already have.
- The output is plain text that Rami Levi's "shop from list" accepts as it is.

## 2. Users

One user (me), mostly on my phone, sometimes on a computer. No sharing or multiple accounts in v1.

## 3. Core concepts

| Concept | Meaning | Example |
|---|---|---|
| **Weekly item** | Bought almost every week. Included by default. | חלב, ביצים, לחם |
| **Sometimes item** | Bought now and then. Asked about each time. | סבון כלים, נייר טואלט |
| **Extra** | One-off for this week only. Can be saved as weekly or sometimes. | אבוקדו for a recipe |
| **Order** | One run through the questions that produces one list. | This week's list |

Each saved item has:
- **Name**: written the way I'd search for it on Rami Levi (usually Hebrew).
- **Type**: weekly or sometimes.
- **Default quantity**: usually 1.
- **Last ordered**: date of the last order it was in (filled in automatically).

## 4. The weekly flow

### Step 1: Approve weekly items
- Show all weekly items, **all ticked**.
- I untick what I still have, and can change a quantity with − / +.
- One big button: **"Approve N items"**.

### Step 2: Sometimes items, one at a time
- Show one item per screen: **"Do you need _סבון כלים_?"**
- Under it: "Last ordered 3 weeks ago" (or "never").
- Two big buttons: **Yes, add** / **Not now**. Answering moves to the next item right away.
- **Back** goes to the previous question. **Skip the rest** jumps to step 3.
- Shows progress: "Item 4 of 12".

### Step 3: Extras
- A text box to add one-off items for this week.
- Each extra can be marked **keep as weekly** or **keep as sometimes**, so it becomes a saved item from next week on.

### Step 4: The list
- One item per line, in a box I can see before copying.
- **Copy list** button.
- Option: include quantities (off by default; see open question 1).
- A link that opens Rami Levi's site.
- **"Mark as ordered"**: records today as the last ordered date for every item in the list and starts a fresh order next time.

If I leave in the middle, the order should still be where I left it when I come back.

## 5. Managing items

A separate **My items** screen:
- Two lists: **Every week** and **Sometimes**, each with an Add box.
- Move an item between weekly and sometimes with one tap.
- Rename, change the default quantity, delete.
- First-time use: an empty state offering to add a set of common example items that I can then edit.

## 6. Output format

- Plain text, one product per line, no numbering or bullets.
- Weekly items first, then sometimes items, then extras.
- No duplicates (adding an extra that is already a saved item uses the saved one).

```
חלב
ביצים
לחם
סבון כלים
אבוקדו
```

## 7. Data and storage

- My items and their last-ordered dates must be kept between visits and survive a phone browser clearing its cache, so they should be saved to my account, not only in the browser.
- The in-progress order can be kept in the browser.
- Nice to have: export / import my item list as a file, as a backup.

## 8. Platform

- A web page that works well on a phone (big buttons, one hand) and also on a computer.
- Supports Hebrew item names (right-to-left text) inside an English interface.
- Light and dark mode.

## 9. Not in v1

- Connecting to Rami Levi directly (logging in, adding to cart automatically). Rami Levi has no public API for this; copy and paste is the hand-off.
- Prices, budgets or product photos.
- Sharing the list with another person in the household.
- Learning automatically which items I buy (for example, suggesting a sometimes item becomes weekly).

## 10. Ideas for later

- Suggest moving an item to weekly if I said yes to it 4 orders in a row, or to sometimes if I unticked it often.
- "Usually every N weeks" per sometimes item, and only ask when it's due.
- Group items by category (dairy, produce, cleaning) to match how I walk the house checking.
- Shared household list.

## 11. Open questions

1. **Quantities in the output:** does Rami Levi's "shop from list" understand quantities written in the line (e.g. `חלב 2`), or does it only take product names and I set amounts on the site? This decides whether quantities are worth tracking at all.
2. **Order of sometimes questions:** alphabetical, by room/category, or longest-since-last-ordered first?
3. **Item names:** generic (`חלב`) or specific brand and size (`חלב תנובה 3% 1 ליטר`)? More specific names give better matches on the site but are longer to type.
4. **Language:** should the app's own buttons and text be in Hebrew instead of English?
5. **Where it lives:** a private page in my Claude account, or a page hosted from this GitHub repository?
