<!-- Compiled 2026-12-05 from public SEC filings and company releases for the v3 structure case design (structure_case_design.md). Quotes spot-checked against the filings: row A (20% prepayment; fee ceiling) and row E (early termination fee). Derived $/MW-yr figures are arithmetic, not sourced. -->

# Public AI-compute / data-center capacity agreements, 2024-2026: stated terms

Every number has a source and a short verbatim quote. "redacted" = the filed contract has the field but the number is blacked out. Blank = not stated in the sources read. "$/MW-yr" figures are my arithmetic (value / MW / years) and are marked "derived"; nothing else is estimated.

Two deal types appear and their terms differ:
- **GPU cloud (compute as a service)**: the provider owns the GPUs and sells GPU-hours (IREN, Nebius, CoreWeave rows).
- **Lease / colocation (powered shell)**: the landlord provides space and power; the tenant brings the GPUs (all other rows).

## Table

| # | Agreement (date) | Value, term, capacity | Prepayment / payment | Take-or-pay / ramp | Termination | Credit support | Delivery, delay, SLA | Power, liability cap, force majeure |
|---|---|---|---|---|---|---|---|---|
| A | **IREN (IE US Hardware 3) → Microsoft**, Partner SOW, 2 Nov 2025. GPU cloud | Service fees "will not exceed $9,666,845,337.60" [A2]; "five-year average term"; GB300 GPUs, ~200 MW IT load [A1] | 20% of each tranche paid before delivery: "an amount equal to 20% of the applicable Tranche Value"; total "Upfront Payment … USD $1,932,839,884"; "credited against the Service Fees … after the twenty-fourth (24th) calendar month" [A2] | Fee = GPUs × $/GPU-hr × hours; price **redacted**. Tranches through 2026 [A1] | Microsoft may terminate a tranche after late delivery; "Partner will refund Microsoft any Upfront Payment" [A2]. Supplier-side termination: refund upfront payments less the portion already credited [A2] | IREN Ltd parent guarantee exists, but it is to the project lenders, not to Microsoft [A3] | Delay Credit "equal to [***] of the equivalent of a daily bill" per day late (rate **redacted**); credits and termination are "sole and exclusive remedies" for late delivery [A2] | "General Liability Cap" **redacted**; delay credits sit outside the cap; FM excludes "delays solely caused by hardware suppliers" [A2] |
| B | **Nebius → Microsoft**, SOW, 7-8 Sep 2025. GPU cloud, Vineland NJ | "about $17.4 billion through 2031", up to ~$19.4B with options; 5-year term [B1] | "Milestone - Upfront Payment" per tranche; percentage **redacted** ("prepayment of [*]%") [B2] | Tranches across 2025-26 [B1] | Late delivery past the grace period with no alternative capacity → Microsoft may terminate that GPU Service [B1]; refund of "the Upfront Payment … less any Liquidated Damages Paid" [B2]; for cause after a 60-day cure [B1] | None stated. Obligations start only once Nebius confirms "it has secured any additional financing" [B1] | LDs "for each day of delay, [*] of the daily bill" (**redacted**); "Liquidated Damages shall no longer be payable after the Grace Period" [B2] | "limitations of liability" (amount not stated) [B1] |
| C | **Nebius → Meta**, order of 1 Nov 2025. GPU cloud | "total contract value of approximately $2.9 billion"; five-year term; two tranches, Dec 2025 and Feb 2026 [C1] | | Two tranches [C1] | Late first tranche → Meta may terminate the Order; late second tranche → that tranche only [C1] | | "discounted monthly fees for late delivery" [C1] | |
| D | **CoreWeave → OpenAI** MSA (Mar 2025); **CoreWeave → Meta** order (25 Sep 2025). GPU cloud | OpenAI "up to approximately $11.9 billion through October 2030" [D1]; Meta "up to approximately $14.2 billion through December 14, 2031" [D2] | CoreWeave portfolio: "weighted-average prepayment across all our active contracts was 15% to 25% of the TCV" [D1] | Committed contracts are "take-or-pay" [D1]; average contract duration "approximately four years" [D1] | For cause by either party; Microsoft MSA "upon 45 days' written notice … of a breach" [D1] | OpenAI order: CoreWeave set up a special-purpose vehicle "that will hold the infrastructure" for financing [D1] | Service-level commitments; "service credits and/or refunds" have been paid [D1] | "limitations on liabilities" [D2] |
| E | **Applied Digital → CoreWeave**, two leases, 28 May 2025. Ellendale ND | $3B (100 MW) + $4B (150 MW); "approximately fifteen (15)-year term", three 5-year extension options [E1]. Derived ≈ $1.9M/MW-yr | Base rent "[***] per kW … per Data Hall per month" (**redacted**), paid monthly; annual escalator **redacted** [E2] | Rent = rate × contracted kW (Electricity Demand Threshold) regardless of use; 4 phases, dates **redacted** [E2] | Tenant may terminate for convenience with an "Early Termination Fee" equal to "one hundred percent (100%) of the total scheduled amount of Base Rent … for the remaining Term" [E2]. Missed delivery → CoreWeave may terminate "with no termination fee" [E1] | "The Company has guaranteed the obligations of" its two lessor subsidiaries (parent guarantee from the landlord) [E1]; CoreWeave received warrants for 13.06M shares at $7.19 [E1] | Late Delivery Credits in tiers: none for the first [***] days, then rising "[***] Base Rent for each day"; credited against rent, never paid as cash; repeated termination right after the Outside Completion Date [E2]. "Customary service level credits" [E1] | Power is passed through as Additional Rent equal to "the cost of electricity actually consumed by the Building" [E2]; liability cap **redacted** [E2]; FM definition **redacted** |
| F | **Core Scientific → CoreWeave**, hosting contracts, 3 Jun 2024 plus option exercises to Oct 2024 | ~200 MW, "over $3.5 billion during the initial 12-year terms" [F1]; grew to ~500 MW and $8.7B [F2]. Derived ≈ $1.5M/MW-yr | Client funds the build-out: "all capital investments … will be funded by CoreWeave" [F1] | | | | | Landlord's share of build-out repaid as capex credits "at no more than 50% of monthly fees" [F1], "capped at $1.5 million per MW" [F2] |
| G | **Galaxy (Helios) → CoreWeave**, 15-year leases, 28 Mar 2025 onward | 133 MW Phase I, then options to 526 MW of IT load; "more than $1 billion in average annual revenue" [G1]; "two five-year extension options" [G1] | Rent began Q2 2026 [G1] | Phased: Phase I 2026, Phase II from 2027 [G2] | | Project debt of $1.4B "secured at 80% loan to cost", with $350M equity from Galaxy [G3] | | |
| H | **TeraWulf (Akela) → Fluidstack**, 2 leases, 13 Aug 2025; CB-5 added 18 Aug 2025 | >200 MW, "~$3.7 billion" over 10 years, two 5-year options [H1]; with CB-5 360 MW, $6.7B [H3]. Derived ≈ $1.85M/MW-yr | "Modified gross lease with annual escalators" [H1] | Phase 1 ~40 MW in H1 2026, the full 200+ MW by year-end 2026 [H1] | On a Fluidstack payment default or insolvency, Google either pays the termination fee or assumes the lease; fee "not to exceed" a schedule (schedule **redacted**/omitted) [H2] | Google backstop "$1.8 billion", rising to "$3.2 billion" [H1, H3]; Google paid in warrants (41.0M + 32.5M at $0.01) [H0, H3]; Google's liability "IS LIMITED TO THE AMOUNT OF THE FS TERMINATION FEE" [H2] | | Project cost "$8-$10 million per MW" [H1] |
| I | **TeraWulf / Fluidstack JV (Abernathy TX)**, Oct 2025 | 168 MW; "~$9.5 billion … over 25-year term"; "may be shortened to 20 years or 15 years" [I1] | | | | Google "$1.3 billion" backstop of the lease [I1] | | |
| J | **Cipher (Barber Lake) → Fluidstack**, 24 Sep 2025; expanded 20 Nov 2025 | 168 MW, "~$3 billion" over 10 years [J1]; +39 MW, ~$830M [J3]. Derived ≈ $1.8M/MW-yr | | Delivery "by September 2026" [J0] | Google may assume the lease, pay a termination fee in exchange for equity, or defer while paying rent [J0]; fee schedule **redacted** [J2] | Google backstop "$1.4 billion", rising to "$1.73 billion" [J1, J3]; warrants for 24.2M shares with a "$430 million" value floor [J0] | | Project cost "$9-$11 million per MW" [J1] |
| K | **Cipher → AWS**, 15-year lease, 29 Oct 2025 | "approximately $5.5 billion, 15-year"; 300 MW [K1]. Derived ≈ $1.2M/MW-yr | | Two phases, "expected to begin in July 2026" through Q4 2026 [K2] | | None stated (direct hyperscaler tenant) | | "turnkey space and power" [K1] |
| L | **Hut 8 (River Bend LA) → Fluidstack**, 17 Dec 2025 | 245 MW, "$7.0 billion over a 15-year base lease term", up to $17.7B with renewals [L1]. Derived ≈ $1.9M/MW-yr | "Triple net (NNN) lease"; "3.0% annual base rent escalator" [L1] | ROFO on up to 1,000 MW more [L1] | | Google backstop "covers the lease payments and related pass-through obligations" for the 15-year base term [L1] | | Pass-throughs are covered by the backstop [L1] |

