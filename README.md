# Task 2: Quarterly User Access Review

**Company:** Ghatpath Coach Lines Pvt Ltd (fictional)  
**Review date:** Monday, 30 November 2026  
**Prepared by:** Purohit Sangeetha  
**Policy applied:** `policy/ACCESS-POLICY.md` (v1.3)

---

## 1. What this review is and why it was done

When an employee leaves a company or a contractor’s engagement ends, their system accounts must be switched off. If they remain enabled, an ex-staff member or expired contractor can still sign in — for example to access customer data, change bookings, or approve payments.

This review checks:
- who left the company (or has an expired contract) as of **30 November 2026**, and
- whether their accounts are still **enabled** in the company systems (Directory and VPN), and
- whether any account shows **activity after the permitted end date**.

---

## 2. What I did (Method)

1. **Read the standard** (`policy/ACCESS-POLICY.md`):
   - `exit_date` / `access_end` is the **last permitted day**; access is allowed until **23:59:59 IST** on that day.
   - A contractor is expired if `access_end` is **before** 30 November 2026.
   - Timestamps in exports are not all in the same time zone, so I converted all **UTC → IST (UTC + 5:30)** before comparing against HR dates.
   - “Enabled” differs per system: Directory `TRUE`, Booking Console `Active` or `Locked`, Finance `Y`, VPN `yes`.

2. **Built the leaver list** from `hr/hr_roster.csv`:
   - Filtered `status = Left` with `exit_date` on or before 30 Nov 2026.
   - Where an `employee_id` appeared twice (GCL-0060), used the row with the **latest `join_date`** (Active), as required by policy.

3. **Built the expired contractor list** from `hr/contractors.csv`:
   - Checked `access_end` before 30 Nov 2026.
   - Note: CTR-07 has `access_end = 30 Nov 2026`, which is **not before** the review date, so not expired.

4. **Checked each leaver/contractor in the exports**:
   - `exports/directory_accounts.csv` by `employee_id` / contractor work email
   - `exports/vpn_accounts.csv` by `username`
   - Verified whether the account is still enabled.

5. **Checked post-exit activity**:
   - Directory: `last_logon_utc`
   - VPN: rows in `exports/vpn_sessions.csv` with `start_utc` after exit
   - Converted each timestamp to **IST** and compared against the person’s last allowed day.

6. **Wrote findings** in `findings.csv` and validated with `tools/check_findings.py`:
   - Result: **17 PASS, 0 FAIL**

---

## 3. Findings table

| # | Person | System | Problem | What to do |
|---|---|---|---|---|
| 1 | Aarti Deshpande (GCL-0181) | Directory | Leaver (exit 14 Nov 2026). Account still **enabled = TRUE**. | Disable within 1 working day. |
| 2 | Aarti Deshpande (GCL-0181) | VPN | Leaver. VPN account still **enabled = yes** (group: staff). | Disable within 1 working day. |
| 3 | Aarti Deshpande (GCL-0181) | Directory | **Post-exit activity.** Last logon **21 Nov 2026 22:11 IST**, after exit. | Escalate to security lead today as a possible incident. Disable all accounts. Keep logs. Do not contact the former employee. |
| 4 | Aarti Deshpande (GCL-0181) | VPN | **Post-exit activity.** VPN sessions **15 Nov 2026 00:35 IST** and **21 Nov 2026 22:10 IST** (389 MB and 613 MB outbound). | Escalate to security lead today as a possible incident. Disable all accounts. Keep logs. Do not contact the former employee. |
| 5 | Harshad Shaikh (GCL-0182) | Directory | Leaver (exit 16 Oct 2026). Account still **enabled = TRUE**. | Disable within 1 working day. |
| 6 | Harshad Shaikh (GCL-0182) | VPN | Leaver. VPN account still **enabled = yes** (group: staff). | Disable within 1 working day. |
| 7 | Madhuri Gavade (GCL-0037) | VPN | Leaver (exit 30 Sep 2026). Directory disabled, but VPN still **enabled = yes**, group **admin**. | Disable within 1 working day. |
| 8 | Seema Pujari (CTR-04) | Directory | Expired contractor (`access_end` 31 Oct 2026). Account still **enabled = TRUE**. | Disable within 1 working day and notify sponsor GCL-0154. |
| 9 | Kailas Sawant (CTR-12) | VPN | Expired contractor (`access_end` 15 Nov 2026). VPN still **enabled = yes**, group **vendor**. | Disable within 1 working day and notify sponsor GCL-0188. |

**Total: 9 findings — 2 Critical (post-exit activity), 7 High (leaver or expired-contractor access still enabled).**

---

## 4. Why these findings were raised (evidence & reasoning)

- **Aarti Deshpande (GCL-0181)** — exit 14 Nov 2026.
  - Directory last logon: `2026-11-21T16:41:07Z` → **21 Nov 2026 22:11 IST** (after 14 Nov) → post-exit activity.
  - VPN session VS100227 start: `2026-11-14T19:05:33Z` → **15 Nov 2026 00:35 IST** (after 14 Nov).
  - VPN session VS100247 start: `2026-11-21T16:40:12Z` → **21 Nov 2026 22:10 IST**.
  - Both Directory and VPN accounts were still enabled.

- **Harshad Shaikh (GCL-0182)** — exit 16 Oct 2026. Directory and VPN still enabled; no post-exit activity found.

- **Madhuri Gavade (GCL-0037)** — exit 30 Sep 2026. Directory already disabled, but VPN still enabled with `admin` group.

- **Seema Pujari (CTR-04)** — contractor `access_end` 31 Oct 2026. Directory still enabled; Booking Console also active in the full export.

- **Kailas Sawant (CTR-12)** — contractor `access_end` 15 Nov 2026. VPN still enabled with `vendor` group.

---

## 5. Message to the IT Team

**To:** IT Team, Ghatpath Coach Lines  
**Subject:** Urgent — disable post-exit access for Aarti Deshpande (GCL-0181)

Hi IT team,

The most urgent item from this quarter's access review is **Aarti Deshpande (GCL-0181)**. She left on **14 November 2026**, but her **directory and VPN accounts are still enabled**, and the VPN logs show sessions **after her exit** — **15 Nov 2026 00:35 IST** and **21 Nov 2026 22:10 IST** — with large outbound data volumes. Please disable all her accounts **today**, preserve the logs, and treat this as a possible incident. Please do **not** contact the former employee.

Please also disable within one working day:

- **Harshad Shaikh (GCL-0182)** — directory and VPN
- **Madhuri Gavade (GCL-0037)** — VPN (group: admin)
- **Seema Pujari (CTR-04)** — directory (notify sponsor GCL-0154)
- **Kailas Sawant (CTR-12)** — VPN (notify sponsor GCL-0188)

Thank you.

---

## 6. Files in this repository

- `README.md` — this explanation, findings table, and IT message
- `findings.csv` — machine-readable findings validated by `tools/check_findings.py`
- `SUBMISSION.md` — short submission copy (optional)

Validation output from `tools/check_findings.py`:
