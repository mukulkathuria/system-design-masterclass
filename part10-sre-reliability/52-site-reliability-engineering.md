# Site Reliability Engineering (SRE): A Complete Guide

> "Hope is not a strategy." — Traditional SRE saying

---

## Table of Contents

1. What is SRE?
2. Eliminating Toil
3. Error Budgets
4. SLIs, SLOs, and SLAs
5. Blameless Postmortems
6. Incident Management
7. A Full Worked Postmortem Example
8. Agent Discussion (Q&A)
9. Top 10 Interview Questions

---

## 1. What is SRE?

### The Plain English Version

Imagine you run a restaurant. The kitchen staff (developers) want to constantly try new recipes,
rearrange the layout, and experiment with new equipment. The health inspector (operations) wants
everything to stay exactly the same so nothing breaks. These two groups are constantly at war.

Site Reliability Engineering (SRE) is Google's answer to that war. Instead of having "operations
people" who resist change and "developers" who demand it, SRE says: let's use software engineering
to make the operations job so automated and well-measured that change becomes safe and predictable.

**SRE = Applying software engineering principles to operations problems.**

### The Origin Story

In 2003, Google hired Ben Treynor Sloss and asked him to run "production" — the systems that keep
Google's services alive. He was a software engineer, not a traditional sysadmin. So he did what
engineers do: he wrote code to automate everything, measured what mattered, and built systems that
could heal themselves.

