# Changelog

All notable changes to the **Benefit Plan Standard Schema** will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] – DRAFT (2026-11-27), draft 1: amounts that cover both networks together

The 1.3.0 schema is a draft under the release rule in `docs/governance.md` (Releases): each published draft is a git tag, and this one is `v1.3.0-draft.1`; the final needs at least 1 independent adopter and the reference implementation to implement and validate a draft, both recorded in `ADOPTERS.md` (below, "Changed: the release rule"). It is a minor release: every addition is optional, nothing in 1.2.0 changes meaning, and every document valid against 1.2.0 is valid against 1.3.0 (checked on every example, the pharmacy module examples, a formulary list, and the 7,195 Medicare documents of contract year 2027 built before this change). It folds in the unreleased 1.2.1, which is not tagged: its importer changes and `vocabularies/categories.json` 1.3.0 ship in 1.3.0 (below, "Folded in").

**Why.** The Standard could not say that an amount covers the in-network and out-of-network tiers together. In the CMS Plan Benefit Package files for contract year 2027, 531 Medicare Advantage PPOs (528 local, 3 regional) file 1 deductible that applies in and out of network, which the 1.2.1 importer wrote as `individual_deductible` with `network_tier` null, a null the 1.2.0 schema does not define (it says the legacy slots default to `IN`); and 2,632 plans (2,411 local PPOs, 148 HMO-POS, 73 regional PPOs) file a maximum for both networks beside the in-network one, which had no slot and was only quoted (HealthSpring H7849-002: $4,450 in network, $6,700 in and out of network combined). The Marketplace public files give the same kind of amount in their `CombInnOon` columns: 3,498 medical plans of plan year 2026 and 2,558 of 2027.

### Changed: the release rule (`docs/governance.md`, Releases)

- A final release now requires validation by at least one independent adopter and by the reference implementation, HealthPlanAPI, which is maintained by the author of the Benefit Plan Standard and is not independent. Until now it required at least two independent adopters, and 1.2.0 was released under that rule.
- The rule changes while 1.3.0 is a draft, and 1.3.0 is the first release under it. One independent adopter, RxCare, has validated draft 1, on documents that carry no combined slot. The combined slots have been validated by the reference implementation only.

### Added: `schema/v1.3.0/`

- `benefit-plan.schema.json` (draft 1): v1.2.0's, with 4 optional slots in `accumulators`, `combined_individual_deductible` and `combined_family_deductible` (the `deductible_accumulator` shape) and `combined_individual_oop_max` and `combined_family_oop_max` (`oop_max_accumulator`): 1 amount that counts what a member pays in network and out of network together.
  - Their `network_tier` is absent or null: the slot counts all of the plan's tiers. This is the only place null has that meaning. On the per-network slots it has none, and the legacy slots still default to `IN` and the `oon_*` slots to `OUT`.
  - A plan may have a combined slot beside the per-network slots, each counting its own costs. A combined maximum counts what the in-network maximum counts, unless the plan says otherwise.
  - A deductible the plan states for both networks is written in `combined_individual_deductible` only, never also as `individual_deductible`.
  - `cost_shares[].deductible_ref` and `moop_ref` gain the recommended value `combined`, which names the combined slot. `medical` and `pharmacy` keep their meaning, and both fields were already strings, so a 1.2.0 validator accepts the value. An in-network step keeps the in-network maximum (`medical` or absent), which the combined maximum also counts; `combined` names a step that counts toward the combined maximum and no per-network one, such as an out-of-network step on a plan with no out-of-network maximum.
  - `accumulators` carries an example (`examples`): H7849-002 as the 2027 PBP files state it, $525 for both networks, $4,450 in network and $6,700 combined.
  - The root description opens with the draft 1 paragraph; the rest of it is v1.2.0's.
- `formulary.schema.json`: v1.2.0's, with its own `$id`.
- Tests: `scripts/schema.test.js` 5 (v1.3.0 is v1.2.0 plus the 4 slots, their example and descriptions; a combined slot takes `network_tier` absent or null only; the example; the refs; every 1.2.0 document stays valid).

### Changed: `scripts/from-pbp.js` (docs/specs/pbp-importer.md)

- Writes `schema_version` "1.3.0" and checks its output against `schema/v1.3.0`.
- **The deductible for both networks (rule 7.3).** A PPO deductible whose scope names in-network services, alone or with out-of-network ones, is `combined_individual_deductible`, never also `individual_deductible` (before, `individual_deductible` with `network_tier` null).
- **The combined maximum (gap 9.1).** `pbp_d_comb_max_enr_amt` is `combined_individual_oop_max`, beside the in-network maximum. The HMO-POS combined deductible with an amount (`pbp_d_comb_deduct_amt`) is `combined_individual_deductible`; one that is the Medicare-defined Part B deductible still writes no slot, and its tier note now says so.
- **Refs in place of the notes.** A step whose flag refers to a combined slot carries `deductible_ref` or `moop_ref` `combined`, in place of the tier note that said the amount had no slot. An in-network step keeps the in-network maximum and no ref.
- **The zero-dollar D-SNPs (section 5.11), kept on review.** A deductible for both networks on a zero-dollar plan is still written out of network only (`oon_individual_deductible`, `OUT`; 6 PPOs in 2027): in network the member pays none, so a combined slot would say the deductible applies where it does not. An HMO-POS combined deductible on such a plan is an error (0 plans).
- **Words.** The notes and excerpts that said the Standard had no slot say what is written; every quoted cell stays, in its sentence. The decision 1 excerpt (218 PPOs) says the reading is confirmed on UnitedHealthcare H2406-013-000 and Humana R0110-001-000, and what is still to confirm; the HMO-POS out-of-network deductible (decision 4) says it is confirmed on Aetna H1609-028-000, and the HMO-POS out-of-network maximum that it is still to be confirmed.
- **Over the CY 2027 files**, built at this entry's commit and compared document by document with the build of the customer-words change (04e6d90b): 7,195 documents built, 0 failing `schema/v1.3.0`, and the 7,195 documents of that earlier build pass `schema/v1.3.0` too. 532 documents have `combined_individual_deductible` and no `individual_deductible`: the 531 PPOs of rule 7.3 (528 local, 3 regional) and the HMO-POS H3305-038-000 ($250). 2,632 have `combined_individual_oop_max` (2,411 local PPOs, 148 HMO-POS, 73 regional PPOs; 1,941 open to individuals; 158 also have an out-of-network maximum). The 6 zero-dollar D-SNP PPOs keep their deductible out of network only, and no per-network slot has `network_tier` null. 36,697 steps on the 532 documents carry `deductible_ref` `combined`, and 74,547 steps on 2,474 documents (the 2,632 less the 158 with an out-of-network maximum) `moop_ref` `combined`, each on a step whose flag is written and `moop_ref` only out of network or at the point-of-service option. Every other difference is text: 83,854 notes and excerpts, each exactly the old text with the rewrites above (the decision 1 excerpt on 218 documents, the HMO-POS deductible on 32 and maximum on 63); the sentence a ref replaces goes from 17,996 tier notes on the deductible and 70,409 on the maximum, and the only cell quotes that go are the 70,409 of `pbp_d_comb_max_enr_amt` in those sentences. No other value, id, benefit or structure changes.
- The 7 golden documents and the 10 Part D formulary examples are rebuilt: `schema_version` in each, and on H2406-013, H1609-028 and H5533-019 the combined maximum ($10,750, $10,100, $9,000), its refs on 30, 17 and 32 out-of-network or point-of-service steps, and its excerpt. `scripts/from-pbp.test.js`: 88 tests (86 before; 2 new, and the rule 7.3, decision N1, zero-dollar and schema tests changed).

### Changed: `scripts/from-marketplace-puf.js` (docs/specs/marketplace-puf-importer.md)

- Writes `schema_version` "1.3.0". The Plan Attributes file's `CombInnOon` cells are the 4 combined slots (`DedCombInnOonIndividual`, `DedCombInnOonFamilyPerGroup`, `CombInnOonIndividualMOOP`, `CombInnOonFamilyPerGroupMOOP`, with the `FamilyPerPerson` cells for `embedded`), from the same family (`MEHB` or `TEHB`) as the plan's other slots and with `applies_to` set the same way, and no `network_tier`. The cells stay quoted in `source_references`.
- **Over the public files**, built at this entry's commit with every medical plan of each file (each cost-sharing variant a plan; stand-alone dental plans left out), all built and valid against `schema/v1.3.0`, 0 refused. Plan year 2026: 3,498 of 20,670 plans (1,866 of 4,202 standard components) gain a combined slot, 3,479 a combined deductible, 3,268 a combined maximum and 3,249 both (individual 3,352, small group 146; HMO 1,724, POS 600, PPO 898, EPO 276). Plan year 2027: 2,558 of 18,698 (1,438 of 3,817), 2,545, 2,384 and 2,371 (individual 2,510, small group 48; HMO 1,183, POS 556, PPO 624, EPO 195). The combined deductible equals the in-network one on 2,716 plans of 2026 and 1,946 of 2027, the combined maximum on 2,697 and 1,930; the documents write it as the file states it. Built again with the importer before this change, every document differs only in the combined slots, `schema_version` and the excerpt that names the version.
- The 5 golden files change in `schema_version` and the excerpt that names the version; BCBS Louisiana 97176LA0340010-01, the 1 with `CombInnOon` values, gains the 4 slots. 2 tests.

### Changed: `scripts/from-partd-formulary.js`

- Writes and checks schema 1.3.0, since its plan documents are the PBP importer's. The 5 lists in `examples/partd-formulary/` change in `schema_version` only, and the 5 plan documents as the PBP documents do.

### Changed: the FHIR converter, the crosswalks and the definitions

- `scripts/to-insuranceplan.js` reads 1.3.0 documents. A combined slot is a `plan.generalCost` entry like the others, with `type.text` "... in and out of network combined", the same `comment`, the slot in `bps-accumulator` and no `networkTier`: CARIN InsurancePlan's `generalCost` has no network element, so the combination is said in the text and the extension only. A step's `combined` ref goes in `bps-cost-share`, and `DeductibleApplies` stays (converter spec 6.4, 6.7 and 7).
- `fhir/carin-sbc-crosswalk.json`, `fhir/pbp-crosswalk.json` and `fhir/marketplace-puf-crosswalk.json` gain an `accumulators` statement: they place benefits, and where each importer's combined amounts go and how they map.
- `fhir/definitions/`: the `slot`, `deductibleRef` and `moopRef` descriptions name the combined slots.
- The 5 PBP Bundles are regenerated and re-pinned and the 5 Marketplace Bundles written again; the 10 others are byte-identical. The HL7 validator was not run (no Java on the machine that built them); it is to be run before the final. The site index label of the PBP Bundles says they validate against v1.3.0.

### Changed: `scripts/validate.js`

- Validates against v1.3.0 when no `--schema` is given (it was v1.2.0); `--schema schema/v1.2.0/benefit-plan.schema.json` keeps the 1.2.0 check. 1 test.
- The whole suite (`node --test`): 276 tests, 265 before.

### Migration from 1.2.0 (release notes)

- A 1.2.0 document needs no change: it is valid against 1.3.0. To say a document is a 1.3.0 document, set `schema_version` to "1.3.0".
- **Read the combined slots.** A document that has one may have no legacy slot for that amount. The 531 Medicare Advantage PPOs of contract year 2027 whose deductible applies in and out of network have `combined_individual_deductible` and no `individual_deductible`, so a reader of the legacy slots alone shows no deductible on them.
- A combined slot beside a per-network slot is a second amount, not a correction: H7849-002's in-network maximum is $4,450 and its combined maximum $6,700. A combined amount can equal the in-network one (on the Marketplace, 2,716 of the 3,479 combined deductibles of 2026), and the document writes it as the file states it.
- A combined slot has no `network_tier`; do not default it to `IN`.
- `deductible_ref` or `moop_ref` `combined` on a step: the flag refers to the combined slot. A reader that takes an unknown ref for `medical` would count an out-of-network step toward the in-network maximum.
- `node scripts/validate.js` checks against 1.3.0; a document with a combined slot fails `--schema schema/v1.2.0/benefit-plan.schema.json`.
- The three importers write 1.3.0 documents.

### Folded in: the unreleased 1.2.1 (no tag), the Medicare Advantage importer's zero-dollar D-SNPs, in-network deductible scopes and point-of-service maximum

These were written as a 1.2.1 patch to the tools and ship in 1.3.0 instead (decided by Diego Orofino on 2026-11-26). 10 plans of contract year 2027 from 5 organizations other than UnitedHealthcare (Humana, Wellcare, Kaiser Permanente, HealthSpring, Priority Health) were checked with `scripts/pbp-sob-check.js` against their own Summaries of Benefits on 2026-11-25: 750 checks, 648 match, 41 readings, 61 differences, 40 of them values the importer did not read. 36 of the 40 were the cost sharing of zero-dollar D-SNPs, 1 a deductible scope and 1 a maximum; the other 2 are gap G12 (optional supplemental packages), which stays.

#### `scripts/from-pbp.js` (docs/specs/pbp-importer.md)

- **Zero-dollar cost-sharing D-SNPs (section 5.11).** A plan whose Section A answers `pbp_a_dsnp_zerodollar` "1" ("Is this D-SNP plan a Medicare zero-dollar cost sharing plan (this does not apply to Part D Services)?") charges $0 in network for Medicare-covered services: each step of an in-network row of a Medicare-covered benefit becomes a $0 copay with its basis and day range, and the row's notes give the cost sharing the plan files. The in-network deductible is not written; a deductible that applies in and out of network is written out of network only. Out-of-network and point-of-service rows, the out-of-pocket maximums, the supplemental benefits and Part D stay as filed. Before, the document served the filed Medicare cost sharing as what these members pay. CY 2027: 739 plans, all open to individuals (HMO 492, HMO-POS 132, local PPO 114, regional PPO 1).
- **The in-network deductible scopes (section 7.3).** A PPO deductible whose scope (`pbp_d_ann_deduct_bens`) names in-network services also covers the out-of-network Medicare-covered services, which the scope has no position for, as decision 1 reads a blank scope. The `010`, `001` and `011` scopes, read as in network only before, are written `individual_deductible` with `network_tier` null (since 1.3.0 draft 1, `combined_individual_deductible`, above), and every scope that names in-network services now flags the out-of-network Medicare-covered steps from `pbp_c_oon_mc_bendesc_cats`. Confirmed on HealthSpring H7849-002 and Network Health H5215-008 and H5215-011. CY 2027: 537 plans; the 489 with a `010` or `011` scope (479 open to individuals, 10 employer-only) had their deductible on `IN`, now null (483) or, on the 6 zero-dollar D-SNPs among them, out of network.
- **The point-of-service maximum plan benefit coverage (section 5.12).** `pbp_c_pos_maxplan_*`, not read before, is 1 benefit entry, `PBP_C_POS_MAXPLAN`, after the Reductions in Cost Sharing entries and before Part D: a `dollars` limit, and the network and the categories it covers as `conditions`; each listed benefit's `POS` row names it. CY 2027: 164 HMO-POS plans, all every year.
- No golden plan meets any of the 3 rules, so `examples/*.pbp.json` and the FHIR Bundles are unchanged. Over the CY 2027 files, 7,195 documents built, 0 failing the schema; 1,404 differ from 1.2.0, each only where 1 of the 3 rules says. 4 tests.
- **Words a customer reads (2026-11-26).** The notes, excerpts and tier descriptions a document carries no longer name a repository path (`docs/specs/...`, `fhir/pbp-crosswalk.json`), a spec section, a decision, question or warning label, a "schema gap" or "the workgroup MVP", and the importer no longer names itself. A gap in the Standard is said as a gap: "the Benefit Plan Standard has no field for a maximum that covers both networks together; the plan files it as pbp_d_comb_max_enr_amt ...". Every quoted cell stays as it was, in the sentence that quotes it. On the 6 zero-dollar D-SNP PPOs whose deductible applies in both networks (H7355-003-000 and -009, H7397-003-000 and -009, H7766-025-000 and -026), the deductible's excerpt now says what the document writes: `oon_individual_deductible` with `network_tier` `OUT` only. Over the CY 2027 files: 7,195 documents built, 0 failing the schema; each differs from the build before only in text (489,773 notes, excerpts and tier descriptions; 0 values, slots, ids or structure; 0 quoted cells changed, dropped or moved); 0 documents with "docs/specs/", "spec section", "schema gap", "workgroup" or "importer". The 7 golden documents, the 5 PBP Bundles (re-pinned) and the 5 Part D formulary plan examples change in their text only. `scripts/from-partd-formulary.js` still writes such references in 8 lines and is changed separately.

#### `vocabularies/categories.json` 1.3.0

- `POINT_OF_SERVICE_MAXIMUM`, the category of the point-of-service maximum entry (39 codes).

## [1.2.0] – 2026-11-13: release

The Benefit Plan Standard 1.2.0 is final. It was published as 9 drafts, tagged `v1.2.0-draft.1` through `v1.2.0-draft.9`, and the release is tagged `v1.2.0`. The release schemas are draft 9's with 2 descriptions changed: the root description of `schema/v1.2.0/benefit-plan.schema.json` no longer says DRAFT, and the description of `schema/v1.2.0/formulary.schema.json` opens with "(new in v1.2.0)" where it said "(v1.2.0 draft 9)". Under the release rule in `docs/governance.md` (Releases), a draft becomes final after 2 independent adopters implement and validate it; the 2 on record are in `ADOPTERS.md`, unchanged by the release. The entries below this one record each draft as it was published.

### What 1.2.0 adds to 1.1.0

Every addition is optional. Compared with 1.1.0, no property is removed, none becomes required and no type is narrowed, and the 7 examples that validate against 1.1.0 validate against 1.2.0 unchanged.

