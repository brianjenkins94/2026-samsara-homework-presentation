---
theme: ./theme
title: "Samsara <> ACME"
info: |
  Samsara Solutions Integration Engineer IV — round 2 homework.
  Part A: ACME's IT Director (≤30 min). Part B: Samsara Product Manager (≤15 min).
transition: slide-left
mdc: true
layout: cover
---

<div class="oec-kicker">Solution Proposal</div>

# Samsara welcomes ACME Corporation

<div class="oec-meta">
  <span>Brian Jenkins · Solutions Integration Engineer IV</span>
</div>

<!--
**SAY**

Thanks for having me. For the next half hour I'm your Samsara Solutions Engineer.

[To the IT Director] You asked how to get your OEM telematics for 450,000 vehicles into Samsara
using the tools you already run. I'll show you a design that does that, what it takes to build,
and how we roll it out without a big bang. At the end I'll switch hats and talk to Product about
one change that would make this easier.

**REFERENCE**

Framing: presenting as the Samsara Solutions Engineer.
- Part A (sections 01–04) is for ACME's IT Director: how their current tools and
  technologies build this.
- Part B (section 05) is for the Samsara Product Manager: product changes that would make this
  easier for ACME and the next customer like them.

Everything in this deck traces back to an answer from the discovery call. Section 01 lists them.
-->

---
layout: section
tone: navy
---

# Agenda

<div class="oec-agenda">

1. **What we heard**
2. **The design**
3. **What it takes**
4. **Rollout**
5. **Product ask**

</div>

<!--
**SAY**

Five parts. First I'll play back what I heard on our discovery call, so you can correct me before
I build on it. Then the design, what it takes to build and run, and the rollout. The last section
is for Product. Please interrupt anytime.

**REFERENCE**

Sections 01–04 are Part A for the IT Director: about 25 minutes, leaving room for questions.
Section 05 is Part B for the Samsara Product Manager: about 10 minutes.
-->

---
layout: section
number: "01"
tone: navy
---

# What we heard

<!--
**SAY**

Let's start with what you told us.
-->

---

# What you told us

<OecGrid :cols="3" gap="16px">

<OecNote label="One platform">Consolidate separate systems into Samsara.</OecNote>

<OecNote label="Keep your providers">No hardware swap. We ingest what you already get.</OecNote>

<OecNote label="OEM data in your cloud">Ford, GM and Stellantis already deliver to you.</OecNote>

<OecNote label="You run Kafka">It's the source, and it carries the output.</OecNote>

<OecNote label="VIN is the identity">The key everywhere, end to end.</OecNote>

<OecNote label="GPS first">Speed, engine hours and diagnostics later.</OecNote>

</OecGrid>

<!--
**SAY**

Before any design, here's what I took away from our call, because every decision after this
traces back to one of these.

The big one for me: nothing changes upstream. Ford, GM and Stellantis already deliver to your
cloud, it lands in Kafka, and you're keeping your providers. So this isn't a hardware project.
It's a data-movement project, and it starts inside your cloud.

The VIN is the identity everywhere, which keeps matching simple. GPS is the priority. Speed comes
along inside the location reading, and the rest of the diagnostics come once the pipeline is
proven.

Two constraints shaped everything else: Samsara takes one location per vehicle every 15 minutes,
and you want serverless, no EC2. And I sized it for a ping every 5 seconds per vehicle, as we
discussed. If the real feed is slower, that's just headroom.

Did I get anything wrong?

**REFERENCE**

Each card is "here's what you told us," and the body is what I did with it.

- Consolidation: ACME is new to Samsara and consolidating several separate systems.
  Legacy views retire as each phase lands.
- Providers: they're keeping their current telematics providers. Samsara ingests data
  ACME already receives.
- Data path: OEMs (Ford, GM, Stellantis) send telematics into ACME's cloud. The pipeline
  starts in their cloud, so there are no new OEM integrations or contracts.
- Kafka: they run Kafka clusters. Kafka is the pipeline's source and also carries the 15-minute
  output.
- VIN: the Kafka message key, the fleet registry key, and the Samsara asset's identity.
- Priorities: GPS is priority zero. Speed, engine hours and diagnostics are available. Speed
  rides along inside the GPS reading; diagnostics are a planned later phase with a capacity
  check.
- The brief says the IT Director wants existing tools reused. Every component maps to a managed
  service in their cloud (see "Built from tools you already run").
Constraints from discovery (each one has its own slide later):
- Ping rate: discovery said to treat the OEM feed as a ping every 5 seconds per vehicle. The
  written brief said every minute. Sizing for 5 s is 12× the brief, so the 1-minute case is
  covered automatically.
- 15 minutes: one location per vehicle every 15 minutes is a hard limit Samsara enforces.
  ACME isn't paying for high-frequency data, and its use cases don't need it. So we reduce
  180:1 inside ACME's cloud, before anything leaves it.
- Serverless: no EC2 instances or other hosts. Managed stream processing plus functions.
- Kafka: the brief mentions a Kafka consumer, but discovery said Samsara can't stream directly
  from ACME's Kafka today (its documented Kafka connector sends data OUT of Samsara). We
  use the Readings API now. (We weighed asking Product for inbound Kafka; see Part B.)
- Rate limits: batch 1,000 readings per call, pace at half the limit, and create vehicles in
  scheduled windows.
- Rollout: a massive company that won't go big-bang. Phased rollout with exit criteria.
- Also from discovery: Samsara can provide more than one environment (see the Environments
  slide).
- "Make an assumption and defend it": the assumptions slide lists each one with what happens if
  it's wrong.
-->

---
layout: section
number: "02"
tone: teal
---

# The design

<!--
**SAY**

So here's the design.
-->

---

# Two problems, two fixes

<div class="oec-lead">The telematics providers send <span class="oec-coral">too often</span>, and <span class="oec-coral">one vehicle at a time</span> is too many calls.</div>

<OecGrid :cols="2">

<OecCard title="Downsampling" tone="teal">

**Problem:** the providers report each vehicle every few seconds. Samsara takes one location per vehicle every 15 minutes.

**Fix:** keep only each vehicle's latest location, once per window.

</OecCard>

<OecCard title="Batching" tone="navy">

**Problem:** one call per vehicle is 50× Samsara's rate limit.

**Fix:** send 1,000 vehicles per call.

</OecCard>

</OecGrid>

<OecCallout>Together: <strong>450,000 vehicles in 450 calls</strong>, every 15 minutes.</OecCallout>

<!--
**SAY**

There are really only two problems to solve here, and once you see them the rest of the design
follows.

First, your providers send far more than Samsara will take. Each vehicle reports every few
seconds, and Samsara wants one location every 15 minutes. That's about 180 pings for every one we
keep. So we downsample: keep each vehicle's most recent location and drop the rest. The latest
one, not an average, because an averaged GPS point can put a truck somewhere it never was.

Second, even after downsampling, one vehicle per API call would be 500 calls a second. That's
fifty times what the ingest API allows. So we batch, 1,000 vehicles per call.

Put together, your whole fleet goes to Samsara in 450 calls every 15 minutes.

**REFERENCE**

This is where the two core ideas get introduced. Everything after this slide is how we do these
two things with ACME's own tools. Each one gets its own slide later in the section.

- Downsampling: Samsara enforces one location per vehicle every 15 minutes (discovery), and the
  OEMs report every few seconds (discovery said to assume 5 s). So we keep only the latest location
  per vehicle per 15-minute window. Latest, not average.
- Batching: the Readings API accepts up to 1,000 readings per call, at 10 calls per second.

The math: 450,000 vehicles × one location per 15 minutes = 450,000 readings per cycle. At
1,000 readings per call, that's 450 calls. One call per vehicle would be 500 req/s, 50× the
Readings API's 10 req/s limit.

