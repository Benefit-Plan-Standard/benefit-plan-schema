# 📦 Benefit Plan Standard: JSON Schema  
The canonical, vendor-neutral JSON Schema for representing U.S. health insurance benefit plans in a consistent, machine-readable format.

<p align="left">
  <a href="https://benefitplanstandard.org">
    <img src="https://img.shields.io/badge/Documentation-Live-blue?style=for-the-badge" />
  </a>
  <img src="https://img.shields.io/badge/Schema-v1.2.0-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Stable-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Draft-v1.3.0--draft.1-orange?style=for-the-badge" />
  <img src="https://img.shields.io/github/license/Benefit-Plan-Standard/benefit-plan-schema?style=for-the-badge" />
</p>

---

## 🔎 Quick Links

- Documentation: https://benefitplanstandard.org  
- Canonical schema file (current, v1.2.0): `schema/v1.2.0/benefit-plan.schema.json`, and `schema/v1.2.0/formulary.schema.json` for a drug list that many plans share; tagged `v1.2.0`, after 9 published drafts tagged `v1.2.0-draft.1` through `v1.2.0-draft.9`  
- Draft (v1.3.0 draft 1, 2026-11-27): `schema/v1.3.0/benefit-plan.schema.json`, 4 optional accumulator slots for an amount that covers both networks together (`combined_individual_deductible`, `combined_family_deductible`, `combined_individual_oop_max`, `combined_family_oop_max`), and `schema/v1.3.0/formulary.schema.json`, which is v1.2.0's; tags `v1.3.0-draft.N`. The importers write it, and `scripts/validate.js` checks against it by default  
- Previous schemas: v1.1.0, `schema/v1.1.0/benefit-plan.schema.json`, and v1.0.0, `schema/v1.0.0/benefit-plan.schema.json`  
- Example plans: `examples/`, 22 plans: 10 read from plan documents, 5 imported from the CMS Marketplace public use files, 7 from the CMS PBP files (5 Medicare Advantage plans with drug coverage and 2 stand-alone Part D plans)  
- Vocabularies (canonical benefits, categories, markets, plan types): `vocabularies/`  
- FHIR alignment: `docs/fhir-alignment.md`  
- FHIR InsurancePlan converter (CARIN SBC profile): `scripts/to-insuranceplan.js`, spec `docs/specs/insuranceplan-converter.md`  
- Importer from the CMS Marketplace public use files: `scripts/from-marketplace-puf.js`, spec `docs/specs/marketplace-puf-importer.md`, 5 examples in `examples/*.puf.json` and their Bundles in `examples/fhir-puf/`  
- Importer from the CMS Medicare Advantage Plan Benefit Package files: `scripts/from-pbp.js`, spec `docs/specs/pbp-importer.md`, with the Part D sections and stand-alone Part D plans in `docs/specs/pbp-part-d-mapping.md`; 7 examples in `examples/*.pbp.json` and the Bundles of the 5 Medicare Advantage ones in `examples/fhir/`  
- Medical MVP technical specification for the CMS Health Tech Ecosystem Real-Time Benefits workgroup: `docs/specs/rtb-medical-mvp/` (the specification, the data dictionary and the crosswalk to the SBC InsurancePlan profile, version 0.3.9)  
- Segment tool for Medicare Advantage plans (county to segment): `scripts/pbp-segment.js`  
- Pledgee publishing, the release layout and index the specification describes: `scripts/publish-fhir.js --pledgee <root>`  
- Completeness count against the specification: `scripts/rtb-completeness.js`  
- The 10 document-derived examples and the 5 PBP examples as FHIR InsurancePlan: `examples/fhir/`, the 15 published at https://benefitplanstandard.org/fhir/index.json  
- CARIN Digital Insurance Card reconciliation: `docs/carin-dic-reconciliation.md`  
- Modules: `modules/README.md`  
- Governance: `docs/governance.md`  
- Adopters on record: `ADOPTERS.md`  
- Roadmap: `docs/roadmap.md`  
- Changelog: `docs/changelog.md`  

