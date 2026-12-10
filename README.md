# Usize Lwako – Service Tracker

A simple, private web app to **record, track and manage** service bookings for Usize Lwako (household cleaning, washing, gardening, baby care, Thuma Mina errands, IT help, etc.).

All data stays in **your browser**. No accounts, no server, no monthly fees.

---

## Live Demo / Hosting on GitHub Pages

### Option A – Fastest way (recommended)

1. Create a new GitHub repository (e.g. `usize-tracker` or `usize-lwako`).
2. Upload **all files** from this folder into the repository (drag & drop is fine).
3. Go to the repository → **Settings** → **Pages**.
4. Under **Source**, choose:
   - Branch: `main` (or `master`)
   - Folder: `/ (root)`
5. Click **Save**.
6. Wait 1–2 minutes. GitHub will show you a URL like:

   ```
   https://YOUR-USERNAME.github.io/usize-tracker/
   ```

7. Open that link on your phone or computer. Bookmark it.

That’s it. The site is now live.

### Option B – Using Git (if you prefer the terminal)

```bash
git clone https://github.com/YOUR-USERNAME/usize-tracker.git
cd usize-tracker
# copy all files from this folder into the repo
git add .
git commit -m "Initial Usize Lwako Tracker"
git push
```

Then enable GitHub Pages as in Option A (step 3–6).

---

## Features

| Feature | Description |
|---------|-------------|
| **Dashboard** | Counts by status + revenue from completed jobs |
| **New Booking** | Full form with client, service, date/time, price, payment |
| **Job tracking** | Search, filter by status, open & edit any job |
| **Image uploads** | Attach before/after photos, receipts, site photos |
| **WhatsApp button** | One-click message with order number + all details |
| **PDF order** | Download a clean order confirmation |
| **Excel export** | Download all records as spreadsheet (backup) |
| **Service catalog** | All services from your notebook + execution notes |
| **Clients list** | Auto-built from jobs (name, contact, spend) |
| **Original notes** | Your 4 notebook pages for reference |

---

## First-time setup (after the site is live)

1. Open the site.
2. Click **Settings** (bottom of the left menu).
3. Enter your **WhatsApp Business number** (e.g. `27821234567` – no + or spaces).
4. Optionally change the Business Name.
5. Click **Save Settings**.

Now the “Send WhatsApp” button will open a chat to your number with the order ready to send.

---

## Important notes

- **Data is stored only in the browser** you use (IndexedDB).  
  → Use **Export Excel** regularly as a backup.
- Different phone / computer / browser = empty data (until you import an Excel backup later).
- Clearing browser data will delete all jobs and photos.
- The site works offline after the first load (CDN libraries are cached).

---

## Order number format

Generated automatically when you first save a job:

`DDMMYYHHMM`  
Example: 13 November 2026 at 14:50 → `1311261450`

---

## Services included

- **Washing** – clothes, blankets, carpets/sofas, tekkies, car
- **Gardening** – grass cutting, yard cleaning, rubble removal
- **House Maintenance** – cleaning, painting, furniture, minor electrical
- **Special Services** – Trisobeng / full event support (weddings, funerals)
- **Plumbing** & **Electricity**
- **Baby Care** – sitting, school runs, homework, cooking, etc.
- **Thuma Mina** – errands, payments, clinic/school runs for elderly or busy people
- **Request IT** – computer/laptop/printer setup, repairs, software

---

## Files in this repo

```
index.html          ← the whole app
notes_page-1.jpg    ← scanned notebook pages
notes_page-2.jpg
notes_page-3.jpg
notes_page-4.jpg
README.md
.nojekyll           ← needed for GitHub Pages
```

---

Made for the Usize Lwako team.  
Open issues or suggestions are welcome.