- Network tiers and limits, from the reconciliation with the CARIN Digital Insurance Card changes of June 2026 (`docs/carin-dic-reconciliation.md`): `network_tiers[].tier_class`, `parent_tier_id` and `provider_set`, and `limits[].raw_text`.
- Medicare Advantage fields (gaps G1 to G11 and G14 of `docs/medicare-advantage-notes.md`): `plan_identifiers`, `service_area`, `premium`, `part_b_premium_reduction`, the `pharmacy` accumulators, cost-share unit ranges, caps and ranges, `deductible_ref`, `coverage_basis`, `alternative_group`, limit `scope`, `shared_limit_id` and `carryover`, and per-benefit `source_references`.
- For the medical MVP specification of the CMS Health Tech Ecosystem Real-Time Benefits workgroup: `contacts` and `network_tiers[].provider_directory_url`.
- The pharmacy module in core (draft 6, copying the module v0.2.1, then v0.2.2 at draft 7 and v0.2.3 at draft 9): the rest of the `pharmacy` object and the benefit extension fields, and `cost_shares[].moop_ref`.
- Draft 7: `pharmacy.deductible.family_amount`, `cost_shares[].min_amount` and `min_basis`, `network_cost_shares[].covered_under` and `not_covered_reason`, and `source_references[].document`.
- Draft 8: `limits[].unlimited`, with `limits[].value` null on such an entry and only there.
- Draft 9: `pharmacy.formulary_reference.formulary_version` and `formulary_items_url`, `formulary_items[].coverage_basis`, `negotiation_selected_drug`, `capped_benefit` and `source_references`, `premium.drug_amount`, `formulary_items[].drug_name` and `quantity_limit_detail.units` optional, and `schema/v1.2.0/formulary.schema.json`, a drug list written once for the plans that share it.
- Vocabularies: `canonical-benefits.json` 1.4.0 (124 keys), `markets.json` 1.2.0 (`medicare_part_d`), `categories.json` 1.2.0 (38 codes, with `REDUCTIONS_IN_COST_SHARING`).
- Tools in this repository: the Marketplace, Medicare Advantage and Part D formulary importers, the converter to the CARIN SBC `InsurancePlan` profile, and `scripts/validate.js`, which now validates against 1.2.0 when no `--schema` is given (it was 1.1.0).

### Migration from 1.1.0

- A 1.1.0 document needs no change. To say it is a 1.2.0 document, set `schema_version` to "1.2.0".
- `node scripts/validate.js plan.json` validates against 1.2.0; `--schema schema/v1.1.0/benefit-plan.schema.json` keeps the 1.1.0 check.
- A document written against a 1.2.0 draft validates against 1.2.0 as it is: the release schema is draft 9's.
- What a reader written for 1.1.0 can misread in a 1.2.0 document:
  - `limits[].value` is null when `unlimited` is true: the source states no limit of that type.
  - `premium.amount` is not the whole premium when `premium.drug_amount` is present: the monthly premium is their sum (a Medicare Advantage plan with drug coverage).
  - `pharmacy.formulary_items[].drug_name` and `quantity_limit_detail.units` can be absent.
  - An accumulator's `network_tier` is the `tier_id` of a tier in `network_tiers`, such as `IN`, `OUT` or `POS`; the importers write tier ids.
  - A benefit can have no `canonical_key` and no `network_cost_shares` rows, such as a Medicare Advantage Reductions in Cost Sharing entry (`category` `REDUCTIONS_IN_COST_SHARING`), whose amount is a `dollars` limit.

### Not in this release

Items 1 and 2 of the v1.2.0 list in `docs/roadmap.md`: the validator does not flag a plan-identity value that has no source reference, and the rule that `market` comes from a dataset with provenance is not written into a tool.

## [1.2.0] – DRAFT (2026-11-11), draft 9: room for the CMS Part D formulary files

The 1.2.0 schema stays a draft under the release rule in `docs/governance.md` (Releases); each published draft is a git tag, and this one is `v1.2.0-draft.9`. Every addition is optional, and the 2 properties that stop being required leave every draft 8 document valid, so every document valid against draft 8 is valid against draft 9 unchanged. The motivation is the CMS monthly public use file "Prescription Drug Plan Formulary and Pharmacy Network Information", read for the Part D formulary importer ([`docs/specs/partd-formulary/stop-0.md`](specs/partd-formulary/stop-0.md)): release `2027_20261008`, contract year 2027, lists 286 formularies shared by 5,492 plans, up to 660 plans on 1 list, and 963,666 drug rows. Read against draft 8, 8 of its facts had no place (gaps F1 to F8 of stop 0): a formulary item required a drug name and a quantity limit required a unit, and the file gives neither; an item could not cite the row it was read from; the formulary version, the negotiation flag, the excluded-drug case and the capped-benefit flag had no field; and a list shared by many plans had no document of its own. Decisions D1 to D9 of stop 0 were decided on November 11, 2026.

### Added

- `schema/v1.2.0/benefit-plan.schema.json` (draft), 6 optional properties (a seventh, `premium.drug_amount`, below):
  - `pharmacy.formulary_reference.formulary_version` (string or null): the version of the formulary the items were read from, the file's `FORMULARY_VERSION` (versions 4 to 16 in 2027). The list under 1 id can change from 1 monthly file to the next.
  - `pharmacy.formulary_reference.formulary_items_url` (string or null, format `uri-reference`): where the plan's drug list is published as a formulary list document. The plan's list is then that list's items together with the document's own `formulary_items`, and an item in the document replaces a list item with the same `rxcui` and `coverage_basis`. `formulary_url` keeps format `uri`.
  - `pharmacy.formulary_items[].coverage_basis` (string or null), with the recommended values of `benefits[].coverage_basis`: `medicare_covered` for a Part D drug (a Basic Drugs Formulary row), `supplemental_mandatory` for a drug Part D excludes that the plan covers as a supplemental benefit (an Excluded Drugs Formulary row, 14,074 rows on 2,081 plans in 2027). 43 plan rows in 2027 put 1 drug on both lists, so a plan can carry 2 items with 1 `rxcui`, told apart by this field.
  - `pharmacy.formulary_items[].negotiation_selected_drug` (boolean or null): the drug is one of the Part D drugs selected for negotiation under the Medicare Drug Price Negotiation Program (`SELECTED_DRUG_YN`, 25,754 rows).
  - `pharmacy.formulary_items[].capped_benefit` (boolean or null): the Excluded Drugs file's capped benefit flag (`CAPPED_BENEFIT_YN`, 2,448 rows), which gives no amount.
  - `pharmacy.formulary_items[].source_references` (the core `source_reference`): the row an item was read from. Measured on 1 list of 3,494 drugs: 1.29 MB pretty-printed with 1 row excerpt per item, 0.72 MB without.
- `schema/v1.2.0/formulary.schema.json`: a new schema beside core for a drug list written once for the plans that share it, with `formulary_reference`, `plan_year`, `formulary_items` and `source_references` in the core shapes, by `$ref` to `benefit-plan.schema.json`. `formulary_reference`, `formulary_items` and `schema_version` are required, and nothing else is allowed. The list carries no tiers: its `formulary_tier_id` values name tiers in each plan document that points at it. Written once per list, the 2027 file is 286 lists of 0.7 to 1.3 MB; written into every plan, 4 to 7 GB.
- `modules/pharmacy/v0.2.3/`: the pharmacy module with the same changes, in a new folder as v0.2.2 was, and a copy of the core `source_reference` in its `$defs`, which `formulary_item.source_references` refers to. Every v0.2.2 document validates against v0.2.3, and core now copies v0.2.3. Its 2 examples are the v0.2.2 examples with the version in their text changed.
- `scripts/validate.js`: given a schema that is not `benefit-plan.schema.json`, it loads the `benefit-plan.schema.json` beside it first, so `--schema schema/v1.2.0/formulary.schema.json` validates a list.
- [`docs/specs/partd-formulary-importer.md`](specs/partd-formulary-importer.md): the importer's specification and mapping, column by column, with decisions D1 to D9 written in. `scripts/from-partd-formulary.js` is not written yet.
- Tests: `scripts/schema.test.js` 5 (v0.2.3 validates as v0.2.2 plus the draft 9 changes; an item with no drug name and a quantity limit with no unit; the 4 item properties; the 2 reference properties; the formulary list schema), `scripts/validate.test.js` 1 (a list passes and fails by the core item shape), with `test/fixtures/validate-formulary/`. `node --test scripts/*.test.js`: 240 tests, was 234.

### Changed

- `pharmacy.formulary_items[].drug_name` and `quantity_limit_detail.units` are no longer required, in core and in the module v0.2.3: the CMS Part D formulary files identify a drug by RXCUI and NDC and name none, and give a quantity limit as an amount and a number of days with no unit. Absent means the source does not state it. `quantity_limit_detail` is also the shape of the benefit extension's `quantity_limit` and of an indication's `restrictions_override.quantity_limit`, so `units` is optional there too.
- `schema/v1.2.0/benefit-plan.schema.json` (draft): the root description names draft 9, and the draft 7 sentence now says core then copied v0.2.2; the descriptions that say what core copies name the pharmacy module v0.2.3; the description of `$defs/source_reference` names its 2 new users.
- `scripts/schema.test.js`: the draft 6 checks read the module v0.2.3 and the examples of v0.2.1 to v0.2.3, and the draft 7 checks read v0.2.2.
- `docs/specs/partd-formulary/stop-0.md`: the decisions and the field names.
- Docs: `README.md`, `modules/README.md`, `docs/roadmap.md` (v1.2.0 list, item 4).

### Added after the schema commit: the Part D formulary importer

- `scripts/from-partd-formulary.js`: reads Plan Information, Basic Drugs Formulary, Excluded Drugs Formulary, Beneficiary Cost and Indication Based Coverage, and writes a formulary list per `FORMULARY_ID` and a plan document per plan, which starts from `scripts/from-pbp.js`'s document for the plan (spec: `docs/specs/partd-formulary-importer.md`). `--plan` writes 1 plan with its list inline, `--formulary` 1 list, `--all` every list once and every plan pointing at its list, with a count report and a comparison of the file's cost cells with the PBP documents. On release `2027_20261008`: 286 lists and 5,478 plans, all valid, 0 errors, and 17 plans refused (3 suppressed, 14 of plan types the PBP importer does not cover); 642,243 of 642,271 compared cells and facts agree with the PBP documents, and the file's `PREMIUM` turns out not to be the PBP premium (spec section 15).
- `examples/partd-formulary/`: 5 lists and 5 plans (S5921-383, S4802-146, H2406-013, H1036-068, H5533-019), whose tiers, benefits and other fields are those of the plans' PBP examples. 2 are checked against the carrier's published drug list, 10 drugs each: `docs/specs/partd-formulary/drug-list-checks.md`, 19 of 20 agree.
- `scripts/from-pbp.js`: `loadPlans()`, which reads the rows of many plans with each PBP file streamed once, for `--all`; `loadPlan()` and it share 1 function that assembles a plan's rows, and a test in `scripts/from-pbp.test.js` checks that both give the same rows and documents for the 7 golden plans.
- Decided after stop 2 (`docs/specs/partd-formulary/stop-2.md` section 6): a stand-alone drug plan's document gains `premium` from the file's `PREMIUM` (`per_month`), which no PBP file holds; and `scripts/from-pbp.js` writes the file's amount after the out-of-pocket threshold on a tier of excluded drugs only (52 tiers in 2027, 2 of them $10), keeping the $0 of question Q6 on every other tier.
- `schema/v1.2.0/benefit-plan.schema.json` (draft 9, decided after stop 2): `premium.drug_amount` (number or null), the Part D (drug) part of a Medicare Advantage plan's premium, when the source gives it apart; `amount` is then the premium without it, and the monthly plan premium is their sum. The PBP files give a Medicare Advantage premium without its Part D part (`pbp_d_mplusc_premium`, "Plan Premium Amount (A/B)"), and before this a reader could take it for the whole premium: H5533-019 read $5, where its Summary of Benefits prints $33. Checked on 3 plans whose 2 parts are both above $0, each adding up to its Summary of Benefits ($13 + $13 = $26, $13 + $105 = $118, $5 + $28 = $33). The Medicare Advantage importer says in `premium.notes`, on a plan with drug coverage, that its amount leaves the Part D part out, so the 5 Medicare Advantage golden documents and their 5 Bundles change (each Bundle's premium entry gains a `comment`; re-pinned; the HL7 validator's thirteenth run, on all 20 Bundles: 0 errors and the twelfth run's counts); the formulary importer writes `drug_amount` from the file's `PREMIUM`. `scripts/schema.test.js` 1 test.
- `scripts/from-pbp.js`: the Part D parameters of contract year 2026 ($615 deductible, $2,100 threshold), from the 2026 column of the same Rate Announcement tables, for the 2026 PBP files.
- `test/fixtures/partd-formulary/2027_20261008/` (17,649 rows, byte for byte) and a `.gitattributes` line for it; `scripts/from-partd-formulary.test.js`, 17 tests. `node --test scripts/*.test.js`: 260 tests, was 240.
- `docs/specs/pbp-sob-checks/`: 8 check files (H1045-026, H1045-001, H5420-001, H1045-059, S5921-356, S5921-403, S5921-367 and S5921-413), and the H2406-013 and S5921-383 files run again, for 10 UnitedHealthcare and AARP plans against their 2027 Summaries of Benefits, premium included: 453 checks, 423 match, 29 readings, 1 difference. The difference was a value the Medicare Advantage importer did not read: H1045-059's $450 credit every 3 months, filed as Reductions in Cost Sharing in `pbp_Section_D.txt` (`pbp_d_rics_*`, 95 plans in 2027), which the importer reads since the same day (next item): 424 match, 0 differences. Rollup: [`docs/specs/partd-formulary/stop-2a.md`](specs/partd-formulary/stop-2a.md).
- `scripts/from-pbp.js`: the Reductions in Cost Sharing groups of Section D, 1 benefit entry per group, `PBP_D_RICS_<n>`, after the medical benefits: the amount as a `dollars` limit with its period, the categories it applies to, its delivery mode and whether it can be applied to a deductible as `conditions`, and every cell quoted ([`docs/specs/pbp-importer.md`](specs/pbp-importer.md) section 5.10). A group that shares its amount with a combined supplemental benefit group takes that group's `shared_limit_id` (78 of the 110 groups in 2027, each stating its group's name, amount and period). `vocabularies/categories.json`: the category `REDUCTIONS_IN_COST_SHARING`. No golden plan files a reduction, so no golden document or Bundle changes. H1045-059's check points at the entry, and its pointers into the Part D benefits move up by 1. `scripts/from-pbp.test.js` 1 test. `node --test scripts/*.test.js`: 261 tests.

### Not changed

`schema/v1.1.0/`, the pharmacy modules v0.2.0 to v0.2.2, the vocabularies apart from 1 category code (above), the crosswalks in `fhir/`, the converter, `ADOPTERS.md`, `docs/governance.md`, and, apart from the 5 Medicare Advantage golden documents and their 5 Bundles (the premium note, above), the 22 documents in `examples/` and the 20 Bundles in `examples/fhir/` and `examples/fhir-puf/`. None of them carries a new property; all 22 documents and the module examples of v0.2.1 to v0.2.3 validate against draft 9.

## [1.2.0] – DRAFT (2026-11-04), draft 8: a limit that the source states as no limit

The 1.2.0 schema stays a draft under the release rule in `docs/governance.md` (Releases); each published draft is a git tag, and this one is `v1.2.0-draft.8`. The addition is optional, and `limits[].value` takes null only on an entry that uses it, so every document valid against draft 7 is valid against draft 8 unchanged. The motivation is a count over the 6,872 contract year 2027 Medicare Advantage plans the PBP importer writes: when a plan files "no maximum" or "unlimited" for an extra benefit, the importer wrote nothing in `benefits[].limits`, so an app could not tell "no limit" from "not read", and the limits row of the medical MVP extras read 37 of 2,681 covering plans for meals, 1,367 of 4,795 for fitness and 1,551 of 1,816 for rides. The causes in the 2027 files: `pbp_b13c_maxplan_yn` "2" (meals), `pbp_b14c_maxplan_yn` "2" or a 14c maximum list that does not name fitness (fitness) and `pbp_b10b_bendesc_lim_pal` or `_lim_al` "1" (unlimited trips). The schema could not carry the answer: a limits entry required `type` and a numeric `value`, with no other property allowed.

### Added