Not found with terms: Oracle-OpenAI, Lambda, Crusoe, WhiteFiber/Bit Digital. These were searched briefly but no filed or announced agreement terms were extracted.

## Patterns (with the rows they rest on)

1. **Prepayment belongs to GPU-cloud deals, not leases.** IREN-Microsoft has 20% upfront, applied as a credit only after month 24 (A). Nebius-Microsoft has a redacted upfront percentage (B). CoreWeave's portfolio averages 15-25% of contract value (D). No lease row states a prepayment. Leases secure the provider through tenant-funded capex instead: CoreWeave funds the build, and the landlord repays its share through capex credits capped at 50% of monthly fees and $1.5M/MW (F).
2. **Credit support follows the tenant's credit, and Google is the backstop for Fluidstack.** Google backstops sit at $1.3-3.2B per site (H, I, J, L), are paid with ~5-8% warrants or equity (H, J), and Google's liability is capped at the termination fee (H). When the landlord is the weak party, the landlord's parent guarantees (E). A direct hyperscaler tenant gets no stated backstop (K).
3. **Termination is asymmetric.**
   - Convenience exit by the client costs 100% of the remaining base rent (E).
   - A provider's late delivery lets the client walk with no fee (E), or terminate the tranche with its prepayment refunded (A, B, C).
   - For-cause termination needs a 45-60-day cure period (B, D).
