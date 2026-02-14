# Job Notification Tracker – Verification Checklist

Use this list to confirm all features work as intended.

---

## How to run the app

1. **Option A – Local server (recommended)**  
   From the project root (`JOB_KD`):
   ```bash
   npx serve .
   ```
   Then open: **http://localhost:3000** (or the URL shown).  
   Go to **Dashboard**: http://localhost:3000/routes/dashboard/

2. **Option B – Direct file**  
   Open `index.html` in your browser, then click **Dashboard** in the nav (or open `routes/dashboard/index.html` directly).  
   If job cards do not appear, use Option A so `data/jobs.js` loads correctly.

---

## 1. Dashboard – Job cards

- [ ] Open **Dashboard** (link in top nav or `/routes/dashboard/index.html`).
- [ ] You see **job cards** (not “No jobs yet”).
- [ ] Each card shows:
  - **Title** (e.g. SDE Intern, Junior Backend Developer)
  - **Company** (e.g. Amazon, TCS, Razorpay)
  - **Location** (e.g. Bangalore, Chennai)
  - **Mode** (Remote / Hybrid / Onsite)
  - **Experience** (Fresher, 0-1, 1-3)
  - **Salary range** (e.g. 3–5 LPA, ₹30k–₹50k/month Internship)
  - **Source badge** (LinkedIn, Naukri, Indeed)
  - **Posted time** (e.g. “Today”, “2 days ago”, “5 days ago”).
- [ ] There are **60 jobs** (scroll to confirm count).

---

## 2. Indian companies and roles

- [ ] Companies include: **Infosys, TCS, Wipro, Accenture, Capgemini, Cognizant, IBM, Oracle, SAP, Dell, Amazon, Flipkart, Swiggy, Razorpay, PhonePe, Paytm, Zoho, Freshworks, Juspay, CRED**, and other realistic names.
- [ ] Roles include: **SDE Intern, Graduate Engineer Trainee, Junior Backend Developer, Frontend Intern, QA Intern, Data Analyst Intern, Java Developer (0-1), Python Developer (Fresher), React Developer (1-3)** and similar.

---

## 3. View modal (description + skills)

- [ ] On any job card, click **View**.
- [ ] A **modal** opens.
- [ ] Modal shows:
  - Job **title** and **company**
  - Full **description** (several lines)
  - **Skills** as tags (e.g. Java, React, SQL).
- [ ] Click **Close** or click outside the modal → modal closes.

---

## 4. Save → Saved page

- [ ] On a job card, click **Save**.
- [ ] The button changes to **Saved** and is disabled.
- [ ] Click **Saved** in the top nav to open the Saved page.
- [ ] That job **appears on the Saved page** with the same card layout (title, company, location, mode, experience, salary, source, posted time).
- [ ] Save 2–3 different jobs and confirm all appear on Saved.

---

## 5. Filter bar

- [ ] On Dashboard you see a **filter row** with:
  - **Keyword** search (placeholder: “Keyword (title, company)”)
  - **Location** dropdown (All locations + Bangalore, Chennai, etc.)
  - **Mode** dropdown (All modes, Remote, Hybrid, Onsite)
  - **Experience** dropdown (All experience, Fresher, 0-1, 1-3, 3-5)
  - **Source** dropdown (All sources, LinkedIn, Naukri, Indeed)
  - **Sort** dropdown (Latest, Oldest).
- [ ] Typing a **keyword** (e.g. “Amazon” or “React”) filters cards.
- [ ] Choosing **Location = Bangalore** (or another city) filters cards.
- [ ] Choosing **Mode**, **Experience**, or **Source** filters cards.
- [ ] **Sort: Latest** shows “Today” / lowest “days ago” first; **Oldest** shows higher “days ago” first.
- [ ] With filters that match nothing, you see: **“No jobs match your filters”**.

---

## 6. Apply button

- [ ] On any job card, click **Apply**.
- [ ] A **new browser tab** opens.
- [ ] The URL is the job’s apply URL (e.g. linkedin.com, naukri.com, indeed.com).  
  (It may be a placeholder path; the important part is that a new tab opens.)

---

## 7. Saved page – Remove and empty state

- [ ] On **Saved**, click **Remove** on a job → that job disappears from the list.
- [ ] Remove all saved jobs (or open in a private window with no saved jobs).
- [ ] You see the **empty state**: “No saved jobs yet” and a **Go to Dashboard** button.
- [ ] Click **Go to Dashboard** → you are taken to the Dashboard.

---

## Summary

| Feature              | Expected behaviour                                      |
|----------------------|---------------------------------------------------------|
| Dashboard job cards  | 60 jobs, title, company, location, mode, experience, salary, source, posted time |
| View                 | Modal with description + skills                         |
| Save                 | Button → “Saved”, job appears on Saved page             |
| Apply                | Opens apply URL in a new tab                            |
| Filter bar           | Keyword + Location, Mode, Experience, Source, Sort      |
| Saved page           | Lists saved jobs; Remove; empty state when none         |

If any item above fails, run the app with **`npx serve .`** from the project root and try again.
