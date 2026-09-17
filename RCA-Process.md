# Root Cause Analysis Process

## Before implementation

Search the repository `docs/rca` directory, this wiki, ADRs, and linked GitHub issues for a similar failure. Reuse a prior corrective action or guard when it applies. Record the search in the feature or bug issue.

## When an RCA is required

Write an RCA for an authorization bypass, data exposure, data corruption, repeated production failure, or substantial user-visible outage. Link the RCA from the fix issue and pull request.

## Required sections

1. Summary and impact.
2. Evidence-based timeline.
3. Root cause, not only the symptom.
4. Contributing factors and detection gap.
5. Immediate correction and prevention work with owners.
6. Verification that covers sibling paths through the same root cause.
7. ADRs, tests, or checklists updated so the lesson is reused.

Use the repository [RCA template](https://github.com/Eshan-Mishra/course-scope-dashboard/blob/main/docs/rca/TEMPLATE.md). The RCA index currently records no significant incidents.

