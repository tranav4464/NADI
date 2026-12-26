# Public release scope

This repository is the reviewer-facing, reproducibility-oriented release of NADI.

## Included

- Source code required to inspect the decision framework.
- Canonical configurations and command-line entry points.
- Tests, provenance manifests, evidence matrices, and locked result summaries.
- Documentation describing the data contract, claim boundaries, and reproduction procedure.
- Figures and a reviewer-facing evidence dossier.

## Not included

Third-party raw datasets, local virtual environments, temporary files, private development notes, and large generated run logs are not redistributed here. Their acquisition instructions, checksums, and provenance records are retained where permitted.

The omission of a third-party dataset from this repository does not imply that the result is synthetic. It reflects licensing, size, and redistribution constraints. A clean reproduction should acquire the permitted source data, verify the recorded checksum, and then run the canonical workflow.

## Scientific claim boundary

NADI is a decision-support and testing-prioritisation framework. The public release does not claim direct sensor detection of *E. coli*, completed biological validation of a drinking-water pipe network, or automatic field actuation.
