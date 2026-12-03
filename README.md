# Orbit Driftwatch

**Observable Multi-Agent Reasoning**

Orbit Driftwatch is a public showcase application for making multi-agent workflow behavior visible and understandable. It combines **Driftwatch-derived observability**—roles, traces, disagreement, evidence coverage, source bindings, and failure visibility—with **Orbit-derived interpretation** through plain-language Today, Patterns, and Open Questions views.

> **Current status: PROVIDER + RETRIEVAL ARCHITECTURE IMPLEMENTED / DETERMINISTIC CONTROL VERIFIED.** The deterministic provider remains the reproducible default. A server-backed OpenAI Responses provider, built-in web-search retrieval path, and source-provenance contract are implemented and CI-tested. Live hosted execution/retrieval is **not yet verified** because it requires an authorized server deployment with a server-only `OPENAI_API_KEY`. Internal telemetry is not a measure of factual correctness.

## Five-minute evaluation path

If you are evaluating this as an AI systems portfolio artifact, start here.

**1. Run the deterministic control.** No model key or package install is required.

```bash
python -m http.server 4173
```

Open `http://localhost:4173` with **Deterministic control** selected.

**2. Inspect what is observable.** The application exposes the four role observations (Planner, Researcher, Skeptic, Verifier), disagreement, evidence coverage, unsupported claims, provider identity, source bindings, and Orbit's Today / Patterns / Open Questions interpretation instead of showing only a final answer.

**3. Inspect the governance demonstration.** Open `http://localhost:4173/claim-audit.html`. The default readiness claim fails closed because independent review, freeze, and authorization are intentionally unresolved even though software/provenance checks are marked verified.

**4. Verify the repository evidence.**

```bash
npm test
```

CI also regenerates the frozen deterministic example and verifies its SHA-256 sidecar.