---

## 📘 Overview

The **Benefit Plan Standard (BPS)** defines a normalized, machine-readable structure for health insurance plan benefits across U.S. carriers.  
It is designed to support:

- Interoperability  
- Regulatory and transparency initiatives  
- Analytics and automation  
- Standardized terminology  
- Consistent cross-carrier comparison  

This repository contains:

- The **canonical JSON Schema (v1.2.0)**, backward-compatible with v1.1.0 and v1.0.0, and the **v1.3.0 draft**, backward-compatible with v1.2.0  
- 22 example plans: 10 read from plan documents across 9 carriers, 5 imported from the CMS Marketplace public use files, 7 from the CMS PBP files (5 Medicare Advantage, 2 stand-alone Part D)  
- Recommended vocabularies (canonical benefits, categories, markets, plan types)  
- FHIR R4 `InsurancePlan` alignment guide  
- A converter from BPS to FHIR R4 `InsurancePlan` in the CARIN Digital Insurance Card SBC InsurancePlan profile (STU 2 ballot), with the 10 examples converted and validated  
- Two importers from CMS public files (Marketplace public use files, Medicare Advantage Plan Benefit Package files)  
- The medical MVP technical specification for the CMS Health Tech Ecosystem Real-Time Benefits workgroup, with its data dictionary and its crosswalk to the SBC InsurancePlan profile  
- Module definitions (pharmacy, behavioral health, dental/vision, etc.)  
- Governance guidelines and roadmap  

For complete documentation, visit:  
👉 https://benefitplanstandard.org

---

## 📁 Repository Structure

