# Pocket Budget

> **Note:** This app is vibecoded. It was built with Claude (AI) from my requirements; I tested it, but the code was AI-generated.

A personal expense and e-wallet tracker (GCash, Maya, GoTyme, Cash, beep card) in pesos.
No account, no server. Data stays on each device. Sync is by export/import file.

GoTyme has **GoalSave**: open the Wallets tab, tap GoTyme, and create savings goals with an optional target.
Add moves money from the GoTyme main balance into a goal; Withdraw moves it back. "Set balance (interest)"
matches a goal to the amount the GoTyme app shows, including interest.

**Transport:** pick Expense > Transport, then a ride (LRT, MRT, Jeep, Tricycle, Bus, Other). LRT/MRT pay from the beep wallet, others from Cash; you can change it. The app remembers your last fare per ride. Load beep with Add > Transfer (for example Cash to beep); loading is not spending. The Budgets tab splits Transport into train vs jeep/trike/other.

**Notes tab:** write budget reminders, tick them off when done, and pin the important ones so they show at the top of the Add tab. Notes sync with Export/Import too.

## Put it online (GitHub Pages, free)

1. Sign in at https://github.com and create a new **public** repository, for example `pocket-budget`.
2. On the repo page, click **Add file > Upload files**. Drag in all files from this folder:
   `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`. Click **Commit changes**.
3. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**,
   Branch to **main**, folder **/ (root)**. Click **Save**.
4. Wait about 1 minute. Your app is at `https://<your-username>.github.io/pocket-budget/`.

## Install

- **Android (Chrome):** open the link, tap the menu (three dots), then **Add to Home screen** or **Install app**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
- **PC (Chrome or Edge):** open the link, click the install icon at the right end of the address bar
  (or menu > **Install Pocket Budget**). It opens in its own window and appears in the Start menu.

After the first visit it works offline.

## Sync between phone and PC

1. On the device with the newest entries, tap **Backup & sync**, then **Export file**.
2. Send the file to the other device (Google Drive, Messenger, email).
3. On the other device, tap **Backup & sync**, then **Import file**, and pick the file.

Import merges. It adds entries the device does not have, applies deletions, and keeps the newer budgets.
It never wipes data. If you added entries on both devices, export and import in both directions.

The export file is also your backup. Keep a recent one somewhere safe.
Clearing your browser data for the site deletes the app's data on that device.

## Updating the app

Upload the changed files to the same repo. Then in `sw.js` change `pocket-budget-v4` to
`pocket-budget-v4` (and so on) so devices fetch the new version.