Backup numbers, only if asked (these depend on assumptions about ACME's environment):
- 90,000 pings/s into ACME's Kafka: one per vehicle every 5 s (7.8 billion a day).
- 500 readings/s out to Samsara on average: one per vehicle every 15 minutes (450,000 per
  900 s = 30,000 a minute).
- 180:1 reduction before data leaves ACME's cloud.
- 450 API requests per 15-minute cycle, at 1,000 readings each.
- 5%: the Readings API limit is 10 req/s × 900 s = 9,000 requests per cycle, so 450 is 5%.
- 50×: calling the API once per vehicle would take 500 req/s. That's 50× the ingest endpoint's
  limit and 2.5× Samsara's org-wide 200 req/s. Batching is the only path.

Limits are from developers.samsara.com: POST /readings is 10 req/s with up to 1,000 points per
request; org-wide is 200 req/s.
If asked "why not just...?" (alternatives considered):
- Forward every ping: breaks Samsara's 15-minute limit. Even batched, it's 90 req/s, 9× the
  endpoint limit, and ACME pays for egress it doesn't need.
- One call per vehicle every 15 minutes: 500 req/s, 50× the endpoint limit.
- Container or EC2 consumer: discovery said serverless only. No hosts to patch, scale or keep
  running.
- A function writes every ping to a database and a scheduler sends a snapshot: the most common
  first instinct. At this volume it's about 7.8 billion writes a day just to keep 450,000 rows
  current. It would be fine for a 5,000-vehicle fleet.
- Chosen: a managed stream job keeps the latest ping per VIN for each 15 minutes, and a function
  sends batches. It uses ACME's Kafka, stays serverless, and needs 450 requests per cycle.
-->

---
footer: false
---

<div class="oec-vcenter">
<div class="oec-diagram bp-anim">
<svg viewBox="0 0 900 340" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Animation: telematics providers stream pings for every vehicle into ACME's cloud, where a 15-minute window keeps the latest location per vehicle; when the window closes, ACME sends one batched request to Samsara">
  <defs>
    <marker id="bp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--oec-gray-d)" />
    </marker>
  </defs>

  <!-- ownership zones -->
  <g class="zone"><rect x="10" y="8" width="400" height="32" rx="6" /><text x="210" y="29" class="lh">Telematics providers · Ford, GM, Stellantis</text></g>
  <g class="zone"><rect x="425" y="8" width="225" height="32" rx="6" /><text x="537" y="29" class="lh">ACME cloud</text></g>
  <g class="zone zone--us"><rect x="665" y="8" width="225" height="32" rx="6" /><text x="777" y="29" class="lh lh--us">Samsara</text></g>
  <rect class="zbody" x="10" y="48" width="400" height="258" rx="6" />
  <rect class="zbody" x="425" y="48" width="225" height="258" rx="6" />
  <rect class="zbody zbody--us" x="665" y="48" width="225" height="258" rx="6" />

  <line class="bp-lane" x1="25" y1="102" x2="405" y2="102" />
  <circle class="bp-dot" cx="30" cy="102" r="3.2" style="animation-delay:-0.26s" />
  <circle class="bp-dot" cx="30" cy="102" r="3.2" style="animation-delay:-1.06s" />
  <circle class="bp-dot" cx="30" cy="102" r="3.2" style="animation-delay:-1.86s" />
  <line class="bp-lane" x1="25" y1="118" x2="405" y2="118" />
  <circle class="bp-dot" cx="30" cy="118" r="3.2" style="animation-delay:-0.12s" />
  <circle class="bp-dot" cx="30" cy="118" r="3.2" style="animation-delay:-0.92s" />
  <circle class="bp-dot" cx="30" cy="118" r="3.2" style="animation-delay:-1.72s" />
  <line class="bp-lane" x1="25" y1="134" x2="405" y2="134" />
  <circle class="bp-dot" cx="30" cy="134" r="3.2" style="animation-delay:-0.52s" />
  <circle class="bp-dot" cx="30" cy="134" r="3.2" style="animation-delay:-1.32s" />
  <circle class="bp-dot" cx="30" cy="134" r="3.2" style="animation-delay:-2.12s" />
  <line class="bp-lane" x1="25" y1="150" x2="405" y2="150" />
  <circle class="bp-dot" cx="30" cy="150" r="3.2" style="animation-delay:-0.06s" />
  <circle class="bp-dot" cx="30" cy="150" r="3.2" style="animation-delay:-0.86s" />
  <circle class="bp-dot" cx="30" cy="150" r="3.2" style="animation-delay:-1.66s" />
  <line class="bp-lane" x1="25" y1="166" x2="405" y2="166" />
  <circle class="bp-dot" cx="30" cy="166" r="3.2" style="animation-delay:-0.43s" />
  <circle class="bp-dot" cx="30" cy="166" r="3.2" style="animation-delay:-1.23s" />
  <circle class="bp-dot" cx="30" cy="166" r="3.2" style="animation-delay:-2.03s" />
  <line class="bp-lane" x1="25" y1="182" x2="405" y2="182" />
  <circle class="bp-dot" cx="30" cy="182" r="3.2" style="animation-delay:-0.29s" />
  <circle class="bp-dot" cx="30" cy="182" r="3.2" style="animation-delay:-1.09s" />
  <circle class="bp-dot" cx="30" cy="182" r="3.2" style="animation-delay:-1.89s" />
  <line class="bp-lane" x1="25" y1="198" x2="405" y2="198" />
  <circle class="bp-dot" cx="30" cy="198" r="3.2" style="animation-delay:-0.05s" />
  <circle class="bp-dot" cx="30" cy="198" r="3.2" style="animation-delay:-0.85s" />
  <circle class="bp-dot" cx="30" cy="198" r="3.2" style="animation-delay:-1.65s" />
  <line class="bp-lane" x1="25" y1="214" x2="405" y2="214" />
  <circle class="bp-dot" cx="30" cy="214" r="3.2" style="animation-delay:-0.41s" />
  <circle class="bp-dot" cx="30" cy="214" r="3.2" style="animation-delay:-1.21s" />
  <circle class="bp-dot" cx="30" cy="214" r="3.2" style="animation-delay:-2.01s" />
  <line class="bp-lane" x1="25" y1="230" x2="405" y2="230" />
  <circle class="bp-dot" cx="30" cy="230" r="3.2" style="animation-delay:-0.03s" />
  <circle class="bp-dot" cx="30" cy="230" r="3.2" style="animation-delay:-0.83s" />
  <circle class="bp-dot" cx="30" cy="230" r="3.2" style="animation-delay:-1.63s" />
  <line class="bp-lane" x1="25" y1="246" x2="405" y2="246" />
  <circle class="bp-dot" cx="30" cy="246" r="3.2" style="animation-delay:-0.35s" />
  <circle class="bp-dot" cx="30" cy="246" r="3.2" style="animation-delay:-1.15s" />
  <circle class="bp-dot" cx="30" cy="246" r="3.2" style="animation-delay:-1.95s" />
  <line class="bp-lane" x1="25" y1="262" x2="405" y2="262" />
  <circle class="bp-dot" cx="30" cy="262" r="3.2" style="animation-delay:-0.06s" />
  <circle class="bp-dot" cx="30" cy="262" r="3.2" style="animation-delay:-0.86s" />
  <circle class="bp-dot" cx="30" cy="262" r="3.2" style="animation-delay:-1.66s" />
  <line class="bp-lane" x1="25" y1="278" x2="405" y2="278" />
  <circle class="bp-dot" cx="30" cy="278" r="3.2" style="animation-delay:-0.07s" />
  <circle class="bp-dot" cx="30" cy="278" r="3.2" style="animation-delay:-0.87s" />
  <circle class="bp-dot" cx="30" cy="278" r="3.2" style="animation-delay:-1.67s" />
  <text x="25" y="298" class="tn" style="text-anchor: start">⋮ 450,000 vehicles</text>

  <text x="525" y="80" class="ts">15-min window</text>
  <rect class="box" x="455" y="92" width="140" height="196" rx="8" />
  <rect class="bp-sq" x="520" y="98" width="10" height="8" rx="2" style="animation-delay:-0.26s" />
  <rect class="bp-sq" x="520" y="114" width="10" height="8" rx="2" style="animation-delay:-0.12s" />
  <rect class="bp-sq" x="520" y="130" width="10" height="8" rx="2" style="animation-delay:-0.52s" />
  <rect class="bp-sq" x="520" y="146" width="10" height="8" rx="2" style="animation-delay:-0.06s" />
  <rect class="bp-sq" x="520" y="162" width="10" height="8" rx="2" style="animation-delay:-0.43s" />
  <rect class="bp-sq" x="520" y="178" width="10" height="8" rx="2" style="animation-delay:-0.29s" />
  <rect class="bp-sq" x="520" y="194" width="10" height="8" rx="2" style="animation-delay:-0.05s" />
  <rect class="bp-sq" x="520" y="210" width="10" height="8" rx="2" style="animation-delay:-0.41s" />
  <rect class="bp-sq" x="520" y="226" width="10" height="8" rx="2" style="animation-delay:-0.03s" />
  <rect class="bp-sq" x="520" y="242" width="10" height="8" rx="2" style="animation-delay:-0.35s" />
  <rect class="bp-sq" x="520" y="258" width="10" height="8" rx="2" style="animation-delay:-0.06s" />
  <rect class="bp-sq" x="520" y="274" width="10" height="8" rx="2" style="animation-delay:-0.07s" />
  <rect class="bp-snap" x="513" y="96" width="24" height="188" rx="4" />

  <line class="arr" x1="600" y1="190" x2="746" y2="190" marker-end="url(#bp-arrow)" />
  <text x="673" y="170" class="ts">POST /readings</text>
  <g class="bp-packet">
    <rect x="604" y="179" width="58" height="22" rx="4" />
    <text x="633" y="194">1 call</text>
  </g>

  <rect class="box box--us bp-samsara" x="750" y="150" width="125" height="80" rx="8" />
  <text x="812" y="186" class="tb">Samsara</text>
  <text x="812" y="206" class="tn">Readings API</text>

  <text x="210" y="330" class="ts">Every vehicle, every few seconds</text>
  <text x="537" y="330" class="ts">Keep the latest per vehicle</text>
  <text x="777" y="330" class="ts">450 calls, 1,000 each</text>
</svg>
</div>

<div class="oec-diagram__note">Samsara only receives <strong class="oec-teal">each vehicle's latest location</strong>. Older pings are dropped.</div>
</div>

<style>
.bp-anim .bp-lane { stroke: #eef1f3; stroke-width: 1; }
.bp-anim .bp-dot { fill: var(--oec-gray-m); opacity: 0; }
.bp-anim .bp-sq { fill: var(--oec-navy); opacity: 0.7; }
.bp-anim .bp-snap { fill: var(--oec-teal); opacity: 0; }
.bp-anim .bp-packet rect { fill: var(--oec-teal); }
.bp-anim .bp-packet text { fill: #fff; font-size: 12px; font-weight: 700; text-anchor: middle; }
.bp-anim .bp-packet { transform: translateX(40px); }

html:not(.print-mode) .bp-anim .bp-dot { animation: bp-flow 2.4s linear infinite; }
html:not(.print-mode) .bp-anim .bp-sq { animation: bp-update 0.8s ease-out infinite; }
html:not(.print-mode) .bp-anim .bp-snap { animation: bp-snap 4s linear infinite; }
html:not(.print-mode) .bp-anim .bp-packet { animation: bp-send 4s ease-in-out infinite; }
html:not(.print-mode) .bp-anim .bp-samsara { animation: bp-land 4s linear infinite; }

@keyframes bp-flow {
  0% { transform: translateX(0); opacity: 0; }
  8% { opacity: 1; }
  92% { opacity: 1; }
  100% { transform: translateX(420px); opacity: 0; }
}
@keyframes bp-update { 0% { opacity: 1; } 45%, 100% { opacity: 0.35; } }
@keyframes bp-snap { 0%, 56% { opacity: 0; } 60% { opacity: 0.55; } 70%, 100% { opacity: 0; } }
@keyframes bp-send {
  0%, 59% { transform: translateX(0); opacity: 0; }
  61% { transform: translateX(0); opacity: 1; }
  85% { transform: translateX(82px); opacity: 1; }
  90%, 100% { transform: translateX(82px); opacity: 0; }
}
@keyframes bp-land { 0%, 84% { stroke-width: 1; } 87% { stroke-width: 4; } 96%, 100% { stroke-width: 1; } }
</style>

<!--
**SAY**

Here's what that looks like.

[Point left] This is everything your providers send. It's upstream of us and it doesn't change.

[Point middle] In your cloud, we keep one slot per vehicle, and every new ping just overwrites it.

[Point right] When the 15-minute window closes, we ship that snapshot to Samsara, in batches of
1,000.

The point I want you to take away: all that traffic on the left stays in your cloud. Samsara only
ever sees the snapshot.

**REFERENCE**

The big picture, before the details, and who owns each part.
Left, the telematics providers (Ford, GM, Stellantis): every vehicle pings constantly into ACME's
cloud (discovery said to assume every 5 seconds). That's all upstream of us and unchanged. Middle, ACME's cloud: ACME keeps only each vehicle's latest location; watch the squares refresh
as new pings replace old ones. Right, Samsara: when the 15-minute window closes, ACME sends the
latest locations together, 1,000 vehicles per call.

Say it plainly: "All of this traffic stays in your cloud. Samsara only ever sees the teal packet."

The 12 lanes stand in for 450,000 vehicles. The real cycle is 15 minutes; the animation loops
every 4 seconds.
Downsampling detail, if asked:
Discovery: 15 minutes is enforced by Samsara and the OEM pings every 5 s, so per vehicle per
window it's 180 pings in and 1 out.

1. Normalize: each OEM's payload maps to one shape: vin, time, lat, lon, speed (m/s), heading.
   The VIN is validated (17 characters, check digit) and anything not in the registry is dropped.
2. Window: a 15-minute tumbling window per VIN keeps the latest ping by event time. The state is
   450,000 small rows, only tens of MB.
3. Emit: at window close, one record per VIN goes to positions.15m. If a vehicle sent nothing,
   nothing is sent. Samsara keeps showing the last known position, and nothing is invented.

Latest, not average: an averaged GPS point can land somewhere the truck never was. Also, Samsara's
docs say happenedAtTime must not be older than the last reading stored for that series, so late or
out-of-order pings are dropped at the window rather than sent.
-->

---
footer: false
---

<div class="oec-vcenter">
<div class="oec-diagram">
<svg viewBox="0 0 900 380" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Integration architecture: OEM feeds into ACME's Kafka, a stream job reduces to one reading per VIN per 15 minutes, a sender batches to Samsara's Readings API; a fleet registry drives asset creation">
  <defs>
    <marker id="arch-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--oec-gray-d)" />
    </marker>
    <marker id="arch-arrow-hot" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--oec-teal)" />
    </marker>
    <marker id="arch-arrow-dash" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--oec-gray-m)" />
    </marker>
  </defs>

  <!-- zone headers -->
  <g class="zone"><rect x="10" y="10" width="140" height="36" rx="6" /><text x="80" y="33" class="lh">OEMs</text></g>
  <g class="zone"><rect x="165" y="10" width="560" height="36" rx="6" /><text x="445" y="33" class="lh">ACME cloud · serverless</text></g>
  <g class="zone zone--us"><rect x="740" y="10" width="150" height="36" rx="6" /><text x="815" y="33" class="lh lh--us">Samsara</text></g>

  <!-- zone bodies -->
  <rect class="zbody" x="10" y="54" width="140" height="316" rx="6" />
  <rect class="zbody" x="165" y="54" width="560" height="316" rx="6" />
  <rect class="zbody zbody--us" x="740" y="54" width="150" height="316" rx="6" />

  <!-- row 1: the data path -->
  <rect class="box" x="20" y="118" width="120" height="64" rx="6" />
  <text x="80" y="145" class="tb">OEM feeds</text><text x="80" y="165" class="tn">Ford, GM, Stellantis</text>

  <rect class="box" x="180" y="118" width="110" height="64" rx="6" />
  <text x="235" y="145" class="tb">Kafka</text><text x="235" y="165" class="tn">OEM topics</text>

  <rect class="box" x="320" y="118" width="110" height="64" rx="6" />
  <text x="375" y="145" class="tb">Stream job</text><text x="375" y="165" class="tn">15-min window</text>

  <rect class="box" x="460" y="118" width="110" height="64" rx="6" />
  <text x="515" y="145" class="tb">Kafka</text><text x="515" y="165" class="tn">positions.15m</text>

  <rect class="box" x="600" y="118" width="110" height="64" rx="6" />
  <text x="655" y="145" class="tb">Sender</text><text x="655" y="165" class="tn">1,000 per call</text>

  <rect class="box box--us" x="752" y="118" width="126" height="64" rx="6" />
  <text x="815" y="145" class="tb">POST /readings</text><text x="815" y="165" class="tn">Readings API</text>

  <line class="arr" x1="140" y1="150" x2="177" y2="150" marker-end="url(#arch-arrow)" />
  <line class="arr" x1="290" y1="150" x2="317" y2="150" marker-end="url(#arch-arrow)" />
  <line class="arr" x1="430" y1="150" x2="457" y2="150" marker-end="url(#arch-arrow)" />
  <line class="arr" x1="570" y1="150" x2="597" y2="150" marker-end="url(#arch-arrow)" />
  <line class="arr arr--hot" x1="710" y1="150" x2="749" y2="150" marker-end="url(#arch-arrow-hot)" />

  <text x="160" y="205" class="ts">90,000/s</text>
  <text x="445" y="205" class="ts">~500/s</text>
  <text x="731" y="205" class="ts ts--hot">≤5 req/s</text>

  <!-- registry gates which VINs flow -->
  <path class="arr arr--dash" d="M235 268 V236 H375 V186" marker-end="url(#arch-arrow-dash)" />
  <text x="305" y="229" class="tn">active VINs only</text>

  <!-- row 2: vehicle creation -->
  <rect class="box" x="180" y="268" width="110" height="64" rx="6" />
  <text x="235" y="295" class="tb">Fleet registry</text><text x="235" y="315" class="tn">VIN · phase · active</text>

  <rect class="box" x="600" y="268" width="110" height="64" rx="6" />
  <text x="655" y="295" class="tb">Provisioner</text><text x="655" y="315" class="tn">Step Functions</text>

  <rect class="box box--us" x="752" y="268" width="126" height="64" rx="6" />
  <text x="815" y="295" class="tb">POST /assets</text><text x="815" y="315" class="tn">Create asset</text>

  <line class="arr" x1="290" y1="300" x2="597" y2="300" marker-end="url(#arch-arrow)" />
  <text x="445" y="292" class="ts">VIN list per phase</text>
  <line class="arr" x1="710" y1="300" x2="749" y2="300" marker-end="url(#arch-arrow)" />
  <text x="731" y="355" class="ts">≤100/min</text>
</svg>
</div>

<div class="oec-diagram__note">Everything runs in your cloud. Samsara sees one batched feed.</div>
</div>

<!--
**SAY**

Here's the same thing with real components.

The top row is the data path. Your OEM topics in Kafka are the starting point; we just add a
reader. A managed Flink job does the downsampling and writes one record per vehicle to a new
topic. A Lambda function picks those up, batches them, and calls Samsara, paced to stay well
under the limits.

The bottom row is how vehicles get into Samsara in the first place. The fleet registry is a table
of VINs: which phase each one is in, and whether it's active. Only active VINs flow through the
top row. So that table is how we roll out phase by phase, and it's also the kill switch.

Everything here runs in your cloud. The only thing that leaves is one batched feed to Samsara.

**REFERENCE**

Left to right:
1. OEM feeds already land in ACME's Kafka. Nothing changes upstream, and the OEM contracts
   stay as they are.
2. A managed stream job normalizes each OEM's format and keeps the latest ping per VIN per
   15 minutes.
3. Output goes to a small compacted topic, one record per VIN per window.
4. A function batches 1,000 readings per call and paces itself under Samsara's limit.
5. Bottom row: the fleet registry drives vehicle creation in Samsara. Only "active" VINs flow
   through the stream job (dashed line), so the registry is both the rollout control and the
   kill switch.
Assumptions behind this design, if asked:
Discovery instruction: "make an assumption, defend that assumption."

- Cloud is AWS with Kafka on MSK or Confluent. Kafka was confirmed in discovery, and AWS is the
  most common. If wrong, use the Azure or GCP column; the design is the same.
- OEM pings every 5 s per vehicle (discovery). A slower feed only lowers the load.
- Send the latest ping per 15 minutes, not an average: it's a real position at a real time. No
  impact on Samsara's limit either way.
- Reduce in ACME's cloud, not in Samsara: Samsara enforces 15 minutes, and ACME
  doesn't pay for high-frequency data. 180× less outbound data.
- VIN is the key everywhere (discovery). VIN cleanup (duplicates, typos, non-VIN equipment) is a
  discovery task.
- No ping in a window means nothing is sent; no invented positions. A stale-vehicle alert fires
  after 1 hour.
- Pace at half the API limit because limits are org-wide. A cycle takes 90 s instead of 45 s.
- About 200 bytes per OEM ping (a typical GPS payload): about 18 MB/s into the stream job, which
  scales automatically.
- Dev org free of charge during the build: discussed in discovery, to confirm commercially.

"Managed stream job" on AWS = Amazon Managed Service for Apache Flink (formerly Kinesis Data
Analytics):

- ACME writes one Flink job (Java or Flink SQL): read the OEM topics from MSK, normalize each
  OEM to {vin, lat, lon, heading, speed, ts}, keep the newest ping per VIN per 15-minute window,
  write to positions.15m. AWS runs the cluster, checkpoints, restarts and autoscaling.
- The core of it is a standard window Top-N query:

```sql
INSERT INTO positions_15m
SELECT vin, lat, lon, ts FROM (
  SELECT *, ROW_NUMBER() OVER (
    PARTITION BY window_start, window_end, vin ORDER BY ts DESC) AS rn
  FROM TABLE(TUMBLE(TABLE pings, DESCRIPTOR(ts), INTERVAL '15' MINUTES))
) WHERE rn = 1;
```

- Why Flink, not Lambda alone: the state is "latest ping for 450,000 VINs", about 100 MB, held
  in Flink's memory. Lambda-only would need an external store taking ~90,000 writes/s, which in
  DynamoDB on-demand runs into the hundreds of thousands of dollars a month.
- "You said serverless": no hosts to manage, so it meets "no EC2". But it's billed per capacity
  unit (KPU: 1 vCPU, 4 GB, about $0.11/hour), runs around the clock and doesn't scale to zero.
  Call it "managed" if pushed.
- Rough cost: ~18 MB/s in, guess 8–16 KPUs, about $650–1,300/month. Estimate only until the
  load test.
- Confluent instead of MSK: Confluent Cloud Flink SQL runs the same query next to the topics.
-->

---

# Batching: one call, 1,000 vehicles

<OecEndpoint method="POST" path="/readings" note="beta" title="Ingest readings" />

<div class="oec-lead">450 calls per cycle, <span class="oec-navy">paced well under the limit</span>.</div>

<OecGrid :cols="3">
  <OecStat value="≤5 req/s" label="half the limit, which is shared org-wide" />
  <OecStat value="~90 s" label="to send all 450,000" />
  <OecStat value="429" label="honor Retry-After, then back off" />
</OecGrid>

<p class="oec-source">Failed batches go to a dead-letter queue and can be replayed.</p>

<!--
**SAY**

One level deeper on the sending side, because this is where rate limits bite.

Samsara's ingest endpoint takes up to 1,000 readings per call and 10 calls a second, and that
limit is shared across your whole org. So we deliberately run at half, which leaves room for your
other integrations. At that pace the full fleet goes out in about 90 seconds of every 15 minutes.

If Samsara pushes back with a 429, we wait as long as it tells us to and back off. If a batch
fails outright, it goes to a dead-letter queue where we can replay it. Nothing is silently lost.

One honest note: this endpoint is marked beta today. It's the documented route for third-party
GPS, and it's on my list of things to confirm on the Samsara side.

**REFERENCE**

- 1,000 readings per request is the documented maximum.
- Paced at 5 req/s or less, half the endpoint limit. The limit is org-wide, so the other half
  stays free for ACME's other integrations.
- A full cycle of 450 requests takes about 90 seconds.
- On 429: honor Retry-After, then exponential backoff with jitter.
- Failed batches go to a dead-letter queue with the error, and can be replayed.
- One API token per job, scoped only to Write Readings, stored in the secrets manager.

One reading looks like this (show it if they ask):
  { "entityType": "asset", "externalId": "vin:1FTFW1E50PFA12345", "readingId": "gps",
    "happenedAtTime": "2026-12-01T14:14:57Z",
    "value": { "latitude": 33.7490, "longitude": -84.3880, "speed": 24.6 } }

Readings ingestion (POST /readings) is documented as beta: 10 req/s, max 1,000 data points per
request, and success returns 201 with an empty body. Location is one object with latitude,
longitude and speed (m/s).

To confirm with Samsara before build: the docs show the location reading ID as both "gps" and
"location", and the exact externalId key for VIN. Both are on the dependencies slide.
-->

---

# Creating 450,000 vehicles

<OecEndpoint method="POST" path="/assets" note="100 / min" title="Create an asset" />

<div class="oec-lead">One per call: <span class="oec-coral">75 hours</span> back to back.</div>

<OecGrid :cols="4" gap="16px">

<OecNote label="Pilot">1,000 · 10 minutes</OecNote>

<OecNote label="10%">44,000 · 1 night</OecNote>

<OecNote label="50%">180,000 · 4 nights</OecNote>

<OecNote label="100%">225,000 · 5 nights</OecNote>

</OecGrid>

<OecCallout>Create each phase's vehicles <strong>overnight, before its cutover</strong>.</OecCallout>

<!--
**SAY**

There's one step before any of that works: every vehicle has to exist in Samsara first, and it has
to be created through the API to accept this data.

That endpoint creates one vehicle per call, at 100 a minute. For 450,000 vehicles that's 75 hours
of nonstop calls. We talked about this on the call.

The answer is not to do it all at once. We create each phase's vehicles overnight, in a window we
agree on, before that phase goes live. The pilot takes ten minutes; the biggest phase is about
five nights. So vehicle creation never sits on the critical path of a cutover.

This is also what I'll take to Product at the end.

**REFERENCE**

Discovery: I raised the 75-hour figure on the call, and we discussed giving ACME an agreed
window to do the upload.

Math: POST /assets creates one asset per call, at 100 requests/min per org.
450,000 / 100 per minute = 4,500 minutes = 75 hours. An 8-hour overnight window fits about 48,000.
The cards are the new vehicles created for each phase.

Details:
- Readings can only be sent to assets created through POST /assets with
  readingsIngestionEnabled: true.
- Each asset gets its vin, a "vin:" external ID, type vehicle, and make, model and year from the
  fleet master list.
- A Step Functions run drives the calls from a CSV per phase, and the registry records each VIN's
  asset ID and status.

The prescriptive version: if all 450,000 are created on go-live day, the launch slips about 3 days
and every other integration creating assets gets throttled. So create each phase's vehicles in
agreed overnight windows before its cutover.

Bulk creation is the Part B ask.
-->

---

# Built from tools you already run

<div class="oec-lead">Every piece is <span class="oec-teal">managed or serverless</span>, in any cloud.</div>

<OecGrid :cols="3">

<OecCard title="AWS (assumed)" tone="teal">

MSK or Confluent<br>
Managed Flink<br>
Lambda<br>
Step Functions<br>
DynamoDB

</OecCard>

<OecCard title="Azure" tone="turquoise">

Event Hubs<br>
Stream Analytics<br>
Functions<br>
Durable Functions<br>
Cosmos DB

</OecCard>

<OecCard title="Google Cloud" tone="navy">

Managed Kafka<br>
Dataflow<br>
Cloud Run functions<br>
Workflows<br>
Firestore

</OecCard>

</OecGrid>

<!--
**SAY**

You asked how to use the tools you already have. I've assumed AWS because it's the most common,
but nothing here is AWS-specific.

Kafka you already run. The window is a managed Flink job. The sender is Lambda. Vehicle creation
is a Step Functions workflow, because it runs for days and a single function can't. The registry
is a DynamoDB table.

If you're on Azure or Google Cloud, it's the same design; read across to that column.

Which cloud are you on?

**REFERENCE**

This slide answers the IT Director brief: "how their current tools and technologies can be
utilized." I assumed AWS because it's the most common, but the design is cloud-neutral. Ask which
cloud they're on and point at the column.

Each card is in the same order: event stream, 15-minute window, sender, vehicle creation, registry.
Also in each cloud:
- Secrets: Secrets Manager / Key Vault / Secret Manager
- Failed batches: SQS dead-letter queue + S3 / Service Bus DLQ + Blob / Pub/Sub dead letter + GCS
- Monitoring: CloudWatch / Azure Monitor / Cloud Monitoring
- Infrastructure as code: Terraform or CDK / Terraform or Bicep / Terraform

On Confluent Cloud, Flink SQL can run the window right next to the topics. There are no instances
to host.
-->

---
layout: section
number: "03"
tone: navy
---

# What it takes

<!--
**SAY**

So what does it take to build and run?
-->

---

# Nothing here is a server

<div class="oec-lead">Five managed pieces, <span class="oec-teal">one outbound connection</span>.</div>

<OecGrid :cols="2">

<OecCard title="In your cloud">

- Kafka: OEM topics + `positions.15m`
- Managed Flink job
- Kafka-triggered sender function
- Registry table: 450,000 rows
- Step Functions for vehicle creation

</OecCard>

<OecCard title="Security & operations" tone="navy">

- Egress to `api.samsara.com` only
- Two least-privilege API tokens
- Freshness, lag, 429 and DLQ alarms
- Same Terraform for dev and prod

</OecCard>

</OecGrid>

<!--
**SAY**

You said serverless, no EC2. That's five managed pieces, and nothing to patch.

On security, the whole thing has one outbound connection: HTTPS to Samsara's API. There are two
API tokens, each scoped to just what it needs: one writes readings, one creates vehicles. Both
are stored and rotated in your secrets manager.

Operationally, we alarm on four things: how fresh the vehicles are, whether we're falling behind
on Kafka, whether we're being throttled, and whether anything is landing in the dead-letter queue.

All of it is infrastructure as code, with the same templates for dev and prod.

**REFERENCE**

That's the discovery requirement: serverless only.

ACME cloud, all managed or serverless:
- Kafka: read access to the existing OEM topics, plus a new compacted positions.15m topic keyed by
  VIN, with 24-hour retention.
- Stream job: managed Flink with autoscaling. About 18 MB/s in, 500 records/s out, checkpointed
  state.
- Sender function: Kafka-triggered, with concurrency capped so traffic stays at 5 req/s or less.
- Fleet registry: a 450,000-row key-value table: VIN → asset ID, phase, active, last sent.
- Vehicle creation: a Step Functions run reading a CSV per phase from object storage.

Security and networking:
- Outbound HTTPS to api.samsara.com only (an egress allow-list; NAT if the functions run in a VPC).
- Two Samsara tokens with least privilege, Write Readings and Write Assets, rotated through the
  secrets manager.
- Location data never leaves ACME's cloud more often than every 15 minutes.

Operations: dashboards and alarms for freshness, consumer lag, 429 rate and dead-letter depth.
Everything in Terraform or CDK, with the same templates for dev and prod.
-->

---

# You run it, we stand behind it

<div class="oec-lead">The pipeline is <span class="oec-navy">yours to own</span>. We design, review and support it.</div>

<OecGrid :cols="2">

<OecCard title="You" tone="teal">

- Build and run the pipeline
- Kafka access and OEM samples
- VIN list per phase
- Tokens and egress
- OEM data rights
- Phase sign-off

</OecCard>

<OecCard title="Samsara" tone="navy">

- Reference design and reviews
- Help mapping each OEM
- Org setup and runbook
- Least-privilege scopes
- Platform support
- Hypercare after each phase

</OecCard>

</OecGrid>

<!--
**SAY**

I want to be clear about what's yours and what's ours.

The pipeline lives in your cloud, so you build it and you own it. That's deliberate: it's your
data, your Kafka and your security boundary.

But you're not alone with it. We give you the reference design and sample code, help map each
OEM's format, set up the org and the runbook for creating vehicles, and review each phase before
you move on. And we stay hands-on through the rollout.

On your side, the things only you can do: Kafka access and sample payloads, a clean VIN list for
each phase, and confirmation from legal that your OEM contracts let you share that data with us.

**REFERENCE**

"Clearly define the customer's required actions" is named in the brief. Read across the two cards;
each line on the left pairs with the line on the right.

- Pipeline: ACME builds, owns and operates it in their cloud (stream job, sender,
  registry). Samsara provides the reference design and sample code, and reviews each phase gate.
- Data access: ACME grants Kafka read permissions, creates the output topic, and shares
  OEM payload samples. Samsara helps map each OEM format.
- Vehicles: ACME supplies the VIN list per phase and fixes bad VINs. Samsara sets up the
  org and the vehicle creation runbook.
- Security: ACME stores and rotates tokens and approves egress. Samsara scopes tokens to
  least privilege.
- Legal: ACME confirms OEM data-sharing rights.
- Operations: ACME monitors and is on call for the pipeline. Samsara supports the platform
  and escalates API issues to Product.
- Rollout: ACME approves phase gates and tells dispatchers and users. Samsara provides
  hypercare after each phase.
- Consolidation is ACME's stated goal, so retiring the legacy systems Samsara replaces is
  on their side, with Samsara helping feature by feature.
-->

---

# A dev org, running the same code

<div class="oec-lead">Samsara can provide <span class="oec-teal">more than one environment</span>. Use it.</div>

<OecGrid :cols="2">

<OecCard title="Dev org" tone="turquoise">

Isolated from production. Replayed traffic and a full-rate load test. Free during the build.

</OecCard>

<OecCard title="Prod org" tone="navy">

Vehicles created phase by phase. Same code, different config, promoted through CI/CD.

</OecCard>

</OecGrid>

<!--
**SAY**

On the call you said Samsara can stand up more than one environment, and to call it out if we need
one. We do.

A separate dev org lets us replay your real traffic and run a full-rate load test without a single
test vehicle showing up on a dispatcher's map. It's also where we test the beta API and run
failure drills.

Prod runs exactly the same code; only the config changes. It's promoted through your CI/CD after
dev signs off.

And as we discussed, the dev org should be free during the build. I'll confirm that on our side.

**REFERENCE**

Discovery: Samsara can provide more than one environment, and "if there is really a need for a
dev environment, make sure you call it out." This is the call-out, with the reason.

Dev org:
- A separate Samsara organization, isolated from production.
- Fed by replayed Kafka traffic: about 1,000 real VINs, plus a full-rate (90,000/s) load test of
  the pipeline.
- Where reading IDs, the beta API's behavior and failure drills get tested.
- No billing during the build, as discussed (to confirm).

Prod org:
- ACME's real organization; vehicles are created per phase.
- The same code and templates; only config differs (token, org, VIN allowlist).
- Promoted through CI/CD after dev sign-off.

Why it's worth it, if asked: test vehicles created in production would clutter reports and the
map, and the ingest endpoint is beta.
-->

---

# Designed to recover on its own

<div class="oec-lead"><span class="oec-teal">Recovery is automatic.</span></div>

<OecGrid :cols="4" gap="16px">

<OecCard title="Durable" tone="teal">

Kafka holds 24 hours. An outage loses nothing.

</OecCard>

<OecCard title="Stateless" tone="turquoise">

The sender keeps nothing between runs.

</OecCard>

<OecCard title="Recoverable" tone="navy">

Everything resumes from a checkpoint.

</OecCard>

<OecCard title="Observable" tone="coral">

Vehicles updated in the last 15 minutes.

</OecCard>

</OecGrid>

<OecEyebrow>Samsara APIs that help</OecEyebrow>

<OecGrid :cols="2" gap="12px 32px">
<div class="oec-api"><OecMethod method="GET" /><code>/readings/latest</code><span class="oec-muted">confirm delivery</span></div>
<div class="oec-api"><OecMethod method="GET" /><code>/readings/history</code><span class="oec-muted">find and backfill gaps</span></div>
<div class="oec-api"><OecMethod method="GET" /><code>/assets</code><span class="oec-muted">reconcile the registry</span></div>
<div class="oec-api"><OecMethod method="POST" /><code>/webhooks</code><span class="oec-muted">alerts back to ACME, signed</span></div>
</OecGrid>

<!--
**SAY**

This is the question I'd be asking in your seat: what happens when something breaks? It's designed
so the answer is usually "it catches up on its own."

Kafka holds the data, so if Samsara or our sender is down, nothing is lost. The sender keeps no
state, so any copy can pick up any batch. Flink checkpoints, so a restart resumes where it left
off. And the one number we watch is the share of your active vehicles updated in the last 15
minutes. We target 99%.

Samsara's own APIs close the loop. The ingest call doesn't confirm each vehicle, so each cycle we
read back a sample of locations to confirm they landed. History lets us find and fill gaps after
an outage. The asset list lets us reconcile the registry. And webhooks let Samsara alert back into
your on-call tooling.

**REFERENCE**

Frame it as four properties, not a list of failures.
- Durable: positions.15m keeps 24 hours, and the OEM topics keep their own retention. If Samsara or
  the sender is down, nothing is lost.
- Stateless: the sender function holds no state between invocations. It reads a batch, sends it,
  commits the offset. Any instance can pick up any batch, so scaling and restarts are trivial.
- Recoverable: the stream job checkpoints its window state and Kafka offsets. On restart it
  resumes where it left off. After a Samsara outage, send the latest snapshot first (~90 s), and
  backfill missed windows only if wanted.
- Observable: the headline metric is the share of active VINs updated in the last 15 minutes
  (target 99%+). Alarms on consumer lag, 429 rate, dead-letter depth, and stale vehicles.

Samsara APIs on the slide:
- GET /readings/latest (readings snapshot): POST /readings returns 201 with an empty body, so
  there's no per-reading confirmation. Read back a sample of VINs each cycle to confirm the
  location landed. It takes up to 3 reading IDs per request.
- GET /readings/history: after an outage, find which windows are missing for which assets, and
  backfill them in order (Samsara rejects readings older than the latest stored, so backfill
  before sending newer data, or skip it).
- GET /assets: reconcile ACME's fleet registry against what actually exists in Samsara, e.g. after
  a vehicle-creation run is interrupted partway through.
- POST /webhooks (plus alert configurations via the API): Samsara POSTs an AlertIncident webhook
  when a configured alert fires, so Samsara-side problems land in ACME's on-call tooling.
  Payloads are HMAC-signed (X-Samsara-Signature, SHA-256 over "v1:<timestamp>:<body>"), must go
  to an HTTPS endpoint, and Samsara retries up to 5 times with exponential backoff.
  Other event types worth naming: GeofenceEntry/Exit and RouteStop* (both beta). They could feed
  ACME's dispatch systems from the locations we send, which is the payoff of the integration.
  Caveats: there's no "asset not reporting" alert type (GPS Signal Loss and Gateway Disconnected
  look gateway-based), so ACME's own freshness check stays. (A future product ask.) The docs don't
  say whether these events fire for API-ingested assets, so confirm with Samsara.
