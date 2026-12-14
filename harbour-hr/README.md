# Harbour HR for Hong Kong SMEs

A working HR prototype in one HTML file (about 214 KB). It runs locally on Windows and Mac. The demo uses a fictional company and sample records. You can try it without signing in or installing software.

## Open the demo

1. Open [Harbour-HR-SME.html](./Harbour-HR-SME.html) on GitHub.
2. Select **Download raw file** (the down arrow above the code). Save the file with its `.html` extension.
3. Open the saved file in Chrome or Edge. The demo starts on **Overview**.

If you see source code on GitHub, download the file first. You only need this one file.

## Three things to try

- **Recruitment** — Open an offer, accept it and check the new employee’s onboarding tasks.
- **Payroll** — Select November 2026 and open **Bank check**. The four-person sample has HK$94,000 gross pay and HK$90,250 net pay. You can also review MPF contributions and individual payslips.
- **Tasks** — Choose **Team handoff** to preview an owner’s task list and see how to exchange updates by CSV.

**Help & rules** explains the assumptions behind monthly pay, MPF and employer tax reporting. The demo data is dated 14 December 2026.

## Scope and privacy

Use fictional data only. This prototype does not submit tax forms, send payments, connect to eMPF or synchronise changes between users. No data is sent back to the author. The sample workspace and CSV exports are unencrypted. Browser storage can be cleared or become unavailable.

The calculation logic was tested with 500 fictional employees across 12 departments and 12 pay periods. The app is intended for exploration. A live deployment would require independent checks of payroll rules, employee data protection, access controls and integrations.

This standalone demo is separate from the Personal HR OS installation. See the [repository licence](../LICENSE) and the icon credits in the HTML file.
