# NSUSC AGM'26 gate pass

* **Guest page** (`index.html`): members enter their registered phone number and position (Sub EB / GM / PM) and download their QR gate pass.
* **Admin page** (`admin.html`): staff log in, scan passes with the camera, check guests in and mark cash payments.

Guest data stays in the registration Google Sheet. A private Apps Script inside the sheet is the only thing that reads it; it is not stored in this repo. See `SETUP.md`.