- Also worth mentioning: 429 responses carry a Retry-After header, which the sender honors.
- Possibly: Samsara's Kafka connector streams asset readings OUT to a customer's Kafka. If it
  includes API-ingested readings (to confirm), ACME could compare what it sent with what Samsara
  stored, entirely in its own Kafka.

Specific failure scenarios, if asked:
- 429: honor Retry-After, then exponential backoff. Automatic. Alarm if more than 1% of requests
  are throttled.
- Samsara outage: the sender pauses, and positions.15m keeps 24 hours. On recovery, send the latest
  snapshot first (~90 s); backfill missed windows only if wanted.
- Bad OEM payload: rejected at normalization and sent to the dead-letter queue with the reason.
  Fix the mapping and replay.
- Unknown or invalid VIN: filtered out because it isn't in the registry. Correct it in the master
  list, then create the asset.
- Stream job restart or upgrade: resumes from its checkpoint and Kafka offsets. No data loss.
- Vehicle goes quiet: nothing is sent and Samsara shows the last known position. A "stale
  vehicle" alert fires after 4 empty windows (1 hour).

Headline metric: the share of active VINs updated within the last 15 minutes. Target 99% or more.

Samsara's 201 response has an empty body, so there's no per-reading confirmation. The freshness
metric is computed on our side, plus a spot check that reads back a sample of VINs. That gap is
also a future product ask.

