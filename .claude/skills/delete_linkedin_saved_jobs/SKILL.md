---
name: delete_linkedin_saved_jobs
description: Delete every job in the Saved tab of my LinkedIn job tracker (https://www.linkedin.com/jobs-tracker/), page by page, until none are left. Uses Claude in Chrome. Touches only the Saved tab, never Applied, In Progress, Interview or Archived. Use when I call /delete_linkedin_saved_jobs or ask to clear or delete my saved LinkedIn jobs.
---

# /delete_linkedin_saved_jobs: clear my LinkedIn Saved jobs

Usage: I call `/delete_linkedin_saved_jobs`. Calling it is my approval to delete **all** jobs in the Saved tab. Do not ask again unless something below says to.

## 1. Read first
`CLAUDE.md` and `MEMORY.md`. Call `mcp__ccd_session__mark_chapter` as usual.

## 2. Safety checks before deleting
- Deleting is permanent. LinkedIn says "This can't be undone." It does not affect applications I have already submitted.
- Check that my saved jobs were exported first: look for a `linkedin_saved_jobs.json` in an `output/YYYYMMDD/` folder from today or the most recent run. If there is none, ask me once: "No export of your saved jobs found. Run /extract-linkedin-jobs first, or delete anyway?"
- Only delete from the **Saved** tab. Never select or delete anything in Applied, In Progress, Interview or Archived. Never use Unsave or Archive instead unless I ask.

## 3. Browser setup
- Use Claude in Chrome. Load the tools in one ToolSearch call: `navigate, computer, find, browser_batch, tabs_close_mcp`.
- Open your own new tab (`navigate` with `newTab: true`) on `https://www.linkedin.com/jobs-tracker/`. Never touch my own tabs.
- If LinkedIn shows a sign-in or checkpoint page, stop and ask me to sign in. Never enter credentials.
- Take a screenshot. Check that the **Saved** pill is selected (green) and note its count, e.g. "Saved · 99".

## 4. Delete loop (10 jobs per page)
One round:
1. Click the **Select all** checkbox at the top left of the list (left of the "Jobs" header). Every row ticks and the bar changes to "N selected · Unsave · Archive · Delete".
2. Click **Delete** in that bar.
3. A dialog titled "Delete N jobs" appears. Click its blue **Delete** button.
4. Wait for the "N jobs deleted" toast and the next 10 jobs to load (see pacing below).

### Pacing: quick, with random waits (set on 2026-12-15)
Each page takes 3 to 6 s, then a 3 to 6 s pause before the next page. 10 pages take about 1 to 2 minutes.
- Between clicks inside a round: wait a random 0.8 to 1.8 s (for example 1.1, 1.6, 0.9), so the whole round takes 3 to 6 s including the page load. Never use the same value twice in a row, and never a round number every time.
- Between rounds: wait a random 3 to 6 s (for example 3.4, 5.2, 4.7). No longer breaks.
- Up to 3 rounds per `browser_batch`, to cut tool round trips. End each batch with a zoom on the pill row to read the Saved count.
- Never retry a failed click at once. Wait at least 20 s first.
- If LinkedIn shows a warning, a checkpoint, a CAPTCHA, a "too many requests" message or an error toast, stop at once and tell me. Do not continue or try to get around it.

- Do the first round step by step with a screenshot after each click, to learn the button positions at the current window size. Before confirming, check that the dialog says "Delete N jobs" and that the page is still on Saved.
- After that, batch rounds as above. Zoom on the dialog before each confirm click inside a batch, so its text is on record.
- If the Saved count did not go down by 10 per round in a batch, stop and check before continuing.
- When fewer than 10 jobs are left, take a screenshot before confirming, because the dialog may move.
- Repeat until the list shows "No jobs here".

## 5. Finish
- Reload `https://www.linkedin.com/jobs-tracker/?stage=saved` and check the list is empty.
- The Saved count may still show a small number (e.g. "Saved · 3") with an empty list. LinkedIn's "Not seeing some jobs?" note explains that hidden or flagged postings are counted but not listed, and they can't be selected. Tell me, and don't keep trying.
- Close the tab you opened.
- Report in a few lines: how many were deleted, the final Saved count, and that the JSON export still has them.

## Stop and ask me if
- A round's count does not go down, a click selects the wrong tab, or the page layout looks different from the above.
- The same action fails 2 to 3 times.
