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
  level for each clause: the eight existing terms (warranty, damages rate, liability
  cap, readiness, consequential, deposit, escrow, burn-in) and three new ones
  (take-or-pay floor, termination fee schedule, ramp schedule).

The schema must contain the optimum. Procurement's mechanism study found that a
restricted policy format rarely reached the best policy (median gap $19; PM-D-01),
so a gap that belongs to the format must not be read as the agent's.

## The client

Hidden type, prior stated in the brief and correlated:

| Dimension | Values | What it drives |
|---|---|---|
| risk charge | 0.3, 1.2 (current) | what the client will pay to shed risk |
| usage ramp | slow, expected, fast | demand shortfall against the take-or-pay floor |
| exit propensity | low, high | early termination |
| solvency | sound, weak | client default on payments after delivery |

New events, each depending on the client's type: demand shortfall, early termination,
client default. These put the client's type into the integrator's own payoff. A client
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

## Baselines

| | Baseline | How it is computed | The gap above it measures |
|---|---|---|---|
| B0 | standard draft | the integrator's playbook as written | |
| B1 | price only | best price on the draft | pricing |
| B2 | common practice | stated rules: proof of funds, 25% deposit, standard termination fee, best price | standard practice |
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
  - the client-type events (shortfall, termination, default) and the three new clauses;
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

## Questions for the owner

1. Menu size: at most three options, or one (no screening, a simpler task)?
2. The prior: stated in the brief (main arm), plus an arm that gives a sample of past
   deals to estimate it from?
3. Checks: does each check reveal its type dimension exactly, or noisily?
4. Negotiation: keep a second stage in which the agent negotiates inside its own
   structure, scored separately, or leave it out of v3?
