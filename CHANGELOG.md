# Changelog

All notable changes to `sdcgovernance` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.3.2] - 2026-12-07

### Fixed
- `jcs`: a string holding an unpaired surrogate raises `JCSError` instead of `UnicodeEncodeError`, from `canonicalize`
  as well as `canonicalize_bytes`. Such a string has no UTF-8 form and so no canonical form.

### Added
- **Decision-table and governance-Receipt vectors** (`test-vectors/decision-tables.json`, `test-vectors/governance-receipts.json`), built from the library by `test-vectors/build_governance_vectors.py`, for other implementations to check against.
  - The tables give each `table_hash`, each decision with its matched rules, reasoning and errors, the spellings that hash alike, the tables that must not load, and the registry's version order. Python's semantics are spelled out where another language would differ.
  - The Receipts give each wire form with whether its `receipt_hash` recomputes, including a legacy one and two tampered ones.
  - `tests/test_governance_vectors.py` fails if the library and the files disagree. No change to the package.

## [4.3.1] - 2026-10-25

### Security
- Rebuilt with pip 26.2.2 pinned by hash in CI and the release job (the eMudhra/emSign CA compromise: pip before 26.2.2 trusts the compromised root through its vendored certifi). No change to the package.

## [4.3.0] - 2026-10-18

### Added

