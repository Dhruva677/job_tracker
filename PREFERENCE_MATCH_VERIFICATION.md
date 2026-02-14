# Preference logic and match scoring – verification

## 1) Confirmation: scoring rules match specification

The match score engine implements exactly:

| Rule | Points | Implementation |
|------|--------|-----------------|
| Any roleKeyword in job.title (case-insensitive) | +25 | Once per job; first keyword match in title adds 25 |
| Any roleKeyword in job.description | +15 | Once per job; first keyword match in description adds 15 |
| job.location in preferredLocations | +15 | Single check |
| job.mode in preferredMode | +10 | Single check |
| job.experience === experienceLevel | +10 | Exact match |
| Overlap job.skills and user skills (any match) | +15 | Once per job; first skill overlap adds 15 |
| postedDaysAgo <= 2 | +5 | Single check |
| source === "LinkedIn" | +5 | Single check |
| **Cap** | **100** | `score > 100 ? 100 : score` |

No other factors affect the score. All comparisons are case-insensitive where specified (title, description, skills/keywords).

---

## 2) Match score calculation logic (brief)

1. **Parse preferences:** roleKeywords and skills are split on commas, trimmed, and lowercased for comparison.
2. **Title match:** If any role keyword appears in `job.title` (case-insensitive), add 25 (once).
3. **Description match:** If any role keyword appears in `job.description` (case-insensitive), add 15 (once).
4. **Location:** If `job.location` is in the user’s `preferredLocations` array, add 15.
5. **Mode:** If `job.mode` is in the user’s `preferredMode` array, add 10.
6. **Experience:** If `job.experience` equals the user’s `experienceLevel`, add 10.
7. **Skills overlap:** If any user skill (substring or equals, case-insensitive) matches any job skill, add 15 (once).
8. **Recency:** If `job.postedDaysAgo <= 2`, add 5.
9. **Source:** If `job.source === "LinkedIn"`, add 5.
10. **Cap:** Return `Math.min(score, 100)`.

If preferences are not set, the function returns 0 for all jobs (banner shown: “Set your preferences to activate intelligent matching.”).

---

## 3) Verification steps

### Example preference to test

1. Go to **Settings**.
2. Set:
   - **Role keywords:** `Intern, Developer`
   - **Preferred locations:** Select **Bangalore** (and optionally **Chennai**).
   - **Preferred mode:** Check **Hybrid** and **Remote**.
   - **Experience level:** **Fresher**.
   - **Skills:** `Java, React, SQL`
   - **Minimum match score:** **40** (default).
3. Click **Save preferences**.

### Expected match behavior

- **High score (e.g. 80–100):** Job has “Intern” or “Developer” in title, is in Bangalore (or Chennai), is Hybrid or Remote, is Fresher, has at least one of Java/React/SQL in skills, posted ≤2 days ago, or from LinkedIn — several of these true.
- **Example:** “SDE Intern” at Amazon, Bangalore, Hybrid, Fresher, skills Java — should get +25 (title “Intern”), +15 (location Bangalore), +10 (mode Hybrid), +10 (experience Fresher), +15 (skill Java), +5 (LinkedIn) = 80+ → green badge.
- **Toggle “Show only jobs above my threshold”:** With min 40, only jobs with score ≥ 40 appear. With min 70, only higher matches appear.
- **Sort by Match Score:** Jobs with higher match score appear first.
- **No preferences saved:** Banner shows “Set your preferences to activate intelligent matching.” All jobs show “0% match” (grey badge) until preferences are saved.
- **No results:** After applying filters and/or threshold, if no job passes, empty state shows: “No roles match your criteria. Adjust filters or lower threshold.”

### Quick checks

1. Save preferences as above → reload Dashboard → banner disappears; job cards show “X% match” badges (green/amber/neutral/grey).
2. Enable “Show only jobs above my threshold” with threshold 60 → only jobs with score ≥ 60 remain.
3. Sort by **Match Score** → order is descending by score.
4. Sort by **Salary** → order is by first number in salary range (higher first).
5. Clear localStorage key `jobTrackerPreferences` → reload Dashboard → banner appears, all scores 0%.
