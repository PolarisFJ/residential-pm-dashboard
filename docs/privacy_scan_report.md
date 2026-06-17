# Privacy Scan Report

**Export:** residential-pm-dashboard
**Scan Date:** 2026-06-18
**Source File:** bcr_html/pm_dashboard_public.html
**Scanned by:** Claude Code / github-public-demo-export skill

## Result: CONDITIONAL PASS

## Checklist

| Category | Status | Notes |
|---|---|---|
| Location | ✅ Anonymised | "Residential Development Project" — no real address |
| People | ✅ Anonymised | "Project Manager" — no real names |
| Companies | ✅ Anonymised | "Contractor A", "Supplier A" — no real company names |
| Regulatory refs | ✅ Anonymised | BUN-XXXXXX, ENG-XXXXXX, BCO-XXXXXX |
| Financial figures | ✅ Representative | $2.0M forecast, $496K paid, $75K unpaid, $12K variance — rounded demo values |
| Invoice refs | ✅ None found | No real invoice numbers present |
| Contact info | ✅ None found | No phone, email, or postal address |
| Internal paths | ✅ None found | No Windows or Dropbox paths in HTML source |
| Site photos | ⚠️ User-verified | site_photo.png replaced by user before export — user confirmed safe to publish |
| Internal notes | ✅ Cleaned | HTML comment on line 2 states "Demo dashboard generated from anonymised project data" |
| Dates | ⚠️ Review recommended | Specific date combinations (2026-01-25 start, 2026-11-25 PC, 2027-03-17 deadline) retained as demo values — may be identifiable to parties with direct knowledge of the project |

## Findings

1. **Site photo** — Original `site_photo.jpg` replaced by user with updated `site_photo.png` prior to export. Content verified safe by user. Exported as `assets/site_photo.png`.

2. **Project dates** — Specific dates are present throughout (start, PC, milestone, payment due dates). These are representative demo values. If the real project has the same dates, consider offsetting by several months before publishing.

3. **Financial amounts** — $2.0M forecast, $496K paid, $75K unpaid. Values have been rounded. If the real project matches these figures closely, consider adjusting to further representative values.

## Outstanding Items

- [ ] **User to verify**: Do the project dates (2026-01-25 start / 2026-11-25 PC / 2027-03-17 deadline) match the real project closely enough to be identifiable? If yes, offset dates by 1–3 months.
- [ ] **User to verify**: Is the site_photo.png content confirmed not to reveal the actual site location or building?
- [ ] **Optional**: Add a dashboard screenshot to `screenshots/dashboard-preview.png` for the README live demo link.
