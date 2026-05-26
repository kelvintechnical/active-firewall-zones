# Lab: Inspecting Active Firewall Zones — Production Bindings and Drift

- **Series:** linux-ops-mastery — RHCSA Firewall
- **Subjects covered:** `firewall-cmd --get-active-zones`, `--get-default-zone`, `--list-all` scoped per active zone, runtime vs `--permanent` comparisons, correlating **interfaces** and **sources** to policy, service/port inventory under real bindings
- **Career arcs covered:** RHCSA (verify tasks post-reboot), RHCE (assertions in playbooks), SRE (on-call “why is this NIC wide open?”), DevOps (config drift hunting), AI/MLOps (multi-NIC training nodes)
- **Prerequisite:** Lab **firewalld-zones** (vocabulary) — this lab is the **ops audit** companion, not the catalog tour
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 health + default · 2–3 parse active map · 4 per-zone deep inventory · 5 drift runtime vs permanent · 6 capstone report + cleanup

---

## Objective

Lab **firewalld-zones** taught the **flashcards** — every zone name and its intent. **This** lab teaches the **wiring diagram**: which **interfaces** and **source CIDRs** are attached to which zones **right now**, what services/ports each active zone actually exposes, and whether **runtime** diverges from **`--permanent`** (a classic post-change-window surprise).

You will not reorganize NICs here — that is **Lab 61**. You will read like an auditor preparing a Sev-2 handoff: default zone, active map, per-zone `list-all`, and a drift matrix.

> **Lab safety note:** Read-only inspection plus `/tmp` report file. **Cleanup** deletes the report — no firewall mutations.

---

## Concept: “Active” Means “Has Bindings,” Not “Busy with Packets”

```
firewalld's view:

  ZONE A  ◄── interface ens160, source 10.0.0.0/24
  ZONE B  ◄── interface ens192

`--get-active-zones` only lists zones that currently own
at least one binding (interface or source).
Default zone may still apply to *unclassified* traffic.
```

> **Why this matters:** On-call tickets rarely say “zone” — they say “eth1 is wrong.” This lab maps NIC lines to policy blocks you can screenshot.

---

## 📜 Why “Active Zone Inspection” Became an Ops Discipline — The Story

Firewalls used to be static files you could `diff` against Git. `firewalld` split configuration into **runtime** (kernel-enforced now) and **permanent** (files describing next boot). Automation and human hotfixes both touch runtime first — which means production can **silently diverge** from the supposedly authoritative permanent tree until someone runs `reload` or reboots.

Operational discipline therefore adds a recurring question: **“What is active on the NICs that carry customer traffic?”** Not the philosophical list of all zones — only the **subset currently bound**. Red Hat Enterprise Linux has shipped `firewalld` as the default firewall service since **RHEL 7**, and multi-interface servers only grew more common afterward — same daemon, more wiring.

> **The point of the story:** Auditing **active** bindings is how you catch “we fixed it in the file but not in the firewall” before a reboot does it for you at 3 AM.

---

## 👪 The Active Inspection Family — Who Lives There

### By question

| Question | Command |
|---|---|
| What zones have bindings? | `firewall-cmd --get-active-zones` |
| What is fallback default? | `firewall-cmd --get-default-zone` |
| What does this zone allow? | `firewall-cmd --list-all --zone=Z` |
| What does disk say? | `firewall-cmd --permanent --list-all --zone=Z` |

### By binding type

| Type | Appears as |
|---|---|
| Interface | `interfaces: ens160` |
| Source CIDR | `sources: 192.0.2.0/24` |

### By contrast with Lab 56

| Lab 56 | Lab 60 (this) |
|---|---|
| Catalog **every** zone template | Focus **only** on zones with live bindings |
| Learn names/trust | Learn **wiring + drift** |

> **The point of the family tree:** Catalog ≠ audit. Both skills are mandatory.

---

## 🔬 The Anatomy of `--get-active-zones` — In One Diagram

