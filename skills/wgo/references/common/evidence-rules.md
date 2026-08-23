# Evidence Rules

Use these rules whenever WGO collects or reports evidence.

Compare direct evidence and artifacts; summaries and handoffs are navigation,
not proof.

1. Register reusable material evidence as `E-###` before relying on it. Record
   source type, precise locator, observed/effective time, cutoff eligibility,
   factual summary, limitation, and sensitivity.
   Use exactly one cutoff label:
   - `within-cutoff`: the evidence was effective or observed no later than the
     audit cutoff;
   - `post-cutoff-validation`: evidence obtained after the cutoff is used only
     to validate a cutoff-bounded claim, with that limit stated;
   - `historical-undated`: the evidence is historical but has no reliable
     effective or observation date; or
   - `unknown`: its timing cannot be established.
2. Keep implementation, live state, observed behavior, ownership, approval,
   readiness, cost, security control, and data correctness distinct. Source code
   does not prove the other dimensions.
3. A material stakeholder statement needs role attribution, date, scope, and
   limitation. It does not prove live state.
4. Bound absence claims to the approved source set and cutoff. Say what was not
   found, not that it never existed.
5. When an in-scope source points to a material source outside the approved
   boundary, say `Documented outside audited scope; not independently
   verified.` Cite the pointer, state what it cannot establish, and recommend
   the smallest scope expansion or verification. Do not turn it into a new
   register or treat it as an absence claim.
6. Never store secret values, session tokens, private keys, credentials, or
   unnecessary PII. Use a redacted locator or classification.

## Evidence Posture And Decision Calibration

Classify each material statement by what the approved evidence establishes:

- `verified strength`: affirmative evidence reduces a mandate concern;
- `verified concern`: direct evidence establishes an adverse condition or
  supported risk path;
- `claim/evidence conflict`: an attributed claim conflicts with direct evidence;
- `bounded inference`: evidence supports a limited conclusion with named
  assumptions; or
- `neutral unknown`: the approved evidence cannot establish the fact.

Separately state its effect on the current mandate: changes the current
decision, becomes a stakeholder/interview question, becomes post-decision or
first-30-day verification, or has no current effect.

Before treating unavailable evidence as adverse, test normal visibility. Ask
whether the evidence is normally available at this decision stage, was approved
and expected in scope, is contradicted by direct evidence or a specific incident,
and would distinguish this subject from a comparable subject under the same
evidence boundary. Evidence that is normally private is a neutral unknown unless
one of those conditions supplies a specific contrary signal.

A neutral unknown does not receive severity, negative decision weight, an open
item, or an acceptance condition merely because its hypothetical failure would
be serious. Keep it as a limitation or proportionate post-decision discovery.
Promote it only when the current decision genuinely requires the proof, expected
approved evidence was unavailable, or direct evidence makes the uncertainty a
specific concern.

For example, unavailable restore-test records are neutral first-month discovery
in a public candidate assessment; they are a verification gap in an internal
operational audit where those approved records were expected; and they are a
decision dependency in vendor assurance when tested recovery is a stated buying
criterion. The evidence fact can be identical while the decision effect differs.

## Portable Artifact Paths

Every filesystem path written to an audit artifact must be portable and
relative. Use `/` separators in artifacts on every platform.

An internal artifact locator may be relative to the audit root. A Markdown link
may be relative to the containing artifact with a target inside the audit root.
Paths inside another source are qualified by a stable source ID.

- A locator for another audit artifact is relative to the audit root, for
  example `controls/open-items.md#OI-003`. A Markdown link may instead be
  relative to the containing artifact, including `..` segments, only when its
  normalized target remains inside the audit root.
- A path inside an approved repository or document source is qualified by its
  stable source ID and is relative to that source root, for example
  `primary-code:app/models/submission.rb` or
  `DOCSRC-001:contracts/vendor.pdf`.
- A core reviewer package uses a portable package locator such as
  `core:references/reviewers/architecture/reviewer.md`; a project extension
  uses `project:plugins/wgo-reviewers/<reviewer-id>/reviewer.md`.
- Never write a leading `/`, a drive-qualified or UNC path, `~`, `file://`, or
  a relative path that normalizes outside the audit root into an audit
  artifact.
- URLs, repository coordinates, Git refs, and commit SHAs are source
  identities rather than filesystem paths and may remain absolute.

The coordinator and workers may resolve supplied paths to absolute paths in
memory and pass absolute paths to tools that require them. They must not copy
those runtime paths into the audit brief, catalog, ledger, packets, controls,
reports, manifests, cost evidence, or operator aids.

## Source Access

An inaccessible expected source is an audit limitation, not evidence that its
content is absent. Record material access events in
`evidence/source-access-register.md` with attempted method, failure, affected
question, impact, approved fallback or exclusion, owner, and next step. Do not
substitute local Git data for unavailable hosted metadata without stating the
limitation.

Every GitHub code repository URL supplied for the audit, or a GitHub `origin`
in the current repository, automatically authorizes read-only use of that
repository's accessible PRs, issues, Projects, Actions, releases, and history.
Use public data and private data available through the existing GitHub session.
Do not ask for consent or request credentials. Bound inspection to each named
repository and the audit cutoff; record inaccessible GitHub metadata as a limit.

When material sources conflict, state the exact conflict, what each source
establishes, the risk of a wrong assumption, and the closure route in the
reviewer report. Add an open item only if a future owner, authority decision,
or proof is needed. State when no material conflict was found, and preserve
post-cutoff and inaccessible-evidence limits in the reviewer report.