Deployment risks, if asked:
- Readings ingestion is beta: the API could change and there's no SLA. Contract tests against the
  dev org; GA would be a future product ask.
- Rate limits are org-wide: our traffic could throttle other integrations, or theirs ours. Pace at
  half the limit, honor Retry-After, alarm on 429s.
- 75 hours to create vehicles: a big-bang launch is impossible. Create per phase, in overnight
  windows, ahead of cutover.
- Late or out-of-order pings: Samsara rejects readings older than the latest stored. The window
  emits only the latest ping; late pings are dropped.
- OEM schema drift: missing or wrong positions for one OEM. A normalizer and schema check per OEM,
  plus the dead-letter queue and alerts.
- Also: VIN quality (readings for unknown assets are rejected; check-digit validation and the
  registry gate) and silent failures (the 201 response has an empty body; freshness metric plus
  read-back spot checks).
- Gateway: assets set up for ingestion can't later take a Samsara gateway (from the POST /assets
  docs), so adding Samsara hardware later needs a migration. This matters for any future hardware
  upsell, like dash cams or gateways.
-->

---
layout: section
number: "04"
tone: teal
---

# Rollout

<!--
**SAY**

Now, how we get it live.
-->

---

# Full fleet in 14 weeks

<div class="oec-lead"><span class="oec-teal">One OEM first</span>, then by share of the fleet.</div>