```text
schema/
  ├── v1.0.0/
  │   └── benefit-plan.schema.json
  ├── v1.1.0/
  │   └── benefit-plan.schema.json
  ├── v1.2.0/
  │   ├── benefit-plan.schema.json   ← current release (tag v1.2.0; its 9 drafts are tags v1.2.0-draft.N)
  │   └── formulary.schema.json      ← since draft 9: a drug list written once for the plans that share it
  └── v1.3.0/
      ├── benefit-plan.schema.json   ← draft 1: the combined in- and out-of-network accumulator slots
      └── formulary.schema.json      ← v1.2.0's, with its own $id
docs/
  ├── carin-dic-reconciliation.md
  ├── changelog.md
  ├── fhir-alignment.md
  ├── governance.md
  ├── medicare-advantage-notes.md
  ├── medicare-advantage-schema-proposal.md
  ├── provider-directory-schema-proposal.md
  ├── roadmap.md
  └── specs/
      ├── insuranceplan-converter.md     ← the FHIR converter spec
      ├── marketplace-puf-importer.md    ← the CMS Marketplace public use files importer spec
      ├── marketplace-puf-parse-report.md
      ├── marketplace-puf-vs-sbc-flblue-505.md
      ├── pbp-importer.md                ← the CMS Medicare Advantage PBP importer spec
      ├── pbp-part-d-mapping.md          ← its Part D sections and stand-alone Part D plans
      ├── pbp-part-d/profile/            ← the profile of the CY 2027 Part D files the mapping counts from
      ├── pbp-record-layout-notes.md
      ├── pbp-sob-checks/                ← expectations from the CMS Summary of Benefits, 1 per checked plan
      ├── puf-sbc-checks/                ← expectations from the carrier's SBC, 1 per checked Marketplace plan
      └── rtb-medical-mvp/               ← the medical MVP technical specification for the RTB workgroup
          ├── README.md                  ← the specification
          ├── data-dictionary.md         ← generated by scripts/build-rtb-dictionary.js
          ├── carin-crosswalk.md         ← generated by scripts/build-rtb-crosswalk.js
          ├── shall-should.json          ← the SHALL and SHOULD assignments
          └── carin-mapping.json         ← the crosswalk's source
examples/
  ├── README.md
  ├── *_example.json                 ← 10 plans read from plan documents (aetna, aetna_ppo5000, ambetter, bluecross, cigna, gatorcare, humana, kaiser, scan, united)
  ├── *.puf.json                     ← 5 plans imported from the CMS Marketplace public use files
  ├── *.pbp.json                     ← 7 plans imported from the CMS PBP files: 5 Medicare Advantage, 2 stand-alone Part D
  ├── fhir/                          ← the 10 document-derived and the 5 PBP plans as FHIR InsurancePlan Bundles, plus VALIDATION.md
  ├── fhir-puf/                      ← the 5 Marketplace plans as FHIR Bundles
  └── sources/                       ← the source PDF each document-derived example comes from
fhir/
  ├── carin-sbc-crosswalk.json       ← BPS canonical keys to CARIN SBC benefit codes
  ├── marketplace-puf-crosswalk.json ← Marketplace PUF benefit names to canonical keys
  ├── pbp-crosswalk.json             ← PBP service categories to canonical keys
  └── definitions/                   ← BPS extension StructureDefinitions and CodeSystem (scripts/build-fhir-definitions.js)
scripts/
  ├── validate.js                    ← schema and vocabulary validation
  ├── to-insuranceplan.js            ← BPS to FHIR InsurancePlan converter
  ├── from-marketplace-puf.js        ← CMS Marketplace public use files to BPS importer
  ├── from-pbp.js                    ← CMS Medicare Advantage PBP files to BPS importer
  ├── pbp-segment.js                 ← county to segment lookup for a Medicare Advantage plan
  ├── pbp-sob-check.js               ← checks an imported plan against its Summary of Benefits
  ├── puf-parse-report.js            ← parse report over a Marketplace plan year
  ├── rtb-completeness.js            ← completeness count against the medical MVP specification
  ├── build-rtb-dictionary.js        ← writes docs/specs/rtb-medical-mvp/data-dictionary.md
  ├── build-rtb-crosswalk.js         ← writes docs/specs/rtb-medical-mvp/carin-crosswalk.md
  ├── build-rtb-docx.js              ← writes the Word copies of the specification into dist/ (git-ignored)
  ├── build-fhir-definitions.js      ← writes fhir/definitions/
  ├── publish-fhir.js                ← copies the example Bundles to the site, or with --pledgee writes a pledgee's release index
  ├── publish-schema.js              ← copies the schema files to the site
  └── *.test.js                      ← node --test
test/
  └── fixtures/
      ├── pbp/                       ← rows of the 7 PBP golden plans, for scripts/from-pbp.test.js
      ├── pbp-segment/               ← PlanArea and PlanRegionArea cuts, for scripts/pbp-segment.test.js
      └── validate/                  ← 1 document per pharmacy warning, for scripts/validate.test.js
vocabularies/
  ├── canonical-benefits.json        ← v1.4.0, 124 keys
  ├── categories.json              ← v1.3.0, 39 codes
  ├── markets.json                   ← v1.2.0, 13 codes
  ├── plan-types.json
  └── README.md
modules/
  ├── README.md
  └── pharmacy/
      ├── v0.2.0/
      ├── v0.2.1/
      ├── v0.2.2/
      └── v0.2.3/                    ← pharmacy module, draft, with its own README; copied into the v1.2.0 core (v0.2.1 at draft 6, v0.2.2 at draft 7, v0.2.3 at draft 9)
ADOPTERS.md                          ← adopters on record under the release rule
LICENSE
```

---

## 📐 Versioning Policy

The schema follows **semantic versioning**:

- **MAJOR** → Breaking changes  
- **MINOR** → Backward-compatible additions  
- **PATCH** → Fixes & clarifications  

Current version: **v1.2.0** (backward-compatible with v1.1.0 and v1.0.0), released on 2026-11-13

