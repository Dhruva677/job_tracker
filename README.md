# Job Notification Tracker

A premium SaaS web app for browsing and saving Indian tech jobs. Built on the **KodNest Premium Build System** (off-white background, deep red accent, serif headings, calm layout).

## What’s included

- **Landing** (`/`) – Headline, subtext, “Start Tracking” → Settings  
- **Dashboard** (`/routes/dashboard/`) – 60 realistic Indian tech jobs, filter bar, job cards with View / Save / Apply  
- **Saved** (`/routes/saved/`) – Jobs saved in the browser (localStorage), Remove, empty state  
- **Settings** (`/routes/settings/`) – Preference form (role keywords, locations, mode, experience)  
- **Digest** (`/routes/digest/`) – Placeholder empty state  
- **Proof** (`/routes/proof/`) – Placeholder for artifact collection  

## Dataset

- **60 jobs** in `data/jobs.js`: Indian companies (Infosys, TCS, Wipro, Accenture, Amazon, Flipkart, Razorpay, Zoho, etc.), realistic roles (SDE Intern, GET, Junior Backend Developer, Frontend Intern, etc.), salary ranges (3–5 LPA, 6–10 LPA, ₹15k–₹40k/month Internship), LinkedIn/Naukri/Indeed, posted 0–10 days ago.

## How to run

1. **Recommended – local server** (so `data/jobs.js` loads on Dashboard and Saved):

   ```bash
   cd JOB_KD
   npx serve .
   ```

   Then open **http://localhost:3000** and go to **Dashboard**:  
   **http://localhost:3000/routes/dashboard/index.html**

2. **Alternative – direct file**  
   Open `index.html` in your browser and use the nav. If the Dashboard shows no job cards, use the local server above.

## Verification

See **[VERIFICATION.md](./VERIFICATION.md)** for a step-by-step checklist to confirm:

- Job cards on Dashboard (title, company, location, mode, experience, salary, source, posted time)  
- 60 jobs with real Indian company names  
- **View** → modal with description and skills  
- **Save** → job appears on Saved page  
- Filter bar: keyword, location, mode, experience, source, sort  
- **Apply** → opens apply URL in a new tab  

## Tech stack

- Static HTML, CSS, and JavaScript  
- Job data in `data/jobs.js`  
- Saved job IDs in `localStorage` (key: `job-notification-tracker-saved`)  
- No backend, no build step  