<OecGrid :cols="2" gap="32px">

<div>
<OecEyebrow>Phases</OecEyebrow>
<div class="oec-flow">
  <div class="oec-flow__step"><span class="n">0</span><div><strong>Build</strong> <span class="oec-muted">— weeks 1–6, dev org only</span></div></div>
  <div class="oec-flow__step"><span class="n">1</span><div><strong>Pilot</strong> <span class="oec-muted">— weeks 7–8, one OEM, 1,000 vehicles</span></div></div>
  <div class="oec-flow__step"><span class="n">2</span><div><strong>Early</strong> <span class="oec-muted">— weeks 9–10, 45,000</span></div></div>
  <div class="oec-flow__step"><span class="n">3</span><div><strong>Half</strong> <span class="oec-muted">— weeks 11–12, 225,000</span></div></div>
  <div class="oec-flow__step"><span class="n">4</span><div><strong>Full</strong> <span class="oec-muted">— weeks 13–14, 450,000</span></div></div>
  <div class="oec-flow__step"><span class="n">5</span><div><strong>Diagnostics</strong> <span class="oec-muted">— week 15 on</span></div></div>
</div>
</div>

<div>
<OecEyebrow>To move to the next phase</OecEyebrow>

<OecCard title="Hold for 7 days" tone="navy">

