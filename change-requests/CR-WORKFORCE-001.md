# CR-WORKFORCE-001 - Establish the governance shell of the Digital Employee Workforce Model

**Status:** closed by implementation, 2027-01-01
**Owner:** Emmanuel A. Otchere
**Author:** Emmanuel A. Otchere

## 1. Objective

Bring the `digital-employee-workforce-model` repository onto the same footing as the canonical
repository: a stated scope, the organisation's licence posture, a closed
change request, and CI that calls the organisation's shared reusable
validation workflow.

## 2. Why

The organisation holds sixteen repositories. Fourteen of them were
single-README placeholders, and the organisation completeness gate reported
that as a failure. The gate is right to report it. A repository that exists
but cannot say what it is for, cannot say what it consumes, and cannot be
validated by the organisation's own rules is a repository no consumer can
rely on.

The shell is the smallest artefact that makes those statements true. It does
not pretend to publish content it does not hold.

## 3. What was built

| | |
|---|---|
| Scope statement | `README.md`, derived from this repository's own registry record |
| Licence | `LICENSE` (Apache-2.0) and `NOTICE` in the organisation's house form |
| Validation | `.github/workflows/validate.yml`, calling the shared reusable workflow |
| Governance | This change request, closed by the implementation it governs |

## 4. The decisions

1. **The scope statement is derived from the registry, not written beside
   it.** The repository's role, description, conformance position and its
   inbound and outbound references are read from `registry/repositories.yaml`
   in the organisation repository. A scope statement written independently of
   the classification is a second source of truth, and the two will disagree.
2. **No published content is claimed.** The repository says plainly that it
   holds a shell and no content. The organisation gate reports a content
   census separately from the seven criteria, so that this cannot be mistaken
   for a repository that has content.
3. **The licence posture follows the organisation's.** Content is Apache-2.0
   with a NOTICE in the house form, matching every upstream content
   repository and the canonical repository.

## 5. Impact

Governance only. No normative content is added, changed or withdrawn. The
repository's conformance position against the canonical repository is
`specialisation` and is unchanged.