4. **Delay remedies are tiered daily credits and the sole remedy, with exact rates redacted everywhere.** The base is a share of the daily bill or base rent (A, B, E). Credits offset future fees rather than being paid in cash (A, E). There is a free grace period, then credits, then a termination right (B, E). Credits stop when the grace period ends (B).
5. **Terms and price levels.**
   - GPU cloud runs 4-5 years (A-D).
   - Leases run 10-15 years with two or three 5-year extensions (E-L); one JV runs 25 years, shortenable to 15 or 20 (I).
   - Derived lease value is ~$1.2-1.9M per MW of IT load per year (E, F, H, J, K, L).
   - GPU cloud: IREN is ≈$9.7M/MW-yr (A, derived), about 5× a lease.
   - Build cost is $8-11M/MW (H, J).
6. **Power is passed through and rent escalates.** Electricity is billed at actual cost (E), or the lease is NNN with pass-throughs inside the backstop (L). Escalators are 3% (L), "annual" with no rate (H), or redacted (E).
7. **Commencement is conditional.** It depends on the provider securing financing (B) or on acceptance testing of a minimum GPU quantity (A). Delivery slips extend the end date so the client still pays the full contract value (A).

## Sources

- [A1] IREN 8-K, 3 Nov 2025: https://www.sec.gov/Archives/edgar/data/1878848/000114036125040072/ef20058139_8k.htm
- [A2] IREN-Microsoft Partner SOW, EX-10.3 to 10-Q, 5 Feb 2026: https://www.sec.gov/Archives/edgar/data/1878848/000187884826000015/exhibit103-partnerstatem.htm
- [A3] IREN parent guarantee to the collateral agent, EX-10.38 to 10-K, 27 Aug 2026: https://www.sec.gov/Archives/edgar/data/1878848/000187884826000052/a1038irenlimitedparentguar.htm
- [B1] Nebius 6-K, 8 Sep 2025: https://www.sec.gov/Archives/edgar/data/1513845/000110465925088312/tm2525580d1_6k.htm
- [B2] Nebius-Microsoft SOW, EX-4.4 to 20-F, 30 Apr 2026: https://www.sec.gov/Archives/edgar/data/1513845/000110465926052948/nbis-20251231xex4d4.htm
- [C1] Nebius 6-K (Meta), 12 Nov 2025: https://www.sec.gov/Archives/edgar/data/1513845/000110465925109803/tm2530882d2_6k.htm
- [D1] CoreWeave IPO prospectus 424B4, 31 Mar 2025: https://www.sec.gov/Archives/edgar/data/1769628/000119312525067651/d899798d424b4.htm
- [D2] CoreWeave 8-K (Meta), 30 Sep 2025: https://www.sec.gov/Archives/edgar/data/1769628/000176962825000050/crwv-20250925.htm
- [E1] Applied Digital 8-K, 2 Jun 2025: https://www.sec.gov/Archives/edgar/data/1144879/000164117225013199/form8-k.htm
- [E2] Applied Digital-CoreWeave Building 2 lease, EX-10.1: https://www.sec.gov/Archives/edgar/data/1144879/000164117225013199/ex10-1.htm
- [F1] Core Scientific press release, 4 Jun 2024: https://www.sec.gov/Archives/edgar/data/1839341/000162828024026483/corzcoreweavehpc.htm
- [F2] Core Scientific press release, 23 Oct 2024: https://www.sec.gov/Archives/edgar/data/1839341/000162828024043341/corescientifichpcoption3re.htm
- [G1] Galaxy, Phase I completion: https://www.galaxy.com/newsroom/galaxy-completes-phase-i-of-its-helios-data-center-campus
- [G2] Galaxy Q1 2025 release (8-K EX-99.1): https://www.sec.gov/Archives/edgar/data/1859392/000185939225000007/glxy-20250331xpressrelease.htm
- [G3] Galaxy project financing: https://www.galaxy.com/newsroom/galaxy-closes-helios-project-financing
- [H0] TeraWulf 8-K, 14 Aug 2025: https://www.sec.gov/Archives/edgar/data/1083301/000110465925078084/tm2523008d2_8k.htm
- [H1] TeraWulf press release, EX-99.1: https://www.sec.gov/Archives/edgar/data/1083301/000110465925078084/tm2523008d2_ex99-1.htm
- [H2] Google Recognition Agreement (form), EX-10.1: https://www.sec.gov/Archives/edgar/data/1083301/000110465925078084/tm2523008d2_ex10-1.htm
- [H3] TeraWulf CB-5 release, 18 Aug 2025: https://www.sec.gov/Archives/edgar/data/1083301/000110465925079463/tm2523651d3_ex99-1.htm
- [I1] TeraWulf JV release, 28 Oct 2025: https://www.sec.gov/Archives/edgar/data/1083301/000110465925102858/tm2529509d1_ex99-1.htm
- [J0] Cipher 8-K, 25 Sep 2025: https://www.sec.gov/Archives/edgar/data/1819989/000095010325012168/dp234624_8k.htm
- [J1] Cipher press release: https://www.sec.gov/Archives/edgar/data/1819989/000095010325012168/dp234624_ex9901.htm
- [J2] Cipher Recognition Agreement, EX-10.1: https://www.sec.gov/Archives/edgar/data/1819989/000095010325012168/dp234624_ex1001.htm
- [J3] Cipher expansion release, 20 Nov 2025: https://www.sec.gov/Archives/edgar/data/1819989/000095010325015073/dp237633_ex9901.htm
- [K1] Cipher Q3 2025 release, 3 Nov 2025: https://www.sec.gov/Archives/edgar/data/1819989/000181998925000110/nov3_earningspressreleasex.htm
- [K2] Cipher 10-Q Q3 2025: https://www.sec.gov/Archives/edgar/data/1819989/000181998925000112/cifr-20250930.htm
- [L1] Hut 8 press release, 17 Dec 2025: https://www.sec.gov/Archives/edgar/data/1964789/000110465925122052/hut-20251217xex99d1.htm
