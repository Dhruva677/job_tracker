# Manual Testing Checklist for Job Notification Tracker

## STEP-BY-STEP VERIFICATION

### TEST 1: Settings Page - Preference Form
**Navigate to:** http://localhost:5000/routes/settings/index.html

**Action:**
1. Fill in all fields:
   - Role keywords: "Backend Developer, SDE"
   - Preferred locations: Select "Bangalore" and "Hyderabad"
   - Preferred mode: Check "Hybrid" and "Remote"
   - Experience level: Select "0-1"
   - Skills: "Python, PostgreSQL, Node.js"
   - Minimum match score: Drag slider to 60

2. Click "Save preferences"
3. Confirm alert shows "Preferences saved."
4. Refresh the page (F5)

**Expected Result:**
- ✓ Form auto-populates with all values
- ✓ Locations: Bangalore and Hyderabad selected
- ✓ Modes: Hybrid and Remote checked
- ✓ Experience: "0-1" selected
- ✓ Skills: Text appears
- ✓ Slider: Shows 60

**Issue if Failed:**
- Check localStorage in DevTools: `localStorage.getItem('jobTrackerPreferences')`
- Should show full preference object

---

### TEST 2: Dashboard - Match Score Badges
**Navigate to:** http://localhost:5000/routes/dashboard/index.html

**Visual Check:**
- Each job card should show a badge with format: "XX% match"
- Examples: "72% match", "85% match", "45% match"

**Expected Appearance:**
- Badge should be on the right side of the Source badge
- Font: 12px, bold
- Shows percentage number + "% match" text

**Issue if Failed:**
- Open DevTools (F12)
- Check Console for errors
- Look in HTML for `.job-card__score` elements
- Should contain "XX% match" text

---

### TEST 3: Match Score Color Coding
**On the Dashboard page (same as TEST 2):**

**Color Verification:**
- **Green backgrounds** → Look for scores 80-100
  - Example: "85% match", "92% match"
  - CSS class: `job-card__score--high`
  - Color should be: `rgba(63, 106, 74, 0.15)` (light green)

- **Amber backgrounds** → Look for scores 60-79
  - Example: "72% match", "65% match"
  - CSS class: `job-card__score--medium`
  - Color should be: `rgba(138, 90, 0, 0.12)` (light amber)

- **Neutral backgrounds** → Look for scores 40-59
  - Example: "48% match", "55% match"
  - CSS class: `job-card__score--neutral`
  - Color should be: `rgba(17, 17, 17, 0.06)` (light grey)

- **Grey backgrounds** → Look for scores <40
  - Example: "35% match", "25% match"
  - CSS class: `job-card__score--low`
  - Color should be: `rgba(17, 17, 17, 0.04)` (very light grey)

**Issue if Failed:**
- Check CSS in HTML (look for `.job-card__score--*` classes)
- Verify scoreBadgeClass() function returns correct class
- Check in DevTools Elements tab for applied classes

---

### TEST 4: "Show Only Matches Above Threshold" Toggle
**Prerequisites:** Must have saved preferences with threshold value (e.g., 60)

**Action:**
1. On dashboard, notice checkbox labeled "Show only jobs above my threshold"
2. Leave unchecked initially → All jobs should display
3. Check the checkbox → Only jobs with score >= minMatchScore should show
4. Uncheck → All jobs return

**Expected Behavior:**
- When unchecked: All ~60 jobs visible
- When checked with threshold=60: Fewer jobs visible (only those with ≥60% match)
- When checked with threshold=40: Most jobs visible (most have ≥40%)

**Issue if Failed:**
- Verify `document.getElementById("toggle-threshold")` exists
- Check listener in code (`addEventListener("change", onFilterChange)`)
- Verify filter logic includes: `if (onlyAboveThreshold && item.matchScore < minScore) return false;`

---

### TEST 5: Multiple Filters - AND Logic
**Actions (in sequence):**

**Filter Set 1: Location + Mode**
1. Set Location = "Bangalore"
2. Set Mode = "Remote"
3. Result: Should show 0-1 jobs (most Bangalore roles are Hybrid)

**Filter Set 2: Add more filters**
1. Keep Location = "Bangalore"
2. Change Mode = "Hybrid"
3. Add Experience = "Fresher"
4. Result: Should show several jobs (intersection of all conditions)

**Filter Set 3: Isolated filter**
1. Clear Location to "All locations"
2. Clear Mode to "All modes"
3. Set Source = "LinkedIn"
4. Result: Should show many LinkedIn jobs

**Expected Logic:**
```
job included IF (
  keyword_matches AND
  location_matches AND
  mode_matches AND
  experience_matches AND
  source_matches AND
  (if threshold enabled: score >= minScore)
)
```

**Issue if Failed:**
- Check filter logic around lines 794-800 in dashboard.html
- Each condition should use `&&` (AND) not `||` (OR)

---

### TEST 6: Sorting Options
**Actions (on dashboard with jobs visible):**

**Sort 1: Latest (default)**
1. Select "Latest" from sort dropdown
2. Jobs should order by postedDaysAgo ascending (newer first)
3. First job should say "Today" or "0 days ago"

**Sort 2: Match Score**
1. Select "Match Score" from sort dropdown
2. Jobs should order by matchScore descending (highest first)
3. First job should have highest match percentage

**Sort 3: Salary**
1. Select "Salary" from sort dropdown
2. Jobs should order by salary numeric value descending
3. High-paying jobs appear first

**Expected:**
- Sort controls visible in filter bar
- Sorting applies immediately when changed
- Order visibly changes in job list

**Issue if Failed:**
- Check filter-sort dropdown in HTML
- Verify salarySortValue() function extracts numeric salary correctly
- Check sort conditions around lines 806-810

---

### TEST 7: No Preferences - Banner Display
**Action:**
1. Open DevTools (F12) → Console
2. Run: `localStorage.removeItem('jobTrackerPreferences')`
3. Refresh dashboard page (F5)

**Expected Result:**
- Red/accent banner appears above filter bar
- Text reads: "Set your preferences to activate intelligent matching."
- All job cards show "0% match" (grey badges)
- Settings link should be prominent in navigation

**Issue if Failed:**
- Check syncBanner() function in dashboard
- Verify banner HTML element with id="prefs-banner"
- Check localStorage access in getPreferences()

---

## QUICK CHECKLIST

- [ ] Settings form: Save and reload preserves values
- [ ] Dashboard: Job cards show "XX% match" badges
- [ ] Colors: Green (80+), Amber (60-79), Neutral (40-59), Grey (<40)
- [ ] Toggle: "Show only matches" filters jobs correctly
- [ ] Filters: AND logic (all conditions must pass)
- [ ] Sorting: Latest, Match Score, Salary all work
- [ ] Banner: Appears when no preferences set
- [ ] No console errors
- [ ] Responsive: Mobile view works

---

## SQL-STYLE PSEUDO-CODE FOR VERIFYING LOGIC

```sql
-- Filter logic verification
SELECT jobs
WHERE 
  (keyword IS NULL OR job.title LIKE keyword OR job.company LIKE keyword)
  AND (location IS NULL OR job.location = location)
  AND (mode IS NULL OR job.mode = mode)
  AND (experience IS NULL OR job.experience = experience)
  AND (source IS NULL OR job.source = source)
  AND (toggleThreshold IS FALSE OR matchScore >= minScore)
ORDER BY {latest|matchScore|salary}
```

Expected: All AND conditions, no OR