- `schema/v1.2.0/benefit-plan.schema.json` (draft), 1 optional property: `benefits[].limits[].unlimited` (boolean or null). true says the source states that the benefit has no limit of the entry's `type`; `value` is then null, and `period`, `scope`, `shared_limit_id` and `carryover` do not apply. An `if`/`then`/`else` on the limits item ties the 2: `unlimited` true takes `value` null, and any other entry takes a number, as before. `type` and `value` stay required. Absent, null or false means a limit with a value, the reading before draft 8. Why this design, the smallest that holds the answer: a null `value` alone would read as "not stated", which is what null means elsewhere in the schema and is the ambiguity being fixed; taking `value` out of `required` would change the shape of every entry and still leave a draft 7 reader of `value` with nothing; a string such as "unlimited" in `value` would put 2 types in a numeric field; and a benefit-level flag would need 1 per kind of limit. With the flag on the entry, `type` still says which kind of limit the source rules out (a plan can have no dollar maximum and a visit count), and `raw_text` quotes the source as other limits do.
- `scripts/from-pbp.js`: a no-limit entry, `{type, value: null, unlimited: true, raw_text}`, for every unlimited or no-maximum answer on a covered benefit, across every crosswalk row that reads a `lim` column ("Is this benefit unlimited ...?", 1 Yes) or a `maxplan_yn` column ("Is there a maximum plan benefit coverage amount?", 2 No), and the additional inpatient and SNF days (`pbp_b1a_bendesc_lim_ad`, `pbp_b2_benedesc_lim_ad` 1). For fitness it also writes one when `pbp_b14c_maxplan_yn` is "1" and `pbp_b14c_maxplan_ehc` ("Which Other Defined Supplemental Benefits have a Maximum Plan Benefit Coverage amount") does not name 14c4, quoting both cells: the dictionary gives each listed subcategory its own amount columns, and on all 972 rows of the 2027 file that answer Yes the listed subcategories have their amounts and the unlisted ones none (`docs/specs/pbp-importer.md` 5.6). Fitness is the only 14c subcategory on the medical MVP extras list. `raw_text` quotes the cell as the other limits do, with "(unlimited)" or "(no maximum)", and for 10b the location type and the trip type with its label, for example "Plan Approved Health-related Location: pbp_b10b_bendesc_lim_pal "1" (unlimited); pbp_b10b_bendesc_tt_pal "1" (One-way)." A plan that files nothing writes nothing, as before, and an answer other than 1, 2 or blank is an error that quotes the cell. 2 cases write no entry, because a combined supplemental benefit group that lists the category answers for it (`docs/specs/pbp-importer.md` 5.9): a group maximum caps a category whose own columns state no maximum, and a group's shared visit or trip count limits a category whose own count is unlimited. Over the 6,872 plans: 37,199 entries on 36,208 benefit rows, and 3,782 answers kept out by a group (1,456 of them OTC items, whose allowance is the group's). 0 errors and 0 schema failures.
- `scripts/rtb-completeness.js`: `limitsAnswered()`, the rule of an extra benefit's limits row, stated in the header: a limit with a value or a no-limit entry answers it. The row is SHOULD and the script counts SHALL items only, so its output on the 10 examples is unchanged.
- Tests: `scripts/from-pbp.test.js` 6 (`draft 8, meals`, `draft 8, fitness`, `draft 8, transportation`, inpatient days, the combined groups, and the shape of the 38 entries in the golden files), `scripts/schema.test.js` 2, `scripts/to-insuranceplan.test.js` 1. `node --test scripts/*.test.js`: 234 tests, was 225.

### Changed

