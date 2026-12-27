# Task 2: Quarterly User Access Review

**Company:** Ghatpath Coach Lines Pvt Ltd (fictional)
**Review date:** Monday, 30 November 2026
**Scope:** Directory, VPN, Booking Console, Finance — accounts belonging to leavers and expired contractors
**Prepared by:** _<sangeetha kumari>_
**Date of report:** _<2026-12-27>_

---

## 1. Purpose

This review checks whether people who have left the company — or contractors whose engagement has ended — still hold active access in any company system, and whether any access was used after the permitted end date. All findings are reported against the company's written access review standard (`policy/ACCESS-POLICY.md`, v1.3).

**Rule applied:** a leaver's access is permitted only until **23:59:59 IST** on their `exit_date`. A contractor's access is permitted only until **23:59:59 IST** on their `access_end`. All exported timestamps were converted to IST (UTC + 5:30) before comparison with HR dates.

**Review date:** 30 November 2026. A contractor is expired if `access_end` is **before** this date.

---

## 2. Findings

| #   | Person                     | System    | Problem                                                                                                                              | What to do                                                                                                                       |
| --- | -------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Aarti Deshpande (GCL-0181) | Directory | Leaver (exit 14 Nov 2026). Account still **enabled = TRUE**.                                                                         | Disable within 1 working day.                                                                                                    |
| 2   | Aarti Deshpande (GCL-0181) | VPN       | Leaver. VPN account still **enabled = yes** (group: staff).                                                                          | Disable within 1 working day.                                                                                                    |
| 3   | Aarti Deshpande (GCL-0181) | Directory | **Post-exit activity.** Last logon **21 Nov 2026, 22:11 IST** — after exit.                                                          | Escalate to security lead today as a possible incident. Disable all accounts. Keep all logs. Do not contact the former employee. |
| 4   | Aarti Deshpande (GCL-0181) | VPN       | **Post-exit activity.** VPN sessions started **15 Nov 2026, 00:35 IST** and **21 Nov 2026, 22:10 IST** (389 MB and 613 MB outbound). | Escalate to security lead today as a possible incident. Disable all accounts. Keep all logs. Do not contact the former employee. |
| 5   | Harshad Shaikh (GCL-0182)  | Directory | Leaver (exit 16 Oct 2026). Account still **enabled = TRUE**.                                                                         | Disable within 1 working day.                                                                                                    |
| 6   | Harshad Shaikh (GCL-0182)  | VPN       | Leaver. VPN account still **enabled = yes** (group: staff).                                                                          | Disable within 1 working day.                                                                                                    |
| 7   | Madhuri Gavade (GCL-0037)  | VPN       | Leaver (exit 30 Sep 2026). Directory disabled, but VPN still **enabled = yes**, group **admin**.                                     | Disable within 1 working day.                                                                                                    |
| 8   | Seema Pujari (CTR-04)      | Directory | Expired contractor (`access_end` 31 Oct 2026). Account still **enabled = TRUE**.                                                     | Disable within 1 working day and notify sponsor GCL-0154.                                                                        |
| 9   | Kailas Sawant (CTR-12)     | VPN       | Expired contractor (`access_end` 15 Nov 2026). VPN still **enabled = yes** (group: vendor).                                          | Disable within 1 working day and notify sponsor GCL-0188.                                                                        |

**Total findings:** 9 — **2 Critical** (post-exit activity), **7 High** (leaver or expired-contractor access still enabled).

---

## 3. Message to the IT Team

**To:** IT Team, Ghatpath Coach Lines
**From:** Access Review
**Subject:** Urgent — disable post-exit access for Aarti Deshpande (GCL-0181)

Hi IT team,

The most urgent item from this quarter's access review is **Aarti Deshpande (GCL-0181)**. She left the company on **14 November 2026**, but her **directory and VPN accounts are still enabled**, and the VPN logs show sessions **after her exit** — at **15 Nov 2026 00:35 IST** and **21 Nov 2026 22:10 IST** — with large outbound data volumes. Please disable all her accounts **today**, preserve the logs, and treat this as a possible incident. Please do **not** contact the former employee.

Please also disable the following accounts within one working day:

- **Harshad Shaikh (GCL-0182)** — directory and VPN
- **Madhuri Gavade (GCL-0037)** — VPN (group: admin)
- **Seema Pujari (CTR-04)** — directory (expired contractor; notify sponsor GCL-0154)
- **Kailas Sawant (CTR-12)** — VPN (expired contractor; notify sponsor GCL-0188)

Thank you.

---

## 4. Evidence summary

| Finding      | Evidence (timestamps in IST)                                                                                                                   |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| F-003        | Directory `last_logon_utc` = 2026-11-21T16:41:07Z → **21 Nov 2026, 22:11 IST**                                                                 |
| F-004        | VPN session VS100227 start 2026-11-14T19:05:33Z → **15 Nov 2026, 00:35 IST**; VS100247 start 2026-11-21T16:40:12Z → **21 Nov 2026, 22:10 IST** |
| F-001, F-002 | Directory `enabled = TRUE`; VPN `enabled = yes` — exit 14 Nov 2026                                                                             |
| F-005, F-006 | Directory `enabled = TRUE`; VPN `enabled = yes` — exit 16 Oct 2026                                                                             |
| F-007        | VPN `enabled = yes`, group `admin` — exit 30 Sep 2026                                                                                          |
| F-008        | Directory `enabled = TRUE` — contractor `access_end` 31 Oct 2026                                                                               |
| F-009        | VPN `enabled = yes`, group `vendor` — contractor `access_end` 15 Nov 2026                                                                      |

---

## 5. Verification

The machine-readable findings file `findings.csv` was validated with `tools/check_findings.py`:

---

## 6. Notes on methodology

- **Leavers** were taken from `hr/hr_roster.csv` where `status = Left` and `exit_date ≤ 30 Nov 2026`. Where an `employee_id` appeared more than once (GCL-0060), the row with the latest `join_date` was used, per policy section 3.
- **Expired contractors** were taken from `hr/contractors.csv` where `access_end < 30 Nov 2026`. CTR-07 (`access_end` 30 Nov 2026) was **not** treated as expired.
- **"Enabled"** was interpreted per policy section 4: `TRUE` (directory), `Active` or `Locked` (Booking Console), `Y` (finance), `yes` (VPN).
- **Timestamps** were converted from UTC to IST before comparison with HR calendar dates.
- **Scope note:** This submission covers the leaver and contractor account checks required for the Task 2 certificate. A fuller review covering excess roles, dormancy, unmatched accounts, unregistered service accounts and segregation-of-duties conflicts is available separately in `findings.csv`.