The idea spread across Google and eventually became a book ("Site Reliability Engineering"
published by O'Reilly in 2016) that changed how the entire industry thought about keeping software
alive in production.

### The Fundamental Tension

```
DEVELOPER MINDSET              OPS MINDSET
===================            ================
"Ship the feature!"            "Don't break things!"
"Move fast"                    "Move carefully"
"Customers want this"          "Customers want uptime"
"Change is good"               "Change is risk"

        |                             |
        +------------- WAR -----------+
```

Before SRE, this tension was managed politically. Ops could say "no" to deployments. Developers
would work around ops. Things got tense. Deployments became infrequent, big, risky events. When
things broke, people blamed each other.

SRE resolves this tension **mathematically**. It says: you have a reliability budget. As long as
your service is above the reliability target, you can spend your budget on risk (deployments,
experiments). When you're below the target, you must spend time fixing reliability. No politics.
Numbers.

### SRE vs DevOps

These two terms get confused a lot. Here is the honest distinction:

| Dimension | DevOps | SRE |
|-----------|--------|-----|
| What is it? | A philosophy / culture | A specific implementation of that philosophy |
| Origin | Emerged from industry practitioners (2008-2009) | Created at Google (2003) |
| Prescriptiveness | High-level principles | Specific practices (error budgets, SLOs, etc.) |
| Role definition | Often means "developer who also does ops" | Dedicated SRE team with specific mandate |
| Toil limit | Not specified | 50% hard limit |
| Key tool | CI/CD, collaboration | Error budgets, SLOs, blameless postmortems |

The Google SRE book says: "SRE is what you get when you ask a software engineer to design an
operations function." DevOps is the broader movement; SRE is one opinionated way to do DevOps.

You can think of it like this: DevOps is "eat healthy and exercise." SRE is a specific diet and
workout program with weekly measurements and rules.

### What Does an SRE Actually Do?

An SRE's time is split into two buckets:

```
SRE TIME ALLOCATION
===================

[###########50%###########] Engineering work
    - Building automation
    - Reducing toil
    - Improving systems
    - Capacity planning
    - Writing code

[###########50%###########] Operational work
    - On-call response
    - Incident handling
    - Monitoring review
    - Performance analysis

The 50/50 rule is enforced. If ops work exceeds 50%,
work is handed back to the development team until
engineering capacity is restored.
```

---

## 2. Eliminating Toil

### What is Toil?

Toil is the kind of work that makes experienced engineers want to quit. It is:

- **Manual**: You have to sit there and do it yourself
- **Repetitive**: You do the same thing over and over
- **Automatable**: A sufficiently motivated engineer could write code to do it
- **Reactive**: It comes at you (an alert, a ticket) rather than you planning it
- **No enduring value**: When you finish, you're back where you started — the work doesn't make the system better

**Real-world analogy**: Imagine being a bank teller in 1980 who manually counted cash for every
transaction. When ATMs were invented, that was toil elimination. The tellers didn't disappear —
they moved to higher-value work like loans and financial advice. SRE does the same thing for
operations.

**Examples of toil:**

- Manually restarting a service every Tuesday because it leaks memory
- Copying database records from one table to another by hand because a migration script doesn't exist
- Answering the same "how do I deploy?" question to new developers every week
- Manually checking 15 dashboards every morning to see if the system is healthy
- Running a capacity review spreadsheet by hand each month

### The 50% Rule

Google's SRE teams have a hard rule: **no more than 50% of an SRE's time should be spent on toil.**

Why 50% and not 0%? Because some toil is unavoidable. New systems have rough edges. Emergencies
happen. The goal is not zero toil but continuous reduction.

What happens if toil exceeds 50%? The SRE team escalates to management and the development team
takes back operational responsibility until the problem is fixed. This creates a real incentive for
developers to write more operable software.

### How to Identify Toil

Ask these questions about any task:

```
TOIL IDENTIFICATION CHECKLIST
==============================

[ ] Does this require human judgment, or could a script decide?
[ ] Does completing this task make future occurrences less likely?
[ ] Would I be comfortable automating this and never doing it manually again?
[ ] Is this triggered by a system event (alert, cron) vs. me planning it?
[ ] If I did this 100 more times, would the system be better off?
[ ] Is there a runbook for this? (If yes, it's probably toil)

If you answered "no" to the first two and "yes" to the rest: IT IS TOIL.
```

### The Toil Reduction Ladder

Toil reduction is not an on/off switch. It happens in stages:

```
TOIL REDUCTION LADDER
=====================

Level 4: SELF-HEALING
    +----------------------------------+
    |  System detects and fixes        |
    |  itself automatically.           |
    |  Human never involved.           |
    |  Example: K8s restarts pod       |
    +----------------------------------+
              ^ eliminate alert

Level 3: AUTOMATION
    +----------------------------------+
    |  Human gets alert.               |
    |  Runs a script. Done in 30s.     |
    |  Example: ./restart-service.sh   |
    +----------------------------------+
              ^ automate response

Level 2: RUNBOOK
    +----------------------------------+
    |  Human gets alert.               |
    |  Follows written steps.          |
    |  Takes 15 minutes.               |
    |  Same steps every time.          |
    +----------------------------------+
              ^ document steps

Level 1: HEROICS
    +----------------------------------+
    |  Human gets alert.               |
    |  Figures it out from scratch.    |
    |  Takes 2 hours.                  |
    |  Tribal knowledge required.      |
    +----------------------------------+

Start here. Work your way up.
```

### Toil vs. Overhead vs. Engineering Work

Not all non-engineering work is toil. There is useful distinction:

| Type | Example | Is it bad? |
|------|---------|------------|
| Toil | Manually restarting a service | Yes — automate it |
| Overhead | Team meetings, hiring interviews | Mostly unavoidable |
| Engineering | Building an auto-restart system | No — this is the goal |

The goal of SRE is to convert toil into engineering work: instead of spending 2 hours restarting
services, spend 2 hours writing the system that restarts them automatically, then never think about
it again.

---

## 3. Error Budgets

### The Genius of Error Budgets

Here is a common lie in the software industry: "We target five nines of availability (99.999%)."

Why is that often a lie? Because five nines means only 5.26 minutes of downtime per year. Almost
no service achieves that. And more importantly: chasing impossible reliability targets has a cost.
You cannot deploy. You cannot experiment. Your developers are handcuffed.

The error budget reframes the question. Instead of asking "how reliable should we be?" it asks:
"how much unreliability can we afford?"

**Real-world analogy**: A city has a noise ordinance. Before 10 PM, you can make noise. After 10
PM, quiet. The ordinance doesn't say "never make noise" — it says "here's your budget." Throwing a
party until 9:59 PM is fine. Throwing one until midnight burns your budget and has consequences.

Error budgets work the same way.

### Calculating an Error Budget

```
ERROR BUDGET CALCULATION
=========================

Given:
  SLO = 99.9% availability
  Time period = 30 days

Step 1: Calculate total minutes
  30 days x 24 hours x 60 minutes = 43,200 minutes

Step 2: Calculate allowed downtime
  (100% - 99.9%) x 43,200 = 0.1% x 43,200 = 43.2 minutes

Step 3: Your error budget = 43.2 minutes per month

Translation:
  Your service can be down for up to 43.2 minutes this month.
  Every deployment that causes an outage spends this budget.
  When budget = 0, deployments must stop.
```

More examples:

| SLO Target | Monthly Downtime Budget |
|------------|------------------------|
| 99% | 7.2 hours |
| 99.5% | 3.6 hours |
| 99.9% | 43.2 minutes |
| 99.95% | 21.6 minutes |
| 99.99% | 4.32 minutes |
| 99.999% | 25.9 seconds |

### The Error Budget Burn-Down Chart

```
ERROR BUDGET BURN-DOWN (Monthly View)
======================================

Budget  |
100%    |############
        |            ########
 75%    |                    ####
        |                        ##  <- Deploy caused 10% burn
 50%    |                          ########
        |                                  ###
 25%    |                                     ######
        |                                           ####
  0%    |============================================== <- FREEZE LINE
        +--------------------------------------------------
        Day 1                                       Day 30

        ^ Deployments          ^ Major incident
        happening (small burns)  (big burn)

When the line hits 0%: ALL deployments freeze until next month.
```

### Error Budget Policy

An error budget policy is a written agreement about what happens at different burn rates. It
removes politics from deployment decisions.

```
SAMPLE ERROR BUDGET POLICY
============================

Budget Remaining | Action Required
-----------------+------------------------------------------
> 50%            | Normal operations. Deploy freely.
25% - 50%        | Review deployment risk. Prefer low-risk changes.
10% - 25%        | No new feature deployments. Bug fixes only.
                 | Weekly review with engineering leads.
< 10%            | Freeze all deployments except P0 fixes.
                 | Mandatory reliability sprint begins.
0%               | All hands on reliability. No feature work.
                 | Executive escalation if not resolved in 48h.
-----------------+------------------------------------------
```

### The Political Power of Error Budgets

Before error budgets, reliability debates were political:

- SRE: "We can't deploy, it's too risky"
- Dev team: "You're blocking our roadmap"
- Engineering VP: "Who do I side with?"

With error budgets, the debate becomes mathematical:

- Dashboard: "You have 12 minutes of error budget left"
- Dev team: "Okay, we'll wait until next month"
- SRE: "Or fix the memory leak and we'll restore the budget faster"

Nobody has to fight. The number makes the decision. This is the political power of error budgets:
they turn a culture war into a shared objective function.

**An important subtlety**: Error budgets also protect developers from over-cautious SREs. If the
SRE team refuses deployments when there is still 80% budget remaining, developers have an
objective measure to push back: "We have plenty of budget — your caution is not justified by data."

---

## 4. SLIs, SLOs, and SLAs

### The Hierarchy

```
SLI / SLO / SLA HIERARCHY
===========================

        +--------------------------------------+
        |              SLA                     |
        |  (Legal contract with customers)     |
        |  "If we miss this, we owe you        |
        |   credits / money."                  |
        |                                      |
        |    +-----------------------------+   |
        |    |           SLO              |   |
        |    |  (Internal target we aim   |   |
        |    |   for -- always stricter   |   |
        |    |   than the SLA)            |   |
        |    |                            |   |
        |    |   +-----------------+      |   |
        |    |   |      SLI        |      |   |
        |    |   |  (The actual    |      |   |
        |    |   |   measurement   |      |   |
        |    |   |   you collect)  |      |   |
        |    |   +-----------------+      |   |
        |    +-----------------------------+   |
        +--------------------------------------+

SLI: "Our p99 latency right now is 187ms"
SLO: "We aim for p99 latency < 200ms, 99.9% of the time"
SLA: "If p99 latency exceeds 500ms for > 1 hour, customers get 10% credit"
```

### SLI: Service Level Indicator

An SLI is a specific, measurable number that reflects user experience.

**Key rule**: Measure what users care about, not what's convenient to measure.

Bad SLIs:
- CPU utilization (users don't feel CPU usage directly)
- Memory usage (same problem)
- Network packets per second (too low-level)

Good SLIs:
- Request success rate (did the user get a valid response?)
- Request latency (how fast did the user get a response?)
- Error rate (what fraction of requests returned an error?)
- Availability (was the service reachable at all?)

**Real-world analogy**: A restaurant doesn't measure "how hot the oven was" as its quality metric.
It measures "how many customers said the food was good" and "how long did they wait." Those are the
things customers experience.

### SLO: Service Level Objective

An SLO is a target range for your SLI, over a time window.

**Format**: [SLI measurement] [comparison] [threshold] over [time window] for [X]% of requests.

**Example SLO definitions with real numbers:**

```
EXAMPLE SLOs FOR A PAYMENT API
================================

SLO 1: Availability
  "99.9% of payment requests will receive a non-5xx response
   over any rolling 30-day window."

SLO 2: Latency
  "95% of successful payment requests will complete in < 300ms
   over any rolling 30-day window."
  "99% of successful payment requests will complete in < 1000ms
   over any rolling 30-day window."

SLO 3: Error Rate
  "The error rate for payment requests will not exceed 0.1%
   over any rolling 24-hour window."

SLO 4: Freshness (for a data pipeline)
  "95% of data records will be available in the reporting
   system within 5 minutes of being created in the source
   system, over any rolling 7-day window."
```

**Why have multiple latency SLOs?** Because a single threshold hides distribution shape. A service
could have 94% of requests at 10ms and 6% at 30 seconds — the average looks fine but users are
suffering. By setting p95 and p99 targets, you catch this.

### SLA: Service Level Agreement

An SLA is a legal contract. If you miss an SLA, you face financial consequences (service credits,
refunds, contract termination).

**Key insight**: Your SLO should always be stricter than your SLA. Why? Because you want to catch
SLO violations internally, fix them, and never let them become SLA violations. The SLO is your
early warning system.

```
SLO vs SLA BUFFER EXAMPLE
===========================

SLA (external promise to customer):
  "99.5% availability per month.
   If we miss this, you get 25% service credit."

SLO (internal target):
  "99.9% availability per month."

Buffer = 99.9% - 99.5% = 0.4%
This gives us time to notice and fix problems
before we owe customers money.
```

### The Four Golden Signals (Google)

Google identified four metrics that, taken together, describe the health of almost any service:

```
THE FOUR GOLDEN SIGNALS
========================

1. LATENCY
   How long does it take to service a request?
   - Measure success and error latency separately
   - Focus on percentiles (p50, p95, p99) not averages
   - Slow success is a problem; fast failure hides problems

2. TRAFFIC
   How much demand is being placed on the system?
   - HTTP requests per second
   - Transactions per second
   - Active connections
   - Helps contextualize other signals

3. ERRORS
   What rate of requests are failing?
   - Explicit failures (HTTP 500s)
   - Implicit failures (HTTP 200 with wrong content)
   - Policy failures (slow responses that violate SLO)

4. SATURATION
   How "full" is the service?
   - CPU utilization
   - Memory pressure
   - Disk I/O queue depth
   - Network bandwidth
   - Key insight: saturation predicts future problems
```

### The RED Method (for Microservices)

Coined by Tom Wilkie, RED is a simpler frame for service-to-service calls:

- **R**ate: requests per second coming in
- **E**rrors: how many of those requests are failing
- **D**uration: how long each request takes

RED is especially useful for microservices where each service calls others. You apply RED to each
service independently.

### The USE Method (for Infrastructure)

Coined by Brendan Gregg, USE is for hardware and OS-level resources:

- **U**tilization: what percentage of time is the resource busy?
- **S**aturation: is there a queue of work waiting to be processed?
- **E**rrors: are there error events from this resource?

Apply USE to each resource: CPU, memory, disks, network interfaces. It helps identify bottlenecks
in the underlying infrastructure.

| Method | Best For | Focus |
|--------|----------|-------|
| Four Golden Signals | Any service | User-facing health |
| RED | Microservices, APIs | Request handling |
| USE | Infrastructure, hardware | Resource health |

### How to Set Realistic SLOs

Do not set SLOs by guessing or by copying what sounds impressive. Set them by measuring.

```
SLO SETTING PROCESS
====================

Step 1: Measure current performance
  Run your service for 4 weeks. Record:
  - Actual availability: turns out to be 99.7%
  - Actual p99 latency: turns out to be 450ms

Step 2: Understand what users actually need
  Survey users. Run user research. Ask:
  "How slow is too slow?"
  "What error rate would make you leave?"

Step 3: Set SLO slightly better than current reality
  If you're at 99.7%, set SLO at 99.5%
  (gives you room to improve; don't set 99.99% from day 1)

Step 4: Review and tighten over time
  Every quarter, ask: did we meet the SLO?
  If yes consistently, tighten it.
  If struggling, investigate why.

Step 5: Never set SLO at 100%
  100% is unachievable. It means no deployments.
  It means no maintenance windows.
  It creates perverse incentives to hide outages.
```

---

## 5. Blameless Postmortems

### Why Blame is Counterproductive

Imagine a surgeon makes a mistake during surgery. If you fire every surgeon who makes a mistake,
two things happen:

1. Surgeons hide their mistakes instead of reporting them
2. The systemic reasons why mistakes happen (bad equipment, poor lighting, understaffing) never
   get fixed

The same applies in software engineering. When you blame individuals for outages, engineers get
defensive, stop taking ownership, hide problems, and the underlying systemic issues remain unfixed.
The same outage happens again.

**Blameless postmortem principle**: Systems fail, not people. The goal is to understand what
happened and make the system more resilient — not to find someone to punish.

This does not mean there are no consequences for negligence. But it means the investigation frame
is "what about our system allowed this failure?" rather than "who screwed up?"

### The Blameless Postmortem Format

```
POSTMORTEM TEMPLATE
====================

Title: [Service/Feature] Outage - [Date]
Status: [In Progress / Complete]
Severity: [P0 / P1 / P2]
Author(s): [Names]
Date of Incident: [YYYY-MM-DD]
Duration: [HH:MM]

=================================================
SUMMARY
=================================================
One paragraph. What happened, what was the user impact,
and what was the immediate fix.

=================================================
IMPACT
=================================================
- Users affected: [number or percentage]
- Duration of impact: [HH:MM]
- Revenue impact: [$amount if known]
- Regions affected: [list]
- SLO impact: [minutes of error budget spent]

=================================================
TIMELINE (all times in UTC)
=================================================
[timestamp] - Event description
[timestamp] - Event description
...

=================================================
ROOT CAUSE ANALYSIS
=================================================
The Five Whys:
Why 1: Why did users see errors?
Why 2: Why did [thing] fail?
Why 3: Why was [thing] in that state?
Why 4: Why was there no protection against this?
Why 5: Why was the underlying condition allowed to exist?

Root Cause: [specific, systemic finding]

=================================================
ACTION ITEMS
=================================================
| Action | Owner | Due Date | Status |
|--------|-------|----------|--------|
| ...    | ...   | ...      | ...    |

=================================================
LESSONS LEARNED
=================================================
What went well:
- ...

What went poorly:
- ...

Where we got lucky:
- ...
```

### How to Run a Postmortem Meeting

1. **Schedule it within 48-72 hours of the incident** — while details are fresh
2. **Invite everyone involved** — on-call engineer, developers who made recent changes, PM if needed
3. **Share the draft postmortem before the meeting** — people should come prepared
4. **Designate a facilitator** — their job is to keep the conversation on facts, not blame
5. **Walk the timeline** — go through what happened chronologically, filling in gaps
6. **Do the 5 Whys** — drill into root cause together
7. **Agree on action items with owners** — vague actions die; specific ones get done
8. **Review at next meeting** — check if action items were completed

**Facilitator phrases that work:**
- "What was the system doing at that point?" (not "what were you doing?")
- "What information did you have available at that time?" (removes hindsight bias)
- "What would have helped you detect this faster?" (forward-looking)

### Common Postmortem Anti-Patterns

| Anti-Pattern | What It Looks Like | Why It's Harmful |
|-------------|-------------------|------------------|
| Blame assignment | "Alice pushed the bad commit" | Stops systemic analysis; creates fear |
| Vague action items | "Improve monitoring" | Never gets done; no accountability |
| Action item graveyard | Items from 6 months ago still open | Erodes trust in the process |
| Missing the root cause | "The database crashed" (not why) | Same failure happens again |
| Too many action items | 30 items from one incident | Nothing gets prioritized; all languish |
| No lessons learned | Just the timeline, no reflection | Missed opportunity to grow |
| Blaming the vendor | "AWS had an outage" (end of analysis) | Misses why your system couldn't tolerate it |

### How Google Publishes Postmortems Publicly

Google occasionally publishes postmortems for major outages affecting its public services (Gmail,
GCP, etc.). This builds enormous trust with customers. When something breaks and Google says
"here's exactly what happened, here's what we learned, here's what we're doing," customers feel
respected.

Other companies (Cloudflare, Stripe, GitHub) have adopted this practice. A transparent postmortem
turns a failure into a demonstration of engineering maturity.

---

## 6. Incident Management

### Severity Levels

```
INCIDENT SEVERITY LEVELS
=========================

P0 - CRITICAL (All hands on deck)
  Definition: Complete service outage or data loss in progress.
  Examples: Payment processing down, user data being corrupted,
            security breach in progress.
  Response time: Immediate (< 5 minutes)
  Escalation: Engineering VP notified within 15 minutes
  War room: Mandatory

P1 - HIGH (Urgent)
  Definition: Major feature unavailable, significant user impact.
  Examples: Login broken for 30% of users, API latency > 5x normal.
  Response time: < 15 minutes
  Escalation: Engineering manager notified within 30 minutes
  War room: Recommended

P2 - MEDIUM (Important)
  Definition: Partial feature degradation, workaround exists.
  Examples: Search slow but functional, one region degraded.
  Response time: < 2 hours
  Escalation: Team lead awareness
  War room: Not required

P3 - LOW (Normal)
  Definition: Minor issue affecting small percentage of users.
  Examples: A non-critical API endpoint intermittently slow.
  Response time: < 24 hours
  Escalation: Via ticket system
  War room: No

P4 - INFORMATIONAL (Track it)
  Definition: Anomaly worth watching, no user impact yet.
  Examples: Saturation rising, error rate ticking up slightly.
  Response time: Next business day
  Escalation: None
  War room: No
```

### The Incident Response Process

```
INCIDENT RESPONSE FLOW
========================

        [ALERT FIRES]
             |
             v
    +-----------------+
    |  DETECT         | <- Monitoring, PagerDuty, user report
    |  "Something is  |
    |   wrong"        |
    +--------+--------+
             |
             v
    +-----------------+
    |  ACKNOWLEDGE    | <- On-call engineer claims the incident
    |  "I'm looking   |    Stops alert from paging again
    |   at it"        |
    +--------+--------+
             |
             v
    +-----------------+
    |  TRIAGE         | <- What severity is this?
    |  "How bad       |    Who needs to know?
    |   is it?"       |    Do I need help?
    +--------+--------+
             |
         P0/P1?
         +---+---+
        YES      NO
         |        |
         v        v
    Open      Continue
    War Room   Solo
         |
         v
    +-----------------+
    |  INVESTIGATE    | <- Look at dashboards, logs, recent changes
    |  "What broke?"  |    Form hypotheses, test them
    +--------+--------+
             |
             v
    +-----------------+
    |  MITIGATE       | <- Stop the bleeding NOW
    |  "Stop the      |    Rollback, feature flag off,
    |   bleeding"     |    redirect traffic, scale up
    +--------+--------+
             |
             v
    +-----------------+
    |  RESOLVE        | <- Service confirmed back to normal
    |  "We're back"   |    Update status page
    +--------+--------+
             |
             v
    +-----------------+
    |  POSTMORTEM     | <- Within 48-72 hours
    |  "What did      |    Document, learn, improve
    |   we learn?"    |
    +-----------------+
```

### The Incident Commander Role

For P0 and P1 incidents, designate one person as the **Incident Commander (IC)**. Their job is NOT
to fix the problem. Their job is to coordinate people who are fixing the problem.

**IC responsibilities:**
- Opens the war room / incident channel
- Decides who needs to be involved
- Assigns investigation tasks ("Alice, check the database; Bob, check the deploy history")
- Keeps track of what has been tried
- Manages communication (internal updates, status page)
- Makes the call on mitigations (approve the rollback)
- Declares incident resolved when ready

**Why have an IC?** Without one, in a crisis, everyone talks at once, people duplicate effort,
nobody is managing communication, and important decisions get delayed because nobody has authority
to make them. The IC pattern comes from emergency services — fire departments and emergency rooms
use it for the same reasons.

**The IC is not necessarily the most senior person.** It is whoever is best at coordination under
pressure. A junior engineer can be a great IC if they're calm, organized, and good at
communication.

### Alert Design Philosophy

Good alerts are about **user impact** (symptoms), not **system internals** (causes).

```
BAD ALERTS (cause-based)           GOOD ALERTS (symptom-based)
===========================        ==============================
"CPU utilization > 80%"            "Error rate > 1%"
"Memory usage > 70%"               "p99 latency > 2 seconds"
"Disk I/O wait > 50ms"             "Checkout page unavailable"
"GC pause time > 200ms"            "Payment success rate < 99%"
"Thread pool at 80% capacity"      "API response time SLO at risk"

Why cause-based is wrong:          Why symptom-based is right:
- High CPU with happy users        - These directly reflect
  = not a problem                    what users experience
- Engineers cannot act on CPU      - Engineers know what
  without more context               "fix it" means
- Alert fatigue increases          - Fewer, higher-signal
  from too many noise alerts         alerts
```

### Alert Fatigue

Alert fatigue is what happens when there are too many alerts and engineers stop treating them as
urgent. It is one of the most dangerous failure modes in SRE.

Signs of alert fatigue:
- Engineers routinely silence alerts without investigating
- On-call engineers describe alerts as "background noise"
- The same alert has fired 500 times without being acted on
- Engineers start auto-resolving alerts without reading them

How to fight alert fatigue:
1. **Every alert must be actionable** — if there's no action to take, delete the alert
2. **Alerts should fire at most a few times per week** — if it fires every hour, it's broken
3. **Track alert signal-to-noise ratio** — what % of alerts led to real action?
4. **Have an "alert review" in postmortems** — did the right alerts fire? Did wrong ones fire?
5. **Regularly audit and prune alert rules** — stale alerts accumulate over time

### On-Call Rotations

On-call is the practice of assigning engineers to be reachable outside business hours to respond
to production incidents.

```
ON-CALL ROTATION DESIGN
========================

Primary On-Call           Secondary On-Call
-----------------         ------------------
First to be paged.        Paged if primary
Has 5 minutes to          does not acknowledge
acknowledge.              in 5 minutes.

Week 1: Alice             Week 1: Bob
Week 2: Bob               Week 2: Charlie
Week 3: Charlie           Week 3: Alice
...                       ...

ESCALATION PATH:
  Alert fires
    -> Primary paged (5 min SLA)
    -> Secondary paged if no ack (5 min)
    -> Engineering lead paged if no ack (5 min)
    -> VP Engineering paged (for P0)

HANDOFF NOTES (written at end of shift):
  - Open incidents
  - Ongoing changes in flight
  - Known flaky systems to watch
  - Anything that might page tonight and why
```

**On-call health best practices:**
- Engineers should get compensatory time off after a bad on-call week
- No more than 2 incidents per on-call shift on average (if more, fix the alerts)
- New engineers should shadow experienced on-call engineers before going solo
- On-call rotation should be across the whole team, not just a few "ops people"

### Status Pages and Communication

During incidents, customers need to know what is happening. This is where status pages come in.

A status page (statuspage.io, Atlassian Statuspage, etc.) shows:
- Current status of each service component
- History of past incidents
- Real-time updates during active incidents

**Communication cadence during incidents:**
- P0: Update every 15 minutes, even if it's just "still investigating"
- P1: Update every 30 minutes
- P2: Update when status changes

**What to write in updates:**
- What users are experiencing (not internal technical details)
- What you are doing about it
- When you expect the next update

**Example good update**: "We are investigating elevated error rates for users attempting to log in.
Our team has identified the likely cause and is working on a fix. Next update in 20 minutes."

**Example bad update**: "The auth service's JWT validation is failing due to a Redis cluster
split-brain scenario. We are rebalancing shards." (Too technical, doesn't tell users what to do.)

---

## 7. A Full Worked Postmortem Example

```
================================================================
POSTMORTEM: Payment Processing Outage
Date: 2024-03-15
Duration: 47 minutes (14:23 UTC - 15:10 UTC)
Severity: P0
Status: Complete
Author: Sarah Chen (SRE), Marcus Williams (Backend Eng)
================================================================

SUMMARY
--------
On March 15, 2024 at 14:23 UTC, ShopFast's payment processing
service became completely unavailable for 47 minutes.
Approximately 12,400 users were unable to complete purchases
during this window. Estimated revenue impact: $148,000. The
outage was caused by a misconfigured database connection pool
setting in a configuration change deployed at 14:20 UTC. The
service was restored by rolling back the configuration at 15:10.

IMPACT
-------
- Users affected: ~12,400 (all users attempting checkout)
- Duration: 47 minutes
- Revenue impact: ~$148,000 (estimated from avg order value)
- Regions: All regions (US-East, US-West, EU-West)
- SLO impact: 47 minutes of error budget consumed
  (monthly budget = 43.2 min; this single incident exceeded it)
- Support tickets opened: 847
- Social media complaints: 312

TIMELINE (all times UTC)
--------------------------
14:18 - Config change deployed to production by Marcus W.
        Change: database connection pool max_connections 100->10.
        (Intended to reduce DB load; typo caused wrong value)

14:20 - Deployment marked complete. No errors observed at deploy.
        Connection pool not exhausted yet with low traffic.

14:23 - PagerDuty alert fires: "Payment API error rate > 5%"
        On-call engineer Alice K. acknowledges.

14:24 - Alice opens #incident-p0 Slack channel.
        Tags IC: James L. (engineering lead, on rotation)
        Tags secondary: Marcus W. (deployment author)

14:26 - James L. declares P0. Opens Zoom war room.
        Status page updated: "Investigating payment issues"

14:28 - Alice checks payment API error logs.
        Sees: "HikariPool-1 - Connection is not available,
        request timed out after 30000ms"
        Database connection pool exhaustion confirmed.

14:30 - Marcus checks recent deploys. Sees his config change.
        Reviews the diff: max_connections changed 100 to 10.
        Reports to war room: "I may have caused this - checking"

14:32 - Marcus confirms: the config file had a typo.
        Intended: max_connections = 100 (reducing from 200)
        Actual deployed: max_connections = 10

14:35 - James L. makes call: rollback the config change.
        Marcus prepares rollback.

14:38 - Rollback deployed to production.
        Status page: "Fix deployed, monitoring recovery"

14:42 - Error rate begins declining. Still above normal.
        Connection pool recovering as old connections drain.

14:55 - Error rate at 2%. Mostly tail-end of affected requests.

15:05 - Error rate back to baseline (0.08%).
        Payment success rate confirmed normal.

15:10 - All-clear declared. War room closed.
        Status page: "Issue resolved. Investigating cause."

15:11 - Postmortem document created. Meeting scheduled Mar 17.

ROOT CAUSE ANALYSIS
--------------------
Why 1: Why did users see payment errors?
  -> The payment service could not obtain database connections.

Why 2: Why were database connections unavailable?
  -> The connection pool was configured with max_connections=10,
     which was exhausted under normal production traffic.

Why 3: Why was max_connections set to 10?
  -> A configuration change was deployed with a typo.
     The engineer intended to change the value from 200 to 100
     but typed 10.

Why 4: Why did a typo get deployed to production?
  -> The configuration change had no automated validation that
     enforced a minimum value for max_connections. The code
     review approved a diff that looked plausible at a glance.

Why 5: Why was there no validation for connection pool settings?
  -> Configuration parameters have never had range validation.
     This type of misconfiguration has not caused an outage
     before, so the risk was not identified.

ROOT CAUSE:
  The system lacked input validation for database connection
  pool configuration parameters. A single character typo caused
  a 10x reduction in connection pool size, leading to complete
  service unavailability at normal production traffic levels.

CONTRIBUTING FACTORS:
  - No canary deployment: change went to 100% of traffic at once
  - No alerting on connection pool size changes
  - Error budget was already at 80% consumed from earlier issues
  - Review checklist did not include "validate numeric ranges"

ACTION ITEMS
-------------
| # | Action                                    | Owner  | Due   | Status |
|---|-------------------------------------------|--------|-------|--------|
| 1 | Add range validation for max_connections  | MarcusW| Mar22 | Done   |
|   | (must be between 20 and 500)              |        |       |        |
| 2 | Implement canary deploys for config       | SRE    | Apr 5 | Open   |
|   | changes (10% traffic before full rollout) |        |       |        |
| 3 | Add alert: conn pool utilization > 80%    | AliceK | Mar20 | Done   |
| 4 | Add automated config linting to CI        | MarcusW| Apr12 | Open   |
| 5 | Update deployment checklist with numeric  | JamesL | Mar19 | Done   |
|   | range review step                         |        |       |        |
| 6 | Review all other connection pool configs  | SRE    | Mar29 | Open   |
|   | for similar misconfiguration risk         |        |       |        |

LESSONS LEARNED
----------------
What went well:
  - Alert fired within 3 minutes of the issue starting
  - On-call engineer acknowledged quickly
  - War room was productive; good signal-to-noise ratio
  - Root cause identified in under 10 minutes
  - Rollback was straightforward and effective
  - Marcus immediately flagged his deployment as likely cause
    (psychological safety working as intended)

What went poorly:
  - No canary deployment for configuration changes
  - No validation preventing nonsensical configuration values
  - Error budget was already stressed; this one incident
    exceeded our entire monthly budget
  - Status page update was delayed by 3 minutes initially
  - Secondary on-call was not notified (fixed in rotation)

Where we got lucky:
  - The issue was in config, not code -- rollback was instant
  - Marcus recognized the change quickly
  - Outage occurred at 14:23 UTC (low-traffic hour); peak hour
    would have had 4x the revenue impact
================================================================
```

---

## 8. AGENT DISCUSSION

The following is a Q&A between Agent-A (a junior SRE, six months in) and Agent-B (a senior SRE
with twelve years of experience). These conversations happened over lunch and during on-call
handoffs.

---

**Q1. Agent-A: I keep hearing "SRE is just DevOps with a fancier name." Is that true?**

Agent-B: Not quite, though I understand why people say that. DevOps is a philosophy — break down
silos between dev and ops, automate everything, deploy frequently. SRE is a specific, opinionated
implementation of that philosophy with concrete practices: error budgets, SLOs, the 50% toil cap,
blameless postmortems. If DevOps is "eat healthy," SRE is a specific meal plan with calorie
targets. You can disagree with the specific prescription while accepting the philosophy. Many
companies do DevOps without calling it SRE, and that is fine. What matters is whether you have
measurable reliability targets and a process for improving them.

---

**Q2. Agent-A: Why does the 50% toil limit actually work? Can't management just ignore it?**

Agent-B: It works because it's explicit and written down, not because management is forced to
comply. The power is in having the conversation. Before the toil limit, SREs would silently suffer
through 80% toil and burn out. With the limit, they can say "I'm at 70% toil — here's the list of
toil, which items should we automate first?" That forces a prioritization conversation. And at
Google, if a team consistently exceeds 50% toil, the excess work gets handed back to the
development team. That creates a real incentive for developers to write more operable software.
Management ignoring the limit would be like ignoring a production error rate — technically
possible, but it has consequences.

---

**Q3. Agent-A: How do you explain error budgets to a VP who thinks they're being asked to accept failure?**

Agent-B: I reframe it. "We're not accepting failure — we're quantifying it honestly." Every
service goes down sometimes. The question is whether you acknowledge that mathematically or pretend
it won't happen. Without error budgets, developers deploy changes with no accountability for
reliability impact. With error budgets, the team self-regulates. The VP might also be surprised to
hear that error budgets protect developers from over-cautious SREs. If the SRE team refuses a
deployment when there's 90% of the error budget remaining, the error budget is objective evidence
that the SRE is being too conservative. It works in both directions.

---

**Q4. Agent-A: What if a service is so critical that the error budget is practically zero? Like, we can't afford any downtime.**

Agent-B: Then you're either in denial or you need to architect for it differently. No software
system achieves 100% availability — the network will fail, the data center will have a power blip,
a bug will slip through. If you say "zero downtime," what you're really saying is "I'd rather not
have an honest conversation about trade-offs." The right answer for extremely critical services is
multi-region active-active architectures, chaos engineering to test failure modes, very
conservative deployment practices, and accepting that the error budget is tiny — maybe five nines
(5.26 minutes per year). You can still have an error budget; it's just very small and you're very
careful about spending it.

---

**Q5. Agent-A: What's the difference between a good SLI and a bad one? How do I know which metric to pick?**

Agent-B: Ask one question: "Would a user directly notice if this number got worse?" CPU
utilization going from 40% to 80% — would a user notice? Not directly, no. Request latency going
from 100ms to 800ms — absolutely. So latency is a good SLI; CPU is not (though it might be a
useful supporting metric). The other filter is: can users use your service to meet their goal?
Availability, latency, and correctness are almost always good SLIs because they directly reflect
whether users can accomplish what they came to do. Internal system metrics — queue depths, thread
counts, garbage collection pauses — are useful for debugging but rarely good SLIs on their own.

---

**Q6. Agent-A: We had a postmortem where the team kept saying "the system failed" but nobody wanted to say what actually happened. How do I get to root cause?**

Agent-B: Use the Five Whys technique and be persistent but non-judgmental. "The system failed" is
never a root cause — it's a symptom. Ask "Why did the system fail?" Get an answer. Ask "Why did
that happen?" Eventually you'll reach something concrete: a config value, a code path, a missing
validation, a test that wasn't written. The thing that makes postmortems hard isn't finding the
technical cause — it's the social dynamics. People are afraid that answering "why" honestly will
land them in trouble. Your job as a facilitator is to make it safe by celebrating honesty, not
punishing it. The moment someone says "I made a mistake," the right response is "thank you for
telling us — what can we change so that mistake is impossible or less impactful next time?"

---

**Q7. Agent-A: What's the most common mistake I'll see in alert design?**

Agent-B: Alerting on causes instead of symptoms. I've seen systems with hundreds of alerts — one
for each microservice's CPU, memory, GC pause, thread count, connection pool — and the on-call
engineer learns to ignore most of them because 90% of the time they fire when users aren't
affected. Then the one time users ARE affected, the signal is buried in noise. The second most
common mistake is alerts with no runbook. An alert that says "disk usage > 80%" with no guidance
on what to do sends the on-call engineer scrambling at 3 AM. Every alert should have a link to a
runbook that says "here's what this means, here's what to check, here's how to resolve it."

---

**Q8. Agent-A: How do I handle it when a developer is defensive in a postmortem and starts making excuses?**

Agent-B: Don't engage with the defensiveness directly. Redirect to the system. If they say "I
wouldn't have made that mistake if the CI pipeline had caught it," respond with "You're right —
let's put that in the action items. What would the CI check look like?" You've just turned their
excuse into an improvement action. The other technique is timeline anchoring: "Let's look at what
information was available to you at 14:18 when you made this decision." This establishes context
without blame and helps the team understand why a reasonable person made the choice they did.
Hindsight is 20/20 — during the postmortem, you should explicitly acknowledge that the person was
working with incomplete information in a high-pressure situation.

---

**Q9. Agent-A: Is it always bad to page someone at 3 AM? What if the system is just a little degraded?**

Agent-B: A page at 3 AM should meet a high bar: a human must take action right now, and it cannot
wait until morning. If the answer to either of those is no, the alert should not be a 3 AM page.
Maybe it's a lower-priority ticket created for the morning shift. Maybe it's a Slack message to a
team channel. The acid test I use is: if I page someone at 3 AM and they look at it and say "this
could have waited until 9 AM," I've made a mistake. That mistake costs real human wellbeing —
lost sleep, cortisol spikes, a grumpy engineer who makes worse decisions the next day. Alert
fatigue often starts with exactly this: too many 3 AM pages that "might be important," until the
on-call engineer starts ignoring all of them.

---

**Q10. Agent-A: We're a startup with a team of 8 engineers. Do we need a dedicated SRE?**

Agent-B: Almost certainly not yet. At 8 engineers, you probably don't have enough production
complexity to justify a dedicated SRE. What you DO need are SRE practices: define at least one or
two SLOs, set up basic monitoring on the four golden signals, have a simple on-call rotation, and
run postmortems when things break. Assign one engineer each quarter as the "reliability owner" who
drives improvement. When you hit 30-50 engineers, or when your infrastructure complexity makes it
hard for individual developers to understand production, that's when a dedicated SRE starts to
make sense. Google waited until they had millions of users and dozens of services.

---

**Q11. Agent-A: How do you decide when to mitigate vs. fix during an incident?**

Agent-B: Always mitigate first, fix later. This is the cardinal rule. Mitigation stops users from
being harmed right now. The fix addresses the root cause so it doesn't happen again. These are
separate concerns and mixing them causes problems. During a P0 outage, I do not care about fixing
the underlying code. I care about getting the service healthy: rollback, feature flag off,
redirect traffic, scale up, whatever it takes. Once users are no longer affected, I can breathe,
investigate properly, and design a real fix. Many outages are extended because engineers try to
fix the root cause in production under pressure, introduce a second bug, and make things worse.
When in doubt: rollback first, ask questions later.

---

**Q12. Agent-A: What's a "chaos engineering" experiment and should we be doing them?**

Agent-B: Chaos engineering is the practice of intentionally injecting failures into your
production or staging system to see how it responds. Netflix famously runs Chaos Monkey, which
randomly terminates EC2 instances in production to make sure their services can survive instance
failures. The principle is: if you don't test failure modes, you're hoping your disaster recovery
works without ever practicing it. For most teams, I'd recommend starting in staging, not
production. Pick one failure mode: "what if the database becomes unavailable for 30 seconds?" Run
the experiment, see what breaks, fix it. Build confidence. Then gradually move toward production
chaos experiments once you trust your system's resilience. Don't do it if you haven't first
written runbooks and validated your monitoring.

---

**Q13. Agent-A: How do you handle it when the team's error budget is gone and management still wants features shipped?**

Agent-B: This is exactly the conversation the error budget policy was written to make easy. You
pull out the error budget policy (which should be pre-agreed, in writing, before this situation
arises) and say "per our error budget policy, we are at zero budget and the policy requires a
deployment freeze." If management overrides the policy, that's their call, but they are now
explicitly accepting the reliability risk — it's not an SRE decision anymore. The important thing
is that the policy existed and was communicated before the conversation, not invented in the
moment. If you don't have a written policy, management pressure will almost always win. The policy
is what gives SREs the standing to say no without it being a personal judgment call.

---

**Q14. Agent-A: What's the difference between MTTR and MTBF and which matters more?**

Agent-B: MTBF is Mean Time Between Failures — how often does the system break? MTTR is Mean Time
to Recovery — how quickly do you fix it when it does break? Both matter, but for most modern
distributed systems, MTTR is far more actionable. You cannot prevent every failure. Networks go
down, bugs slip through, hardware fails. What you can control is how fast you detect and fix
problems. A system that breaks every week but recovers in 30 seconds is often better than one
that breaks once a month and takes 4 hours to fix. Focus on MTTR: better monitoring, better
runbooks, better rollback capabilities, practicing incident response so your team is fast under
pressure. MTBF improves as a byproduct of good engineering, but it's harder to directly move.

---

**Q15. Agent-A: Should SREs write code? Or is it all about monitoring and incident response?**

Agent-B: SREs absolutely write code — that's the whole point. The "software engineering" in Site
Reliability Engineering is not metaphorical. SREs write automation that replaces toil, build
tooling that makes deployments safer, create monitoring systems, develop self-healing
infrastructure, and contribute to the services they support. An SRE who only does incident
response and doesn't write code to reduce that incident volume is doing the job wrong. The 50%
engineering / 50% operations target means at least half your time should be writing code. This is
also why good SREs are often recruited from software engineering backgrounds rather than
traditional sysadmin backgrounds — the coding skills are essential.

---

**Q16. Agent-A: How do you stop a runbook from becoming stale and useless?**

Agent-B: Two mechanisms: ownership and verification. Every runbook should have an owner — a
person whose job it is to keep it current. And every time an alert fires, the on-call engineer
should update the runbook if anything was wrong or missing. The deeper solution is to regularly do
"runbook drills" — have an engineer follow a runbook step by step in staging to verify it still
works. This is especially important for disaster recovery runbooks that may not be exercised for
months. Some teams run quarterly game days: simulate a failure, use only the runbook, find the
gaps. The gaps get fixed. The runbook gets better. You also reduce the number of runbooks you
need by building better automation — the best runbook is one that says "this alert auto-resolves;
you don't need to do anything."

---

**Q17. Agent-A: We have a vendor SLA that promises 99.95% uptime. Can I count on that?**

Agent-B: Read the fine print, and no. Vendor SLAs typically have narrow definitions of
"availability" that may not match how you use the service. They often include carve-outs for
"scheduled maintenance," "customer-caused issues," and "force majeure" events. And the remedy is
usually small service credits — not compensation for the business impact you suffered. A more
important question is: can my system tolerate this vendor being down? If the answer is no, you
have a single point of failure. The SRE response to vendor SLAs is to build for vendor
unavailability: circuit breakers, fallback mechanisms, graceful degradation, multi-vendor
architectures for critical dependencies. The SLA tells you what the vendor promises to pay you if
they fail; it doesn't help your users while the service is down.

---

**Q18. Agent-A: What's the hardest thing about being on-call?**

Agent-B: The psychological unpredictability. You can be fine for a week, sleep well, feel good —
and then get paged at 2:47 AM on a Friday, spend four hours on a P0 that you can't quite solve,
fix it at 7 AM, sleep for three hours, and then be expected at work. The technical challenges are
learnable. The people challenges are learnable. But the disruption to sleep and personal life is
genuinely hard, and teams that don't take on-call health seriously burn out their SREs. Good teams
compensate: time off after hard on-call weeks, reducing the rotation scope when someone is
overwhelmed, post-on-call retrospectives to fix the alerts that caused unnecessary pages, and
treating on-call engineers as humans rather than machines. If you're on a team where on-call is
miserable, fix it or leave — that pattern is unsustainable.

---

**Q19. Agent-A: What does "observability" mean and how is it different from monitoring?**

Agent-B: Monitoring is asking specific questions you thought of in advance: "Is the CPU above
80%?" "Is the error rate above 1%?" Observability is the property of a system that lets you ask
questions you didn't anticipate. An observable system lets you understand its internal state from
its outputs — logs, metrics, and traces — without having to add new instrumentation every time
something unexpected happens. The famous definition: "A system is observable if you can understand
why it's misbehaving just from looking at its output." In practice, this means rich structured
logging (every event has context), distributed tracing (you can follow a request across 10
microservices), and high-cardinality metrics (you can slice by user ID, region, feature flag
value). Monitoring tells you something is wrong. Observability helps you figure out why.

---

**Q20. Agent-A: If I could only implement three SRE practices at my company right now, which three would you pick?**

Agent-B: Great question. First, define SLOs. Without agreed-upon targets, every reliability
conversation is a political debate. Even rough initial SLOs are better than none — they create the
feedback loop that drives improvement. Second, run blameless postmortems after every significant
incident. This changes your culture more than any tool. People start treating failures as learning
opportunities, systemic problems get surfaced, and the same incidents stop repeating. Third, build
and maintain runbooks for every recurring operational task. Even if you can't automate yet,
written runbooks reduce your incident response time dramatically, make on-call survivable for
junior engineers, and are the first step toward automation. Everything else — error budget
policies, chaos engineering, canary deployments — builds on these three foundations.

---

## 9. TOP 10 INTERVIEW QUESTIONS

---

**Q1: What is an error budget and how does it change the relationship between development teams and SRE teams?**

An error budget is the amount of unreliability a service is allowed to have in a given time
window, derived from its SLO. If the SLO is 99.9% availability, the error budget for a 30-day
month is 43.2 minutes of downtime. The genius of error budgets is that they transform reliability
from a political argument into a mathematical one. When the budget is healthy, the development
team can deploy freely and experiment. When the budget is exhausted, deployments freeze until the
next period or until reliability is improved. This removes the traditional adversarial dynamic
where SREs say "no" to deployments and developers push back. Both teams now have a shared
incentive to keep the error budget healthy — developers want budget to ship features, and SREs
want it to avoid firefighting. Error budgets also protect developers from overly conservative
SREs: if there is plenty of budget remaining, SREs cannot justifiably block a deployment.

---

**Q2: Explain the difference between SLI, SLO, and SLA. Give an example of each.**

An SLI (Service Level Indicator) is a specific, measurable metric that captures something users
care about — for example, "the fraction of HTTP requests to the payment API that return a 2xx
response in under 500ms." An SLO (Service Level Objective) is the internal target you set for
that SLI — for example, "99.9% of requests will return a 2xx response in under 500ms, measured
over a rolling 30-day window." An SLA (Service Level Agreement) is an external, legally binding
commitment with financial consequences — for example, "if availability falls below 99.5% in any
calendar month, customers receive a 20% service credit." The critical design principle is that
your SLO should always be stricter than your SLA, giving you a buffer: you detect and fix
violations internally before they become SLA breaches that cost you money and customer trust.

---

**Q3: What is toil and why does Google say no more than 50% of SRE time should be spent on it?**

Toil is operational work that is manual, repetitive, automatable, reactive, and has no enduring
value — it doesn't leave the system better off after it is done. Examples include manually
restarting services that crash, copying data by hand due to missing automation, and running
capacity reviews by hand monthly. Google caps toil at 50% because SREs are hired as software
engineers, not operators. If SREs spend most of their time on toil, they never build the
automation that reduces future toil, they burn out, and the reliability of the service doesn't
improve over time. When a team exceeds 50% toil, Google's practice is to hand the excess work
back to the development team, creating a powerful incentive for developers to build more operable
software. The goal is a virtuous cycle: engineering reduces toil, freeing time for more
engineering, reducing more toil.

---

**Q4: What is a blameless postmortem and why is blamelessness so important?**

A blameless postmortem is a structured analysis of an incident conducted after it is resolved,
focused on understanding what happened and preventing recurrence rather than assigning personal
blame. The postmortem includes a timeline, root cause analysis, impact assessment, and action
items with owners and due dates. Blamelessness is critical because blame is counterproductive in
complex systems. When engineers fear punishment for failures, they hide problems, become defensive
in postmortems, avoid taking responsibility for risky work, and the systemic conditions that
caused the failure remain unaddressed. The same outage happens again. Blameless culture says
"systems fail, not people" — even when a single person's action triggered the failure, the
investigation asks why the system allowed that action to have such a severe consequence. This
leads to systemic fixes like better validation, better rollback mechanisms, and better testing,
which prevent entire classes of future failures.

---

**Q5: What are the four golden signals and why those four?**

The four golden signals (from Google's SRE book) are: Latency (how long requests take), Traffic
(how much demand the system is under), Errors (what fraction of requests fail), and Saturation
(how full the system's capacity is). These four were chosen because together they describe the
complete health of almost any service from a user perspective. Latency and errors capture whether
users are getting correct, timely responses. Traffic provides context — a high error rate during
low traffic is very different from the same rate during peak traffic. Saturation is a leading
indicator: systems that are nearly saturated will soon experience latency increases and errors
even before they actually fail. Any important symptom of service degradation that matters to
users can typically be expressed as a combination of these four signals. Internal metrics like
thread counts and GC pauses are useful for debugging but are usually not the right thing to
alert on directly.

---

**Q6: How would you design an on-call rotation for a team of 10 engineers?**

I would start with a primary/secondary structure: one engineer is on-call at a time, with a
second as backup if the primary doesn't respond within five minutes. With 10 engineers, each
person would be on-call roughly one week every five weeks — a manageable cadence. I would define
clear escalation paths: primary, then secondary, then engineering lead, then VP for P0s. I would
make sure every alert has a runbook so the on-call engineer doesn't have to figure things out
from scratch at 3 AM. I would track alert volume per on-call week and set a target: no more than
two incidents per shift on average. Above that, we run a reliability sprint to fix the alerts.
After each on-call week, the rotating engineer gives a brief on-call report covering what fired,
what was fixed, and what runbooks need updating. New engineers shadow experienced ones before
going solo, and I would make sure the organization compensates engineers for difficult on-call
weeks with time off.

---

**Q7: Describe the incident response process from detection to postmortem.**

Incident response begins with detection — an alert fires from monitoring, a customer reports an
issue, or an engineer notices something wrong. The on-call engineer acknowledges the alert within
the defined SLA (typically 5 minutes). They then triage severity: is this a P0 that needs all
hands, or a P2 that can be handled solo? For P0/P1, an Incident Commander is assigned whose job
is coordination, not technical investigation. A war room or incident Slack channel is opened,
and the status page is updated to inform customers. The team investigates in parallel — checking
logs, dashboards, and recent changes — to identify the cause. Crucially, the team prioritizes
mitigation over root cause analysis: rollback the deploy, disable the feature flag, redirect
traffic — whatever stops users from being harmed right now. Once service is restored, the
all-clear is declared and the status page is updated. Within 48-72 hours, a blameless postmortem
is conducted and action items are assigned to prevent recurrence.

---

**Q8: What is alert fatigue and how do you fix it?**

Alert fatigue is the condition where engineers become desensitized to alerts because they fire
too frequently, too noisily, or too often without requiring action. When every on-call shift
involves dozens of alerts that mostly don't matter, engineers start treating all alerts as
background noise — including the critical ones. To fix alert fatigue, start with an audit: for
every alert, ask "what action does the on-call engineer take when this fires?" If the answer is
"nothing" or "wait and see," delete the alert. Every alert must be actionable. Track the
signal-to-noise ratio: what percentage of alerts in the last 30 days led to a human taking
action? That number should be above 90%. Set a target: alerts should fire at most a few times
per on-call shift. Move from cause-based alerts (CPU high) to symptom-based alerts (error rate
elevated). Add runbooks to every alert so engineers know immediately what to do. Run regular
alert review sessions to prune stale and noisy rules.

---

**Q9: How do you measure the success of an SRE team?**

An SRE team's success is measured against the reliability targets they are responsible for
maintaining. The primary metrics are SLO compliance (is the service meeting its targets?), error
budget consumption (are we spending budget wisely on valuable changes, or burning it on
preventable incidents?), and toil percentage (is the SRE team's time improving over time or
still dominated by manual work?). Secondary metrics include MTTR (mean time to recovery — how
fast do we fix incidents?), repeat incident rate (are we fixing root causes or seeing the same
failures again?), and postmortem action item completion rate (are we actually improving from our
incidents?). Good SRE teams also track developer velocity impact — the goal is not to block
deployments but to enable safe, frequent deployment. If developers are shipping faster and the
service is more reliable, the SRE team is succeeding.

---

**Q10: If you joined a company that had no SRE practices at all, what would you do in the first 90 days?**

In the first 30 days, I would observe and understand before changing anything. I would talk to
developers, ops engineers, and support staff to understand what breaks most often, what the
biggest pain points are, and what the informal reliability processes already look like. I would
review the last six months of incidents and outages. I would map the critical user journeys
through the system. In days 31-60, I would define two or three SLOs for the most critical
services based on what I learned, set up basic monitoring covering the four golden signals, and
establish a simple on-call rotation if one doesn't exist. I would run a postmortem on the most
recent significant incident, making sure to make it blameless and get action items with owners.
In days 61-90, I would identify the top three sources of toil from the on-call data, start
automating or eliminating the highest-impact one, and present the SLO dashboards to leadership
as a foundation for the error budget conversation. The goal in 90 days is not to implement SRE
fully — it is to establish measurement, create feedback loops, and show early wins that build
organizational trust in the approach.

---

*End of Document — Site Reliability Engineering Masterclass*
*Part 10, Section 52 | System Design Masterclass Series*