```
$ firewall-cmd --get-active-zones
public
  interfaces: ens160
internal
  interfaces: ens192
  sources: 198.51.100.0/24
```

Parse tree:

```
public                          ← active zone header
  interfaces: ens160           ← NIC bound here
internal                        ← second active zone header
  interfaces: ens192           ← second NIC
  sources: 198.51.100.0/24      ← optional source-based mapping
```

> **Reading rule:** Indentation groups lines under the nearest **non-indented** zone name above them.

---

## 📚 Active Zone Inspection Reference Table

| Task | Command | Notes |
|---|---|---|
| Quick map | `firewall-cmd --get-active-zones` | Start here on any pager |
| Default | `firewall-cmd --get-default-zone` | Compare to each binding |
| Rich runtime | `firewall-cmd --list-all --zone=public` | Services + ports + masquerade |
| Rich permanent | `firewall-cmd --permanent --list-all --zone=public` | Drift detection |
| NIC list | `ip -br addr` | Correlate interface names to subnets |
| Persistence files | `ls /etc/firewalld/zones` | When you need raw XML story |

> **Rule one of audits:** Always capture **default + active + per-zone list-all** in the same ticket attachment.

---

## 🧪 Extended Verification Playbook (Optional Depth)

| Situation | Command | What “good” looks like |
|---|---|---|
| Policy version | `firewall-cmd --version` | Matches classroom docs / support matrix |
| Panic flag | `firewall-cmd --query-panic` | Should be `no` on healthy hosts |
| Full zone dump (careful) | `firewall-cmd --list-all-zones \| wc -l` | Huge number → always prefer targeted audits |
| Interface driver context | `ethtool -i "$IFACE" 2>/dev/null \| head` | Helpful when NIC names bounce with drivers |
| Routing context | `ip route` | Explains asymmetric paths that confuse zone logic |
| DNS vs IP binding | `getent hosts hostname` | Mis-DNS rarely affects zones but often affects testers |
| Historical edits | `ls -lt /etc/firewalld` | Recently touched files explain “who changed what” |
| Correlation to NM | `nmcli -f DEVICE,STATE,CONNECTION dev` | Shows which connection profile owns each NIC |

This playbook is for **production audits** and post-incident reviews — it is intentionally broader than the minimum RHCSA verification path.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | Verifying your own exam changes means reading active map, not assuming UI defaults. |
| **RHCE candidate** | Assert `get-active-zones` output in post-conditions — catches missing `--permanent`. |
| **SRE / Platform** | Pager duty: prove which NIC is in `trusted` before you blame the app team. |
| **DevOps** | Golden AMI checks should include active zone map hash. |
| **AI / MLOps** | GPU vs management NIC audit — different subnets, different zones. |

---

## 🔧 The 6 Tasks

> Read-only except `/tmp` report artifact.

---

### Task 1 — Service health + default zone snapshot

**Purpose:** Establish daemon liveness and global default before reading bindings.

```bash
sudo -i
systemctl is-active firewalld
firewall-cmd --state
firewall-cmd --get-default-zone
```

**Human-Readable Breakdown:** If `firewalld` is not `active`, later listings fail — fail fast here.

**Reading it left to right:** `state` == `running` is the boolean operators expect.

**The story:** Auditors timestamp health checks — you mimic that habit with `date` optionally.

**Expected output:**

```text
active
running
public
```

**Switches**

| Token | Meaning |
|---|---|
| `systemctl is-active` | Quick boolean |
| `--state` | Daemon-level running |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| inactive | `systemctl start firewalld` |

---

### Task 2 — Core A: print active zone map and NIC addresses side by side

**Purpose:** Correlate **kernel interface names** with **zone ownership**.

```bash
firewall-cmd --get-active-zones
ip -br addr
```

**Human-Readable Breakdown:** `ens*` lines should match `interfaces:` lines — if not, investigate VPN/tunnel interfaces.

