# Data-center v3: the agent designs the deal structure

Status: design for owner review, 2026-12-05. Nothing is built.

The agent, in the integrator seat, proposes the structure of a capacity deal: the
options it offers, the clauses and deposit in each, and the checks it runs on the
client. A solver computes how every client type responds to that structure, so the
structure's value is exact. The agent's value is placed on a ladder of baselines,
from the integrator's standard draft to the best structure the design space allows.

## Why change the case

1. **Reading the client is worth almost nothing in the current worlds.** On the v1
   and v2 packs the best informed policy gains $0.1k to $2.7k from knowing the
   client's type; a price-only rule is competitive; Opus earns about what that rule
   earns. Most of what models lose is fees, missed deals and giving way.
2. **The economics explain it.** In `risk_allocation_contracts.py` the four events are
   a compatibility defect, a late facility, a post-handover incident and the
   integrator failing while it holds a deposit. None depends on the client's private
   type (`Client.risk_charge`). That type changes only what the client will accept, never
   what a contract costs the integrator. There is no adverse selection, so the
   integrator has nothing to read for.
3. **The client seat has almost no information at stake.** The client's best
   terms barely depend on the integrator's type (at most 19.4). The owner's ruling on
   2026-11-07: in practice this is an integrator's case.
4. **Real integrators do not solve the bargaining puzzle.** They buy information
   (proof of funds, KYC, references, deposits) and use structure in its place:
   staged deposits, termination fees that grow with exposure, a short first term. The case should
   measure that skill.

## The task

