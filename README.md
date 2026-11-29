# reSTART Team Leave Dashboard

Internal dashboard showing every team member's annual, sick, emergency and holiday extra leave, pulled live from the Leave Tracker Google Sheet.

**Live at:** https://restartmarketinguae-bit.github.io/teamleave/

***

## Connect the Google Sheet (5 minutes)

Until this is done, the dashboard shows sample data.

### Step 1: Put the tracker in Google Sheets

1. Upload the leave tracker `.xlsx` file to Google Drive
2. Open it, then go to **File → Save as Google Sheets**
3. Work in that new Google Sheet from now on

**Important:** the dashboard cannot read an `.xlsx` file sitting in Drive. It has to be a real Google Sheet (no ".XLSX" badge next to the file name).

Keep the tab named exactly `Leave Tracker` and keep the column titles in row 1 as they are: Employee Name, Annual Leave Used, Annual Leave Remaining (30), Sick Leave Used, Sick Leave Remaining (15), Emergency Leave Used, Emergency Leave Remaining (15), Holiday Extra Leave Earned, Holiday Extra Leave Used, Holiday Extra Leaves Remaining, Notes.

### Step 2: Share the Sheet

1. Click **Share** (top right)
2. Under **General access** choose **Anyone with the link**, role **Viewer**
3. Copy the Sheet ID from the URL: `https://docs.google.com/spreadsheets/d/THIS_IS_YOUR_SHEET_ID/edit`

### Step 3: Paste the ID into index.html

Open `index.html` in this repo, click the pencil icon to edit it, and find this line near the top of the script:

```javascript
const SHEET_ID = '';
```

Paste your Sheet ID between the quotes:

```javascript
const SHEET_ID = '1AbCdEfGhIjKlMnOpQrStUvWxYz1234567890';
```

Click **Commit changes**. The live page updates within a minute or two.

***

## Hosting

GitHub Pages serves this repo from **Settings → Pages → Deploy from a branch → main / (root)**. Every commit to `main` updates the live page.

***

## How It Works

* Data loads fresh from the Google Sheet every time someone opens the page or clicks Refresh
* The allowance for each leave type is read from the column title, so `(30)` and `(15)` set the standard
* A person's allowance is used plus remaining, exactly as entered in the sheet, so carry overs and prorated joiners are handled automatically
* **Over limit:** any balance below zero
* **Fully used:** annual balance exactly zero
* **Year End Plan:** positive annual balances plus holiday extra days owed, flagged when someone has more leave left than days left in the year
* Search works across names and notes, and every column in All Staff can be sorted
* Click the Annual Days Left, No Annual Left, Over Limit or Holiday Days Owed cards to jump to the matching view

***

## Updating Data

Just edit the Google Sheet. Changes show on the dashboard next time anyone opens it or clicks Refresh. No code changes needed.

**Keep numbers in the number columns and text in Notes.** Google drops any value whose type does not match the rest of its column, so a number typed into Notes (or text typed into a number column) will not appear on the dashboard.

***

## Privacy

This page shows staff leave data. GitHub Pages sites on a free plan are public, and the Sheet ID is visible in the page source, so anyone with the dashboard link can view the balances and open the sheet as a viewer. The page is set to `noindex` so search engines skip it. Share the link only with people who should see it.