**Reading it left to right:** First output is policy ownership; second is L3 addressing reality.

**The story:** “Why is this /24 hitting the wrong zone?” almost always starts with these two commands diffed mentally.

**Expected output:**

```text
public
  interfaces: ens160
lo               UNKNOWN        127.0.0.1/8
ens160           UP             192.0.2.10/24
```

**Switches**

| Token | Meaning |
|---|---|
| `ip -br addr` | Brief addresses per iface |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Extra virbr / docker bridges | Normal — note bindings carefully |

---

### Task 3 — Core B: for each active zone header, run `list-all`

**Purpose:** Build the **policy inventory** per active zone (services/ports/masquerade).

```bash
for z in $(firewall-cmd --get-active-zones | awk '/^[a-zA-Z]/ {print $1}'); do
  echo "######## ZONE:$z ########"
  firewall-cmd --list-all --zone="$z" || true
done
```

**Human-Readable Breakdown:** Awk grabs zone tokens at line start — indentation lines are skipped.

**Reading it left to right:** Loop body is your automated audit attachment generator.

**The story:** This loop is copy-paste gold for weekly compliance email.

**Expected output:**

```text
######## ZONE:public ########
public (active)
  target: default
  services: cockpit dhcpv6-client ssh
...
```

**Switches**

| Token | Meaning |
|---|---|
| `--list-all --zone` | Full runtime stanza |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Awk picks wrong tokens | Fallback: manually call `--list-all` twice for your two zones |

---

### Task 4 — Verification: compare `--list-all` vs `--permanent --list-all` per active zone

**Purpose:** Surface **drift** — the soul of this lab.

```bash
for z in $(firewall-cmd --get-active-zones | awk '/^[a-zA-Z]/ {print $1}'); do
  echo "######## DRIFT:$z ########"
  echo "-- runtime --"; firewall-cmd --list-all --zone="$z" | egrep 'services|ports|masquerade|forward'
  echo "-- permanent --"; firewall-cmd --permanent --list-all --zone="$z" | egrep 'services|ports|masquerade|forward'
done
```

**Human-Readable Breakdown:** `egrep` reduces noise — you only compare the high-risk fields.

**Reading it left to right:** If lines differ, someone edited runtime only or permanent only — investigate before reboot.

**The story:** The worst outages are “we rebooted for patching and the firewall came back different.”

**Expected output:**

```text
######## DRIFT:public ########
-- runtime --
  services: cockpit dhcpv6-client ssh
  ports:
  masquerade: no
  forward: yes
-- permanent --
  services: cockpit dhcpv6-client ssh
  ports:
  masquerade: no
  forward: yes
```

**Switches**

| Token | Meaning |
|---|---|
| `--permanent --list-all` | On-disk policy projection |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Differences shown | Decide source of truth → `reload` or runtime adds |

---

### Task 5 — Edge case: source-based zones + rich rules peek

**Purpose:** Some hosts bind **CIDR sources** instead of NICs — learn to recognize the stanza.

```bash
firewall-cmd --list-all --zone=trusted 2>/dev/null | head || echo "trusted not active"
firewall-cmd --list-rich-rules --zone=public | head
```

**Human-Readable Breakdown:** `trusted` may be inactive — that is fine. Rich rules sample shows advanced matches beyond simple services.

**Reading it left to right:** Rich rules appear rarely on exam VMs but often in real DC firewalls.

**The story:** When `services:` looks tight yet traffic still passes, **rich rules** are suspect #1.

**Expected output:**

```text
trusted not active
(no rich rules or a small list)
```

**Switches**

| Token | Meaning |
|---|---|
| `--list-rich-rules` | Advanced match/accept language |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Long output | Pipe through `head` / `less` |

---

### Task 6 — Capstone: single `/tmp` audit bundle + cleanup

**Purpose:** Produce one attachment a shift lead can read without shell access.

