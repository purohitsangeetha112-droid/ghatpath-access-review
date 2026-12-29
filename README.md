# Task 3: Threat Hunt in DNS Logs

**Company:** Ghatpath Coach Lines (fictional)  
**Hunt period:** 16 November 2026 00:00 IST to 22 November 2026 23:59 IST  
**Analyst:** Sangeetha Kumari  
**Classification:** Internal

---

## Summary

A one-week DNS threat hunt across both the head-office resolver and the depot resolver identified **two malicious patterns** after removing normal company services and change-window traffic:

1. **Beaconing (H1)** — `BGM-CTR-02` (Belagavi depot ticket counter PC) queried `status.cdn-mirror-sync.example` every ~5 minutes from **17 November 2026 14:25:07 IST** to **22 November 2026 23:59:12 IST** (1,562 queries). This matches the reported “very slow since Tuesday” incident (`CHG-2026-121`).
2. **DNS tunnelling (H3)** — `HQ-SRV-RPT01` (head-office reporting server) sent **1,062 TXT queries** to `cloudsync-backup.example` on **21 November 2026 between 01:11:41 and 02:35:17 IST**, using **1,041 unique long random subdomains** with sequence numbers (`00000`, `00001`, …). This indicates data exfiltration.

Recommended action: block `cdn-mirror-sync.example` and `cloudsync-backup.example` at both resolvers and isolate both hosts for forensic investigation.

---

## Step 1 — Learn what DNS is

DNS logs record every domain name that devices ask the resolver to look up. We used the full week of DNS logs from:

- head-office resolver (`dns-hq`, UTC timestamps)
- depot resolver (`dns-depots`, IST timestamps)

---

## Step 2 — Look at the log

| Log file | Records | Damaged lines | First seen (IST) | Last seen (IST) |
|---|---:|---:|---|---|
| `logs/dns-hq.jsonl.gz` | 82,834 | 3 | 2026-11-16 00:00:07 | 2026-11-22 23:59:48 |
| `logs/dns-depots.log.gz` | 37,828 | 2 | 2026-11-16 00:00:11 | 2026-11-22 23:59:xx |
| **Combined after deduplication** | **120,605** | **5** | | |

The most common domains are routine company and vendor services: `ghatpath.example`, `gcl.internal`, `fastcdn.example`, `avshield.example`, and `officecloud.example`.

---

## Step 3 — Count the questions

### Top 20 registered domains

| Rank | Domain | Queries |
|---:|---|---:|
| 1 | `ghatpath.example` | 24,650 |
| 2 | `gcl.internal` | 21,992 |
| 3 | `fastcdn.example` | 17,479 |
| 4 | `avshield.example` | 10,326 |
| 5 | `officecloud.example` | 8,642 |
| 6 | `jobsbatmya360.example` | 4,232 |
| 7 | `typeface.example` | 3,705 |
| 8 | `gaonportal.example` | 2,000 |
| 9 | `osvendor.example` | 1,564 |
| 10 | `cdn-mirror-sync.example` | 1,562 |
| 11 | `browsercorp.example` | 1,549 |
| 12 | `camvault.example` | 1,456 |
| 13 | `hoteltools.example` | 1,351 |
| 14 | `osupdates.example` | 1,115 |
| 15 | `cloudsync-backup.example` | 1,063 |
| 16 | `lodgestore.example` | 991 |
| 17 | `rasoi-club.example` | 782 |
| 18 | `sahyapay.example` | 744 |
| 19 | `yogakatta.example` | 661 |
| 20 | `paysetu.example` | 600 |

### Top 10 devices

| Rank | Hostname | Queries |
|---:|---|---:|
| 1 | `BGM-CTR-02` | 3,123 |
| 2 | `HQ-LT-ACC07` | 2,812 |
| 3 | `HQ-CC-11` | 2,121 |
| 4 | `HQ-SRV-BKG01` | 2,118 |
| 5 | `HQ-SRV-BKG02` | 2,108 |
| 6 | `HQ-CC-20` | 2,060 |
| 7 | `HQ-CC-17` | 2,035 |
| 8 | `HQ-CC-13` | 2,021 |
| 9 | `HQ-CC-08` | 1,995 |
| 10 | `HQ-CC-02` | 1,994 |

---

## Step 4 — Remove the normal ones

Removed all domains listed in `network/known_services.csv` (17 services) and `sahyapay.example` (new payment partner documented in `CHG-2026-118`).

Top unknown domains remaining:

| Device | Domain | Queries |
|---|---|---:|
| `BGM-CTR-02` | `cdn-mirror-sync.example` | 1,562 |
| `HQ-SRV-RPT01` | `cloudsync-backup.example` | 1,063 |
| Multiple laptops and call-centre PCs | `jobsbatmya360.example` | 76–120 each |

`jobsbatmya360.example` appears across many devices in low volume, consistent with normal employee browsing. The two domains contacted by a **single device** each are the interesting findings.

---

## Step 5 — Look for strange things

### 5.1 Beaconing (H1) — `BGM-CTR-02` → `cdn-mirror-sync.example`

- Total queries: **1,562**
- Query type: all `A`, all `NOERROR`
- Unique qname: `status.cdn-mirror-sync.example`
- First seen: **2026-11-17 14:25:07 IST**
- Last seen: **2026-11-22 23:59:12 IST**
- Median inter-query gap: **297.11 seconds** (minimum 255 s, maximum 644.9 s)
- Night activity: **302 queries between 00:00 and 05:00 IST**

