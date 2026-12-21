# Adopters

An adopter of the Benefit Plan Standard reads or writes the schema in its own production software, and a validation run of what that software reads or writes is the evidence. Under the release rule in [`docs/governance.md`](docs/governance.md) (Releases), a draft becomes final after at least 1 independent adopter and the reference implementation validate it, and this file is the record of both. Contributing code to the Benefit Plan Standard is a separate role; see [`CONTRIBUTING.md`](https://github.com/Benefit-Plan-Standard/benefit-plan-docs/blob/main/CONTRIBUTING.md) in the documentation repository. To be listed, open an [issue](https://github.com/Benefit-Plan-Standard/benefit-plan-schema/issues) or a pull request with the evidence: what the software reads or writes, the version or draft it validates against, and the validation run. The maintainer records in each entry whether the adopter is independent of the maintainer.

## RxCare

- **Who:** RxCare ([rxcare.ai](https://rxcare.ai)), for AidenRx and its broker tools.
- **What it does with the schema:** reads the CMS monthly Part D formulary file into the shape of the pharmacy module v0.2.1, for 2027 Medicare Part D plans.
- **Adopted:** the Benefit Plan Standard 1.2.0 draft, at draft 5, with the pharmacy module v0.2.1.
- **Evidence:** a validation run of Humana Gold Plus Giveback H1036-305 for 2027 against the pharmacy module v0.2.1 schema, October 2026.
- **Validated 1.3.0 draft 1:** a validation run of 47 contract year 2027 Part D plans from RxCare's export, against the tag `v1.3.0-draft.1`, December 2, 2026: valid against core 1.3.0 with the pharmacy module v0.2.3, and against core 1.2.0 with the pharmacy module v0.2.2, with `scripts/validate.js` and RxCare's own JSON Schema checks. 0 errors; 10 advisory plan-type vocabulary warnings, which do not fail validation.
- **Listed:** at the request of RxCare, October 23, 2026.
- **Independence:** no relationship to the maintainer other than the CMS Real-Time Benefits workgroup.

## MyDigiRecords

- **Who:** MyDigiRecords ([mydigirecords.com](https://mydigirecords.com)), for its patient app.
- **What it does with the schema:** reads the CMS Marketplace Plan Attributes file (2026) and the CMS PBP Medicare Advantage files (2027) through the Benefit Plan Standard importers, converts the output to CARIN InsurancePlan with the open converter, and loads both into its production database; the app reads a plan's accumulators and SBC link when a patient connects a card.
- **Adopted:** the Benefit Plan Standard 1.2.0 draft, at draft 6.
- **Evidence:** validation of the importer output against the 1.2.0 schema, 13,764 plans across 10 states, October 2026; no validator or converter flags, warnings included.
- **Listed:** at the request of MyDigiRecords, October 26, 2026; entry confirmed by MyDigiRecords, October 27, 2026.
- **Independence:** no relationship to the maintainer other than the CMS Real-Time Benefits workgroup.

## Reference implementation: HealthPlanAPI

- **Who:** HealthPlanAPI ([healthplanapi.com](https://healthplanapi.com)), a commercial product.
- **Independence:** not independent. It is maintained by the author of the Benefit Plan Standard and is never counted as an independent adopter.
- **What it does with the schema:** imports Benefit Plan Standard documents, stores them, and serves them through its API.
- **Validated 1.3.0 draft 1:** November 27, 2026, on a development build: the 7,195 Medicare documents of contract year 2027 that the Medicare Advantage importer writes at `v1.3.0-draft.1`, read in and written back with 0 values lost, changed or added. 2,633 of them carry a combined slot.
