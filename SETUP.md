# NSUSC AGM'26 gate pass website: setup

The site has two pages:
* **Guest page** (`index.html`): a member enters the phone number they registered with and picks **Sub EB, GM or PM**. They get their QR gate pass to download.
* **Admin page** (`admin.html`): staff log in with a password, scan passes with the phone camera, and see **PAID**, **NOT PAID**, **ALREADY IN** or **UNKNOWN**. From there they can **Check in**, **Mark paid** (cash at the gate), and **Undo**.

The site itself (on GitHub) holds no guest data. Everything is read from and written to your Google Sheet by a small script attached to the sheet. Phone numbers never leave the sheet.

It takes about 15 minutes: part A (the sheet), part B (GitHub), part C (test).

---

## A. Connect the Google Sheet (Apps Script)

1. Open the registration sheet → menu **Extensions → Apps Script**.
2. Delete everything in the editor and paste the whole gate script (kept privately, not in this repo, because it contains the pass codes).
3. At the top of the file:
   * `ADMIN_PASSWORD`: type the password staff will use (8+ characters). Example: `'nsusc-gate-1912'`.
   * `RESPONSES_TAB`: the name of the tab the form writes into. It's normally `Form Responses 1`, and you only need to change it if yours is different.
   * `PHONE_HEADER`: leave it as `''`. The script finds the phone column by itself if its header contains "phone", "mobile", "whatsapp" or "contact". If yours is named differently, put its exact header text here.
4. Click **Save** (the disk icon).
5. In the function box at the top, choose **`setup`** and press **Run**.
   * Google asks for permission: **Review permissions → your account → Advanced → Go to (project) → Allow**.
   * When it finishes, a new tab **Gate** appears in the sheet, with one row per guest and their pass code. Guests from the first gate kit keep the same codes, so any pass already sent still works.
6. Click **Deploy → New deployment**.
   * Gear icon → **Web app**.
   * Execute as: **Me**.
   * Who has access: **Anyone**.
   * Click **Deploy**, then copy the **Web app URL** (it ends in `/exec`).

## B. Put the site on GitHub Pages

1. Open **`site/config.js`** in any text editor. Replace `PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE` with the URL from step A6, keeping the quotes, and save.
2. On github.com: **New repository** → name it e.g. `nsusc-agm26` → **Public** → **Create repository**.
3. Click **uploading an existing file**. Drag in **everything inside the `site` folder** (`index.html`, `admin.html`, `config.js`, `style.css` and the `assets` folder), not the `site` folder itself. Then click **Commit changes**.
4. In the repo, go to **Settings → Pages**. Under Source, choose **Deploy from a branch**, set Branch to **main** and **/ (root)**, then click **Save**.
5. After about a minute, the site is live at:
   * Guest page: `https://YOUR-GITHUB-NAME.github.io/nsusc-agm26/`
   * Admin page: `https://YOUR-GITHUB-NAME.github.io/nsusc-agm26/admin.html`

## C. Test before the gate opens

1. On the guest page, enter your own registered phone and position, and download your pass.
2. On another phone, open the admin page, log in, tap **Scan pass** and allow the camera. Scan your pass: it should show **PAID** or **NOT PAID**.
3. Tap **Check in**, then scan again: it should show amber **ALREADY IN**. Tap **Undo check-in** to reset.
4. Open the **Gate** tab in the sheet: your check-in time and the staff name appear there.

---

## Gate day

* **Share** the guest page link in the WhatsApp groups. Members download their own pass.
* **Staff** open the admin page link and log in once per phone. The login lasts 24 hours.
* **Verdicts**:
  * Green **PAID**: tap **Check in**.
  * Red **NOT PAID**: take the fee, tap **Cash received · mark paid** (this ticks PAID in the sheet), then **Check in**.
  * Amber **ALREADY IN**: this pass was already used, so stop and check.
  * Grey **UNKNOWN**: not on the list. Search the name or NSU ID in the list.
* **No pass or phone dead:** search their name or NSU ID in the admin list and check them in from there.
* **Payments ticked in the sheet** show up on the admin page within 20 seconds.
* **Walk-ins:** add them through the Google Form. They can get their pass from the guest page right away.
* **A phone camera works too:** the QR is a link to the admin page, so a staff phone's normal camera app opens the verdict directly.
* **Passes from the first gate kit** (the claude.ai link QR) also work: scan them with the **Scan pass** button on the admin page.

## Changing things later

* **Date or club name on the pass:** edit `site/config.js` on GitHub and commit.
* **New password:** change `ADMIN_PASSWORD` in Apps Script, save, then **Deploy → Manage deployments → edit (pencil) → Version: New version → Deploy**. The URL stays the same.
* **Any change to Code.gs** needs the same "New version" step before it takes effect.

## Privacy

* Phone numbers are only compared inside the sheet's script. They are never sent to the website, shown on the admin page, or put on a pass.
* A wrong phone number is limited to 8 tries per 15 minutes. Wrong admin passwords are slowed down too.
* Anyone who knows a member's phone number and position can get that member's pass. Pair it with checking the face or NSU ID at the gate if needed.