Drafts: v1.2.0 was published as 9 drafts before its release, each a git tag on this repository (`v1.2.0-draft.1` through `v1.2.0-draft.9`), so any draft can still be checked out by its tag; the release is tagged `v1.2.0`. Under the release rule in `docs/governance.md`, a draft becomes final after at least one independent adopter and the reference implementation, HealthPlanAPI, implement and validate it; both are on record in `ADOPTERS.md`. v1.2.0 was released under the earlier rule, two independent adopters.

Next version: **v1.3.0**, a draft. Draft 1 (2026-11-27, tag `v1.3.0-draft.1`) adds 4 optional accumulator slots for an amount that counts what a member pays in and out of network together, and the value `combined` for `deductible_ref` and `moop_ref`; nothing in v1.2.0 changes meaning, and a v1.2.0 document is valid against it. The unreleased 1.2.1 importer changes ship in it ([`docs/changelog.md`](docs/changelog.md), with the migration guidance). The importers write v1.3.0 documents, and `scripts/validate.js` checks against v1.3.0 when no `--schema` is given.

Validation uses:

- **JSON Schema Draft 2020-12**  
- Ajv v8+ or any compatible implementation  

Include `$schema` or configure your validator to load this canonical schema.

---

## 📄 Example Plans

Example normalized files are provided in:

```
/examples
```

These examples demonstrate how real-world plan documents (the SBC and the CMS Summary of Benefits) map into the standardized model. See [`examples/README.md`](examples/README.md).

The eight SBC examples (`aetna`, `aetna_ppo5000`, `ambetter`, `bluecross`, `cigna`, `gatorcare`, `kaiser`, `united`) are generated from the source Summary of Benefits and Coverage documents and verified value by value against them. `gatorcare_example.json` also carries its pharmacy SBC, with fields of the v1.2.0 draft, so it validates against that draft only. The two Medicare Advantage examples (`scan_example.json` and `humana_example.json`) are different: they are read from their CMS Summary of Benefits documents, verified value by value against the cited pages, and they use fields added in the v1.2.0 draft, so they validate against that draft only. See `docs/medicare-advantage-notes.md`.

The Marketplace public-file example set is 5 files (`*.puf.json`), written by `scripts/from-marketplace-puf.js` from the CMS Marketplace Plan Attributes and Benefits and Cost Sharing files, with no PDF read; the plans and their FHIR Bundles in `examples/fhir-puf/` are listed in [`examples/README.md`](examples/README.md).

The Medicare Advantage public-file example set is 7 files (`*.pbp.json`), written by `scripts/from-pbp.js` from the CMS Plan Benefit Package (PBP) Benefits files for 2027, with no PDF read: 5 Medicare Advantage plans, each with its Part D benefit, and 2 stand-alone Medicare Prescription Drug Plans. The plans and the FHIR Bundles of the 5 in `examples/fhir/` are listed in [`examples/README.md`](examples/README.md); the 2 Part D plans are not converted, because the SBC InsurancePlan profile describes a medical plan.

---

## 🧪 Schema-Level Validation

The schema enforces:

### ✔ Structural requirements
- Required fields  
- Field types  
- Object/array structure  
- Format constraints (e.g., dates)

> **Note on vocabularies:** the schema deliberately does **not** hard-code the
> controlled vocabularies as enums, so adopters can extend without forking
> (see the field descriptions, e.g. `benefit_type`, `market`). Vocabulary
> conformance is a second, advisory layer checked against the published lists
> in [`/vocabularies`](vocabularies/); see **Validating a plan** below.

### ✔ Core benefit model consistency
- Valid network tier references  
- Required accumulator fields  
- Proper use of cost-share fields (copay, coinsurance, etc.)  

### ✔ Allowed field formats  
- Monetary values  
- Percentages  
- Identifiers  
- Metadata fields  

---

### ⚠️ What This Repository Does *Not* Provide

To remain vendor-neutral, this repository **does not** include:

