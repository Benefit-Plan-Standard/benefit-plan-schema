# Roadmap

This document outlines the planned evolution of the **Benefit Plan Standard Schema**.
Dates are indicative and subject to change based on community feedback and implementation experience.

## Delivered

### v1.1.0 (2026-05-21)

- ✅ **Accumulator groups** — added out-of-network deductible and OOP-max slots, `period`, `network_tier`, and `embedded` fields. Closes the v1.0.0 gap where PPO plans with separate in/out-of-network accumulators could not be fully represented.
- ✅ **Plan identity** — added `plan_year`, `coverage_period`, and `market` at the top level to support cross-year grouping and market segmentation.
- ✅ **Benefit discriminator** — added `benefit_type` to `benefits[]` so the same schema can carry medical, pharmacy, dental, vision, and behavioral health benefits without restructuring.
- ✅ **Canonical vocabulary** — published 100 canonical benefit identifiers as a non-normative recommended vocabulary (`vocabularies/canonical-benefits.json`).
- ✅ **FHIR alignment doc** — `docs/fhir-alignment.md` maps BPS to FHIR R4 `InsurancePlan`.

### v1.2.0 (2026-11-13)

Released after 9 published drafts (`v1.2.0-draft.1` to `v1.2.0-draft.9`) and 2 independent adopters on record in `ADOPTERS.md`. What it adds is in `docs/changelog.md`, under 1.2.0: network-tier classification and verbatim limit text from the CARIN Digital Insurance Card reconciliation; the Medicare Advantage fields; the pharmacy module in core; `limits[].unlimited` (item 3 below); room for the CMS Part D formulary files and `premium.drug_amount` (item 4 below). Items 1 and 2 of the v1.2.0 list below are not in the release.

## Near-term goals

1. **Pharmacy module** — Extend the schema to support detailed Part D and commercial pharmacy benefit structures, including tiers, mail-order rules, and cost-sharing stages. v1.1.0 lays the groundwork via `benefit_type: "pharmacy"`; the next step is a pharmacy-specific module schema.
2. **Behavioral health & supplemental modules** — Provide normalized representation of mental health, substance use, dental, vision, and maternity care as opt-in modules referenced via `benefit_type`.
3. **Utilization management conditions** — Richer modeling of prior authorization, referral requirements, and step-therapy rules.
4. **CARIN SBC exporter.** A converter from BPS to the CARIN Digital Insurance Card IG's SBC `InsurancePlan` profile, in this repo (`scripts/to-insuranceplan.js`) so anyone can run it; spec in `docs/specs/insuranceplan-converter.md`. The whole target profile is ballot-stage: `sbc-insurance-plan`, its extensions and the code systems it binds exist only in `hl7.fhir.us.insurance-card#2.0.0-ballot` (draft, experimental). Output is validated against that package and will be refreshed when STU 2.0.0 publishes.
5. **Medicare Advantage worked examples.** First two delivered on 2026-09-20, ahead of the 2026 open enrollment period, and committed publicly to the CMS Real-Time Benefits workgroup on 2026-08-31. `examples/scan_example.json` (SCAN Classic HMO, Los Angeles County) and `examples/humana_example.json` (Humana Gold Plus H1036-025 HMO) are keyed from their CMS Summary of Benefits documents, with both source PDFs in `examples/sources/`, and validate against the v1.2.0 draft, which gained the twelve fields they needed. Analysis and verification record: `docs/medicare-advantage-notes.md`. Still open: more plans and plan types, the two deferred gaps (optional supplemental packages and population-specific cost sharing), and the v1.2.0 release itself.
6. **HealthPlanAPI reference-implementation alignment** — Bring the HealthPlanAPI BIME output into full BPS v1.1.0 conformance (snake_case, top-level fields, `cost_shares[]` array structure, ISO 8601 dates).

### v1.2.0 list

1. **A plan-identity value needs a source.** The validator flags a plan-identity field that has a value and no source reference.
2. **Market comes from a dataset with provenance.** CMS Plan Attributes for Marketplace plans, PBP for Medicare Advantage and Form 5500 Schedule A for employer plans, never a web page read by hand.
3. **No limit, said as such.** Draft 8 (2026-11-04) adds `limits[].unlimited`: an entry with `unlimited` true and `value` null says the source states no limit of its type, and the Medicare Advantage importer writes one for every unlimited or no-maximum answer on a covered benefit, and for fitness when the 14c maximum list does not name it. Still open: the Marketplace importer does not write one (`QuantLimitOnSvc` is not carried); and the SBC InsurancePlan profile's `benefit-limitation` has no element for no limit, so a Bundle carries it as `limitText` and `limitType` only.
4. **A Part D drug list from the CMS formulary files.** Draft 9 (2026-11-11) makes room for the CMS monthly Part D formulary files: `formulary_version` and `formulary_items_url` on `formulary_reference`, `coverage_basis`, `negotiation_selected_drug`, `capped_benefit` and `source_references` on a formulary item, `drug_name` and a quantity limit's `units` optional, and `schema/v1.2.0/formulary.schema.json` for a list that many plans share; and `premium.drug_amount`, the Part D part of a Medicare Advantage premium, which the PBP files leave out of the premium they give. The importer that writes them is specified in `docs/specs/partd-formulary-importer.md`. Still open: drug names (the files name no drug; RxNorm is the likely source), the unit of a quantity limit (the files give none), the meaning of a 999-day quantity limit, and the insulin cost file.