This is a regular ~5-minute beacon running day and night from one device to an unknown domain.

### 5.2 DNS tunnelling (H3) — `HQ-SRV-RPT01` → `cloudsync-backup.example`

- Total queries: **1,063**
- Query types: 1,062 `TXT`, 1 `A`
- Window: **2026-11-21 01:11:41 IST to 02:35:17 IST**
- Unique qnames: **1,041**
- Median inter-query gap: **4.73 seconds**
- Example qnames:
  - `mjxw623jnztxgx3on53dembsgyxgg43w.00000.k7q2.t.cloudsync-backup.example`
  - `mjxw623jnztv62lefr2heylwmvwf6zdborssy4tpov2gklddn5qwg2bm.onswc5bmmzqxezk7nfxhelddnbqw43tfnqwhayltonsw4z3fojpxezlg.00001.k7q2.t.cloudsync-backup.example`

Long random subdomain labels with incrementing sequence numbers sent in TXT records are characteristic of DNS tunnelling.

---

## Step 6 — Write one finding

The device `BGM-CTR-02` (Belagavi depot ticket counter PC) is infected with malware that queries `status.cdn-mirror-sync.example` roughly every five minutes. Activity began on Tuesday 17 November 2026 at 14:25:07 IST and continued until Sunday 22 November 2026 at 23:59:12 IST, with 1,562 A-record queries including 302 overnight queries between 00:00 and 05:00 IST. The median gap is 297.11 seconds, with minimum 255 seconds and maximum 644.9 seconds, so the interval is regular but not perfectly equal—consistent with command-and-control beaconing. This matches the report that the PC was “very slow since Tuesday.” The restart on Friday 20 November (`CHG-2026-121`) changed the device IP from `10.23.0.42` to `10.23.0.57` but did not stop the beaconing. Because `cdn-mirror-sync.example` is not in `known_services.csv` and only this one device contacts it, the activity is suspicious.

Separately, `HQ-SRV-RPT01` (the nightly reporting server) showed DNS tunnelling on Saturday 21 November 2026 between 01:11 and 02:35 IST: 1,062 TXT queries to `cloudsync-backup.example` using 1,041 unique long random subdomains with sequence numbers (`00000`, `00001`, …). This strongly indicates data exfiltration, most likely nightly sales reports.

**Next actions:** block both domains at both resolvers, isolate `BGM-CTR-02` and `HQ-SRV-RPT01`, and investigate what data left `HQ-SRV-RPT01`. Decode TXT payloads locally only; do not upload decoded data.

---

## Benign look-alikes ruled out

| Pattern | Device(s) | Why it is benign |
|---|---|---|
| `api.ghatpath.example` every 5 minutes | `*-KSK-01` kiosks | Heartbeat documented in `known_services.csv` and `CHG-2026-109` (moved from 10 to 5 minutes). |
| `wpad.gcl.internal` NXDOMAIN every 15 minutes | `*-PRN-01` printers | Known misconfiguration `INC-2291`, documented in `known_services.csv`. |
| `<32-hex>.rep.avshield.example` TXT | Windows PCs | File-reputation hash checks, documented in `known_services.csv`. |
| `sahyapay.example` from 18 Nov 11:00 IST | `HQ-SRV-BKG01`, `HQ-SRV-BKG02` | New payment partner documented in `CHG-2026-118`. |
| `jobsbatmya360.example`, `hoteltools.example`, `lodgestore.example`, `rasoi-club.example`, `yogakatta.example` | Many laptops / call-centre PCs | Low volume per device, consistent with user browsing. |

---

## Log problems found and handled

| Problem | Where | Handling |
|---|---|---|
| **Time zones differ** | HQ log = UTC (`Z` suffix); depot log = IST with no marker | Depot timestamps converted to UTC by subtracting 5 h 30 min before comparison and lease lookup. |
| **Damaged lines** | 3 in HQ log, 2 in depot log | Discarded; parsers return `None`. |
| **Exact duplicate lines** | 57 records | Deduplicated using full tuple `(ts, client, qname, qtype, rcode, resp_len)`. |
| **Case and trailing-dot variance** | Depot `qname` (e.g. `API.GHATPATH.EXAMPLE`, `files.gcl.internal.`) | Normalised with `.strip().rstrip(".").lower()` before grouping. |
| **IP reuse and lease change** | `BGM-CTR-02` moved from `10.23.0.42` to `10.23.0.57` at `CHG-2026-121` | Every record mapped through `Leases.host_at(ip, ts)`; 0 unmatched records. |

---

## Deliverables

- `starter/dnshunt.py` — completed helper functions (`parse_depot_line`, `normalise_qname`, `Leases.host_at`); all 8 tests pass.
- `step3_counts.py` — reproduces Step 3 and Step 4 counts.
- `step5_deep.py` — reproduces Step 5 detailed analysis.
- `findings.csv` — structured findings, including benign look-alikes.
- `blocklist.txt` — recommended domains to block.
- `detections.md` — detection rules for H1, H2, and H3 with alert counts.
- `README.md` — this report.

---

## Reproduction

From the repository root:

```bash
python starter/test_dnshunt.py -v
python starter/first_look.py logs/dns-hq.jsonl.gz
python step3_counts.py
python step5_deep.py
python tools/check_hunt.py findings.csv blocklist.txt