- **99%** of VINs fresh within 15 min
- **< 2 min** to visible in Samsara
- **< 1%** throttled requests
- **0** unresolved failures

</OecCard>
</div>

</OecGrid>

<!--
**SAY**

You told us no big bang, so this is phased.

Six weeks of build, entirely in the dev org. Then a pilot: one OEM, 1,000 vehicles. One OEM so we
only debug one data format at a time. Then 10%, half, and the full fleet, two weeks each.
Diagnostics come after that.

[Point right] This is what earns the next phase: hold these four numbers for a full week. If we
don't hold them, we don't move on.

And because the phases are driven by that registry table, moving forward, or rolling back, is a
data change, not a deployment.

**REFERENCE**

Discovery: "they will not go big bang... they'll go in a phased manner." This covers both the
timeline and "solution delivery and deployment preferences" from the brief.

Phases:
- Phase 0, Build (weeks 1–6): dev org, replayed traffic, full-rate load test. Exit: the load test
  at 90,000 pings/s passes and failure drills are done.
- Phase 1, Pilot (weeks 7–8): one OEM, one region, 1,000 vehicles. A single OEM so we only debug
  one payload format at a time.
- Phase 2, Early (weeks 9–10): all OEMs, 45,000 vehicles (10%). Plus each runbook used at least
  once.
