# UBICA — Universal Biometric Identity and Contextual Authorization Architecture

**Version 3.02 · Working paper · 30 December 2026**

[Read the paper (PDF, 159 pages)](UBICA_v3.02.pdf) · [Download the editable version (DOCX)](UBICA_v3.02.docx) · [Zenodo archive](https://doi.org/10.5281/zenodo.25785636)

How can someone who has lost a wallet and phone regain access to a bank account? UBICA proposes a way to verify identity using selected features of the hands. The identity authority sends the bank a confirmation limited to the intended recipient, purpose and time period. The bank retains its account records and decides whether to authorize the requested action.

## How the proposal works

- **Enrollment.** A supervised session records accessible regions of both hands. Later checks can use a compatible subset of the enrolled features.
- **Verification.** A terminal can request a randomized sequence of hand positions or movements. For critical operations, Temporal Integrity Verification examines the continuity of sensor observations.
- **Authorization.** Each service checks current permissions, transaction details and applicable restrictions. A successful identity check alone cannot authorize a transfer.
- **Recovery.** Alternative procedures address injury, inaccessible sensors, equipment failures and disputed decisions.

## Research status

This conceptual technical and commercial proposal describes four scanner geometries and a plan for independent evaluation. It reports no experimental performance results. Proposed internal anatomical and biomechanical measurements require separate validation for safety, accuracy and practical value.

The repository contains the paper and its editable source. It contains no biometric records or operational software.

## Citation

Nashchubskiy Petrechenko, Oleg (2026). *Universal Biometric Identity and Contextual Authorization Architecture (UBICA)*. Version 3.02. Zenodo. [DOI 10.5281/zenodo.25785636](https://doi.org/10.5281/zenodo.25785636)

Independent Researcher — Valencia, Spain · [ORCID 0009-0008-5465-3038](https://orcid.org/0009-0008-5465-3038)

Related work · [Temporal Integrity Verification (TIV)](https://doi.org/10.5281/zenodo.25052298)

## License

© 2026 Oleg Nashchubskiy Petrechenko. [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). When sharing or adapting the work, credit the author, link to the license and indicate any changes.