```bash
REPORT=/tmp/firewalld-active-audit.txt
{
  date
  firewall-cmd --get-default-zone
  firewall-cmd --get-active-zones
  ip -br addr
  for z in $(firewall-cmd --get-active-zones | awk '/^[a-zA-Z]/ {print $1}'); do
    echo "######## $z ########"
    firewall-cmd --list-all --zone="$z"
  done
} | tee "$REPORT"

wc -l "$REPORT"
```

**Human-Readable Breakdown:** Timestamp + default + active map + addresses + inventories = complete story.

**The story:** This is the file you’d upload to the ticket — then delete locally for privacy.

**Expected output:**

```text
public
  interfaces: ens160
...
120 /tmp/firewalld-active-audit.txt
```

**Switches**

| Token | Meaning |
|---|---|
| `wc -l` | Validates non-trivial content |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| huge file | Trim with `head` selectively |

**Cleanup**

```bash
rm -f /tmp/firewalld-active-audit.txt
```

---

## 🔍 Active Zone Audit Decision Guide

```
Pager says "wrong firewall"?
  │
  ├── "Which NIC is involved?"
  │       └── ip -br addr + get-active-zones
  │
  ├── "Which zone owns that NIC?"
  │       └── Match interface line under zone header
  │
  ├── "What does that zone allow?"
  │       └── firewall-cmd --list-all --zone=Z
  │
  ├── "Will reboot change behavior?"
  │       └── diff runtime vs permanent list-all
  │
  └── "Need to move NIC to another zone?"
          └── Lab 61 reassign-interfaces-zones
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Confirm `firewalld` active + record default zone
- [ ] 02 Print `get-active-zones` beside `ip -br addr`
- [ ] 03 Loop `list-all` across active zone names
- [ ] 04 Compare runtime vs permanent high-risk fields for drift
- [ ] 05 Peek `trusted` (if any) + sample `list-rich-rules` on `public`
- [ ] 06 Generate `/tmp` audit via `tee`, verify size, delete in Cleanup

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Skipping permanent compare | Reboot surprise | Always pair runtime/permanent |
| Trusting Lab 56 alone | Missing NIC context | Run this audit when wiring changes |
| Ignoring `sources:` | “No interfaces but zone active” | Read full stanza |
| Pasting huge outputs | TL;DR incident notes | `egrep` high-signal lines |
| Assuming one NIC | Partial map | List all non-loopback ifaces |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize `get-active-zones` + `list-all --zone` as verification duo after every firewall task.

**RHCE candidate**
- Show post-task Molecule test asserting substring in `get-active-zones` output.

**SRE / Platform interview**
- Walk through diagnosing “secondary NIC too open” using this audit ordering.

**DevOps**
- Emit this bundle from a canary host hourly — diff in object storage.

**AI / MLOps**
- Multi-rail InfiniBand/Ethernet — document each rail’s zone separately.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| [firewalld-zones](https://github.com/kelvintechnical/firewalld-zones) | Vocabulary prerequisite |
| [reassign-interfaces-zones](https://github.com/kelvintechnical/reassign-interfaces-zones) | When audit says “move NIC” |
| [default-firewall-zone](https://github.com/kelvintechnical/default-firewall-zone) | Default vs binding interactions |
| [firewalld-add-services](https://github.com/kelvintechnical/firewalld-add-services) | After audit shows missing `ssh`/`http` |

---

## 🎓 After the Lab — 60-Second Oral Exam

Answer out loud without scrolling:

- What does **active** mean in `get-active-zones` (bindings vs packet volume)?
- Why compare **runtime** `list-all` to **`--permanent` `list-all`** before rebooting?
- How do you know a zone is active if it has **no** `interfaces:` line?
- Name the command that maps NIC names to IP addresses in this lab.
- Which later lab actually **moves** NICs after you audit them here?

If any answer wobbles, redo Tasks 2–4 slowly — auditing is a repeatable script, not a talent.

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