- Phase 3, Half (weeks 11–12): 225,000 (50%).
- Phase 4, Full (weeks 13–14): 450,000. Two-week hypercare.
- Phase 5 (week 15+): engine hours, odometer, fuel and fault codes, after the capacity check.

How I'd roll it out:
- The registry is the throttle: moving to the next phase is a data change, not a deploy.
- Kill switch: mark a VIN, an OEM, or everything as inactive, or pause the trigger.
- Stream job upgrades go through snapshot and restore, so no data is lost.
- Two weeks of hypercare after each phase, with a shared dashboard and a weekly review.
- Vehicles for each phase are created in overnight windows during the phase before it.

Exit criteria: each phase must hold these for 7 days before the next one starts. Also: legacy
views retired for each migrated group (the consolidation goal).

Phase 5, diagnostics capacity check, if asked:
Discovery: ACME collects speed, engine hours and diagnostics. "Start with P0, which is
GPS," and pitch whatever is ideal afterward. Speed is already part of the GPS reading's value.

Math: the ceiling is 9,000 requests per 15 minutes at 10 req/s.
- GPS: 450,000 readings per cycle = 450 requests = 5%.
- Plus engine hours, odometer and fuel level: 1.8M readings = 1,800 requests = 20%.
- Plus all 11 ingestible reading types: 4.95M readings = 4,950 requests = 55%.

The prescriptive part: if every diagnostic goes at a 15-minute cadence, this one integration uses
more than half of the org's ingest capacity. So send slow-moving values (engine hours, odometer)
hourly and fault codes only when they change.
Hourly engine hours and odometer plus 15-minute fuel: 450k + 450k + 2 × 112.5k = 1.125M readings
= 1,125 requests, about 12.5%.
-->

---

# About 8–10 engineer-weeks

<div class="oec-lead">Two of your engineers for <span class="oec-navy">about six weeks</span>, with us alongside.</div>

<OecGrid :cols="3" gap="16px">

<OecNote label="Discovery & OEM mapping">1–2 weeks</OecNote>

<OecNote label="Stream job">2 weeks</OecNote>

<OecNote label="Sender, registry, vehicle creation">2 weeks</OecNote>

<OecNote label="IaC, CI/CD, monitoring">2 weeks</OecNote>

<OecNote label="Testing">1–2 weeks</OecNote>

<OecNote label="Biggest unknown">How different the three OEM formats are.</OecNote>

</OecGrid>

<!--
**SAY**

Effort: about 8 to 10 engineer-weeks. Practically, that's two of your engineers for about six
weeks, with our SE alongside.

The biggest chunks are the stream job and the sender. The biggest unknown is how different the
three OEM formats turn out to be. That's why discovery gets a week or two up front. If they're
close, we land at the low end.

**REFERENCE**

A rough estimate, as the brief asks. About 2 ACME engineers plus the Samsara SE part-time,
so about 6 weeks elapsed.

Owners and detail:
- Discovery (OEM payload mapping, VIN master data, cloud and security review): ACME +
  Samsara SE. 1–2 weeks.
- Stream job (per-OEM normalization and the 15-minute window): ACME data engineering. 2 weeks.
- Sender (batching, pacing, retries, dead-letter queue): ACME engineering, from SE reference
  code. 1 week.
- Registry and vehicle creation runs: ACME engineering. 1 week.
- Infrastructure as code, CI/CD, dev and prod environments: ACME platform team. 1 week.
- Monitoring, alerts and runbooks: ACME + Samsara SE. 1 week.
- Testing (full-rate replay against the dev org, failure drills): shared. 1–2 weeks.

The biggest unknown is how different the three OEM formats are; that's why discovery is
1–2 weeks. If Samsara ever ships an inbound Kafka connector, the stream job and sender work
mostly disappears.
-->

---

# Who needs what, from whom

<OecGrid :cols="3">

<OecCard title="From Samsara" tone="teal">

Dev and prod orgs, API tokens, and confirmation of the reading ID and VIN format.

</OecCard>

<OecCard title="From you" tone="turquoise">

A clean VIN list, cloud and Kafka access, and overnight change windows.

</OecCard>

<OecCard title="From your OEMs" tone="coral">

Sample payloads, and the right to share their data with Samsara.

</OecCard>

</OecGrid>

<!--
**SAY**

To close, here's what each of us needs to do to start.

From Samsara: the two orgs, the tokens, and a couple of confirmations on API details.

From you: the VIN list, access, and overnight windows.

From your OEMs, and this is the one I'd start today: sample payloads, and confirmation that your
contracts let you share their data with us. It's cheap to check now and painful to find out in
week ten.

Next steps: you confirm your cloud and Kafka setup and send samples. We provision the dev org. You
pick the 1,000 pilot vehicles. And we kick off together in week one.

What questions do you have?