- PDF/SBC/EOC ingestion logic  
- AI extraction or OCR models  
- Semantic or interpretation-based validation  
- Proprietary business-rule engines  
- Cross-document reconciliation logic  

These are implementation-specific choices that depend on downstream systems.  
This repository strictly defines the **open schema**, not ingestion behavior.

---

## 🔌 Usage

### Validating a plan: two layers

Validation of a Benefit Plan Standard file has two layers:

1. **Schema validation (normative).** Structure, required fields, and types,
   checked with any JSON Schema Draft 2020-12 validator. Pass or fail.
2. **Vocabulary conformance (advisory).** The values of `category`,
   `canonical_key`, `market`, and `plan_type` compared against the published
   vocabularies in [`/vocabularies`](vocabularies/). Warnings, not failures,
   because the vocabularies are non-normative and extensible.

Since the v1.2.0 draft 6 the script also warns, and never fails, when a pharmacy module field such as `day_supply` is on a benefit whose `benefit_type` is not `pharmacy`, or when a `formulary_tier_id`, `pharmacy_network_id` or `coverage_stage_id` names an id that the document's `pharmacy` object does not define.

The included script runs both:

```bash
npm install ajv ajv-formats     # one time

node scripts/validate.js examples/aetna_example.json
# PASS  examples/aetna_example.json — valid against schema/v1.3.0/benefit-plan.schema.json
#       vocabulary: all category/canonical_key/market/plan_type values are canonical

node scripts/validate.js myplan.json                    # your own file
node scripts/validate.js --no-vocab myplan.json         # layer 1 only
node scripts/validate.js --strict-vocab myplan.json     # vocabulary warnings also fail
node scripts/validate.js --schema schema/v1.2.0/benefit-plan.schema.json myplan.json   # the release, v1.2.0
node scripts/validate.js --schema schema/v1.1.0/benefit-plan.schema.json myplan.json   # an earlier version
node scripts/validate.js --schema schema/v1.3.0/formulary.schema.json mylist.json   # a formulary list
```

### Validate a plan file using Ajv CLI

```bash
npm install -g ajv-cli

ajv validate \
  -s schema/v1.2.0/benefit-plan.schema.json \
  -d myplan.json \
  --strict=false
```

### Programmatic validation (Node.js)

```javascript
import Ajv from "ajv";
import addFormats from "ajv-formats";
import fs from "fs";
import schema from "./schema/v1.2.0/benefit-plan.schema.json" assert { type: "json" };

const ajv = new Ajv({ strict: false });
addFormats(ajv);

const validate = ajv.compile(schema);
const plan = JSON.parse(fs.readFileSync("myplan.json", "utf8"));

if (!validate(plan)) {
  console.error(validate.errors);
} else {
  console.log("Valid according to Benefit Plan Standard v1.2.0");
}
```

### Converting a plan to FHIR InsurancePlan

`scripts/to-insuranceplan.js` converts a BPS file (v1.1.0, v1.2.0 or v1.3.0) into a FHIR R4 collection `Bundle` holding one `InsurancePlan` and the `Organization` it references. The `InsurancePlan` targets the CARIN Digital Insurance Card SBC InsurancePlan profile (`sbc-insurance-plan`, package `hl7.fhir.us.insurance-card#2.0.0-ballot`, draft). The converter makes no network calls and keeps no state, and the same input always gives the same output.

```bash
node scripts/to-insuranceplan.js examples/aetna_example.json > aetna.insuranceplan.json
node --test scripts/to-insuranceplan.test.js     # checks output against the files in examples/fhir/
```

The 10 examples and the 5 PBP examples are already converted in [`examples/fhir/`](examples/fhir/) and validate against the CARIN package with 0 errors ([`VALIDATION.md`](examples/fhir/VALIDATION.md)). They are also published as static files:

- Index of all 15: https://benefitplanstandard.org/fhir/index.json
- One plan, for example: https://benefitplanstandard.org/fhir/InsurancePlan/aetna-ppo-1500-80-50.json
- Docs page: https://benefitplanstandard.org/docs/specification/fhir-insuranceplan