- **Decision tables are tracked entities (#3).** `sdcgovernance.tables.TableRegistry`
  holds tables under a stable `table_id` and an immutable `version`, each with a
  content hash (`decision_table_hash`: SHA-256 of the table's RFC 8785 canonical
  JSON, the convention `receipt_hash` and `evidence_pack_hash` already use) and
  an optional domain and policy label. Same content under the same id and
  version is a no-op; different content is refused. A registry saves to and
  loads from a directory, one JSON file per version, and refuses a file whose
  table no longer matches its recorded hash.
- **Receipts name the policy.** `Receipt` carries `table_id`, `table_version`
  and `table_hash`, inside `receipt_hash` when present, so a receipt binds
  evidence, policy, decision and outcome. Receipts issued before 4.3.0 carry no
  table fields and verify exactly as they did. `ReceiptChain.append` takes the
  three fields.
- **MCP.** `evaluate_decision` names a registered table with `table_id` (and
  `table_version`; the highest when omitted) or takes `table_json` inline; the
  result carries `table` and a bound Receipt (inline tables bind by hash alone).
  New tools `register_decision_table` and `list_decision_tables`. The server
  loads and persists the registry in `--tables-dir` / `SDCGOVERNANCE_TABLES_DIR`;
  without it the registry is in memory. Nine tools.
- `parse_decision_table` refuses unknown hit policies, outcomes and operators
  instead of defaulting them; the old `_parse_decision_table` name still works.
- `tests/test_table_registry.py` (29 tests). The Decision Tables and MCP Server
  guides describe the registry, the receipt binding and the new tools.

## [4.2.5] - 2026-10-18

### Fixed

- **The MCP registry entry starts the server (#18).** `server.json` declared
  the package with no `packageArguments`, so a registry client that ran
  `uvx sdcgovernance` reached `main()` with no arguments, which printed the
  CLI help and exited; only `sdcgovernance serve --mcp` started a server.
  `server.json` now passes `mcp`, and the console script starts the stdio
  server with no arguments, with `mcp`, or with `serve --mcp` (kept for
  existing client configurations). `tests/test_registry_launch.py` starts
  the server each way and checks that `server.json` names the released
  version.
- `docs/user/mcp-server.md` said `tools/list` returns six tool definitions;
  it returns seven (`evaluate_decision` and `verify_evidence_pack` were added
  without the count).

## [4.2.4] - 2026-09-28

### Fixed

- **Only the workflow is the workflow.** `extract_workflow_from_model` made
  every `XdOrdinalType` component in a model a workflow path: it computed
  whether a component carried a workflow or SCXML binding and never used the
  answer. On a model with no bound workflow, answer scales (a severity scale, a
  frequency scale) were taken for the state machine, and a valid transition was
  DENIED. Found on the first VSL settlement with an outside party, 2026-09-28.
  The workflow is now, in order of authority: the ordinal components reachable
  from the component the DM's `workflow` element is typed to; otherwise, when
  that element is the generic `ClusterType`, the ordinals carrying a workflow or
  SCXML binding. A model with neither returns `None`, as the docstring always
  said, and an issuer falls back to the instance's own tree as documented.
  Checked over 18 published models: only the one without a workflow changes;
  every model that binds one extracts exactly as before.

## [4.2.3] - 2026-09-16

### Changed

- **★ Obligations are inside the receipt hash (VSL rollout R10).** An
  obligation binds the decision (XACML 3.0 §7.2.1: a PEP that cannot fulfil
  one MUST NOT permit), yet receipts emitted them outside the hash, so they
  could be altered or removed without `verify_hash` noticing. They are now
  part of the hashed content **when present**. A receipt without obligations
  hashes exactly as before, so every receipt and evidence pack published to
  date still verifies; the engine emits none today, so no published hash
  changes. A receipt that carries obligations cannot have them changed.


## [4.2.2] - 2026-09-16

### Fixed

- **The MCP server no longer exits on malformed input (VSL rollout R9).** A
  JSON value that was not an object, or `params` that was not one, raised
  `AttributeError` and ended the process; six such inputs were reproduced.
  Every shape the protocol does not allow is answered with JSON-RPC `-32600`
  (`-32602` for tool `arguments` that are not an object) and the loop keeps
  reading.
- **`evaluate_decision` validates `previous_hash`.** Any JSON type was
  accepted and hashed into the Receipt. It is now a 64-character lowercase
  hex SHA-256 or null; `instance_id`, `instance_version`, `context_hash`,
  `instance_path`, `table_json` and `extra_context` must be strings.

### Added

- `SECURITY.md`: reporting, supported versions, and the MCP server's threat
  model (stdio, no authentication, caller-controlled arguments and paths).


## [4.2.1] - 2026-09-16

### Fixed

- **★ The instance workflow parser now reads reference-model-valid instances.**
  `extract_workflow_from_instance` located states by matching the literal tag
  names `Cluster` and `XdOrdinal`. In the SDC4 reference model `sdc4:XdOrdinal`
  is an abstract element, so no schema-valid instance ever carries that tag:
  a state arrives inside an `sdc4:XdAdapter` wrapper as an `XdAdapter-value`
  with `xsi:type="sdc4:XdOrdinalType"` or as a published `sdc4:ms-...`
  component. The parser therefore returned an empty tree for every valid
  instance, and the engine answered INDETERMINATE (no workflow tree) for
  models that carried a workflow. Only the hand-written test fixtures, which
  are not schema-valid, ever parsed.

  States are now recognised by content: an element with both `ordinal` and
  `symbol` children, which `XdOrdinalType` requires. A path is the nearest
  ancestor that is not an adapter wrapper. The legacy fixture shape still
  parses. A new fixture, `instance-rm-valid-workflow.xml`, is a real generated
  instance of a published SDC4 model that validates against the reference
  model with zero errors.

### Changed

- **Package metadata corrected following a public footprint review (8 September 2026).**
  - PyPI author changed from "Semantic Data Charter Foundation" to **Axius SDC, Inc.**
    No such foundation exists as a legal entity, and a for-profit publishing under a
    Foundation byline reads as open-source-washing in procurement review.
  - `Development Status` classifier raised from `4 - Beta` to
    `5 - Production/Stable`, resolving a contradiction with the README, which
    said "Production-ready." Both statements were public.

  Neither change affects the API or behaviour. Both appear on PyPI at the next release.

## [4.2.0] - 2026-08-30

### Changed

- **★ Canonicalization is now RFC 8785 conformant, not "RFC 8785-aligned."**
  Receipt and audit-record hashes previously used
  `json.dumps(sort_keys=True, separators=(",", ":"), ensure_ascii=False)`.
  That is the right shape but not the standard, and it diverges in three
  places, each silently: the bytes differ, so the hash differs, and the
  artifact looks tampered with rather than misencoded.

  1. **Numbers.** RFC 8785 requires ECMAScript `Number::toString`. Python
     emits `1.0` where the standard requires `1`, `1e+16` where it requires
     `10000000000000000`, and `1e-07` where it requires `1e-7`. **A single
     float anywhere in a hashed document was enough to disagree with every
     conformant implementation.**
  2. **Key ordering.** RFC 8785 sorts by UTF-16 code unit; `sort_keys=True`
     sorts by Unicode code point. These disagree for astral-plane characters.
  3. **String escaping.** The escape set for C0 control characters was not
     pinned.

  A hash only means something if an independent implementation derives the
  same bytes, so this is a correctness fix rather than a tidy-up.

- **`Receipt` carries a `canonicalization` field**, defaulting to `"rfc8785"`,
  and includes it in the hashed content so a receipt cannot be reinterpreted
  under the legacy scheme. **Receipts issued before this release still
  verify**: construct them with `canonicalization=LEGACY_CANONICALIZATION` and
  the previous bytes are reproduced exactly.

- **MCP server advertises `2025-11-25`** (was `2024-11-05`) and now
  **negotiates** rather than answering with a fixed revision: a client asking
  for a version in `SUPPORTED_PROTOCOL_VERSIONS` gets that version back, any
  other client gets our newest and decides for itself.

  `2026-07-28` is deliberately not claimed. It removes the `initialize`
  handshake in favour of per-request `_meta.io.modelcontextprotocol/*` fields,
  which is a different architecture rather than a larger number, and it
  defines a compatibility path for initialization-based servers such as this
  one. `2024-11-05` and `2025-03-26` are also not claimed, because both
  require servers to accept JSON-RPC batches and this server reads one JSON
  object per line.

- **Tool failures are returned as tool errors** (`isError: true` in the
  result) rather than JSON-RPC protocol errors, per SEP-1303, so a calling
  model can see the failure and correct itself. Unknown tool names remain
  protocol errors.

### Added

- **`sdcgovernance.jcs`** — RFC 8785 implementation. `canonicalize()` and
  `canonicalize_bytes()`. Refuses `NaN`, `Infinity`, and integers beyond
  ±(2^53 − 1), which cannot round-trip through a conformant implementation;
  refusing beats emitting a hash that fails only in someone else's verifier.
- **`test-vectors/rfc8785-canonicalization.json`** — 21 published vectors so
  third parties can check an implementation without reading our source. Every
  vector was cross-checked against Node.js before publication.
- **Differential test against Node.js.** Node is a real ECMAScript engine and
  RFC 8785 number formatting is defined in ECMAScript terms, so agreement with
  it is stronger evidence than agreement with our own reading of the spec.
  4,043 cases including 4,000 randomly generated IEEE 754 bit patterns: zero
  disagreements.

### Added

- **`verify_evidence_pack` accepts either canonicalization** and reports which
  one matched, via a new `canonicalization` key (`"rfc8785"`, `"mtcp-legacy"`,
  or `""` on failure). MTCP is moving to conformance (A. Abby, 2026-08-30);
  accepting both means neither implementation needs a flag day. Strictly
  additive: nothing that verified before stops verifying.
- **`compute_evidence_pack_hash_rfc8785`** for callers that want the
  conformant hash explicitly.

### Unchanged, deliberately

- **MTCP Evidence Pack *emission* stays on the legacy convention** until MTCP
  publishes its conformant implementation. MTCP is an
  external wire format whose hashes are produced by the MTCP evaluation
  pipeline, and its published worked example (GPT-4o, V2) contains integral
  floats whose expected hash matches Python's `1.0` rendering, not RFC 8785's
  `1`. Moving this side alone would invalidate every Evidence Pack MTCP
  issues. Migration needs a coordinated change on both sides; see the note in
  `src/sdcgovernance/mtcp.py`.

## [4.1.1] - 2026-08-13

### Added

- **MCP registry publishing metadata.** Added a `server.json` (official MCP
  registry format, schema `2025-12-11`) describing the built-in MCP server, and
  an `mcp-name` ownership marker in the README so the package can be published to
  the official MCP registry. No code or API changes; the MCP server itself is
  unchanged (`uvx sdcgovernance`).

## [4.1.0] - 2026-07-20

### Added

**Sovereign source lineage in receipts and provenance (aligns with SDCRM 4.0.0 Beale-Sovereignty).**
The SDCRM added `source_instance_id` and `source_version_id` to DMType (0..1 each) to preserve
the upstream identifier and version from the originating source system (e.g. Epic, SAP), decoupled
from the sovereign SDC `instance_id`. This release captures that lineage through the governance path:

- `Receipt` now carries `source_instance_id` and `source_version_id`. They are included in the
  tamper-evident hash **only when present**, so receipts without source fields hash identically to
  4.0.x, keeping existing receipt chains verifiable (backward-compatible).
- `ReceiptChain.append()` and `GovernanceEngine.evaluate_transition()` accept the two source fields
  and thread them onto every receipt.
- `mcp_server` extracts `source_instance_id`/`source_version_id` from the instance root alongside
  `instance_id`/`instance_version`.
- `decision.extract_context()` surfaces the source fields in the decision context.
- `provenance_to_rdf()` emits `prov:wasDerivedFrom` to a source entity carrying the RM-defined
  `sdc4:source_instance_id` / `sdc4:source_version_id`, so the PROV-O export records complete
  cross-boundary lineage.

### Changed

- `model_inspector` docstring "source of truth" reference genericized from an absolute local path to
  `SDCRM sdc4/schemas/sdc4.xsd`.

### Notes

- Not affected by the sdcvalidator 4.4.x XSD 1.1 restriction fix: `sdcgovernance` reads schemas with
  lxml and validates instances with pyshacl and DMN logic; it never builds an `XMLSchema11`, so it does
  not encounter the substitution-group restriction false positive.

## [4.0.4] - 2026

- MTCP cross-chain integration with Evidence Packs; reproducible JSON-RPC fixtures.

## [4.0.3] - 2026

- `evaluate_decision` returns a tamper-evident `Receipt`.

## [4.0.2] - 2026

- `evaluate_decision` `instance_path` made optional.

## [4.0.1] - 2026

- Entity hash modeling uses the RM `XdFileType` pattern; conformance report version alignment.

## [4.0.0] - 2026

- Initial release: DMN-based governance decisions, XACML 3.0 decision values, tamper-evident
  receipt chain, W3C PROV-O provenance, SHACL runtime validation, MCP server.