- The 5 Medicare Advantage golden documents in `examples/` gain 38 no-limit entries, regenerated with `node scripts/from-pbp.js --write-golden`: H2406-013 6, H1036-068 11, H1609-028 4 (its fitness entry from the 14c maximum list), H5533-019 8, H5425-140 9, 1 of them on inpatient hospital in each. The 2 PDPs are byte-identical, and `--write-fixtures` re-cut `test/fixtures/pbp/` byte-identical, because no new column is read.
- The 5 PBP Bundles in `examples/fhir/` are regenerated and re-pinned: each inpatient hospital benefit gains 1 `BenefitLimitation` with `limitText` and `limitType` `days` and no `limitValue` or `limitPeriod`; the other benefits that gained an entry are listed by identity only. The converter code is unchanged, because it already leaves out a null value; `docs/specs/insuranceplan-converter.md` 6.6 now says so. The 10 SBC Bundles, the 5 Marketplace Bundles of `examples/fhir-puf/` and `fhir/definitions/` are byte-identical. The HL7 validator's twelfth run, on all 20: 0 errors, and the eleventh run's 183 warnings and 2,906 information messages, file by file.
- `docs/specs/pbp-sob-checks/`: 18 checks of 4 files compared a whole `limits` array. The 2 that check a printed "unlimited" inpatient stay now expect the entry, and the other 16 point at the printed limit beside an entry the line does not print, with a note. The counts are unchanged in all 6 files.
- `scripts/from-pbp.test.js`: 2 `combined groups` tests expect the new entries (H5425-140 transportation's "no maximum", and H1036-068 OTC items with no groups).
- `schema/v1.2.0/benefit-plan.schema.json` (draft): the root description names draft 8, and the descriptions of `limits` and `limits[].value` say what a no-limit entry is.
- The medical MVP specification goes to version 0.3.10 (below), because the data dictionary's rule text for the Medicare Advantage limits rows changes.
- Docs: `README.md`, `docs/roadmap.md` (v1.2.0 list, item 3), `docs/specs/pbp-importer.md` (status, sections 5.6, with the reading of the 14c maximum list, 5.9 and 13), `docs/specs/insuranceplan-converter.md` (sections 6.6, 7 and 12), `docs/carin-dic-reconciliation.md` (section 3.3 and an open item: `BenefitLimitation` has no element for no limit), `examples/README.md`, `examples/fhir/README.md`, `examples/fhir/VALIDATION.md` (twelfth run).

### Before and after, the limits row of the 10 extra benefits

Covering plans with at least 1 limits entry, over the 6,872 plans, before and after draft 8: meals 37 to 2,681 of 2,681; fitness 1,367 to 4,795 of 4,795; rides to medical appointments 1,551 to 1,816 of 1,816; fillings 4,432 to 4,670 of 4,671; routine eye exam 5,290 to 5,387 of 5,387; hearing aids 5,104 to 5,150 of 5,150; routine hearing exam 5,189 to 5,230 of 5,230; dental cleanings 5,233 to 5,263 of 5,263; over-the-counter allowance 3,908 to 3,938 of 3,938; eyeglasses 5,149 of 5,149, unchanged. Of the fitness plans, 2,774 come from a No to the maximum question and 654 from a maximum list that names other 14c benefits only; the rest carried a limit before. The 1 fillings plan left files no limit answer at all, so it still has no entry.

### Not changed

`schema/v1.1.0/`, the pharmacy modules, the vocabularies, the crosswalks in `fhir/`, `scripts/to-insuranceplan.js`, the Marketplace importer, `ADOPTERS.md`, `docs/governance.md`, and the 17 other documents in `examples/` and the 15 Bundles made from them.

## [1.2.0] – DRAFT (2026-11-01), draft 7: a family pharmacy deductible, a floor under a coinsurance, where a not-covered row points, and which document a citation is in

The 1.2.0 schema stays a draft under the release rule in `docs/governance.md` (Releases); each published draft is a git tag, and this one is `v1.2.0-draft.7`. Every addition is optional and no existing field changes type or meaning. 21 of the 22 documents in `examples/` are untouched and validate against draft 7; `examples/gatorcare_example.json` changes on purpose and validates too. 19 of the 20 Bundles in `examples/fhir/` and `examples/fhir-puf/` are byte-identical; the GatorCare Bundle changes with its document. The motivating document is the GatorCare Prime EPO 2026 pharmacy SBC, `examples/sources/gatorcare_pharmacy_sbc_2026.pdf`: it prints 3 things the draft had no field for, and carrying it beside the plan's medical SBC showed a fourth, that a citation could not say which of 2 PDFs it was in.

### Added

- `schema/v1.2.0/benefit-plan.schema.json` (draft), 6 optional properties:
  - `pharmacy.deductible.family_amount` (number or null, default null): the family pharmacy deductible, when the plan prints one beside the individual amount. The pharmacy SBC, page 1: "$125 Individual/$500 Family Pharmacy Calendar Year Deductible". Absent or null means the document states no family amount.
  - `cost_shares[].min_amount` (number or null) and `min_basis` (string or null): the dollar floor under a cost-share step, the mirror of `max_amount` and `max_basis`. The pharmacy SBC, page 2, Tier 1: "25% Coinsurance with $10 Min. to $20 Max." Absent or null means the document states no floor.
  - `network_cost_shares[].covered_under` (string or null, recommended values `medical`, `pharmacy`, `dental`, `vision`, `behavioral_health`): the other benefit the document points to when `covered` is false. It records where the document sends the member, not a statement that the other benefit pays: the pharmacy SBC says insulin pumps "are covered under the medical benefit" (page 4), IUD devices "refer to medical plan for coverage" and other vaccines "may be covered under the medical benefit" (page 5). Absent or null means the document names no other benefit.
  - `network_cost_shares[].not_covered_reason` (string or null, recommended values `excluded`, `not_filed`, `covered_under_other_benefit`, `not_stated`): why `covered` is false, when the source says. Proposed in `docs/specs/pbp-importer.md` section 9.1. Absent or null means no reason is recorded.
  - `source_references[].document` (string or null), at plan level and on a benefit: which source document a citation is in, when the plan was read from more than 1. GatorCare has 2 PDFs, each with its own page 4. Absent or null means the plan's 1 source document.
- `modules/pharmacy/v0.2.2/`: the pharmacy module with `deductible.family_amount`, in a new folder as v0.2.1 was, because `modules/pharmacy/v0.2.1/README.md` says that file stays as it is and v0.2.1 is served at its versioned address. Every v0.2.1 document validates against v0.2.2. Core now copies v0.2.2. 2 descriptions change in the module and the core copy, with no effect on validation: the display-name example on `formulary_tier.name` loses its em dash, and `source_plan_identifiers` no longer says a future release may graduate them to core. The other 5 properties are core only, because the module has no cost shares or citations of its own.
- `scripts/to-insuranceplan.js` and `scripts/build-fhir-definitions.js`: `bps-cost-share` gains `moopRef`, `minAmount`, `minBasis`, `coveredUnder` and `notCoveredReason`; `bps-benefit` gains `formularyTierId` and `daySupply`; `bps-source-reference` gains `document`. A family pharmacy deductible is a second `generalCost` entry, "Pharmacy deductible, family". `coveredUnder` and `notCoveredReason` sit on the `Not covered` entry and are not a text qualifier, because `qualifiers` is bound to the Cost Tier value set. The `moop_ref` follow-up in `docs/specs/insuranceplan-converter.md` section 7 is closed. `fhir/definitions/` is regenerated, at version 0.1.0.
- `fhir/carin-sbc-crosswalk.json`: 3 keys, 41 in all. `preferred_specialty_drugs` and `nonpreferred_specialty_drugs` under `specialty-drugs`, and `prenatal_office_visits` under `pregnancy`. No other document carries them on a placed benefit, so no other Bundle moves.
- `test/fixtures/validate/draft-7-fields.json`, a made-up plan with every new property. `scripts/schema.test.js`, 7 tests (14 in all): v0.2.2 validates as v0.2.1 plus `family_amount`, each new property's shape, `min_amount` and `min_basis` mirror the cap, none is required, and the GatorCare example carries them with a named PDF on every citation. `scripts/validate.test.js`, 1 test (5 in all). `scripts/to-insuranceplan.test.js`, 5 tests (75 in all). `node --test scripts/*.test.js`: 225 tests, was 212.

### Changed

- `examples/gatorcare_example.json` moves from schema 1.1.0 to 1.2.0 and gains its pharmacy side: the `pharmacy` object (the $125 and $500 deductible on tiers T2 to T5, tiers T0 to T5, no separate out-of-pocket maximum, because the pharmacy SBC combines it with the medical one); 1 benefit per tier at a 34-day retail supply; 4 at a 90-day supply, as printed (the SBC prints no 90-day row for T3 or T5); and 5 rows that hand a service to another benefit or to none. The basis of each floor and cap is `per_34_day_supply` or `per_90_day_supply`, because page 2 prints "Maximum Dollar Amount per Prescription: No Maximum". The specialty prior authorization on page 9 names no tier, so it is 1 plan-level citation and is not on T3 or T5.
- In the same file: the 4 medical SBC drug rows move to `benefit_type` `medical` with `covered_under` `pharmacy`. 3 rows the medical SBC prints and the example never carried are added: emergency medical transportation (page 3), pregnancy office visits (page 4) and durable medical equipment (page 5). `market` comes out: it was `self_funded`, and neither SBC states the market. The field is left out rather than null, because its type is string. The 4 accumulators' `network_tier` becomes `IN`, as in every 1.2.0 document. The 22 existing citations are rewritten verbatim and each names its PDF; 6 of them carried sentences the PDFs do not print, and those remarks moved to row `notes` or were dropped. It has 47 benefits (was 29), 33 plan-level citations (was 22) and 15 benefit-level citations (was 0).
- `examples/fhir/gatorcare-prime-epo.json` is regenerated and re-pinned: 36 benefits placed (was 25), 11 listed (was 4). The HL7 validator's tenth run and its eleventh, after `market` came out, on all 20 Bundles: 0 errors; GatorCare keeps its 1 warning.
- `schema/v1.2.0/benefit-plan.schema.json` (draft): the root description names draft 7, and the descriptions that say what core copies name the pharmacy module v0.2.2.
- The medical MVP specification goes to version 0.3.9 (below), because `docs/specs/rtb-medical-mvp/carin-crosswalk.md` prints the crosswalk's key count.
- Docs: `README.md`, `modules/README.md`, `examples/README.md`, `examples/sources/README.md`, `examples/fhir/README.md`, `examples/fhir/VALIDATION.md`, `docs/fhir-alignment.md`, `docs/roadmap.md` (a v1.2.0 list: the validator flags a plan-identity field with a value and no source reference, and `market` comes from a dataset with provenance), `docs/specs/insuranceplan-converter.md` (sections 3, 5.1, 6.4, 6.5, 6.6, 6.7, 7, 8.2, 8.3, 8.4, 9, 10.2, 12), `docs/specs/pbp-importer.md` (section 9.1: `not_covered_reason` is in the schema, and the importer does not write it yet), `test/fixtures/validate/README.md`.

### Not changed

`modules/pharmacy/v0.2.1/`, the vocabularies (`canonical-benefits.json` 1.4.0 and `markets.json`), the 2 importers, `ADOPTERS.md`, `docs/governance.md`, and the 21 other documents in `examples/` and their Bundles.

## Medicare Advantage importer: combined supplemental benefit groups, October 28, 2026

The Medicare Advantage importer reads the combined supplemental benefit groups of PBP Section D (`pbp_d_combo_*`), which the UPMC H5533-019 check of October 27 found unread. No schema, vocabulary, crosswalk or converter change.

### Added

- `scripts/from-pbp.js`: each group's shared maximum is written as a `dollars` limit with `shared_limit_id` `PBP_D_COMBO_<n>` on every benefit the group lists, and the group's cells are quoted in those benefits' `source_references`. Where a benefit's own maximum has the same amount and period, it is written once, with the group's id. The shared visit or trip count and the MA UF and SSBCI lists are quoted, not written. Over the 6,872 contract year 2027 Medicare Advantage plans the importer reads, 2,888 gain a group maximum, on 4,945 benefit rows (OTC items on 1,988 plans); every plan still imports, with 0 errors.
- `scripts/from-pbp.test.js`: 3 tests of the groups, on the golden plans and on altered rows. 212 tests.
- `docs/specs/pbp-sob-checks/H1036-068-000.json`: 2 checks of Humana's over-the-counter allowance, $90 a quarter (match) and its rollover within the plan year (a reading: no column of the group states a carryover). 48 checks: 46 match, 2 readings.

### Changed

- `examples/humana-humana-gold-plus-h1036-068.pbp.json`, `examples/upmc-for-life-upmc-for-life-ppo-rx-choice.pbp.json` and `examples/scan-health-plan-scan-costco-medicare-advantage.pbp.json`, regenerated by the importer: the over-the-counter allowances of H1036-068 ($90 a quarter) and H5533-019 ($20 a quarter), and H5425-140's $125 maximum with the id of the group it shares with groceries. Their Bundles in `examples/fhir/` are byte-identical (the benefits reached are listed by identity only) and pass the HL7 validator with 0 errors, the counts of October 24.
- `docs/specs/pbp-sob-checks/H5533-019-000.json`: the over-the-counter allowance is a match, and the sentence that it does not roll over is a check of its own, a reading. 77 checks: 67 match, 8 readings, 2 contradictions.
- `docs/specs/pbp-importer.md`: section 5.9 describes the groups; section 8 records them as read; section 13 gives the new counts.

Across the 9 plans, 559 values: 465 match, 84 are documented readings and 10 are contradictions between the CMS file and the carrier document. No value is left that an importer does not read.

## Summary of Benefits and SBC checks, October 27, 2026

Every Medicare Advantage example imported from the PBP files and every plan year 2026 Marketplace example now has an accuracy check against the carrier's own document. 4 expectations files are added, run by `scripts/pbp-sob-check.js`, unchanged; the carrier PDFs stay out of the repository (`data/` is git-ignored), and each file records the address, the retrieval date, the SHA-256 hash and the page count of the copy checked.

### Added

- `docs/specs/pbp-sob-checks/H5425-140-000.json`: SCAN Costco Medicare Advantage (HMO) against the San Francisco County column of its 2027 Summary of Benefits (`Y0057_SCAN_22453_2027_M`). 46 checks: 42 match, 3 readings, 1 contradiction, the member services phone (the file gives "(800)559-3500", the document prints 1-833-981-5355). The 11 services the file answers No to copayment and No to coinsurance print as $0, which confirms decision S1 of the Medicare Advantage importer.
- `docs/specs/pbp-sob-checks/H5533-019-000.json`: UPMC for Life PPO Rx Choice (PPO) against its 2027 Summary of Benefits (`H5533_273023_M`). 76 checks: 66 match, 7 readings, 3 differences: 2 contradictions (the inpatient amount for hospital cost-sharing tier 1, $175 a day in the file and $200 in the document, which names no tiers; the provider directory address) and 1 value the Medicare Advantage importer does not read, the $20 a quarter over-the-counter allowance, filed as a combined supplemental benefit group in Section D (`pbp_d_combo_*`), recorded in the Medicare Advantage importer spec section 8.
- `docs/specs/puf-sbc-checks/97176LA0340010-01.json`: Blue Cross and Blue Shield of Louisiana Blue Max Copay (PCP) 50/50 $3300 against its SBC. 69 checks: 63 match, 3 readings, 3 contradictions: the file covers hearing aids and chiropractic care, which the SBC lists as not covered, and the provider directory address.
- `docs/specs/puf-sbc-checks/40220TX0080024-01.json`: UHC Gold Standard against its SBC. 57 checks: 45 match, 12 readings, 0 contradictions.
- `docs/specs/puf-sbc-checks/19898FL0340001-01.json`: AvMed Entrust Gold 125 (2026) against its SBC, the file's 2 in-network tiers checked against the SBC's independent and hospital-affiliated facility amounts. 64 checks: 45 match, 17 readings, 2 contradictions: blood work ($10 in the file's laboratory row, $75 in the SBC's diagnostic test row) and the provider directory address.
- `scripts/from-pbp.test.js` and `scripts/from-marketplace-puf.test.js` pin the counts of the new files and of the UHC Bronze Essential file, and require a note on every reading and difference. 209 tests.

### Changed

- `docs/specs/puf-sbc-checks/68398FL0030058-01.json`: the retrieval note and date say the copy checked is the maintainer's browser download of October 27, 2026, whose SHA-256 is the one recorded, and that the host's robots.txt disallows the address's path for automated fetching. The checks and counts are unchanged.
- `docs/specs/pbp-importer.md`: decision S1 moves from the readings to confirm to the confirmed readings (SCAN H5425-140-000); section 8 records the combined supplemental benefit groups of Section D as not read; section 13 gives the 2 new expectations files.

Across the 9 plans, 556 values: 463 match, 82 are documented readings, 10 are contradictions between the CMS file and the carrier document (6 on links and contacts) and 1 is a value the Medicare Advantage importer does not read yet.

## Medical MVP technical specification, drafts of October 20 to November 4, 2026

From version 0.3.3, dated October 21, 2026, the 3 documents of `docs/specs/rtb-medical-mvp/` state the present only: what the 2 importers read, what the documents carry, the numbers and how to rerun them. The README no longer has a Changes section or the section "Gaps closed on October 20, 2026", and its Status and version section is 1 paragraph that points here. What the README said about its drafts, from version 0.1 to version 0.3.2, is kept below as the README gave it in version 0.3.2. `scripts/build-rtb-dictionary.js` and `scripts/build-rtb-crosswalk.js` print no gap id and no closed gap; an open gap prints in the row as a plain sentence, "The <program> importer does not read <columns> today", and the checks are unchanged. A Changes section returns to the README from the first circulated version on, starting at 0.3.3.

### In 0.3.10, November 4, 2026

Version 0.3.10, dated November 4, 2026, makes 1 change to version 0.3.9 of October 31, 2026:

- **A no-limit entry answers a limits row.** After the Benefit Plan Standard 1.2.0 draft 8, the data dictionary's rule text for the Medicare Advantage limits rows of the 10 extra benefits says that an unlimited count (1), a No to the maximum question (2), or for fitness a 14c maximum list that does not name 14c4, is a limits entry with `unlimited` true and `value` null, and that it answers the row as a limit with a value does, unless a combined supplemental benefit group that lists the category shares a count or states a maximum; a blank answer writes no entry and leaves the row unanswered. The README's Completeness section says that `scripts/rtb-completeness.js` states the same rule, and the Follow-ups gain 1 item: the Marketplace importer writes no such entry, because it does not carry `QuantLimitOnSvc`. The rows stay SHOULD, no SHALL changes, and no verdict.
- The preface of the 3 documents, which `scripts/build-rtb-dictionary.js` writes, and the README's Status and version give version 0.3.10, dated November 4, 2026.

### In 0.3.9, October 31, 2026

Version 0.3.9, dated October 31, 2026, makes 1 change to version 0.3.8 of October 29, 2026:

- **The crosswalk key count goes from 38 to 41**, after the Benefit Plan Standard 1.2.0 draft 7 added 3 keys to `fhir/carin-sbc-crosswalk.json` (`preferred_specialty_drugs`, `nonpreferred_specialty_drugs` and `prenatal_office_visits`). No requirement changes, and no verdict.
- The preface of the 3 documents, which `scripts/build-rtb-dictionary.js` writes, and the README's Status and version give version 0.3.9, dated October 31, 2026. No other change.

### In 0.3.8, October 29, 2026

Version 0.3.8, dated October 29, 2026, makes 1 change to version 0.3.7 of the same day:

- **The remaining display requirement is removed, at the workgroup's request, pending legal review.** Under What an app shows beside the data, the SHALL that an app shows the plan year and the as-of date on the same screen as the values is removed, with the paragraph on provenance on request and the sentence on the app's own wording. The section now says, in 2 sentences, that the files carry the plan year, the as-of date and the source references on every answer, as data (see Source, date and refresh), and that what an app shows and says beside the values is the app's own, pending the workgroup's guidance, which the workgroup may set for GA. The sentence of Source, date and refresh that points to the section and the opening of Conformance no longer describe a display requirement, and Source, date and refresh no longer says how an app gives the provenance: an answer carries the 4 items as data. The file contract is unchanged: Source, date and refresh keeps its SHALL on what every document and every answer carries.
- The preface of the 3 documents, which `scripts/build-rtb-dictionary.js` writes, and the README's Status and version give version 0.3.8, dated October 29, 2026. No other change, and the counts are unchanged.

### In 0.3.7, October 29, 2026

Version 0.3.7, dated October 29, 2026, makes 1 change to version 0.3.6 of October 27, 2026:

- **The consumer statement and its minimum wording are removed, at the workgroup's request, pending legal guidance.** Under What an app shows beside the data, the statement's parts on where the values come from, on calling the insurance company and on services not listed, its minimum wording, the example wording and the sentence on whom the statement protects are removed. The SHALL that an app shows the plan year and the as-of date on the same screen as the values stays, with where both come from, and the CMS file names and addresses stay provenance on request. 1 sentence is added: what an app says to its members about the source and limits of these values is the app's own wording, written with its counsel, and the workgroup may set guidance later. Source, date and refresh no longer mentions a statement.
- The preface of the 3 documents, which `scripts/build-rtb-dictionary.js` writes, and the README's Status and version give version 0.3.7, dated October 29, 2026. No other change: the SBC InsurancePlan Bundle stays SHALL, and the counts are unchanged.

### In 0.3.6, October 27, 2026

Version 0.3.6, dated October 27, 2026, adds these 2 changes to version 0.3.5 of October 24, 2026:

- **A. The SBC InsurancePlan Bundle is SHALL.** Both files of each plan, the Benefit Plan Standard document and the SBC InsurancePlan Bundle, are SHALL for every plan; until this version the Bundle was SHOULD until the SBC InsurancePlan profile publishes. The README says, under What comes back and under The files of each plan, that the Bundle is the one the Benefit Plan Standard converter writes from the document, that the profile it follows is at ballot (`hl7.fhir.us.insurance-card#2.0.0-ballot`), that a pledgee rewrites its Bundles by running the Benefit Plan Standard converter again when the profile changes, and that the document carries what the profile has no element or code for. Every sentence that said "where the pledgee publishes it" of the Bundle names the Bundle as one of the files of each plan. The index writer, `scripts/publish-fhir.js --pledgee`, stops and writes no index and no `service-areas.json` when a document has no Bundle beside it (stop condition 3), so the index entry's `bundle`, `benefits_placed` and `benefits_unmapped` are never null, and the README's field table says so; `scripts/publish-fhir.test.js` and `scripts/pbp-segment.test.js` give every document its Bundle and test the stop. The sentences that said nothing in the MVP SHALL list depends on the crosswalk or the Bundle, in the README and in the crosswalk's preface, which `scripts/build-rtb-crosswalk.js` writes, say what the crosswalk shows: where each value lands in the Bundle and where it does not, the different and not covered rows, and the change requests named on those rows (FHIR-59603, FHIR-59605 and FHIR-59606), which the generator lists from `carin-mapping.json`. The Status and version paragraph on the extra benefits states that their cost shares and limits are in the document, without ranking the 2 files. `shall-should.json` records no Bundle item, so it and the data dictionary are unchanged but for the date.
- **B. The source statement is SHALL on the displaying app, with a minimum wording.** Under What an app shows beside the data, an app that shows a value from these files SHALL tell the member, next to the plan year and the as-of date, at least in these words or in words to the same effect: "This information is not from your insurance company. Call your insurance company to confirm it." Part 3 of the statement is a direction to call the member's insurance company to confirm the values, the example wording opens with the 2 sentences, and 1 sentence says whom the statement protects: the member who acts on a value, and the payer's member services line. The sentence on the October 22, 2026 breakout is removed from the README. `shall-should.json` holds no app display requirement, so nothing is added there.
- From the cold read of October 27, 2026, the README also says: the Bundle is written with `--excluded-services` for a Marketplace document; a pledgee rewrites its Bundles when the Benefit Plan Standard converter is updated to follow a changed profile, with no new import, and runs the index writer again; whether a Medicare Advantage plan covers an extra benefit is in the document only, and a `bps-unmapped-benefit` entry lists an extra benefit whether or not the plan covers it; a stop of the index writer has exit code 1 and removes nothing an earlier run wrote; which files and folders the index writer reads in the root and in a release folder, and which stop condition another file or folder meets; the as-of date is the index entry's `data_date`, for Marketplace the Plan Attributes PUF download date; the statement goes with every answer, the worked example's included; for Medicare Advantage, `contacts.member_services_phone` is the number an app can give with the direction to call; Source, date and refresh points at the on-screen plan year and as-of date; and the example wording says "public government files" for "public plan documents".
- The preface of the 3 documents, which `scripts/build-rtb-dictionary.js` writes, and the README's Status and version give version 0.3.6, dated October 27, 2026. The counts are unchanged.

### In 0.3.5, October 24, 2026

Version 0.3.5 adds 2 proposals to the Conformance section of the README. Both come from the workgroup's breakout of October 22, 2026, where a payer in the workgroup asked that an app say beside MVP values that they are not the payer's, so that members do not call a payer about values the payer did not serve, and the breakout agreed it.

- A new subsection, What an app shows beside the data, proposes a SHALL on an app that displays values from a pledgee's MVP files: on the same screen as the values, a statement that the information does not come from the member's insurance company, the plan year and the as-of date of the release, a direction to check with the plan for the member's own coverage and cost, and that a service not listed may still be covered. The specification sets the 4 parts, not the sentence, and gives 1 example wording. The plan year and the as-of date are those the file contract already carries, under Source, date and refresh.
- A new subsection, Plan identity at GA, says that at GA the plan identifier of a member who has signed in with the payer comes from the payer's coverage record, and the payer supplies the plan's SBC InsurancePlan Bundle; the resolution paths under Identifying the plan are the case where no payer gives the app a coverage record, and the 2 are 1 design.
- The terms define payer, and the opening of Conformance names the 2 new subsections.
- The preface of the 3 documents, which `scripts/build-rtb-dictionary.js` writes, gives version 0.3.5, dated October 24, 2026. Nothing else in the data dictionary or the crosswalk changed, `shall-should.json` has no new item, and the counts are unchanged.

### Status and version, as of 0.3.2

Version 0.3.2, a draft for the workgroup, dated October 21, 2026. Versions 0.3.1, 0.3 and 0.2.1 were dated October 21, 2026, and version 0.2 October 20, 2026. Version 0.1 was written October 17, 2026, and updated October 18, 2026.

Version 0.2 adds these to version 0.1:

- The file contract section is now Retrieval and the file contract, with a new subsection, Source, date and refresh, where the GA draft's source-and-date and refresh checks land. It sets what every document and answer carries and says what each importer stamps today. It also proposes a refresh cadence.
- A new section, What a pledgee publishes, is the minimum contract.
- A new section, Worked example, walks a primary care question through 1 plan in each program.
- Conformance has a proposed number for each measure. Completeness is counted on the 10 examples by the new `scripts/rtb-completeness.js`. Accuracy has its method and results as the GA draft's accuracy check 1b, 198 values across 3 plans with 2 contradictions, both on links and none on a cost share, including the first Marketplace check. Plan match has its test set, and the rule for moving SHOULD items to SHALL at GA is proposed.
- The 8 known gaps were closed on October 20, 2026 (see Gaps closed on October 20, 2026). Both importers write Benefit Plan Standard schema 1.2.0, whose draft has 2 new optional fields, `contacts` and `network_tiers[].provider_directory_url`; the Marketplace importer reads the Network PUF as its third file; and the canonical benefit vocabulary has 1 more key.
- Follow-ups is now 1 section, with follow-ups for the 2 importers and the published files beside those for the Benefit Plan Standard converter spec.
- What comes back now says that a Marketplace row that is not covered quotes no cell.

### Gaps closed on October 20, 2026, as of 0.3.2

Version 0.1 listed 8 things the scope asks for that the 2 importers did not carry. All 8 were closed on October 20, 2026, by work on the 2 importers, 1 key in the canonical benefit vocabulary (version 1.3.0) and 2 optional fields in the Benefit Plan Standard schema 1.2.0 draft, `contacts` and `network_tiers[].provider_directory_url`; none is a change to the scope. No dictionary row carries a gap now.

- **G1.** Physical therapy and speech therapy priced together (category 7i) has the key `physical_and_speech_therapy`.
- **G2.** The Medicare Advantage importer reads preventive services (category 14a): a $0 copay in network on the plan's attestation, `pbp_b14a_mc_prevent_attest`, and the out-of-network and point-of-service cost from the Section C groups that list 14a.
- **G3.** The Medicare Advantage importer writes `premium` and `part_b_premium_reduction` from Section D; a blank premium (1,362 of the 6,872 plans) and a reduction answered No write nothing.
- **G4.** The Medicare Advantage importer writes `contacts.member_services_phone` on every plan, and `contacts.website` when Section A gives a URI with its scheme (457 plans); an address without one is quoted.
- **G5.** Both importers write `network_tiers[].provider_directory_url` on the in-network tier: the Medicare Advantage importer from Section A when the address is a URI with its scheme (1,585 plans), and the Marketplace importer from the Network PUF, now its third file (every one of the 20,670 medical plan variants of plan year 2026).
- **G6.** The Marketplace importer quotes each file's `ImportDate` in the first `source_references` excerpt, beside the download dates.
- **G7.** Marketplace documents are written in Benefit Plan Standard schema 1.2.0, with `plan_identifiers`.
- **G8.** The Marketplace importer quotes the descriptions of coverage outside the service area and outside the country when they are filled.

### Changes

The changes since version 0.2 are listed by version, 0.2.1 first. Version 0.3 settles the 4 items that version 0.2.1 left open, how a county picks a segment, how a pledgee names files and writes an index, how 2 releases of a plan's document sit side by side, and the Medicare Plan Finder link, and removes 1 difference between the 2 importers, the spelling of the network tiers in an accumulator's `network_tier`. Version 0.3.1 lets an app find the plan key from what a pledgee publishes, makes the Bundle SHOULD, and corrects the text after a second reading by an implementer new to the specification. Version 0.3.2 answers the questions of a third reading, by an app engineer, such as which release an app serves and how the segment tool and an app recognize a regional PPO, and asks the workgroup how an app finds a pledgee's files. A bullet that a later version reversed ends with the version that superseded it.

#### In 0.2.1

- A paragraph and list before Purpose define the terms the 3 documents use.
- The 16 SHALL services are named, with their canonical keys, for each program, in place of "the 12 core services".
- Preventive services at $0 in network is stated as the Medicare Advantage reading; for Marketplace the item is the tier 1 cost, here and in the dictionary row.
- The use case 2 network items are 1 bullet each.
- Identifying the plan and Plan match say that resolving an address or FIPS code to an SSA county code and a segment is the pledgee's or the app's step, for version 0.3. (superseded in 0.3)
- The Part B paragraph is 3 sentences and says that Part B is the GA draft's second part, here and in the crosswalk.
- How to get them gives the examples' download dates and how the Network PUF gets its own date.
- The site index is described as 5 Medicare Advantage Bundles from the PBP files and 2 Medicare Advantage and 8 commercial Bundles read from carrier PDFs, and "document" is kept for Benefit Plan Standard JSON.
- The Medicare Plan Finder link is a SHOULD rule with no "or", and its address pattern is a version 0.3 item. (superseded in 0.3)
- The version per release says that this version sets no file name or index field for the release. (superseded in 0.3)
- What a pledgee publishes says that the site's index is the pattern for entry fields, not file names, and lists the `label` field. (superseded in 0.3)
- The sixth thing a document carries states the Marketplace not-covered rows and that they count, and the completeness rule's 4 ways are a list.
- What a reader may assume names the pledgee's 2 published files. (superseded in 0.3.1)
- Plan-level items carry short names given in this specification.
- The plan key label is spelled KEY in all 3 documents.
- Reading the data dictionary tells the 4 states apart in 1 sentence.
- Accuracy reading kind 1 cites section 7.14 for question O1 and section 5.4 for the tier-row rule.
- Reading the data dictionary states the network tier spellings of the 2 importers as a known difference. (superseded in 0.3)
- Completeness says what `scripts/rtb-completeness.js` reads with no arguments and which strings it relies on.
- The dictionary notes on the 4 extra benefits whose covered test differs from the scope's say which test a pledgee follows for the MVP.
- The crosswalk summary table drops the "Not covered" total, so its 4 verdict rows add up to the rows that apply, here and in the crosswalk.
- The dictionary says that documents of both programs follow Benefit Plan Standard schema 1.2.0.
- The dictionary's Plan key row lists `cms_contract_id` and `cms_pbp_id` beside `cms_contract_plan_segment`, and the crosswalk's row names them.
- The `scripts/rtb-completeness.js` header cites the section Gaps closed on October 20, 2026.
- Parenthetical references to a section by name begin with "see".
- Every mention of the Benefit Plan Standard schema and the Benefit Plan Standard converter in the 3 documents gives the full name.

#### In 0.3

- Identifying the plan gives the 4 steps from the HETS 271 to the plan key. The new `scripts/pbp-segment.js` gives a Medicare Advantage plan's segment and plan key from an SSA county code, or from the county's name and state; the terms and the file table name it. (superseded in 0.3.1)
- Plan match runs `scripts/pbp-segment.js --all-pairs` over every county of the 266 contract and plan pairs with more than 1 segment, and each of the 12,640 pair and county checks picks exactly 1 segment.
- What a pledgee publishes names the 2 files of each plan by plan key, puts them in the folder of their CMS release, and describes the index that `scripts/publish-fhir.js --pledgee` writes, field by field. The site's own index keeps its slugs, because the site publishes the Benefit Plan Standard repository's examples. (superseded in 0.3.1)
- Source, date and refresh sets 1 folder per CMS release, named by the release, `PBP-Benefits-2027` for Medicare Advantage and `marketplace-puf-<plan year>-<download date>` for Marketplace, with the release and the download date in every index entry, newest release first. How to get them writes the 2 examples into that layout; the documents and Bundles it writes are unchanged.
- Source, date and refresh gives the Medicare Plan Finder address pattern, checked on 2 plans on October 21, 2026, for the SHOULD link. Benefit Plan Standard schema 1.2.0 has no field for it, so the pledgee builds the link from the plan key and the Medicare Advantage importer writes nothing.
- The Marketplace importer writes each accumulator's `network_tier` as `IN` or `OUT`, the tier ids, as the Medicare Advantage importer does, and the Benefit Plan Standard schema 1.2.0 draft describes `network_tier` as the `tier_id` of a tier in `network_tiers`. Reading the data dictionary says that both importers write the same tier ids. The 5 Marketplace examples and their Bundles were regenerated with that change only; the completeness and accuracy numbers are unchanged.
- A new section, Questions for the workgroup, asks 2 questions: the covered test for 4 extra benefits, and the release layout.

#### In 0.3.1

- The index writer, `scripts/publish-fhir.js --pledgee`, writes `service-areas.json` in every Medicare Advantage release folder, from `PlanArea.txt` and `PlanRegionArea.txt` of the folder's release, with `--data` for the folder of the PBP files; it writes nothing when those files are absent or are another release. The index entry gains `service_areas`. A new subsection of What a pledgee publishes, Service areas, lists the fields of the file, and the test of the index writer checks the list against the fields the index writer writes.
- `service-areas.json` is SHALL for a Medicare Advantage release, in What a pledgee makes available, The files of each plan, Service areas and What counts.
- The segment tool, `scripts/pbp-segment.js`, takes `--service-areas <file>` and gives the same answer and exit code from a pledgee's `service-areas.json` as from `PlanArea.txt`; `--all-pairs` runs over either. Its fixture adds the regional PPO `R0759-001-000` and the rows of `PlanRegionArea.txt`.
- Identifying the plan gives 4 steps an app can follow from the HETS 271, the member's address and the pledgee's `service-areas.json`, says that an app with the PBP files gets the same answer from them, shows `--data test/fixtures/pbp-segment` to try the segment tool without the full download, and says that each of the 73 regional PPO contract and plan pairs of contract year 2027 has 1 segment.
- Plan match runs the proposed test over the pledgee's `service-areas.json`, keeps the 12,640 checks over the full `PlanArea.txt`, explains the 6,813 pairs beside the 6,872 plans, drops the 10 example keys, and states the Marketplace test.
- The Benefit Plan Standard document is SHALL and the SBC InsurancePlan Bundle SHOULD until the SBC InsurancePlan profile publishes, under What comes back and under The files of each plan, a new title for that subsection.
- How to get them writes each download record in its command block, with the examples' values, says that `release_label` is required for Medicare Advantage, gives the release rule for the folder names before the commands, and no longer shows `--downloaded`, which both importers still accept, because a Medicare Advantage document written with it alone carries no release label.
- A Marketplace release is the download date of the Plan Attributes PUF, in every sentence that defines it; the folder name is derived from the first excerpt for Medicare Advantage and constructed by the index writer for Marketplace; newest release first is the index writer's order; and the version per release says what the index writer does today with a release label that a CMS update keeps.
- The fourth SHALL item of Source, date and refresh asks for the web addresses the 2 importers quote, not a statement.
- Completeness shows the output of `scripts/rtb-completeness.js --misses` as it is printed, and The index lists 8 conditions the index writer stops on.
- The terms add Section A, C and D, the PBP benefit category, the tier row, the accumulator and slot, and the excerpt; the file table has 6 scripts, with the index writer; the Word copies are sent with the specification and are not in the repository; the `-01` variant rule has its 3 branches; and the 30 states and the quarterly update are sourced.
- The data dictionary and the crosswalk open with a sentence that points to these terms, the crosswalk defines STU2 where it first uses it, and the dictionary's Deductible row names the Medicare Advantage importer spec and says what a null `network_tier` means.

#### In 0.3.2

- The segment tool, `scripts/pbp-segment.js`, answers a contract and plan with no counties before it looks up the county, so with `--service-areas` a regional PPO gets the regional answer whether the county is given with `--county` or with `--county-name`; a new test checks both on a `service-areas.json` that holds only `R0759-001-000`. Identifying the plan says so, and says that an app recognizes a regional PPO by `counties` empty and `regions` filled.
- An app picks the release by filtering the index by `program`, then by `plan_year` equal to the year of the date of service, and takes the first entry of that year, because from October to December a pledgee may hold 2 contract years side by side; this is in step 3 of Identifying the plan, under The index, and beside the retirement rule and the definition of newest release first under Source, date and refresh.
- Step 3 takes the path of `service-areas.json` from the `service_areas` field of the chosen entry, and that field's row in the index table points at Identifying the plan.
- Identifying the plan says that deriving the plan key is inside the specification and how the app obtained the HETS 271, the address or the HIOS plan id is outside it.
- The Marketplace identifier systems are told apart from the prose: `hios_plan_id` holds the 14-character id with its variant and `hios_id` the 14-character id alone, and the 3 branches of the `-01` rule are the app's rule too.
- Reading the data dictionary gives the 4 `conditions[].type` values the 2 importers write, with the AARP example's authorization condition.
- A benefit missing from a document has 2 exceptions, hearing aids and eyeglasses, and What a pledgee makes available says how an app reads them under the SHALL on the 10 extra benefits.
- What counts is the pledgee's rule for what it publishes; the index writer enforces only the plan key, the release and the download date, and validates no document.
- Source, date and refresh says that an answer carries its source and date as provenance, given on request or on a details view; how each importer writes a blank web address, so that the 2 importers write all 4 items into every document; and that the file-safe rule is the Medicare Advantage branch of the release rule and removes a `-` at the start or the end. How to get them gives both branches of the rule, and calls the download record the one mechanism it uses.
- The index lists the 4 other conditions the index writer stops on: a `segment_id` that is not 1 to 3 digits, a missing column, a row of another contract year, and a file that is not valid JSON, whose message does not name the file.
- A third question for the workgroup asks how an app finds a pledgee's root.
- The 0.3.1 bullet on `--downloaded` says that both importers still accept it.

## Medicare Advantage PBP importer: the Part D sections and stand-alone Part D plans (2026-10-24)

No schema change: the importer writes the `pharmacy` object, the pharmacy module's benefit fields and `moop_ref` of the 1.2.0 draft 6. The mapping, its decisions and its tests are `docs/specs/pbp-part-d-mapping.md`, written in session 1 and built in session 2 the same day.

### Added

- `scripts/from-pbp.js` reads `pbp_mrx.txt`, `pbp_mrx_tier.txt` and `pbp_mrx_p.txt` (24 files read, was 21). A Medicare Advantage plan with drug coverage (`mrx_drug_ben_yn` "1") gets a `pharmacy` object, with the deductible and the tiers it applies to, the out-of-pocket threshold, the coverage stages `DEDUCTIBLE`, `INITIAL` and `CATASTROPHIC`, the formulary tiers and the pharmacy networks, and its Part D benefits after the medical ones, whose indexes do not move: 1 initial coverage benefit per tier, pharmacy network and chosen day supply, and 1 catastrophic benefit per tier. Each step carries `basis` `per_prescription`, `applies_to_deductible` with `deductible_ref` `pharmacy`, and `applies_to_moop` with `moop_ref` `pharmacy`. A plan answering "2", or an employer plan with no Part D design, gets 1 source reference that quotes the answer.
- Stand-alone Medicare Prescription Drug Plans (type 29) are imported: `plan_type` `PDP`, `market` `medicare_part_d`, 1 `IN` tier, no accumulators, service area or premium (the Part D regions and a "no PBP file holds the premium" entry are in `source_references`), and `contacts.member_services_phone` from Section A's `pbp_a_pd_curmbr_phone` ("Customer Service Contact Phone Number for Current Part D Medicare Beneficiaries"), quoted in the contacts entry as the Medicare Advantage phone is, filled on all 323 PDPs built; a PDP leaves `pbp_a_curmbr_phone` blank. Type 30 and the 283 employer PDPs with no Part D design are refused, each with a message that says why.
- 2 values no PBP column states are constants in `PART_D_PARAMETERS`, with their sources: the contract year 2027 out-of-pocket threshold, 2,400 USD (CMS, CY 2027 Rate Announcement, Attachment V, Table V-2, page 95, and Table V-6, page 99), and the $0 cost sharing for a covered Part D drug after it (42 CFR 423.104(d)(5)(i), eCFR of 2026-10-01). The file's post-threshold amount, which on 1,105 rows is the cost sharing of drugs excluded from Part D, is quoted and named in the step's notes, never written as the step's amount (Question Q6).
- The Actuarially Equivalent Standard and Defined Standard benefit types, for which the file leaves the deductible answers blank, get the deductible on every tier, confirmed on the 2027 Summary of Benefits of S5884-105-000, Humana Basic Rx Plan (PDP) (page 4; Question Q3; the PDF is saved in `data/pbp/2027/sob/` and is not in git).
- 2 golden plans, the PDPs S5921-383-000 AARP Medicare Rx Preferred from UHC (`examples/unitedhealthcare-aarp-medicare-rx-preferred-from-uhc.pbp.json`) and S4802-146-000 Wellcare Value Script (`examples/wellcare-wellcare-value-script.pbp.json`). `test/fixtures/pbp/2027/` re-cut: 24 files, 355 records for 7 plans.
- `vocabularies/canonical-benefits.json` version 1.4.0 (was 1.3.0; `vocabulary_id` under `/vocabularies/v1.4.0/`), 124 entries (was 118): `nonpreferred_drugs`, `select_care_drugs`, `injectable_drugs`, `vaccine_drugs`, `supplemental_drugs` and `select_diabetic_drugs` (`pharmacy`), for the CMS Part D tier labels. `fhir/definitions/CodeSystem-canonical-benefits.json` rebuilt (version 1.4.0, 124 concepts). `vocabularies/markets.json` version 1.2.0 (was 1.1.0; `vocabulary_id` under `/vocabularies/v1.2.0/`), 13 codes (was 12): `medicare_part_d`, the stand-alone Medicare Part D prescription drug plan.
- Tests: 30 Part D tests (the PDP phone among them) and the Summary of Benefits checks of H1036-068-000 (46 checks: 45 MATCH, 1 READING) and S5921-383-000 (43 checks: 40 MATCH, 3 READING), 0 differences, in `scripts/from-pbp.test.js` (69, was 34); the canonical keys test checks vocabulary 1.4.0 and the CodeSystem, the PDP document test checks `markets.json` 1.2.0, and the gap G1 test no longer pins the canonical vocabulary's version; 1 converter test in `scripts/to-insuranceplan.test.js` (70, was 69). `node --test scripts/*.test.js`: 206 tests, was 170.

### Changed

- `scripts/to-insuranceplan.js` lists every benefit with a `coverage_stage_id` in `bps-unmapped-benefit`, whatever its key, keeps the `pharmacy.deductible` and `pharmacy.out_of_pocket_max` `generalCost` entries, and refuses a document whose `plan_type` is `PDP` (the SBC InsurancePlan profile describes a medical plan); `pbpExampleFiles()` leaves the PDPs out, and the narrative counts the Part D benefits apart (converter spec section 8.4). The pharmacy module example `humana_part_d_example.json`, a PDP, is refused too, and the converter test of draft 6 now converts only the module's commercial example.
- The 5 Medicare Advantage golden documents gain their Part D benefits (H2406-013 33, H1036-068 42, H1609-028, H5533-019 and H5425-140 67 each) and their Part D source references; the first source reference lists the 24 files read. Their 5 Bundles in `examples/fhir/` are regenerated and re-pinned: 16 benefits placed, as before, and 55 to 89 listed as unmapped; HL7 validator, eighth run in `examples/fhir/VALIDATION.md`: 0 errors, the same 17 warnings. The 10 Bundles read from plan documents are byte-identical. The site copies in `benefit-plan-docs/static/fhir/` are republished from them, with the CodeSystem 1.4.0, and the 2 vocabularies are served at `/vocabularies/v1.4.0/canonical-benefits.json` and `/vocabularies/v1.2.0/markets.json`, beside the unchanged v1.3.0 and v1.1.0 files.
- Over the contract year 2027 file: 6,872 Medicare Advantage plans and 323 PDPs built, 0 errors, 0 schema failures; 235,324 and 16,304 Part D benefits; the member services phone on all 6,872 and all 323; 1 Part D warning (H4045-001-000, a deductible-stage cost share with no field).
- `scripts/rtb-completeness.js` leaves the 2 PDP golden files out of its default list; the completeness of the 10 examples is unchanged. `scripts/publish-fhir.test.js`: the Aetna Bundle's unmapped count is 89. `docs/specs/rtb-medical-mvp/data-dictionary.md` regenerated (vocabulary version 1.4.0, 124 keys), and the README's sentence on the vocabulary says the same; the specification's version is unchanged.
- `docs/specs/pbp-part-d-mapping.md`: status built, section 20 (results and the corrections made while building, each with its reason), and the profile's benefit listings regenerated so the catastrophic rows read $0. The 2 Summary of Benefits check files state that they run on the golden files.
- Docs: `docs/specs/pbp-importer.md` (sections 1, 3, 4.4, 10, 11, 13 and a new section 14 that points at the mapping), `docs/specs/insuranceplan-converter.md` (section 8.4, the lossy table with the `moop_ref` follow-up, sections 3, 6.5, 12 and 13), `README.md`, `examples/README.md`, `examples/fhir/README.md`, `test/fixtures/pbp/README.md`, `vocabularies/README.md`.

## [1.2.0] – DRAFT (2026-10-24), draft 6: the pharmacy module v0.2.1 in core, `moop_ref`, and the first adopter on record

The 1.2.0 schema stays a draft under the release rule in `docs/governance.md` (Releases); each published draft is a git tag, and this one is `v1.2.0-draft.6`. Every addition is optional and no existing field changes type or meaning: the 20 documents in `examples/` validate against draft 6 unchanged, and the 15 Bundles in `examples/fhir/` and the 5 in `examples/fhir-puf/` are byte-identical. The module schema file, `modules/pharmacy/v0.2.1/pharmacy.schema.json`, is unchanged, and the medical MVP specification 0.3.5 is unchanged, with both of its `--check` scripts passing.

### Added

- `schema/v1.2.0/benefit-plan.schema.json` (draft): the pharmacy module v0.2.1 wired into core, by copy and not by a `$ref` to a second file, so a validator needs only the core file. `pharmacy` gains `formulary_tiers` (array of `$defs/formulary_tier`), `pharmacy_networks` (array of `$defs/pharmacy_network`), `formulary_items` (array of `$defs/formulary_item`), `formulary_reference` (`$defs/formulary_reference`) and `mail_order_supply_multiplier` (number), so it has every property of the module's `pharmacy` object and validates as it does. `$defs` gains `formulary_tier`, `pharmacy_network`, `coverage_stage`, `quantity_limit_detail`, `formulary_item`, `coverage_exception`, `formulary_alternative` and `formulary_reference`, copied unchanged from the module. `benefits[]` items gain the module's benefit extension fields, for `benefit_type: "pharmacy"`: `formulary_tier_id`, `pharmacy_network_id` and `coverage_stage_id` (string), `day_supply` (integer), `drug_examples` (array of string), `step_therapy_required` (boolean or null) and `quantity_limit` (`$defs/quantity_limit_detail`). `source_plan_identifiers` stays inside `formulary_reference`, because it names the plan the formulary file was read for, which can differ from the document's own `plan_identifiers`.
- `cost_shares[].moop_ref` (string or null, default null): which out-of-pocket maximum `applies_to_moop` refers to when the plan has more than one, with the recommended values `medical` (the out-of-pocket maximums in `accumulators`) and `pharmacy` (`pharmacy.out_of_pocket_max`, the Part D threshold); absent or null means the plan's medical maximum, the reading before draft 6. It mirrors `deductible_ref`, `applies_to_moop` is unchanged, and the gap was found by RxCare on October 23, 2026.
- `scripts/validate.js` warns, and never fails, when a benefit extension field is on a benefit whose `benefit_type` is not `pharmacy`, and when a `formulary_tier_id`, `pharmacy_network_id` or `coverage_stage_id` names an id that the document's `pharmacy` object does not define. `test/fixtures/validate/` holds 1 document for each warning, and `scripts/validate.test.js` has 4 tests.
- `scripts/schema.test.js`, 4 tests (7 in all): the 8 copied shapes are deep-equal to the module's; core `pharmacy` and the benefit extension fields validate as the module's; `moop_ref` behaves as `deductible_ref`, an unknown string accepted and a number rejected; and the 2 module examples validate against core and against the module. `scripts/to-insuranceplan.test.js`, 1 test (69 in all): the 2 module examples convert, and the module fields and `moop_ref` change nothing in the Bundle, because the SBC InsurancePlan profile has no formulary. `node --test scripts/*.test.js`: 170 tests, was 161.
- `ADOPTERS.md`: what an adopter is under the release rule, how to be listed, and the first entry, RxCare, which adopted the 1.2.0 draft at draft 5 with the pharmacy module v0.2.1. `docs/governance.md` (Releases) points to it.

### Changed

- `schema/v1.2.0/benefit-plan.schema.json` (draft): `pharmacy.coverage_stages` items refer to `$defs/coverage_stage`, the module's shape. The inline item it replaces validated the same way; the item descriptions are now the module's wording. The `pharmacy` description no longer says that the module's other layers are not wired into core, and the root description names draft 6.
- `modules/pharmacy/v0.2.1/examples/`: both examples drop their top-level `_comment`, which core's root does not admit, and give `schema_version` 1.2.0; the module README now says what the comments said. `humana_part_d_example.json`, a standalone prescription drug plan with no medical maximum, moves its $2,100 cap from `accumulators.individual_oop_max` to `pharmacy.out_of_pocket_max`, and its 6 cost shares carry `moop_ref: "pharmacy"`. `formulary_indication_example.json` is a commercial plan with 1 maximum and has no Part D cost share, so it carries no `moop_ref`.
- `modules/pharmacy/v0.2.1/README.md`: Core integration says what draft 6 wired in and closes the `source_plan_identifiers` question, What this module is NOT no longer says it is not wired into core, and How to validate adds the check against core.
- `README.md`: draft 6, `ADOPTERS.md` in the links and the tree, the validator's pharmacy warnings, and the new fixture folder.
- This changelog: the entries of 2026-10-20 and 2026-10-21 said that the 1.2.0 schema is not tagged. Each published draft is a git tag, `v1.2.0-draft.1` of 2026-09-20 and `v1.2.0-draft.2` to `v1.2.0-draft.5` of 2026-10-21, and those 2 sentences now say so.

## [1.2.0] – DRAFT (2026-10-21), medical MVP specification 0.3; accumulator network tiers as tier ids

The 1.2.0 schema stays a draft under the release rule in `docs/governance.md` (Releases); each published draft is a git tag (`v1.2.0-draft.N`).

### Added

- `scripts/pbp-segment.js`: county to segment for a Medicare Advantage plan. From a contract, a plan and an SSA county code (`--county 10150`) or a county name and state (`--county-name "Duval, FL"`), it reads `PlanArea.txt` with the Medicare Advantage importer's reader and prints the segment and the full plan key; it exits 1 when no segment serves the county and 2 when more than 1 does. `--all-pairs` resolves every county of every contract and plan pair with more than 1 segment: in contract year 2027, 266 pairs and 12,640 pair and county checks, each picking exactly 1 segment. `scripts/pbp-segment.test.js` (9 tests) runs on `test/fixtures/pbp-segment/2027/`, 24 `PlanArea.txt` rows cut by `--write-fixtures`.
- `scripts/publish-fhir.js --pledgee <root>`: writes `<root>/index.json` for a pledgee's documents and Bundles, filed as `<root>/<release>/<plan key>.json` and `<plan key>.bundle.json`, with the site index's header fields and 1 entry per document (`id` the plan key, `program`, `document`, `bundle`, `release`, `data_date`, the Bundle's counts and `label`), newest release first. The site mode is unchanged. `scripts/publish-fhir.test.js` (6 tests) includes a check that the README lists the fields the script writes.

### Changed

- `schema/v1.2.0/benefit-plan.schema.json` (draft): the 2 `network_tier` descriptions, on the deductible and the out-of-pocket maximum accumulators, say the value is the `tier_id` of a tier in `network_tiers` (`IN`, `OUT`, `POS` or another tier_id the document defines). The type is unchanged.
- `scripts/from-marketplace-puf.js`, the Marketplace importer, writes each accumulator's `network_tier` as `IN` or `OUT` (was `in-network` and `out-of-network`), as the Medicare Advantage importer, `scripts/from-pbp.js`, does. The 5 `examples/*.puf.json` and their Bundles in `examples/fhir-puf/` are regenerated with the download dates they carried; the tier spelling is the only difference (in the Bundles, the accumulator's `type.text`, `comment` and `bps-accumulator` `networkTier`). HL7 validator, seventh run in `examples/fhir/VALIDATION.md`: 0 errors, with the warnings and information messages of the sixth run. Completeness and the 3 accuracy checks are unchanged. Marketplace importer spec section 4.3 updated; 5 tests check the tier ids on the Marketplace examples.
- `scripts/from-pbp.js` exports `cutFile`, and `scripts/rtb-completeness.js` exports `programOf`, `planKey` and `PROGRAM_NAME`, which the 2 new scripts reuse.
- `docs/specs/rtb-medical-mvp/`: the README is version 0.3, dated October 21, 2026. It gives county to segment in 4 steps, the plan match check and its result, the pledgee's file names, release folders and index, the Medicare Plan Finder address pattern for the SHOULD link (the Medicare Advantage importer writes nothing; the pledgee builds the link from the plan key), and 1 sentence saying both importers write the same tier ids. "Changes in 0.3" lists the 0.2.1 and 0.3 rounds, and a new section asks the workgroup 2 questions. `data-dictionary.md` and `carin-crosswalk.md` are regenerated; only their version changed.

## [1.2.0] – DRAFT (2026-10-20), contacts and the provider directory link; the medical MVP gaps G1 to G8 closed

The 1.2.0 schema stays a draft under the release rule in `docs/governance.md` (Releases); each published draft is a git tag (`v1.2.0-draft.N`).

### Added

- `schema/v1.2.0/benefit-plan.schema.json` (draft), 2 optional fields; nothing removed or renamed. `contacts`, an object with `member_services_phone` (string) and `website` (string, format `uri`), both optional and no other key. `network_tiers[].provider_directory_url` (string, format `uri`): a link a member can open to the plan's provider directory for this tier. An address with no scheme is not a URI; it is quoted in `source_references` and not written. Before the examples were regenerated, all 20 documents in `examples/` validated against their own schema version and against the new draft.
- `vocabularies/canonical-benefits.json` version 1.3.0 (was 1.2.0; `vocabulary_id` under `/vocabularies/v1.3.0/`), 118 entries: `physical_and_speech_therapy` (`rehabilitation`), physical therapy and speech-language pathology priced together, as in the Plan Benefit Package category 7i. `fhir/definitions/CodeSystem-canonical-benefits.json` rebuilt (118 concepts).
- `scripts/schema.test.js`: every document in `examples/` against its own schema version and v1.2.0, and the shape of the 2 new fields (3 tests).

### Changed

- `scripts/from-pbp.js` and `fhir/pbp-crosswalk.json` (41 rows, 35 with a canonical key; was 40 and 33). 7i is keyed `physical_and_speech_therapy` (gap G1). 14a is read into a `preventive_care` benefit, `PREVENTIVE_SERVICES`: a $0 copay in network, not subject to the deductible, on the plan's attestation `pbp_b14a_mc_prevent_attest` (1 on all 6,872 plans), and out of network and at the point of service from the Section C groups that list 14a (gap G2). `premium` from `pbp_d_mplusc_premium` and `part_b_premium_reduction` from `pbp_d_mco_pay_reduct_yn` and `_amt`, with no period, since no file states one; a blank premium or a reduction answered No writes nothing (gap G3). `contacts.member_services_phone` from `pbp_a_curmbr_phone`, `contacts.website` from `pbp_a_org_website` and the in-network tier's `provider_directory_url` from `pbp_a_phys_web_addr`, an address written only when it is a URI with its scheme (gaps G4 and G5). Every new value quotes its cells in `source_references` or in the tier's notes. Over the contract year 2027 file: 6,872 plans, 0 errors, 0 schema failures; premium on 5,510, Part B reduction on 1,412, phone on 6,872, website on 457, directory link on 1,585.
- `scripts/from-marketplace-puf.js` writes schema 1.2.0 (was 1.1.0), with `plan_identifiers` `hios_plan_id` and `hios_id` (gap G7). It reads a third file, the Network PUF, now required, and writes its `NetworkURL` as the in-network tier's `provider_directory_url`, on the row whose `BusinessYear`, `StateCode`, `IssuerId`, `NetworkId` and `MarketCoverage` are the plan's (gap G5; every one of the 20,670 medical plan variants of plan year 2026 has its row). The first excerpt quotes each file's `ImportDate` beside the download dates (gap G6), and `download.json` can give 1 file its own date (`downloaded_files`). `OutOfServiceAreaCoverageDescription` and `OutOfCountryCoverageDescription` are quoted when filled (gap G8).
- The 10 public-file examples and their Bundles are regenerated: the 5 `examples/*.pbp.json` (38 of 41 rows each) with the 5 PBP Bundles in `examples/fhir/` (16 placed, 22 listed; hashes re-pinned in `scripts/to-insuranceplan.test.js`), and the 5 `examples/*.puf.json` with their Bundles in `examples/fhir-puf/`. The 10 Bundles read from plan documents are byte-identical. HL7 validator, sixth run in `examples/fhir/VALIDATION.md`: the 10 changed Bundles pass with 0 errors; 1 more warning on Aetna, a text-only `Point-of-service option` qualifier on the 14a row. The 5 PBP Bundles on the site are those of 2026-10-15 until it is published again.
- Accuracy checks: `H1609-028-000.json` 65 checks, 47 match, 16 readings, 2 contradictions; `H2406-013-000.json` 83, 71, 12, 0; `68398FL0030058-01.json` 50, 39, 11, 0. The new checks cover the premium, preventive care, the member services phone, the website and the provider directory link. The 2 contradictions are on links, not cost shares: the Aetna Summary of Benefits prints `AetnaMedicare.com` and `AetnaMedicare.com/H1609-028`, the file gives "www.aetna.com/medicare" and "www.aetnamedicare.com/findprovider", and all 4 addresses resolved on 2026-10-20.
- `docs/specs/rtb-medical-mvp/`: the README, still version 0.2 dated October 20, 2026, has "Gaps closed on October 20, 2026" in place of the known gaps; both programs in schema 1.2.0, a draft final after 2 independent adopters implement and validate it; completeness 100.0 percent on the 5 Medicare Advantage examples and 97.9 to 100.0 on the 5 Marketplace examples; the accuracy results above; the Network PUF in the commands. `shall-should.json` records each gap with its closing date and how it closed, and no item refers to a gap. `carin-mapping.json` gives the 10 rows that were "not covered, gap" their verdicts: Medicare Advantage 20 aligned, 46 different, 1 not covered; Marketplace 21 aligned, 50 different, 0 not covered. `data-dictionary.md` and `carin-crosswalk.md` regenerated. `scripts/build-rtb-dictionary.js` prints closed gaps as such and marks a quoted value whose field the importer does not write yet (the Marketplace drug deductible, `pharmacy.deductible`); `scripts/rtb-completeness.js` reads the Marketplace key from `plan_identifiers`.
- Docs: both importer specs (the Marketplace importer spec gains section 4.5, the provider directory link), the converter spec's `contact` row (BPS now has `contacts`, which the converter does not map yet), `README.md`, `examples/README.md`, `examples/fhir/README.md`, `examples/fhir-puf/README.md`, `vocabularies/README.md`, and the status of `docs/provider-directory-schema-proposal.md` (superseded by `provider_directory_url`).

## [1.2.0] – DRAFT (2026-10-20), medical MVP specification 0.2 and the first Marketplace check

### Added

- `scripts/rtb-completeness.js`: the completeness count of the medical MVP. It reads `docs/specs/rtb-medical-mvp/shall-should.json` and 1 or more documents written by the public-file importers, and prints for each plan how many of the SHALL items that apply to it the document populates; `--misses` lists each miss and why. An item with a known gap (G1 to G8) counts as a miss. On the 10 examples: the 5 Medicare Advantage plans 84.6 to 86.0 percent, every miss a known gap; the 5 Marketplace plans 91.7 to 93.6 percent. The same output on every run.
- `docs/specs/puf-sbc-checks/68398FL0030058-01.json`: the first Marketplace accuracy check, UHC Bronze Essential against the Summary of Benefits and Coverage that its Plan Attributes PUF row links (document `FL0055 EXFL26IF0275669_000`, retrieved 2026-10-20, SHA-256 recorded). 49 checks run by `scripts/pbp-sob-check.js`, unchanged: 38 match, 11 readings, 0 contradictions. The 11 readings are 1 kind: the SBC prints "Not Covered" out of network where the file gives the benefit `IsCovered` "Covered" and `CoinsOutofNet` "100.00%" (Marketplace importer spec sections 5.4 and 7.4).

### Changed

- `docs/specs/rtb-medical-mvp/README.md`: version 0.2, dated October 20, 2026. "The file contract" is now "Retrieval and the file contract", with a subsection "Source, date and refresh (GA draft checks 2 and 6)": what every document and answer carries, what each importer stamps today (Medicare Advantage the download date and the release label; Marketplace the download date and the file addresses, with `ImportDate` not carried, gap G6), the link to the plan's official documents, and the refresh rules with a proposed cadence of 7 days after a CMS release. New sections "What a pledgee publishes" (the minimum contract) and "Worked example" (a primary care visit for `H1609-028-000` and `68398FL0030058-01`). Conformance has a proposed number for each measure, each labelled a proposal for the workgroup to set: completeness 90 percent per plan, with the 10 example figures; accuracy 0 contradictions, as GA draft check 1b, with the method and the results for 3 plans (186 values, 0 contradictions, 37 documented readings, the 7 Medicare Advantage reading kinds named); plan match 100 percent of a published test set; and a rule for moving SHOULD items to SHALL at GA. "Follow-ups" now has 6 items for the importers and the published files beside the 2 for the converter spec. No change to the schema, the vocabulary, the crosswalks, the importers, the converter or the examples.

## [1.2.0] – DRAFT (2026-10-18), medical MVP crosswalk to the SBC InsurancePlan profile

### Added

- `docs/specs/rtb-medical-mvp/carin-crosswalk.md`: the field-by-field crosswalk from the 106 rows of the medical MVP data dictionary to the SBC InsurancePlan profile of the CARIN Digital Insurance Card implementation guide (`hl7.fhir.us.insurance-card#2.0.0-ballot`), with 1 of 3 verdicts per program: aligned, different or not covered. Medicare Advantage, 67 rows: 19 aligned, 41 different, 7 not covered (1 no element, 6 gaps). Marketplace, 71 rows: 20 aligned, 47 different, 4 not covered (4 gaps). Generated by the new `scripts/build-rtb-crosswalk.js` from `shall-should.json`, the new `carin-mapping.json` and `fhir/carin-sbc-crosswalk.json`; the same bytes on every run, with a `--check` mode. The generator stops, and names the item, when a cited passage is not in the converter spec section it cites or a verdict is not the one the SBC crosswalk gives.

### Changed

- `docs/specs/rtb-medical-mvp/README.md`: still version 0.1, updated October 18, 2026. The folder's file list, a crosswalk paragraph with the counts in the status section, the crosswalk's file name in the Part B sentence, "implementation guide" spelled out, and a list of follow-ups for the converter spec (HMO_POS and INDEMNITY in `plan.type`). No change to the schema, the vocabulary, the crosswalks, the importers, the converter or the examples.

## [1.2.0] – DRAFT (2026-10-17), medical MVP specification for the Real-Time Benefits workgroup

### Added

- `docs/specs/rtb-medical-mvp/`: the medical MVP technical specification for the CMS Health Tech Ecosystem Real-Time Benefits workgroup, draft 0.1. `README.md` (purpose, scope, plan identification, the file contract, how to read the dictionary, known gaps G1 to G8, the conformance outline), `shall-should.json` (70 items with SHALL and SHOULD per program, following the workgroup's medical MVP scope) and `data-dictionary.md` (106 rows), generated by the new `scripts/build-rtb-dictionary.js` from `shall-should.json`, the 2 importer crosswalks and the canonical benefit vocabulary; the same bytes on every run, with a `--check` mode. No change to the schema, the vocabulary, the crosswalks, the importers or the examples.

## [1.2.0] – DRAFT (2026-10-15), the 5 Medicare Advantage PBP Bundles published

### Changed

- `scripts/publish-fhir.js` publishes the 5 PBP Bundles of `examples/fhir/` after the 10 read from plan documents, so `index.json` lists 15 plans. Each of the 5 entries has `bps_example` set to its `.pbp.json` file and the label "Medicare Advantage, imported from the CMS PBP benefits files for contract year 2027, validates against the v1.2.0 draft only."; the 2 Summary of Benefits entries keep their label. The 10 published Bundles are byte-identical, the output is the same from run to run, and `examples/fhir-puf/` stays unpublished.

## [1.2.0] – DRAFT (2026-10-13), Marketplace adult dental, derived excluded services, provider directory proposal

No schema change. The vocabulary version stays 1.2.0.

### Added

- `vocabularies/canonical-benefits.json`: 117 entries (was 114). 3 keys in `dental`: `dental_routine_adult`, `dental_basic_adult` and `dental_major_adult`, the adult dental classes of the CMS Marketplace Benefits and Cost Sharing PUF. Each is a class as the issuer defines it, not a single service; in the PY2026 file's text the routine rows name exams, cleanings and x-rays, the basic rows fillings and simple extractions, the major rows crowns, root canals and dentures. The Medicare Advantage rows stay on `dental_cleaning` and `dental_filling`. `fhir/definitions/CodeSystem-canonical-benefits.json` rebuilt (117 concepts).
- `scripts/to-insuranceplan.js`: option `excludedServices` (CLI `--excluded-services`) writes the CARIN `excluded-services` extension (ballot, draft) on `InsurancePlan`, derived and never typed: 1 `service` per benefit `covered` false on every tier, `serviceType.text` the vocabulary label, `description` "Derived from the plan's coverage flags in the CMS Benefits and Cost Sharing PUF, not from a printed Excluded Services section." Only for documents from the Benefits and Cost Sharing PUF; refused for any other document and with `--write-golden`. The `Not covered` cost entries are unchanged. 3 tests in `scripts/to-insuranceplan.test.js` (68, was 65). Converter spec section 10.1 says why the SBC-sourced examples do not get it.
- `docs/provider-directory-schema-proposal.md`: schema 1.2.0 has no plan-level or network-level URL field, so no provider directory link is written. The proposal is `network_tiers[].provider_network` (`name`, `network_id`, `provider_directory_url`, `source`), 0..1 per network tier; if accepted, Marketplace plans would fill it from the Network PUF's `NetworkURL`. Not in any schema version; the Network PUF stays out of the importer's scope.

### Changed

- `fhir/marketplace-puf-crosswalk.json`: Routine Dental Services (Adult) `dental_routine_adult`, Basic Dental Care - Adult `dental_basic_adult`, Major Dental Care - Adult `dental_major_adult`. 84 of 273 names mapped (was 81); 48 dental rows stay unmapped (was 51), among them the child rows.
- The 5 Marketplace examples have 52 benefits each (was 49). All 5 have the 3 adult dental rows, Not Covered, written with `covered` false on every tier. Unmapped names listed in `source_references`: 21, 23, 23, 16 and 16 for AvMed, Louisiana, Florida Blue, UHC Bronze and UHC Gold (was 24, 26, 26, 19 and 19).
- The 5 Bundles in `examples/fhir-puf/` are rewritten with `--excluded-services`: 27 benefits placed and 25 listed in `bps-unmapped-benefit` each (was 22; the adult dental keys have no SBC benefit category code), and `excluded-services` with 9, 8, 9, 9 and 9 services (AvMed, Louisiana, Florida Blue, UHC Bronze, UHC Gold). 0 errors and the same 31, 4, 30, 12 and 14 warnings; 3 more information messages each (fifth run in `examples/fhir/VALIDATION.md`).
- The 15 Bundles in `examples/fhir/` (the 10 published and the 5 Medicare Advantage Bundles) are byte-identical and validate with the same counts as before.

## [1.2.0] – DRAFT (2026-10-11), Medicare Advantage supplemental benefits and use case 2 settings

No schema change. The vocabulary version stays 1.2.0.

### Added

- `vocabularies/canonical-benefits.json`: 114 entries (was 106). 8 keys: `mental_health_office_visit` (`behavioral_health`; an individual session, narrower than `mental_health_outpatient`), `dental_cleaning` and `dental_filling` (`dental`), `eyeglasses` (`vision`), `otc_allowance`, `meals` and `fitness_benefit` (`specialty_care`) and `transportation` (`other`, beside ambulance). `fhir/definitions/CodeSystem-canonical-benefits.json` rebuilt.
- `fhir/pbp-crosswalk.json`: 10 rows, 40 in all, 33 with a key (was 30 and 23): 7e1 mental health individual sessions, 6 home health (`home_health_care`), 2 skilled nursing facility (`skilled_nursing_facility`), 16b4 dental cleaning, 16c1 dental restorative services, 17b2 eyeglasses (lenses and frames), 13b over-the-counter items, 13c meals, 10b transportation and 14c4 fitness. The 7 rows with no key are unchanged.
- `scripts/from-pbp.js`: the skilled nursing facility through the inpatient reader with its own column names (no per-stay amount, no deductible amount column, additional days at another position) and the SNF columns of Section C for out-of-network and point-of-service stays; supplemental rows offered on a yes or no answer alone (13b, 13c, 10b); 14c "which benefits" columns read as lists of codes; dental rows with no offer column, written `covered` false with a "the plan filed no entry" note when the type of benefit is blank; a transportation row whose location type picks its category code; eyewear maximums from the combined, per-type or 17a columns; `carryover` on the OTC allowance; `shared_limit_id` `PBP_16B_MAXPLAN` (fillings under the 16b maximum) and `PBP_17A_MAXPLAN` (eyeglasses under the 17a maximum, on the routine eye exam row too).
- 3 fixture files in `test/fixtures/pbp/2027/` (`pbp_b6_home_health.txt`, `pbp_b14_preventive.txt`, `pbp_b16_dental.txt`): 21 files, 272 records.

### Changed

- The 5 Medicare Advantage examples write 37 of the 40 rows each (was 27 of 30). Their 5 Bundles in `examples/fhir/` are rewritten and re-pinned: 15 benefits placed and 22 listed in `bps-unmapped-benefit` each (was 14 and 13; only the skilled nursing facility has an SBC benefit category code); 0 errors, 16 warnings (the 15 before, plus the skilled nursing facility's `Point-of-service option` qualifier on Aetna; fourth run in `examples/fhir/VALIDATION.md`). The 10 published Bundles are byte-identical.
- Summary of Benefits checks: H2406-013 78 checks (68 MATCH, 10 READING), H1609-028 59 checks (43 MATCH, 16 READING), 0 differences; the new checks cover the new rows where the documents print a value.
- `fhir/marketplace-puf-crosswalk.json`: Mental Health Office Visit `mental_health_office_visit`, Eye Glasses for Adult and Eye Glasses for Adults `eyeglasses`, Fitness Benefit - Adult `fitness_benefit`. 81 of 273 names mapped (was 77). Active & Fit stays unmapped (a branded program). None of the 5 Marketplace golden plans has these rows: their documents and Bundles are byte-identical and validate with the same counts.
- Whole-file run over the 6,872 MVP plans of contract year 2027: 0 errors, 0 schema failures, 253,928 benefits written (`docs/specs/pbp-importer.md` section 13).

## [1.2.0] – DRAFT (2026-10-09), canonical benefit keys from the CMS public files

No schema change. `canonical_key` stays an optional free string.

### Added

- `vocabularies/canonical-benefits.json` is version 1.2.0 (was 1.1.0, `vocabulary_id` now under `/vocabularies/v1.2.0/`), 106 entries (was 100). 6 keys: `hearing_aids`, `hearing_exam` and `routine_foot_care` (`specialty_care`), `routine_eye_exam` (`vision`), `other_practitioner_office_visit` (`professional_services`) and `physical_and_occupational_therapy` (`rehabilitation`). Each of the first 4 names the routine service, not a Medicare-covered diagnostic row. `physical_and_occupational_therapy` is for a source that states the 2 therapies in one row; `physical_therapy` and `occupational_therapy` are unchanged. `fhir/definitions/CodeSystem-canonical-benefits.json` is rebuilt from it by `scripts/build-fhir-definitions.js` (version 1.2.0, 106 concepts).
- 2 Marketplace examples from the PY2026 public files: `examples/unitedhealthcare-uhc-bronze-essential.puf.json` (UHC Bronze Essential ($0 Virtual Urgent Care), Florida, Bronze HMO, 68398FL0030058-01) and `examples/avmed-avmed-entrust-gold-125.puf.json` (AvMed Entrust Gold 125 (2026), Florida, Gold HMO, 19898FL0340001-01, with a second in-network tier). Their Bundles are in `examples/fhir-puf/`, not published and not in `fhir/index.json`: 0 errors, 12 and 31 warnings. Record in `examples/fhir-puf/README.md`.

### Changed

- `fhir/marketplace-puf-crosswalk.json`: Hearing Aids, Hearing Exam, Routine Eye Exam (Adult), Routine Foot Care, Other Practitioner Office Visit (Nurse, Physician Assistant) and Rehabilitative Occupational and Rehabilitative Physical Therapy have keys. 77 of 273 names mapped (was 71). Diabetic Routine Foot Care and the diabetic eye exam rows stay unmapped, as narrower.
- `fhir/pbp-crosswalk.json`: 18b1 `hearing_aids`, 18a1 `hearing_exam`, 17a1 `routine_eye_exam` and 7f_2 `routine_foot_care`. 23 of 30 rows have a key (was 19). The Medicare-covered rows 18a, 17a and 7f, the single-type hearing aid rows 18b2 to 18b4, and 7i stay carried by name (`docs/specs/pbp-importer.md` section 9.1).
- The 5 Marketplace examples have 49 benefits each (the 3 existing ones had 44). A row the plan does not cover is written with `covered` false on every tier, as before for other mapped rows. In each Bundle 27 benefits are placed in SBC benefit categories and 22 are listed in `bps-unmapped-benefit` (was 17), because none of the 6 keys has a code in the SBC InsurancePlan profile. All 5 Bundles: 0 errors.
- The 5 Medicare Advantage examples carry `canonical_key` on 4 more benefits each. Their 5 Bundles in `examples/fhir/` are rewritten by `--write-golden` and re-pinned in `scripts/to-insuranceplan.test.js`: 0 errors and the same 15 warnings (third run in `examples/fhir/VALIDATION.md`). The Summary of Benefits checks still give 0 differences (H2406-013, 61 checks; H1609-028, 33 checks). The 10 published Bundles are byte-identical.
- `scripts/from-marketplace-puf.test.js`: the synthetic plan's example of an unmapped row is now "Cochlear Implants", because "Hearing Aids" has a key.

## Medicare Advantage PBP importer (2026-10-06)

No schema change.

### Added

- `scripts/from-pbp.js`: CMS Medicare Advantage Plan Benefit Package (PBP) Benefits files in, Benefit Plan Standard v1.2.0 documents out, 1 plan per run. Plan level, network tiers (including point-of-service and hospital cost tiers), deductibles and maximums, and 30 MVP benefits mapped in `fhir/pbp-crosswalk.json` (19 with a canonical key). Every MVP plan of contract year 2027 (6,872) imports with 0 errors. Spec in `docs/specs/pbp-importer.md`, file layout in `docs/specs/pbp-record-layout-notes.md`.
- 5 examples (`examples/*.pbp.json`): AARP Medicare Advantage from UHC FL-0021 (PPO, H2406-013-000), Humana Gold Plus H1036-068 (HMO), Aetna Medicare Select Extra (HMO-POS, H1609-028-000), UPMC for Life PPO Rx Choice (PPO, H5533-019-000) and SCAN Costco Medicare Advantage (HMO, H5425-140-000). Regenerated only with `--write-golden`. `scripts/from-pbp.test.js` builds them from the plans' rows committed in `test/fixtures/pbp/2027/` and needs no download.
- 5 FHIR Bundles in `examples/fhir/`, one per example, written by `scripts/to-insuranceplan.js --write-golden`, hash-pinned in the converter test, and not published to the site. Validated on 2026-10-06 with `validator_cli.jar` 7.0.0: 0 errors on all 5, 15 warnings (14 text-only `cost.qualifiers`, 1 Aetna `plan.type` because the SBC Plan Type value set has no HMO-POS code). Record in `examples/fhir/VALIDATION.md`.
- `scripts/pbp-sob-check.js`, with `docs/specs/pbp-sob-checks/H2406-013-000.json` (61 checks) and `H1609-028-000.json` (33 checks): importer documents checked against their CMS Summary of Benefits, 0 differences.

### Changed

- `scripts/to-insuranceplan.js` maps the point-of-service network tier (`POS`) of HMO-POS plans to `out-of-network` with the text-only qualifier `Point-of-service option` (converter spec 6.3); it refused the tier before. The 10 published Bundles are byte-identical.

## [1.2.0] – DRAFT (2026-10-06), plan-type vocabulary

No schema change.

### Added

- `vocabularies/plan-types.json`: `HMO_POS` (Medicare Advantage HMO with a point-of-service option), added for the PBP importer.

## Examples: deductible flags on silent cells (2026-10-05)

No schema change. Rule: a cell silent about the deductible follows the issuer's annotation convention (false where the chart marks where the deductible applies, true where it marks only where it does not), and otherwise the SBC template footnote and the page 1 answer to "Are there services covered before you meet your deductible?" (`examples/README.md`, "Things to know"). The 4 affected FHIR Bundles are regenerated and re-validated with 0 errors (`examples/fhir/VALIDATION.md`).

### Changed

- United example: 25 deductible flags corrected; the 2 pediatric dental check-up cost shares note the separate dental deductible.
- Aetna PPO 1500 example: 4 deductible flags corrected.
- Aetna PPO 5000 example: 4 deductible flags corrected.
- GatorCare example: 2 deductible flags corrected.

## Marketplace public-file importer and a second in-network tier (2026-10-05)

No schema change.

### Added

- `scripts/from-marketplace-puf.js`: CMS Marketplace Plan Attributes and Benefits and Cost Sharing public use files in, Benefit Plan Standard v1.1.0 documents out. Crosswalk in `fhir/marketplace-puf-crosswalk.json` (71 of 273 PY2026 benefit names mapped, the rest listed unmapped), parse report in `docs/specs/marketplace-puf-parse-report.md`, spec in `docs/specs/marketplace-puf-importer.md`. 3 examples (`*.puf.json`) and their Bundles in `examples/fhir-puf/`.
- The converter maps a second in-network tier (`IN2`) to `in-network` with a cost-tier qualifier: `value-choice` when the tier is named Value Choice, otherwise the tier name as text. The 10 published Bundles are unchanged and pinned by SHA-256 in `scripts/to-insuranceplan.test.js`.

## Examples: limits and deductible flags from the source PDFs (2026-10-05)

No schema change. Each value below is read from the example's source PDF in `examples/sources/`. The 8 FHIR Bundles in `examples/fhir/` are regenerated and re-validated (`examples/fhir/VALIDATION.md`).

### Changed

- Florida Blue example: 3 limits added, 4 deductible flags corrected from the source PDF.
- Aetna PPO 1500 example: 5 limits added, 2 deductible flags corrected from the source PDF.
- Aetna PPO 5000 example: 5 limits added, 2 deductible flags corrected from the source PDF.
- Ambetter example: 4 limits added from the source PDF.
- Cigna example: 5 limits added, 3 deductible flags corrected from the source PDF.
- GatorCare example: 4 limits added from the source PDF.
- Kaiser example: 6 limits added from the source PDF.
- United example: 7 limits added from the source PDF.
- Florida Blue example: 1 limit and 10 conditions added from the source PDF (rehabilitation and inpatient rehab limit wording, drug day supply).
- Aetna PPO 1500 example: 1 deductible flag corrected, 12 conditions and 1 cost-share note added from the source PDF (preventive care exception, drug day supply, specialty maximum copay, precertification penalty).
- Aetna PPO 5000 example: 1 deductible flag corrected, 12 conditions and 1 cost-share note added from the source PDF (preventive care exception, drug day supply, specialty maximum copay, precertification penalty).
- Ambetter example: 9 deductible flags set to false (the plan has no deductible), 1 limit and 7 conditions added from the source PDF (children's glasses, drug day supply).
- Cigna example: 3 conditions added from the source PDF (drug day supply).
- GatorCare example: 2 conditions and 1 cost-share note added from the source PDF (outpatient surgery site of service, inpatient rehab limit wording).
- Kaiser example: 2 deductible flags set to false (the plan has no deductible), 5 conditions added from the source PDF (drug day supply).
- United example: 1 limit period set, 12 conditions added from the source PDF (home health, cardiac and inpatient rehab limit wording, drug day supply, maternity preauthorization).

## Tooling: CARIN SBC InsurancePlan converter (2026-09-24)

No schema change. Every BPS document validates exactly as before.

### Added

- `scripts/to-insuranceplan.js`: converts a BPS v1.1.0 or v1.2.0 document into a FHIR R4 collection `Bundle` (one `InsurancePlan` and the `Organization` it references) targeting the CARIN Digital Insurance Card SBC InsurancePlan profile. The converter is a pure function plus a CLI, with deterministic output and ids derived from `plan_id`. The profile exists only in `hl7.fhir.us.insurance-card#2.0.0-ballot` and is draft and experimental. Spec: `docs/specs/insuranceplan-converter.md`.
- `fhir/carin-sbc-crosswalk.json`: BPS `canonical_key` to SBC benefit category crosswalk used by the converter.
- `scripts/build-fhir-definitions.js` and `fhir/definitions/`: the BPS extension StructureDefinitions (`bps-source-reference`, `bps-plan-metadata`, `bps-identifier-source`, `bps-benefit`, `bps-condition`, `bps-cost-share`, `bps-accumulator`, `bps-unmapped-benefit`) and the canonical-benefits CodeSystem, all draft.
- `examples/fhir/`: the converter output for all 10 examples, validated with the HL7 FHIR validator against the ballot package with zero errors (`examples/fhir/VALIDATION.md`). The files are golden files for `scripts/to-insuranceplan.test.js`, which fails on any drift.

### Changed

- `docs/fhir-alignment.md`: the mapping table and worked example now follow FHIR R4 core and the CARIN SBC profile. Plan design goes in `plan.type` (`sbc-plan-type`) rather than `InsurancePlan.type`. Cost-share types use `coverage-copay-type`, and `cost.applicability` uses the R4 applicability code system. Benefit types carry an `sbc-benefit-category` code, with the BPS canonical key as an additional coding. Quantities carry a currency or UCUM `system`. Deductible applicability uses the `DeductibleApplies` extension. The table covers the profile's `contact` and 2-cost minimum, and moves market and source citations to extensions. The worked example is regenerated from the converter.
- `docs/carin-dic-reconciliation.md`: the whole SBC InsurancePlan profile is ballot-stage, not only the three merged changes. The doc now spells out the qualifier mapping for designation and modality tiers and updates the worked example (the `IN` row carries no qualifier). It adds notes on pharmacy `deductible_ref`, text-only limit types and periods, and the missing home health code.
- `docs/roadmap.md`: item 4 updated.

## Pharmacy module [0.2.1] – DRAFT (2026-09-04)

Additive patch to the draft pharmacy module (`modules/pharmacy/v0.2.1/`). v0.2.0 documents validate unchanged.

### Added

- `carrier_formulary_document` on `pharmacy.formulary_reference.data_sources[].source_type` — a carrier-published formulary document: medication guide, prior-authorization program list, program drug list, or pharmacy policy bulletin. Identify the document with `source_url` and `file_date`. Motivation: employer group plans have no CMS machine-readable formulary file; their drug-to-tier placement, utilization-management flags and indication rules are published only in carrier documents, and the v0.2.0 enum had no value for that origin.
- A `description` on `source_type` defining every value.

## [1.2.0] – DRAFT (2026-07-02)

Backward-compatible minor release, in draft. Existing v1.0.0 and v1.1.0 documents continue to validate against v1.2.0 unchanged. Origin: reconciliation of the three `InsurancePlan` changes merged into the HL7 CARIN Digital Insurance Card IG on June 25, 2026 (FHIR-57525 multi-tier cost sharing, FHIR-57526 deductible applicability, FHIR-57527 structured benefit limitation). Full analysis and field-by-field mapping: `docs/carin-dic-reconciliation.md`.

### Added

- **Network-tier classification** (from FHIR-57525)
  - `tier_class` (string, nullable, default `"network"`) on `network_tiers[]` items — distinguishes an actual provider network (`network`) from a cost-sharing designation within one network (`cost_designation`, e.g. a carrier's "Value Choice" rate) and from a delivery channel (`modality`, e.g. virtual care). Recommended values, not enum-enforced. Absent means `network`, the pre-v1.2.0 meaning.
  - `parent_tier_id` (string, nullable) on `network_tiers[]` items — for designation/modality tiers, the network tier they live within.
  - `provider_set` (object, nullable: `name` required; `description`, `reference` optional) on `network_tiers[]` items — the set of providers a cost designation applies to, joinable to a provider directory (e.g. a Plan-Net Organization). Maps to the CARIN `CostAppliesToNetwork` extension.
- **Limit enhancements** (from FHIR-57527)
  - `raw_text` (string, nullable) on `benefits[].limits[]` items — verbatim limitation text from the source document. Maps to the CARIN `BenefitLimitation.limitText`.
  - `limits[].period` description now recommends `per_plan_year`, `per_calendar_year`, `per_benefit_period`, `per_lifetime` (legacy `per_year`, `per_episode` remain valid), aligning with the CARIN Limit Period value set.
- **Vocabulary updates (non-normative, apply to all schema versions)**
  - `vocabularies/canonical-benefits.json`: added UnitedHealthcare's descriptor-style
    drug-tier phrasings ("Tier 1 - Your Lowest-Cost Option", "Tier 2/3 - Your
    Midrange-Cost Option", "Tier 4 - Additional High-Cost Options") to the aliases and
    `sbc_label_patterns` of `generic_drugs`, `preferred_brand_drugs`,
    `nonpreferred_brand_drugs`, and `specialty_drugs`. Found while regenerating the
    example corpus: UHC SBCs name drug tiers without the words "generic"/"brand", so
    label-driven mappers missed every prescription-drug row.
- **Documentation**
  - `docs/carin-dic-reconciliation.md` — reconciliation of the three merged CARIN Digital Insurance Card IG changes into BPS, with field-by-field mappings.

### Not changed (already covered)

- Per-cost-share deductible applicability (FHIR-57526) was already expressed by `cost_shares[].applies_to_deductible` (since v1.0.0); reconciled as a mapping note only.
- Typed limits (FHIR-57527's `limitType` / `limitValue` / `limitPeriod`) were already expressed by `limits[].type` / `value` / `period` (since v1.0.0).

### Backward compatibility

- All v1.1.0 required fields remain required in v1.2.0; no field types change; all additions are optional.
- All seven carrier examples validate unchanged against both v1.1.0 and the v1.2.0 draft.
- `additionalProperties: false` boundaries are respected.

### Schema URL

- v1.2.0 draft: `https://benefitplanstandard.org/schema/v1.2.0/benefit-plan.schema.json`
- v1.1.0 remains the current released version.

## [1.2.0] – DRAFT (2026-09-20), Medicare Advantage additions

Second additive block in the v1.2.0 draft. Every addition below is optional, so a document that validated against the draft on July 2 validates unchanged. Origin: two 2026 CMS Summary of Benefits documents read end to end on September 16, 2026, the SCAN Classic (HMO) Summary of Benefits for Los Angeles County and the Humana Gold Plus H1036-025 (HMO) Summary of Benefits, mapped construct by construct against the schema. Fourteen constructs had no home in the standard; twelve are added here. Full analysis, page evidence and verification record: `docs/medicare-advantage-notes.md`. Field-by-field proposal: `docs/medicare-advantage-schema-proposal.md`.

### Added

- **Plan identity**
  - `plan_identifiers` (array, optional) at top level, each entry carrying `system` (required), `value` (required) and `source` (string, nullable). Closes gap G1. Recommended systems: `cms_contract_plan_segment`, `cms_contract_id`, `cms_pbp_id`, `hios_id`. Motivation: Humana prints its contract and plan number in the page 1 title and in every page header, while the SCAN Summary of Benefits prints no contract and plan number for either of its plans, so that value has to come from a public CMS plan listing and `source` records where. Distinct from `plan_id`, which stays a document-local readable slug.
  - `service_area` (object, nullable: `state`, and `counties[]` of `name` and `fips`) at top level. Closes gap G2. Motivation: Medicare Advantage plans are sold by county. Humana page 1 lists Hernando, Hillsborough, Pasco and Pinellas counties in Florida, and SCAN pages 1 and 17 name Los Angeles County. Neither document prints a county FIPS code, so `fips` is nullable.
  - `premium` (object, nullable: `amount` required, plus `currency`, `period`, `notes`) and `part_b_premium_reduction` (object, nullable: `amount` nullable, plus `period`, `notes`) at top level. Closes gap G3. Motivation: the Summary of Benefits leads with the monthly premium (SCAN page 3, Humana page 4), while the ACA SBC leaves the premium out by design, which is why the standard never had a field for it. Humana page 4 also prints a Part B premium reduction as a qualified value, so `amount` is nullable there and the printed wording goes in `notes` rather than being reduced to a number.
- **Pharmacy accumulators**
  - `pharmacy` (object, optional) at top level, carrying `deductible` (with `applies_to_tiers`), `out_of_pocket_max` and `coverage_stages[]`, together with `deductible_ref` (string, nullable) on `benefits[].network_cost_shares[].cost_shares[]` items. Closes gap G4. Motivation: a Medicare Advantage plan with drug coverage runs two sets of accumulators, and core had one. The Part D deductible is scoped to drug tiers (SCAN page 8 charges the full cost of Tier 3 through Tier 5 drugs until the member has paid $250; Humana pages 4 and 10 set $615 for Tier 4 and Tier 5), and the Part D out-of-pocket threshold is separate from the medical maximum ($2,100 in both plans, SCAN page 9 and Humana page 11). `deductible_ref` says which deductible a step's `applies_to_deductible` refers to, with `medical` and `pharmacy` recommended; absent or null means the medical deductible, the pre-v1.2.0 reading. The three shapes are inlined from the draft pharmacy module v0.2.1 and are a strict subset of it, so a document valid under core's `pharmacy` is valid under the module's.
- **Cost-share enhancements**
  - `unit_range` (object, nullable: `from` required, `to` nullable) on `cost_shares[]` items. Closes gap G5. Motivation: Humana's copay changes with the day of the stay (page 4 prices inpatient days 1 to 6 at $50 per day and days 7 to 90 at $0 per day; page 9 prices skilled nursing days 1 to 20 at $0 per day and days 21 to 100 at $160 per day). Previously the range sat in `notes`, so a reader had to parse prose to price day 10. The unit itself stays in `basis`; `unit_range` carries only the bounds, so the two cannot disagree.
  - `max_amount` and `max_basis` for caps, and `amount_min`, `amount_max`, `rate_min`, `rate_max` for ranges (all nullable) on `cost_shares[]` items. Closes gap G6. Motivation: where a document prints a cap or a range, no number could go where the document puts one, so the value stayed in `notes`. Caps: SCAN page 7 caps Part B insulin furnished through durable medical equipment at $35 for a one-month supply, and Humana page 11 pairs a coinsurance with a cap in most cells of its insulin grid. Ranges: SCAN page 7 prices Part B drugs as a range of the Medicare-approved amount, and SCAN page 5 prices comprehensive dental by category as dollar ranges. The Kaiser SBC example has the same cap problem, its specialty tier reading "20% coinsurance up to $250 / prescription", and could now carry it as a `rate` with `max_amount` and `max_basis`; that example is not edited in this release.
- **Benefit-level enhancements**
  - `coverage_basis` (string, nullable) on `benefits[]` items, recommended values `medicare_covered`, `supplemental_mandatory`, `supplemental_optional`. Closes gap G7. Motivation: the main Medicare Advantage axis is which program pays for a benefit, and `benefit_type` names the service domain instead. Both documents split each benefit area into a Medicare-covered row and a supplemental one: SCAN labels its supplemental rows non-Medicare-covered or routine on pages 4 through 7, and Humana labels its mandatory supplemental benefits on pages 7 and 8 with the codes HER692, DENF33 and VIS848. SCAN's optional dental package at $55 a month (page 16) motivates the third value. Absent or null means the document does not make the distinction, the pre-v1.2.0 reading.
  - `alternative_group` (string, nullable) on `benefits[]` items. Closes gap G10. Motivation: Humana page 8 prices eyewear as a $300 allowance or, alternatively, two pairs of select eyeglasses per year at no cost. Modeled as two benefits sharing one group identifier, so a consumer that adds benefits up counts at most one per group instead of both.
  - `source_references` (array) on `benefits[]` items, with the item shape factored into `$defs/source_reference` and referenced from both the plan-level and the new benefit-level list. Closes gap G14. Motivation: with 71 and 72 benefit rows, binding an excerpt to the benefit it evidences by position in one plan-level list is fragile. The plan-level refactor is validation-identical to the previous inline definition, so no document's result changes.
  - `moop_applicability` on `benefits[]` items: an explicit null is now authoritative and means the source document does not state whether the benefit counts toward the maximum out-of-pocket, so a consumer must treat it as unknown rather than fall back to the `applies_to_moop` default. Closes gap G8. Description-only change; the field's type and the boolean `applies_to_moop` are untouched, and an absent field keeps its pre-v1.2.0 meaning of `plan_default`. Motivation: SCAN page 3 excludes prescription drugs from the maximum without saying whether Part B drugs are included, so the page 7 Part B rows are recorded as not stated rather than counted.
- **Limit enhancements**
  - `carryover` (string, nullable) on `benefits[].limits[]` items, recommended values `none`, `next_period`, `within_year`. Closes gap G9. Motivation: both plans give a $150 quarterly over-the-counter allowance and differ on what happens to the unused balance. SCAN page 13 carries it into the next quarter but not the next year, and Humana page 14 lets it expire at the end of the quarter. The difference is now data rather than prose.
  - `scope` and `shared_limit_id` (string, nullable) on `limits[]` items, plus `per_12_months` added to the recommended values of `limits[].period`. Closes gap G11 and extends the limit-scope open item in `docs/carin-dic-reconciliation.md` section 5. Motivation: `scope` is the entity a limit counts against, distinct from `type`, the unit counted, as in Humana page 7 allowing one hearing aid per ear per year. `shared_limit_id` marks one count spread across several benefits: SCAN pages 12 and 13 give routine acupuncture and routine chiropractic 30 visits per year combined, and SCAN page 4 prints a single hearing aid limit over a row that prices two grades, so without it a program that sums limits doubles them. `per_12_months` is a rolling window, which is what SCAN means by "every 12 months" on pages 4 and 6, as distinct from a calendar or plan year.
- **Vocabulary (non-normative, applies to all schema versions)**
  - `vocabularies/categories.json`: twelve category codes added for benefit areas the Summary of Benefits prices and the SBC does not (`HEARING`, `DENTAL`, `VISION`, `PART_B_DRUGS`, `PODIATRY`, `TRANSPORTATION`, `OVER_THE_COUNTER`, `MEALS`, `IN_HOME_SUPPORT`, `FITNESS`, `PERSONAL_EMERGENCY_RESPONSE`, `MEMBER_SUPPORT`), each with a one-line description.
  - `vocabularies/benefit-types.json`: new file, the recommended vocabulary for `benefits[].benefit_type`, which had none. It carries the seven values the schema field description already recommends plus `hearing` and `non_clinical`, the second a stopgap name for transportation, meals, in-home support, fitness, a personal emergency response system and member support, which neither source document groups under a collective term.
- **Examples**
  - `examples/scan_example.json` and `examples/humana_example.json`, the first two Medicare Advantage examples, with their source documents added to `examples/sources/`. Both are keyed by hand from their Summary of Benefits and verified value by value against the cited pages, and both validate against the v1.2.0 draft only.
- **Documentation**
  - `docs/medicare-advantage-notes.md`: how the two documents differ from the SBC, the fourteen gaps, how each example was built, and the verification record.

### Deferred

- **G12, optional supplemental packages (riders).** A `riders[]` array carrying a name, a premium and the benefits that apply only when a member buys the package. SCAN's optional dental package at $55 a month (page 16) is the motivating case. Not in this release, and left out of both examples on purpose.
- **G13, population-specific cost sharing.** A marker on a cost-share set for populations with different cost sharing, such as Extra Help replacing the Part D amounts for members who qualify (Humana page 12). Not in this release, and left out of both examples on purpose.

### Not changed

- `schema/v1.0.0/benefit-plan.schema.json` and `schema/v1.1.0/benefit-plan.schema.json` are untouched. Released versions are frozen.
- Every v1.0.0 and v1.1.0 document validates against v1.2.0 unchanged. Every addition above is optional, no existing field changes type or requiredness, and the `additionalProperties: false` boundaries only gain the new keys. Evidence: the eight SBC examples (`aetna`, `aetna_ppo5000`, `ambetter`, `bluecross`, `cigna`, `gatorcare`, `kaiser`, `united`) are not edited in this release and pass `scripts/validate.js` against both v1.1.0 and the v1.2.0 draft with the same result as before these additions, exit 0 for each file and one advisory vocabulary warning in total (`cigna`, `plan_type` "OAP").

## [1.1.0] – 2026-05-21

Backward-compatible minor release. Existing v1.0.0 documents continue to validate against v1.1.0 unchanged.

### Added

- **Plan identity**
  - `plan_year` (integer) at top level — useful when `effective_date` is absent or when grouping plans across years.
  - `coverage_period` object (`start_date`, `end_date`) at top level — captures the coverage window explicitly, which may differ from `effective_date` / `expiry_date`.
  - `market` (string) at top level — market segment (individual, small_group, large_group, medicare_advantage, etc.). See `vocabularies/markets.json`.
- **Accumulator enhancements**
  - 4 new out-of-network accumulator slots: `oon_individual_deductible`, `oon_family_deductible`, `oon_individual_oop_max`, `oon_family_oop_max`. Closes the v1.0.0 gap where PPO plans with separate in/out-of-network deductibles and OOP maxes could not be fully represented.
  - `period` field on every accumulator (e.g. `"per_calendar_year"`, `"per_plan_year"`).
  - `network_tier` field on every accumulator for explicit network scope.
  - `embedded` boolean for family-level accumulators (member-level embedded sub-deductibles/maxes).
  - `applies_to` field is now available on OOP max accumulators (previously only on deductibles).
- **Benefit-level enhancements**
  - `benefit_type` discriminator on `benefits[]` items — enables future modules (pharmacy, dental, vision, behavioral_health) to share the same schema with a discriminator. Default: `"medical"`.
  - `canonical_key` (string) on `benefits[]` items — machine-readable canonical identifier. See `vocabularies/canonical-benefits.json` for the recommended vocabulary of 100 canonical keys.
  - `raw_label` (string, nullable) on `benefits[]` items — optional verbatim label from the source document for traceability.
- **Cost-share enhancements**
  - `notes` field on `benefits[].network_cost_shares[].cost_shares[]` items. Fixes a known issue in the v1.0.0 SCAN example that placed `notes` here but would have failed `additionalProperties: false`.
- **Recommended vocabularies** (new top-level `vocabularies/` directory)
  - `canonical-benefits.json` — 100 canonical benefit identifiers across 13 categories.
  - `categories.json` — recommended uppercase snake_case category codes.
  - `markets.json` — recommended market codes.
  - `plan-types.json` — recommended plan-design codes.
- **Repository hygiene**
  - `LICENSE` file (MIT) added to the root.
  - `.gitattributes` to normalize line endings across platforms.
- **Documentation**
  - `docs/fhir-alignment.md` — mapping of BPS to FHIR R4 `InsurancePlan`, including the `InsurancePlan` ↔ BPS field-by-field crosswalk, gaps, and how to round-trip.

### Fixed

- `examples/scan_example.json` — removed `notes` from inside `cost_shares[]` items. The text was preserved by merging into the parent `network_cost_shares[].notes` field. (The same `notes` field is now formally defined on `cost_shares[]` in v1.1.0, so future examples may use it directly.)

### Backward compatibility

- All v1.0.0 required fields remain required in v1.1.0.
- All v1.0.0 optional fields remain present with the same types.
- All additions are optional and `additionalProperties: false` boundaries are respected.
- A document declaring `"schema_version": "1.0.0"` validates against the v1.1.0 schema without changes.

### Schema URL

- v1.1.0 canonical: `https://benefitplanstandard.org/schema/v1.1.0/benefit-plan.schema.json`
- v1.0.0 remains available at: `https://benefitplanstandard.org/schema/v1.0.0/benefit-plan.schema.json`

## [1.0.0] – 2026-05-21

### Added

- Initial release of the canonical schema (`schema/v1.0.0/benefit-plan.schema.json`).
- Base repository structure with example documents, modules directory placeholder, and governance documentation.
- Documentation stubs for changelog, roadmap, and governance.