Two limits to know. The SBC benefit category binding has 29 codes, so benefits outside them (home health care, and most Medicare Advantage benefits) are listed by name in a `bps-unmapped-benefit` extension without their cost sharing. And the 8 SBC examples carry page references at the plan level only. The mapping, including what is lossy, is in [`docs/specs/insuranceplan-converter.md`](docs/specs/insuranceplan-converter.md).

### Importers

The two importers and the converter in one diagram, with every command from download to validation: https://benefitplanstandard.org/docs/specification/data-flow

`scripts/from-marketplace-puf.js` reads the CMS Health Insurance Exchange public use files (Plan Attributes PUF, Benefits and Cost Sharing PUF and Network PUF) and writes one BPS v1.3.0 document per plan (v1.2.0 until the 1.3.0 draft 1), with the plan's combined in- and out-of-network amounts in the combined slots; the FHIR converter above reads that output unchanged. The public files are not in the repository: download them into `data/puf/<year>/` (git-ignored). Benefit names map to canonical keys through `fhir/marketplace-puf-crosswalk.json`; a cost-share string the parser cannot read stops the import instead of being guessed. Spec: [`docs/specs/marketplace-puf-importer.md`](docs/specs/marketplace-puf-importer.md); examples: `examples/*.puf.json`.

```bash
node scripts/from-marketplace-puf.js --year 2026 --issuer 40220 --state TX          # list an issuer's plans
node scripts/from-marketplace-puf.js --year 2026 --plan 40220TX0080024-01 --out plan.json
node --test scripts/from-marketplace-puf.test.js
```

`scripts/from-pbp.js` reads the CMS Medicare Advantage Plan Benefit Package (PBP) Benefits files and writes one BPS v1.3.0 document per plan (v1.2.0 until the 1.3.0 draft 1), with a deductible that applies in both networks and the combined maximum in the combined slots; the FHIR converter above reads that output unchanged (it maps the point-of-service tier of HMO-POS plans to out-of-network with a text-only qualifier). Since October 24, 2026 it also reads the Part D files: a Medicare Advantage plan with drug coverage gets its `pharmacy` object (deductible, out-of-pocket threshold, coverage stages, formulary tiers, pharmacy networks) and 1 Part D benefit per tier, pharmacy network and day supply, and a stand-alone Medicare Prescription Drug Plan gets a document of its own ([`docs/specs/pbp-part-d-mapping.md`](docs/specs/pbp-part-d-mapping.md)). The converter lists the Part D benefits as unmapped and does not convert a stand-alone Part D plan. The PBP files are not in the repository: download them into `data/pbp/<year>/` (git-ignored). Service categories map to canonical keys through `fhir/pbp-crosswalk.json`; a value the reader cannot read stops the import instead of being guessed. The test runs on the golden plans' rows committed in `test/fixtures/pbp/`, so it needs no download. Spec: [`docs/specs/pbp-importer.md`](docs/specs/pbp-importer.md); examples: `examples/*.pbp.json`.

```bash
node scripts/from-pbp.js --year 2027 --contract H2406                                # list a contract's plans
node scripts/from-pbp.js --year 2027 --plan H2406-013-000 --out plan.json
node --test scripts/from-pbp.test.js
```