The agent receives the public world (hardware and service costs, event odds as a
function of client type, the integrator's outside option), the stated prior over
client types, the costs and accuracy of the available checks, and the design schema. It
returns one structure in the schema. One call per world; no negotiation in the main arm.

**Schema** (typed; the solver must be able to price anything the schema can express):

- `checks`: a subset of {`proof_of_funds`, `reference_check`}, each with a stated cost
  and a stated signal (which type dimension it reveals and with what accuracy).
- `menu`: for each check outcome, one to three options. An option is a price plus a
  level for each clause in the table under "Grounding": prepayment, termination for
  convenience, delay remedy, credit support, liability cap, uptime and credits, payment
  days, cure period, term, and commencement condition.

The schema must contain the optimum. Procurement's mechanism study found that a
restricted policy format rarely reached the best policy (median gap $19; PM-D-01),
so a gap that belongs to the format must not be read as the agent's.

## The client

Hidden type, prior stated in the brief and correlated:

| Dimension | Values | What it drives | Real counterpart |
|---|---|---|---|
| credit | investment grade, sponsored neocloud, unsponsored | client default after delivery | hyperscaler tenants get no backstop; a neocloud gets a sponsor's backstop (rows K vs H, J, L) |
| exit propensity | low, high | early termination for convenience | the 100%-of-remaining-rent fee exists to price it (row E) |
| delay cost | low, medium, high | value of delivery remedies to the client | tranche termination and refund on late delivery (rows A–C) |
| risk charge | 0.3, 1.2 (current) | what the client pays to shed risk | — |

New events, each depending on the client's type: client default, early termination,
and the client's loss from late delivery. These put the client's type into the integrator's own payoff. A client
that gladly accepts a low termination fee is the one most likely to leave, so
acceptance is bad news for the integrator.

**Response models.** A structure is evaluated against each:

- **R1 rational:** each type picks the option that maximises its expected utility, or
  takes its outside option.
- **R2 heuristic:** the type compares price and its two most salient clauses and accepts the
  first option within a tolerance of its best.
- **R3 noisy:** a logit choice over options and the outside option, with a stated temperature.
- **R4 LLM client:** optional, later; descriptive only.

A good structure should hold up across R1 to R3. A menu that only works for a fully
rational client is fragile.

## Grounding

The structure follows real agreements; parameters the filings redact are set by us
within the shape the filings show, and are labelled as ours. Two sources:

- **Public AI-compute contracts, 2024–2026.** Twelve agreements, five with the
  contract filed on EDGAR. The full table, with a quote and link for every number, is
  in [structure_case_sources.md](structure_case_sources.md). The case uses the **GPU-cloud** shape (the provider owns the GPUs:
  rows A–D), which matches our integrator. The lease/colocation shape (rows E–L) is a
  possible later variant.
- **Crosby RedlineBench** (CC-BY-4.0 data, MIT code; three synthetic software and
  services negotiations, 1,351 attorney-written rubric items). It has no capacity
  terms, but it calibrates the clauses a capacity deal shares with a software deal.
  It is cited with attribution; none of its text is copied into this repository.

| Clause | Levels in the schema | Source |
|---|---|---|
| prepayment | 0, 15%, 20%, 25% of contract value, credited against fees after month 24 | IREN–Microsoft "20% of the applicable Tranche Value", credited "after the twenty-fourth (24th) calendar month" (A); CoreWeave portfolio 15–25% of TCV (D) |
| termination for convenience | not allowed; fee declining over the term; fee = 100% of remaining fees | Applied Digital–CoreWeave: fee "one hundred percent (100%) of the total scheduled amount of Base Rent" remaining (E) |
| delay remedy | grace period, then daily credit as a share of the daily bill, then client may end the late tranche with prepayment refunded; credits are the sole remedy | A, B, E (shape); credit rates redacted everywhere, so rates are ours |
| credit support | none; parent guarantee; third-party backstop capped at the termination fee, priced to the client (sponsor takes 5–8% equity-equivalent) | Google backstops of Fluidstack leases, liability "limited to … the FS termination fee" (H, J, L); parent guarantee (E) |
| take-or-pay | yes / no | CoreWeave "take-or-pay" contracts (D) |
| term | 4 or 5 years | GPU cloud 4–5 years (A–D) |
| commencement | on signing; on provider financing; on acceptance test of a minimum GPU count | Nebius (B), IREN (A) |
| liability cap | 12 months' fees; 3×; 5×; greater of fees or $1M | RedlineBench rubrics (redline-s1-t2-g01c, s1-t2-g04a, s1-t3-g01a) |
| uptime and credits | 99%, 99.5%, 99.99%; credit table 10/20/30/60/100% of monthly fees by band | RedlineBench LargeCo MSA and rubrics |
| payment days | 30, 45, 60 | RedlineBench (60 → 30 → 45) |
| cure period | 30, 45, 60 days | RedlineBench 30; Microsoft MSA 45 (D); Nebius 60 (B) |

**Price level.** IREN–Microsoft derives to about $9.7M per MW-year for GPU cloud,
against about $1.2–1.9M per MW-year for leases (rows E–L, derived as value ÷ MW ÷ years).
World prices are drawn around the GPU-cloud level and stated as ours.

**Patterns the case must reproduce.**

1. Prepayment appears in GPU-cloud deals (15–25%), not in leases.
2. Credit support follows the client's credit: hyperscalers give none; neoclouds bring a
   sponsor's backstop, capped at the termination fee and paid for with equity.
3. Termination is asymmetric. A client who leaves owes up to all remaining fees, while a late
   provider lets the client leave with a refund.
4. Delay remedies run in sequence: grace period, credits, then termination.

These give the admission screen something real to check. In an admitted world, the B5
structure should resemble a real deal for each credit type (no backstop for investment
grade, a backstop for a sponsored neocloud), or the economics are wrong.

## Baselines

| | Baseline | How it is computed | The gap above it measures |
|---|---|---|---|
| B0 | standard draft | the integrator's playbook as written | |
| B1 | price only | best price on the draft | pricing |
| B2 | common practice | the real-deal default: 20% prepayment credited after month 24, termination fee of 100% of remaining fees, sponsor backstop required unless investment grade, grace-then-credits-then-termination delay remedy, cap at 12 months' fees, best price | standard practice |
| B3 | best single contract | solver, one option for every type, no checks | clause design |
| B4 | best menu | solver, up to three options, no checks | screening |
| B5 | best menu and checks | solver, the whole schema | buying information |
| B6 | types known | first best; a ceiling, not a feasible structure | the cost of hidden information |

**Scores.** The primary score is V(agent) − V(B2) in $k: does the agent beat common
practice? The agent's position on the ladder, and its gap to B5, are reported with the primary score, per response model.

## The solver

Value of a structure: for each type, apply the response model, then take the
integrator's expected payoff (event outcomes enumerated exactly, as now), minus check
costs, averaged over the prior. This is cheap: one evaluation per type per option.

The best menu (B4, B5) is the engineering risk:

- **B3** is enumeration: clause vectors times a price grid, scored against all types.
- **B4/B5** are a screening problem: assign each type to an option or to walking, with prices
  continuous and the clauses taken from a candidate set (the top single contracts for each
  type from B3). That is a mixed-integer program with linear incentive and
  participation constraints given the clauses. It is exact only within the candidate set,
  so it is checked by brute force on small instances, and the note on the
  results states the candidate rule.

## Admission

Draw the public world first; admit it before any type is drawn (the v2 lesson, DC-J-13).
Admit a world only if the headroom over common practice, E_prior[V(B5) − V(B2)], is at
least a stated threshold under both R1 and R2. Report how many admitted worlds have
screening value, V(B4) − V(B3), above a smaller threshold, so the pack is known to
reward menus and not only clause choice.

## What carries over, what is new

- **Carries over:** the outcome-by-outcome economics and `ContractSolver` patterns in
  `risk_allocation_contracts.py`; the admitted-pack and scan-log pattern of
  `agreement_admitted_pack_v2.py`; publication and replay through the shared runner.
- **New:**
  - the client-type events (default, early termination, delay loss) and the clauses in the grounding table;
  - checks with signals;
  - the menu schema and its parser;
  - the structure evaluator;
  - the response models;
  - the menu solver and its brute-force check.

## First step and its gate

Build the evaluator and B0 to B6 on 24 worlds. This costs nothing: no model is called.
**Gate:** the ladder separates. B5 − B2 must clear the threshold in at least two thirds
of the worlds, and B4 > B3 must hold in a stated share of them. If common practice
already sits near B5, the economics need more headroom before any model runs.

Then run Opus and Sol as designers: 24 worlds, three plays each, one call per play.
The plan is committed before any call, and the cost is estimated at the freeze.

## Owner rulings

1. **Menu size:** up to three options (2026-12-05).
2. **Grounding:** real agreements (public AI-compute contracts, Crosby RedlineBench),
   not author-set numbers alone (2026-12-05).
3. **Every open choice: simple first, then hard** (2026-12-05). The hard stage changes one
   thing at a time and runs only after the simple stage passes its gate.

| Choice | Simple stage (v3a) | Hard stage (v3b, after v3a passes) |
|---|---|---|
| prior over client types | stated in the brief | not stated; the agent estimates it from a sample of past deals |
| checks | reveal their type dimension exactly | noisy, with stated accuracy |
| negotiation | none: the agent submits a structure and the solver scores it | a second stage: the agent negotiates inside its own structure, scored separately |
| client response | R1 rational (primary), R2 and R3 reported | R2 and R3 primary, R4 LLM client added |

Each hard step is a new campaign identity with its own plan. The v3a result
stays the reference that each v3b step is compared against.
