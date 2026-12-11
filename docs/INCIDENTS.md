## 2026-12-10: git push 403 (wrong GitHub account)
- What happened: Push was rejected because Git used my saved office GitHub login over HTTPS.
- How I found it: Checked saved credentials and git config origins (global vs personal vs repo).
- Fix: Switched this repo's remote to SSH, which uses my personal key. Office HTTPS login untouched.
- Lesson: Use SSH for personal repos; never delete shared credentials without checking.