### v1.3.0 list

1.2.1 was not tagged: its importer changes ship in 1.3.0 (decided by Diego Orofino on 2026-11-26), and its list is this one.

1. **Amounts that cover both networks together.** Draft 1 (2026-11-27) adds the 4 `combined_*` accumulator slots and the ref value `combined`, and the Medicare Advantage and Marketplace importers write them (`docs/changelog.md`). Still open before the final: the HL7 validator run over the regenerated Bundles. Draft 1 is validated by 1 independent adopter, RxCare, and by the reference implementation, HealthPlanAPI (`ADOPTERS.md`); the release rule changed with this draft (`docs/governance.md`, Releases).
2. **"Up to $X" with no floor.** The description of `cost_shares[].amount_min` says that `amount_min` stays null when the document prints a ceiling with no floor, such as "Up to $150 copay", written as `amount` null and `amount_max` 150. It is 0 only when the source states a floor of 0, as the CMS Plan Benefit Package files do for a copay range. A clarification of the description, with no change to the schema's structure.

## Evidence from implementation (2026-08)

Verifying a seven-carrier SBC corpus through the reference implementation
(HealthPlanAPI/BIME), value by value against the source PDFs, produced direct
evidence for why BPS models cost sharing the way it does:

- **Carriers price sub-services inside a single SBC row.** Kaiser's 2026 CA HMO
  prints `X-ray: $75 / encounter` and `Lab tests: $40 / encounter` in one
  "Diagnostic test" cell. An extraction or storage model with a single copay slot
  per benefit per tier cannot be faithful to that document — it must either drop a
  value or misstate one. BPS represents it exactly, because the canonical
  vocabulary separates `diagnostic_lab`, `diagnostic_test`, `imaging_standard`,
  and `imaging_advanced` into distinct benefits, each carrying its own
  `cost_shares[]`. The schema is shaped the way the source documents actually are.
- **Cost sharing is a sequence, not a pair.** Real cells like "20% coinsurance
  after $300 copay/visit" (Aetna ER) and "$300 Pharmacy Deductible + 40%
  Coinsurance" (Florida Blue brand drugs) confirm the ordered `cost_shares[]`
  component list (copay, then coinsurance, with per-component deductible/MOOP
  flags) over any flat copay/coinsurance field pair.
- **Caps need a home.** "20% coinsurance up to $250 / prescription"
  (Kaiser specialty tier) is a coinsurance with a per-fill maximum. Candidate for
  a first-class cap field on cost-share components in a future minor version;
  representable today via `limits[]`/notes.

- **Sponsor and administrator are different parties.** GatorCare's 2026 medical SBC
  is produced by Florida Blue as plan administrator: the document titles itself
  "BlueOptions 03768 - Prime EPO Plan" under Florida Blue branding, while the plan
  sponsor (GatorCare) appears nowhere in the header. A single `carrier` field cannot
  say both things, and name-based grouping would file this plan under its
  administrator, next to Florida Blue's own BlueOptions products. FHIR R4
  `InsurancePlan` models this as `ownedBy` (sponsor) vs `administeredBy`; BPS should
  consider `plan_sponsor` / `administered_by` fields in a future minor version so ASO
  and self-funded plans carry both identities explicitly. Until then, the convention
  in the examples is: `carrier` = the sponsor, `plan_name` = the document's own title,
  verbatim.

The corresponding extraction gaps are tracked in the reference implementation
(`HealthPlanAPI: Docs/development/BIME-KNOWN-LIMITATIONS.md`); the split
multi-service case is its top-priority item.

## Long-term vision

The Benefit Plan Standard aims to become the de facto model for publishing, sharing, and comparing health benefit plans across carriers and markets.
Future work may include:

- Integration guidance for HRIS systems, benefit administration platforms, and digital navigators.
- Crosswalking to regulatory formats such as SBC machine-readable files and CMS PBP submissions.
- Bi-directional crosswalks to FHIR R4/R5/R6 `InsurancePlan` and the DaVinci / CARIN profiles. See `docs/fhir-alignment.md` for the v1.1.0 crosswalk.
- Certification and compliance frameworks to encourage adoption and ensure quality.

## Contributing ideas

We welcome feedback and proposals from carriers, technology vendors, regulators, and the public.
Please submit issues or pull requests in this repository to discuss enhancements or new modules.