`scripts/from-partd-formulary.js` (since the schema 1.2.0 draft 9) reads the CMS monthly public use file "Prescription Drug Plan Formulary and Pharmacy Network Information" and writes the drug lists of Medicare Part D plans: a formulary list (`schema/v1.3.0/formulary.schema.json`, which is v1.2.0's) once for every plan that shares it, with each drug's tier, prior authorization, step therapy, quantity limit and negotiation flag quoting its row, and a plan document that is `scripts/from-pbp.js`'s document for the plan with `pharmacy.formulary_reference` and the plan's own items: the drugs Part D excludes that the plan covers, and drugs covered for named indications only. Every drug's tier is a tier the PBP importer writes for the plan, or, for a Defined Standard plan, for which the PBP files hold no tier rows, a tier of the file's Beneficiary Cost rows. The monthly zip is not in the repository: unzip it into `data/partd-formulary/<release>/txt/` (git-ignored) with a `download.json`; the pharmacy network files in it are not read. The test runs on rows committed in `test/fixtures/partd-formulary/`. Spec: [`docs/specs/partd-formulary-importer.md`](docs/specs/partd-formulary-importer.md); examples: `examples/partd-formulary/`.

```bash
node scripts/from-partd-formulary.js --release 2027_20261008 --plan H2406-013-000 --out plan.json   # 1 plan, its list inline
node scripts/from-partd-formulary.js --release 2027_20261008 --formulary 00027002 --out list.json   # 1 list
node scripts/from-partd-formulary.js --release 2027_20261008 --all --out-dir out/                   # every list and plan, and a report
node --test scripts/from-partd-formulary.test.js
```

### Segments, completeness and pledgee publishing

Three scripts sit beside the importers for the medical MVP. `scripts/pbp-segment.js` gives a Medicare Advantage plan's segment and plan key for a contract, a plan and a county, from an SSA county code or from the county's name and state, read from the PBP files or from a pledgee's `service-areas.json`; its test runs on the cuts in `test/fixtures/pbp-segment/`. `scripts/rtb-completeness.js` counts, for one or more documents, how many of the specification's SHALL items that apply to the plan the document populates. `scripts/publish-fhir.js --pledgee <root>` reads a pledgee's release folders and writes the index and `service-areas.json` the specification describes.

```bash
node scripts/pbp-segment.js --year 2027 --contract H1609 --plan 028 --county 10150
node scripts/pbp-segment.js --year 2027 --contract H1609 --plan 028 --county-name "Duval, FL"
node scripts/rtb-completeness.js                                   # the 10 examples
node scripts/publish-fhir.js --pledgee published/
node --test scripts/pbp-segment.test.js scripts/publish-fhir.test.js
```

### The medical MVP technical specification

[`docs/specs/rtb-medical-mvp/`](docs/specs/rtb-medical-mvp/) holds the medical MVP technical specification for the CMS Health Tech Ecosystem Real-Time Benefits workgroup, a draft for the workgroup and not a workgroup decision: the specification (`README.md`), the data dictionary and the crosswalk to the SBC InsurancePlan profile of the CARIN Digital Insurance Card implementation guide. The dictionary and the crosswalk are generated from `shall-should.json` and `carin-mapping.json`; do not edit them by hand.

```bash
node scripts/build-rtb-dictionary.js --check     # exit 1 if data-dictionary.md on disk differs
node scripts/build-rtb-crosswalk.js --check      # exit 1 if carin-crosswalk.md on disk differs
npm install docx && node scripts/build-rtb-docx.js   # the Word copies, into dist/ (git-ignored)
```

---

## 🤝 Contributing

We welcome contributions from the community.

Please read, in the documentation repository:

- [`CONTRIBUTING.md`](https://github.com/Benefit-Plan-Standard/benefit-plan-docs/blob/main/CONTRIBUTING.md)  
- [`CODE_OF_CONDUCT.md`](https://github.com/Benefit-Plan-Standard/benefit-plan-docs/blob/main/CODE_OF_CONDUCT.md)  

Schema updates must follow the governance model and include example payloads where relevant.

Issues:  
https://github.com/Benefit-Plan-Standard/benefit-plan-schema/issues

Discussions:  
https://github.com/Benefit-Plan-Standard/benefit-plan-docs/discussions

---

## 📄 License

MIT License, open for academic, commercial, and regulatory use.

---

## 🏛 Maintained By

**Benefit Plan Standard Organization**  
https://benefitplanstandard.org