**5. Check the limits before accepting any claim.** See the [Evidence boundary](#evidence-boundary). In particular, this repository does **not** currently demonstrate factual correctness, multi-agent superiority, production reliability/security, or a verified live hosted run.

### What this demonstrates

Within the evidence boundary above, this repository demonstrates practical work in:

- multi-agent workflow design with explicit role separation;
- provider abstraction and server-only model credential boundaries;
- source-aware provenance and fail-closed claim/source validation;
- observable disagreement, unsupported-claim, and evidence-coverage mechanics;
- deterministic controls, negative tests, and reproducible artifacts;
- governance logic that distinguishes engineering success from authorization or empirical efficacy.

For deeper implementation detail, continue to the architecture and evidence sections below.

## Architecture

```text
Question
  ↓
Provider boundary
  ├─ deterministic-demo (offline control)
  └─ openai-responses-server
       ↓
     web search
       ↓
 bounded source catalog
       ↓
Planner → Researcher → Skeptic → Verifier
  ↓             ↓
trace       claims/evidence
                 ↓
       sourceRefs / conflictingSourceRefs
  └──────────┬──────────┘
             ↓
         Driftwatch
    observability metrics
             ↓
           Orbit
    plain-language meaning
             ↓
 Explainable run summary + portable artifact
```

## Claim-to-evidence audit demonstration

`claim-audit.html` is a separate deterministic portfolio surface for a narrower governance question: **does the declared evidence actually support a readiness claim?**

The default scenario evaluates the claim **“This system is ready for a pilot.”** It deliberately starts with automated software checks and artifact provenance marked `VERIFIED`, while independent review is `NOT EXECUTED`, freeze is `NOT ESTABLISHED`, and pilot authorization is `NOT GRANTED`. The evaluator therefore fails closed instead of converting engineering success into permission to proceed.

The demonstration:

- separates engineering, provenance, governance, authorization, and empirical evidence classes;
- recomputes the strongest supported claim as gate states change;
- identifies the next unresolved required gate;
- keeps empirical efficacy separate from the prerequisites for beginning a properly authorized pilot;
- exports a portable JSON audit record; and
- runs without a model or external service so the decision logic is directly inspectable and reproducible.

This demonstration evaluates **declared procedural evidence only**. It does not establish factual correctness, scientific efficacy, security, production reliability, or the validity of any external evidence source.

## Implemented and tested

- Deterministic four-role workflow: Planner, Researcher, Skeptic, Verifier.
- Provider-neutral asynchronous execution contract with stable provider identity/version.
- Deterministic offline provider retained as a reproducible control fixture.
- Server-backed OpenAI Responses adapter with a server-only credential boundary.
- Server-side OpenAI built-in web-search retrieval pass.
- Bounded/deduplicated HTTP(S) source records with stable source IDs and retrieval timestamps.
- Explicit claim `sourceRefs` and `conflictingSourceRefs`, with duplicate/orphan rejection.
- Shared fail-closed validation for deterministic and hosted provider output.
- Provider timeout handling and strict size/count/stance/evidence boundaries.
- Negative controls for malformed output, provider outage, source-reference errors, hostile markup, and boundary violations.
- Mechanically defined observability metrics: disagreement, evidence coverage, unsupported claims, convergence complement, and observed role count.
- Orbit interpretation translating telemetry into Today / Patterns / Open Questions.
- JSON run artifacts preserving provider identity and non-empty source provenance.
- Frozen deterministic example with SHA-256 sidecar regenerated byte-for-byte in CI.
- Deterministic claim-readiness evaluator with fail-closed missing-gate behavior and regression tests.
- Provider-bound live-run verification apparatus that retains provider/model/retrieval identity, upstream response IDs, source/claim bindings, and a SHA-256 verification artifact when executed.
- Browser showcase UI with deterministic and hosted-provider selection; no model credential is accepted by browser code.
- GitHub Pages deployment workflow prepared, but Pages site creation is blocked by repository-administration permission and therefore kept manual to avoid false-red main builds.

## Run locally

The deterministic showcase requires no package dependencies:

```bash
python -m http.server 4173
```

Open `http://localhost:4173` and keep **Deterministic control** selected. The claim-to-evidence demonstration is available at `http://localhost:4173/claim-audit.html`.

Verification:

```bash
npm test
```

### Hosted model + retrieval mode

Hosted mode requires a server runtime capable of serving `api/run-agents.js` and a server-only OpenAI key:

```bash
OPENAI_API_KEY=...
OPENAI_MODEL=gpt-5.6-luna  # optional override
```

Never place the key in browser code or a public-prefixed environment variable. The server performs a web-search research pass, derives a bounded source catalog from returned source metadata, then performs synthesis against those source IDs. The downstream workflow rejects orphaned source references. This architecture does **not** make retrieval results automatically true; claims still require evaluation against their bound evidence.

When a deployment exists and is bound to an exact commit, the live verification apparatus can execute one hosted retrieval run and retain provider/source provenance:

```bash
npm run verify:live -- https://<deployment> <expected-commit-sha>
```

A successful verifier output establishes the recorded deployment/provider/source-binding structure only. It does not establish factual correctness or multi-agent efficacy.

## Evidence boundary

| Statement | Current status |
|---|---|
| Role-based orchestration exists | IMPLEMENTED + TESTED |
| Provider contract and fail-closed validation exist | IMPLEMENTED + TESTED |
| Deterministic control is reproducible and digest-bound | VERIFIED IN CI |
| Hosted model adapter exists behind a server endpoint | IMPLEMENTED + TESTED |
| Web-search retrieval path exists | IMPLEMENTED + TESTED AT CODE/CONTRACT LEVEL |
| Source identity and claim-source binding exists | IMPLEMENTED + TESTED |
| Hosted outage/malformed/source-reference failure paths are covered | IMPLEMENTED + TESTED |
| Provider-bound live verification apparatus exists | IMPLEMENTED + TESTED; NOT EXECUTED LIVE |
| Claim-to-evidence audit logic exists | IMPLEMENTED + TESTED |
| Claim-to-evidence audit proves a real system is pilot-ready | **NO — IT DEMONSTRATES PROCEDURAL DECISION LOGIC ONLY** |
| Live OpenAI-backed execution/retrieval has been observed | **NOT YET VERIFIED** |
| Server-only credential boundary is verified in a deployed runtime | **NOT YET VERIFIED** |
| Public showcase deployment is verified | **BLOCKED — PAGES SITE ENABLEMENT REQUIRES REPOSITORY ADMINISTRATION** |
| Required CI enforcement on `main` is configured | **BLOCKED — REPOSITORY ADMINISTRATION REQUIRED** |
| Retrieved sources establish factual correctness | **NOT ESTABLISHED** |
| Metrics predict truth or answer quality | **NOT ESTABLISHED** |
| Multi-agent workflow outperforms a single agent | **NOT ESTABLISHED** |
| Production reliability/security | **NOT ESTABLISHED** |

See [`docs/EPISTEMIC_BOUNDARIES.md`](docs/EPISTEMIC_BOUNDARIES.md).

## Repository structure

```text
Orbit-Driftwatch/
├── api/
│   ├── run-agents.js
│   └── lib/webEvidence.js
├── claim-audit.html
├── index.html
├── scripts/
│   ├── verify-deployment.mjs
│   └── verify-live-run.mjs
├── src/
│   ├── app.js
│   ├── claim-audit/
│   │   └── evaluateClaim.js
│   ├── claim-audit-app.js
│   ├── claim-audit.css
│   ├── domain/
│   ├── orchestration/
│   ├── providers/
│   ├── driftwatch/
│   ├── orbit/
│   ├── provenance/
│   └── ui/
├── examples/
├── tests/
├── docs/
├── ARCHITECTURE.md
├── bar.md
└── .github/workflows/
```

## Relationship to other projects

Orbit Driftwatch is an independent integration/showcase application. It adapts patterns from Orbit and Driftwatch, but cross-repository lineage does not transfer validation or evidence. [Agentic Governance Orchestrator (AGO, formerly DGAF)](https://github.com/ndrorchestration/Agentic-Governance-Orchestrator), Tektite, MORSE, Amethyst, and Agent Control Plane remain separate projects with separate evidence boundaries.

The claim-to-evidence demonstration uses governance concepts that are relevant to those systems, but it does **not** import or upgrade their evidence state. A real readiness decision for AGO / PDMAL must still resolve through that project's own exact-bound governance and evidence records.

## Remaining promotion gates

1. Enable a dedicated public deployment target through an authorized repository/deployment administrator.
2. Configure a server-only `OPENAI_API_KEY` on that target and execute one provider-bound live retrieval run.
3. Verify the deployed run artifact preserves provider identity plus source/claim bindings end to end.
4. Enable repository-enforced required CI for `main` with stale-head protection.
5. Complete accessibility/responsive review and deployment-matched screenshots.
6. Evaluate factual quality externally before interpreting any internal metric as a quality signal.

Tracked gates: issues #4–#7.

## Critic-loop records

- [`bar.md`](bar.md) — checkable external quality bar.
- [`docs/REPO_LOOP_PROGRESS.md`](docs/REPO_LOOP_PROGRESS.md) — piece status, critic verdicts, and gap history.

## License

Apache-2.0. See [`LICENSE`](LICENSE).