[Stop here for the IT Director's questions before switching audiences.]

**REFERENCE**

This closes Part A: what each party needs to do to start.

Internal (Samsara):
- A dev org and a prod org, provisioned before week 1.
- API tokens with the Write Assets and Write Readings scopes.
- Readings ingestion enabled. It's beta today, so we need its path to general availability.
- Confirm the location reading ID (the docs show both "gps" and "location") and the external ID
  format for VIN.
- Rate-limit headroom, since both endpoints' limits are shared org-wide.

External (ACME and third parties):
- OEM feeds (Ford, GM, Stellantis) keep flowing into Kafka under the existing contracts.
- Sample payloads and schema docs for each OEM.
- Rights to share OEM data with Samsara under each OEM agreement. ACME receives OEM data
  under its own contracts, and legal should confirm forwarding it is allowed. Cheap to check
  early, painful to discover late. That's why the OEM card is coral.
- A clean VIN master list from the fleet system of record.
- Cloud account access, Kafka permissions, and security and network approvals.
- Overnight change windows for vehicle creation.

Next steps to say out loud:
1. ACME: confirm the cloud and Kafka platform, and share sample payloads for each OEM.
2. Samsara: provision the dev org and tokens, and confirm the reading ID and external ID format.
3. ACME: the VIN list for the 1,000-vehicle pilot, and start the OEM data-rights check.
4. Joint: build kickoff in week 1, with a weekly checkpoint through the pilot.
5. Samsara: take the bulk-import request to Product (Part B).

Close Part A here. Pause for the IT Director's questions before switching audiences.
-->

---
layout: section
number: "05"
tone: navy
---

# Product ask

<!--
**SAY**

[Turn to the PM] Now I'd like to switch audiences. For this part I'm speaking for ACME.
-->

---

# 75 hours before the full fleet is in

<OecEndpoint method="POST" path="/assets" note="100 / min" title="Create an asset" />

<div class="oec-lead">One vehicle per call. <span class="oec-coral">Vehicle creation sets the rollout schedule.</span></div>

<OecGrid :cols="3">
  <OecStat value="450,000" label="vehicles to create" />
  <OecStat value="100 / min" label="one per call, shared org-wide" />
  <OecStat value="75 hours" label="of back-to-back API calls" />
</OecGrid>

<!--
**SAY**

[To the PM] Of everything in this project, one thing set the schedule, and it wasn't ACME.

Before a single location can come in, every vehicle has to be created through the API: one per
call, at 100 a minute, and that limit is shared with every other integration in the org. For ACME
that's 75 hours of nonstop calls.

We designed around it with overnight windows. But that means API pacing, not the customer's
readiness, decides when they go live.

And it's not just ACME. Any enterprise fleet coming onto Samsara through the API hits this, on day
one, which is the worst time for a bad first impression.

**REFERENCE**

Part B: speaking for ACME to the Samsara Product Manager. One ask.

The problem, in the PM's terms:
- Readings can only be sent to assets created through POST /assets with
  readingsIngestionEnabled: true. So every one of ACME's 450,000 vehicles has to be created first.
- POST /assets creates one asset per call, at 100 requests per minute, and that limit is org-wide.
  450,000 / 100 per minute = 4,500 minutes = 75 hours.
- In Part A we worked around it: create each phase's vehicles in overnight windows (about 48,000 a
  night) during the phase before. That works, but it means vehicle creation, not ACME's readiness,
  sets the rollout schedule. It also blocks every other integration that creates assets in ACME's
  org while it runs.
- It's not just ACME: every enterprise fleet onboarding onto Samsara through the API hits this, and
  it hits it on day one, the worst possible first impression.
-->

---

# The ask: bulk asset import

<div class="oec-lead">Create vehicles in batches, the way <span class="oec-teal">readings already work</span>.</div>

<OecGrid :cols="3">

<OecCard title="What" tone="teal">

A batch `POST /assets`, 1,000 per call, plus a CSV import in the dashboard.

</OecCard>

<OecCard title="For ACME" tone="turquoise">

75 hours becomes **under 5 minutes**. Rollout follows readiness, not API pacing.

</OecCard>

<OecCard title="For Samsara" tone="navy">

Faster onboarding for **every** enterprise fleet, not just Kafka shops.

</OecCard>

</OecGrid>

<OecNote label="Also considered: an inbound Kafka connector" style="height: auto">ACME asked for it, but it only helps customers on Kafka. We'd want to know what other customers run first.</OecNote>

<!--
**SAY**

So the ask is bulk asset import: create vehicles in batches, the same way readings already work.
Up to 1,000 per call, plus a CSV upload in the dashboard for teams without engineers.

At today's rate limit, that takes ACME from 75 hours to under five minutes.

I'll be honest about what I was torn on: an inbound Kafka connector. ACME asked for it directly,
and it would remove most of their build. But it only helps customers already on Kafka. It does
nothing for someone on SQS. Before pushing for it, I'd want to know what your other
third-party-data customers actually run. If Kafka dominates, that's the next ask.

Bulk import helps everyone, now. Let me show you roughly what it could look like.

**REFERENCE**

Why bulk import is the one ask:
- It's concrete and cheap to build: the same batch shape POST /readings already uses (up to 1,000
  items per request), applied to asset creation.
- The number makes the case by itself: 450 calls at the existing rate limit is under 5 minutes,
  versus 75 hours today.
- It helps every customer onboarding a large fleet through the API, regardless of where their
  data lives.

Minimum scope to suggest (the PM owns the solution):
- Up to 1,000 assets per request, with vin, externalIds, type, make/model/year, and
  readingsIngestionEnabled.
- Idempotent on VIN or external ID, so a retried or interrupted import can't create duplicates.
- Per-row results, so a bad VIN fails that row, not the batch.
- An async job with a status endpoint for very large imports, and a CSV upload in the dashboard
  for teams without engineers.

What we were torn between: the inbound Kafka connector.
- ACME asked for it directly on the discovery call, and it would remove most of ACME's build (the
  stream job and sender) and their running cost.
- But it only helps customers whose data is in Kafka. A Kafka connector does nothing for a customer
  on SQS, Event Hubs, Pub/Sub or plain files. Before asking Product to build it, we'd want data on
  what systems other third-party-data customers actually use. If Kafka dominates, it's the next ask.

Other ideas that came up, if asked:
- Readings ingestion out of beta, with an SLA and an enterprise rate tier.
- Per-reading results on POST /readings (today it's an empty 201), and a "not reporting" alert for
  API-ingested assets (today's alert types, like GPS Signal Loss and Gateway Disconnected, look
  gateway-based).
- Sampling on Samsara's side: accept the raw feed and keep the latest location every 15 minutes,
  since Samsara enforces that limit anyway.
- A feature matrix for API-ingested assets, and a path to add a Samsara gateway later (today
  readingsIngestionEnabled can't be set on an asset that has, or will have, a gateway).
- One documented location reading ID (the docs say both "gps" and "location").
-->

---

# A sketch, not a spec

<OecEndpoint method="POST" path="/assets/batch" note="proposed" title="Create assets in bulk" />

<OecGrid :cols="2" gap="24px">

<div>
<OecEyebrow>Request · up to 1,000</OecEyebrow>

```jsonc
{ "data": [
  { "name": "Truck 4521",
    "type": "vehicle",
    "vin": "1FTFW1E50PFA12345",
    "externalIds": { "vin": "1FTFW1E50PFA12345" },
    "make": "Ford", "model": "F-150", "year": 2023,
    "readingsIngestionEnabled": true },
  // …up to 1,000 rows
] }
```

</div>

<div>
<OecEyebrow>Response · one result per row</OecEyebrow>

```json
{ "data": [
  { "index": 0, "status": "created", "id": "2814749…" },
  { "index": 1, "status": "exists",  "id": "2814749…" },
  { "index": 2, "status": "failed",
    "error": "VIN check digit is invalid" }
] }
```

</div>

</OecGrid>

<p class="oec-source">Safe to retry: an existing external ID returns the asset instead of a duplicate.</p>

<!--
**SAY**

This is the request body you already accept, in a list, the same way readings already come in.
Up to 1,000 vehicles per call.

[Point right] Two things make it safe at this scale. Every row gets its own result, so one bad VIN
fails that row, not the other 999. And it's keyed on the external ID: if a row already exists you
get the existing asset back, not a duplicate. That means an import that dies halfway can just be
run again.

Each call would count as one request against today's 100-a-minute limit, so 450,000 vehicles is
450 calls, under five minutes.

That's my sketch. You own the solution, and I'd be glad to be the customer you test it with.

**REFERENCE**

Design choices, if asked:
- Path: a separate /assets/batch so the existing POST /assets contract doesn't change. Alternatives:
  accept an array on POST /assets, or an async import job.
- Body: the same fields as POST /assets today, wrapped in "data", which mirrors POST /readings.
- Idempotency: upsert-or-return on externalIds (VIN). "exists" returns the existing id, so a rerun
  after a timeout is harmless. Alternative: an Idempotency-Key header per request.
- Partial success: always 200 with per-row status, or 207 Multi-Status. Rows are independent; no
  all-or-nothing transaction across 1,000 assets.
- Rate limit: one batch = one request against the existing 100/min, so no new limit tier needed.
  450,000 / 1,000 = 450 calls = 4.5 minutes.
- For very large or non-engineering teams: an async variant (POST /assets/imports with a CSV
  upload, then GET /assets/imports/{id} for progress and per-row errors), and the same CSV import
  in the dashboard.
- Field names here follow the current POST /assets docs as I read them; the exact externalIds key
  for VIN is one of the things to confirm.
-->

---
layout: section
tone: navy
---

# Discussion

<div class="oec-meta" style="margin-top: 1.5rem; color: rgba(255,255,255,0.75)">
  <span>Brian Jenkins · Solutions Integration Engineer IV</span>
</div>

<!--
**SAY**

Thank you. Happy to go deeper on any of it.
-->
