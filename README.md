# CardVault — Android business card scanner

A free, installable PWA. Contacts and original card photos are stored in IndexedDB in the browser on the device. OCR uses Tesseract.js in the browser; no contact data is sent to a server by this app.

## Install on Android for free
1. Upload the contents of this folder to a new public GitHub repository.
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the published HTTPS Pages URL in Chrome on your Android phone.
5. Open Chrome's menu (⋮) and choose **Install app** or **Add to Home screen**.

The first visit and first OCR use need an internet connection to load the OCR engine and English language data. The app shell is cached for offline reopening. OCR may require an internet connection again if the browser clears its cache. No paid service or API key is used.

## Data and backup
- Contacts and card photos remain in this browser's local IndexedDB.
- Use **Backup JSON** for a full restorable backup (including card photos), **Export CSV** for a spreadsheet, and **Export VCF** to import contacts into Android Contacts.
- Browser data clearing, uninstalling Chrome, or resetting the phone can erase local records. Export backups regularly.
- OCR enlarges and enhances a central crop of the card and tests multiple orientations. Verify extracted phone numbers, emails, and addresses before saving. For best results, fill most of the camera frame with the card, keep it flat, and avoid glare.
