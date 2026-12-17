# Research and audit protocol

## Baseline

Count training and inference inside data centres worldwide in 2025, including allocated networking, storage and cooling. Exclude end devices, external networks, manufacturing and construction from this electricity estimate. Track those exclusions for lifecycle work. A mixed facility requires an allocation rule. An AI-focused facility is a proxy with uncertain occupancy and workload mix.

Compute two estimates where coverage permits.

- Top down. Sum regional facility electricity multiplied by the AI share of facility electricity. Record whether the share includes overhead.
- Bottom up. Sum average installed device counts × hours in service per device × average kW across those hours, including idle draw allocated to AI. Add attributable host, storage and network kWh, then multiply by facility-to-IT energy ratio once. Divide kWh by 1 billion for TWh. Use cohort counts and hours consistently to avoid double discounting partial years.

Reconcile scope, missing regions and common sources before comparing. Report unresolved differences. Never average incompatible estimates. Bound unknown shares explicitly and mark an unbounded gap as unknown. Report scenarios separately from statistical confidence intervals. Vary correlated assumptions together and record how the ranking of uncertainties changes.

## Evidence record

Give each observation an immutable ID, publisher, source URL and page or table, retrieval and publication dates, period, geography, boundary, original value and unit, evidence type, uncertainty basis, dependency IDs, rights and content digest. Distinguish reported, measured, inferred and assumed values. Preserve original units alongside conversion steps. Store restricted material only where authorised.

Each release manifest pins input digests, code commit, environment, parameters, seed if used, outputs and known gaps. Corrections add a superseding record with a reason and an impact comparison. Keep prior releases retrievable. A digest detects changes against a trusted copy. Independent evidence is needed to test accuracy.

## Architecture decision 001 • Proposed

Start with Git for methods and small manifests, portable tables for observations and scripted calculations. Mirror signed releases independently before relying on tamper detection. Test by changing one source byte and verifying that reproduction fails. Consider public blockchain checkpoints only if independent parties need to detect conflicting histories without a shared trusted witness. Keep raw data off-chain. Revisit databases and services when access patterns justify them.
