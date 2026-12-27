# VectorCraft Skills

## v0.1.0-dev.49

Specific vector editing tasks can match specialized entry points. Invocation policies and operation contracts are generated together.

## v0.1.0-dev.48

The skills include Chinese task examples, input checks, recovery steps and review criteria. Verify installation, tool availability and the requested output separately. The CLI and MCP runtime versions are unchanged.

Development release34 adds strict protocol parsing, field-scoped brand checks,13 standalone operation contracts and optional durable execution control. Native candidate checks passed; fixed-install, host dispatch and complete V1 acceptance remain separate. [Architecture](docs/VectorCraft-Brand-Gateway-Export-Architecture.md).

Fixed plugin36/source32 passes13 independent native cold installations,26 real workflow tests and52 injected erroneous-update refusals. All64 installed identities match;51 unchanged skills retain revalidated historical cold evidence. Art bundled upgrades and complete V1 remain open. [Fixed acceptance](docs/VectorCraft-Fixed-Brand-Guard-Architecture.md).

Fixed installed appearance-skill verification now includes same-RGB objects without a brand-token link. Only linked consumers change; native properties, unrelated SVG/PNG/PDF and original deliveries remain preserved. Warm runtime verification; no additional V1 task closes. [Acceptance architecture](docs/VectorCraft-Same-Color-Token-Architecture.md).

Create Logo, icon and brand assets as `.vectorcraft` with applicable SVG, PDF and PNG exports.

Current skill source: `0.1.0-dev.47`; companion published plugin: `0.1.0-dev.63`; 14 independent skills (13 domain skills + 1 built-in execution harness).

Source40 adds explicit stable artboardId and actual-ID bindings for creation receipts. Legacy revision index shifts, unknown IDs, conflicts and duplicate outputs refuse before the first export. Manifests expose names, dimensions, native order and PNG preview order. Two silent old53 failures were reproduced natively; candidate three successful mappings/four refusals passed. Full VC-DM-004 qualification at fixed54 is complete; see the four-scenario evidence below. GUI/model/full V1 remain separate.

Companion public fixed plugin53/source39 qualifies all four VC-DM-003 scenarios and completes plugin tasks4.7–4.9: real injected brand faults, same-RGB nonconsumer isolation, Chinese revision/reopen, two SVG text modes and18 route refusals;13 skill digests unchanged. Source39 remains immutable; full V1 remains open. [Scenario evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-brand-text-fixed53-20261009.json).

Companion public plugin51/source38 completed fixed acceptance for geometry4.3 and grouping/boolean4.6: six native geometry save/reopen cases with18 exports and24 boolean workflow/Harness/SDK boundary cases; seven geometry and17 targeted source tests passed. Known/unknown faults were explicitly injected after native success, not engine defect reports. Independent skill snapshots are unchanged; full V1 remains open. [Geometry](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-geometry-fixed51-20261009.json) · [Boolean](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-boolean-fixed51-20261009.json).

Companion public plugin51/source38 passes all five VC-TX-003 scenarios: five actual native cases,115 Node and43 Python tests,13 unchanged skills and13 stopped registered groups; plugin task3.9 closes. Independent source38 and skill snapshots are unchanged; its immutable tag is retained. Full V1 remains open. [Fixed cancellation and budget evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-budget-cancel-fixed51-20261009.json).

Source38 persists actual delivery directory inode, device and manifest digest before rename, including linked-asset package subdirectories. Public installed plugin50/source38 passes all seven VC-TX-002 scenarios and closes plugin task3.6; complete V1 remains open. [Fixed scenario evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-task-recovery-fixed50-20261009.json). These are optional Harness records; standalone workflows remain independent.

Verified first-use platform: macOS arm64 and Python 3.11+. Pinned runtimes install into the user data directory; skill files stay in their host-loaded directory. These are development releases; complete V1 acceptance and generic Skills CLI installation remain open.

## First use

Invoke **`vectorcraft-use`** in your host. All execution goes through the built-in **vectorcraft-harness** skill: set `HARNESS_DIR` to its actually loaded absolute directory, and `SKILL_DIR` to the domain skill directory (for example vectorcraft-use). It may be under user/project `.agents/skills`, the plugin, or a host cache; use the actual path. Each entry below installs/verifies its locked runtime before invoking it.

<!-- CRAFT_FIRST_USE_START -->
```bash
: "${HARNESS_DIR:?Set to the actually loaded vectorcraft-harness skill directory}"
python3 -I -B "$HARNESS_DIR/scripts/cli.py" -- --version
python3 -I -B "$HARNESS_DIR/scripts/cli.py" -- commands
```
<!-- CRAFT_FIRST_USE_END -->

Read the [editable workflow](skills/vectorcraft-use/references/workflow.md) for inputs, native projects and targeted revisions. [Setup and skill entry](skills/vectorcraft-use/SKILL.md) · [version-bound history](RELEASE-HISTORY.md). Command/version queries verify installation and discovery; they do not constitute creative completion.

[First-use navigation evidence](docs/evidence/craft-readme-first-use-navigation-20261007.json).

Fixed installed path acceptance: standalone skills and Art mixed work pass native creation/reopen, targeted revision and export under Chinese-and-space paths; Art also verifies moved delivery. Skills/runtime identities stay unchanged. This is bounded macOS arm64 first-use evidence. [Path acceptance evidence](docs/evidence/craft-fixed-unicode-path-first-use-20261007.json).

Historical source candidate before the fixed release: structurally invalid runtime/Node locks now return local setup diagnostics before runtime writes/downloads. Five candidate native first-use checks pass; published plugin snapshots remain unchanged until separate immutable release acceptance. [Lock diagnostics candidate](docs/VectorCraft-Lock-Shape-Architecture.md).

---

Fixed native first-use and complete-command recovery acceptance passed:58 standalone cold installations, ten Art all-domain cold installations, four partial-download SSL EOF recoveries,72 post-save faults, four healthy command revisions and mixed HD revision/recovery/moved delivery. Installed identities remain unchanged. Only domain2.10/8.11 and Art4.10 close; exhaustive2639-command, GUI, model, generic Skills CLI and fullV1 gates remain open. [Version-bound evidence](docs/evidence/codex-native-download-first-use-20261007.json).

Historical candidate observation before fixed acceptance: Native download recovery candidate: up to three read-only attempts discard partial archives. Earlier fixed cold installs failed on SSL EOF; new fixed installed acceptance remains open.

Historical release record: Current standalone source: `0.1.0-dev.19`; native gradient/appearance recipes included; 12 fixed installed cold appearance cases pass; Art distribution update pending; full V1 remains open.

Previous version-bound failed-stage acceptance: plugin dev.17, standalone source dev.15. All58 independent CLI cold starts,24 original-stage native fault cases and37 native scene tests plus6 contracts pass. Art77 bundle upgrade remains open. [Evidence](docs/evidence/codex-failed-stage-first-use-20261007.json).

Fixed domain-client first use: Film plugin dev.16 / source dev.15; Effect/Photo/Vector plugin dev.15 / source dev.14. Codex discovers 58 skills without errors. Actual installed copies pass 24 post-save faults and four healthy public workflows; the published Art engine with the installed Vector client passes six faults. All58 installed identities remain unchanged. Art dev.75 still bundles earlier domain sources; exhaustive command/GUI/model acceptance remains open. [Version-bound evidence](docs/evidence/codex-public-workflow-session-first-use-20261007.json).
Historical release record: Current standalone source: `0.1.0-dev.19`; native gradient/appearance recipes included; 12 fixed installed cold appearance cases pass; Art distribution update pending; full V1 remains open.
Previous version-bound protocol recovery acceptance passed: 288 cases across 48 standalone source skills, 24 cases in actual installed copies, four healthy revision cases, and 58 unchanged installed skill identities. See [fixed evidence](docs/evidence/codex-protocol-fault-first-use-20261007.json). Exhaustive command/GUI acceptance and the Art domain-bundle upgrade remain open.

Protocol fault repair candidate: all 12 independently copied skills pass separate empty public-runtime installation and six faulty replies after real native save (72 cases; zero skips). Requests are not replayed; unknown receipts, saved-project reopening and delivery/skill preservation are checked. [Evidence](docs/evidence/protocol-fault-first-use-20261007.json). Fixed installed release and Art bundle upgrade remain separate gates.

Fixed plugin 0.1.0-dev.13 / skills 0.1.0-dev.12 installed revision acceptance passes: isolated Codex discovers all 58 skills without loading errors; this installed domain skill completes the documented cold creation/revision plans, saved-project reopening and non-target preservation. All58 installed digests remain unchanged; current fixed release CI passes. [Fixed revision evidence](docs/evidence/codex-complete-command-revision-first-use-20261007.json). Full command/GUI/model acceptance remains open.

All 12 domain skills pass the paired revision plans when copied alone and installed from separate empty public runtimes (79.101 seconds; zero skips). [Revision evidence](docs/evidence/complete-command-revision-first-use-20261007.json). Fixed installation of the updated snapshot remains a separate gate.

The complete-command entry now includes paired executable creation/revision recipes, explicit selection prerequisites after reopening, and native persisted-state/non-target checks. Each standalone skill includes both JSON plans. [Usage](skills/vectorcraft-use/references/command-usage.md#7-可执行局部返工--executable-targeted-revision). Full per-command and GUI acceptance remains open.

Previous fixed Codex snapshot first use passes: five plugins / 58 skills discovered, independent public cold runtime installs for all 58 installed skills, four complete-command native samples, Art HD revision/recovery/package checks, unchanged installed digests and fixed release CI. [Evidence](docs/evidence/codex-complete-command-first-use-20261007.json). This remains bounded native acceptance; generic Skills CLI installation and exhaustive command/GUI acceptance are open.

## Complete native command entry

All 12 standalone skills now pass separate empty-runtime installation from locked public CLI archives, followed by native creation, save/reopen, domain assertions and rendered image checks (74.946 seconds; zero skips). [Cold-first-use evidence](docs/evidence/complete-commands-cold-first-use-20261007.json). This verifies this complete-command sample in every skill; exhaustive command/GUI and actual host installation remain separate.

Published development snapshot: skills dev.11 / plugin dev.12; bounded fixed-host first use passed.

All 585 commands now have verbatim parameters, skill routing, and same-session invocation through `commands.py list / describe / check / run`. Live enabled state is checked; the existing 27-operation delivery workflow remains bounded. GUI commands require explicit bridge mode. Complete registry coverage does not establish full command acceptance.

[Architecture and usage](docs/VectorCraft-Complete-Commands-Architecture.md) · [Complete reference](skills/vectorcraft-use/references/command-reference.md) · [Runnable example](skills/vectorcraft-use/examples/commands-advanced.json)

Independent VectorCraft skills. Implementation is in progress; this repository is not a completed plugin release.

The `vectorcraft-use` skill contains a self-contained Python 3.11+ bootstrap installer for the pinned maintained macOS arm64 CLI. It verifies the archive and executable, retains license files, atomically installs a new version, and reuses an intact installation without downloading again.

Run tests with `python3 -m unittest discover -s tests -v`. Full creative workflow and host acceptance remain pending.

Normative requirements and implementation tracking: [VectorCraft plugin OpenSpec](https://github.com/full-aigc-plugins/vectorcraft-plugin/tree/main/openspec/changes/establish-v1-plugin).

[简体中文](README.zh-CN.md)

The `vectorcraft-use` workflow helper now executes a bounded native plan in one headless MCP session, preserves source revisions, exports two artboards, and validates targeted recoloring in live tests. Run all live tests with `CRAFT_LIVE_TEST=1 python3 -m unittest discover -s tests -v`. Full plugin Harness and host acceptance remain pending.

Development version `0.1.0-dev.1` fixes concurrent first-use/reuse install-lock contention: wait up to 120 seconds, then verify and reuse; timeout preserves installations and never replays editing tasks.

Development version dev.2 includes hash-bound exchange-loss.json with every native delivery. Reports distinguish format losses, observed structure and unknown font/effect fidelity; exported derivatives never replace the retained native project.

## CLI and task skill suite

[VectorCraft Skill Suite Architecture](docs/VectorCraft-Skill-Suite-Architecture.md)

| Skill | Purpose |
| :--- | :--- |
| `vectorcraft-use` | use |
| `vectorcraft-cli` | cli |
| `vectorcraft-cli-setup` | cli setup |
| `vectorcraft-cli-project` | cli project |
| `vectorcraft-cli-paths` | cli paths |
| `vectorcraft-cli-shapes` | cli shapes |
| `vectorcraft-cli-boolean` | cli boolean |
| `vectorcraft-cli-text` | cli text |
| `vectorcraft-cli-appearance` | cli appearance |
| `vectorcraft-cli-artboards` | cli artboards |
| `vectorcraft-cli-assets` | cli assets |
| `vectorcraft-cli-export` | cli export |

`npx skills add full-aigc-skills/vectorcraft-skills --skill <skill-name>`

Commands use `SKILL_DIR`, the absolute directory of the `SKILL.md` actually loaded by the host. User/project `.agents/skills` and plugin-internal/cache layouts are supported; the CLI runtime is installed separately in the user data directory. Each skill was copied alone into all three layouts, including paths with spaces, and its documented script entry points ran `--help`. [Path verification](docs/evidence/installed-skill-paths.json). Existing host caches need an explicit update to receive the corrected documentation.

Version dev.5 adds explicit selection prerequisites for grouping/boolean/symbols and public image placement to the asset skill. Nine task skills independently cold-installed and edited native geometry, type, appearance, artboards and assets, with real SVG/PDF/PNG checks. Full regression: 38 passed, no skips. [Evidence](docs/evidence/task-skill-first-use.json). All 585 commands, complete interchange fidelity and final creative/GUI/model acceptance remain pending.

Additional installed-skill brand export verification passed: changing selected logo/wordmark objects updates both SVG color and decoded PNG pixels; unrelated icon properties and the second artboard PNG stay unchanged. This used existing verified runtime caches, not a new cold install. It does not prove automatic token dependency inference. [Evidence](docs/evidence/brand-export-color.json). Plugin and skill release tags are unchanged.

The native RGB global brand-swatch workflow passed a first-use public cold install from one copied appearance skill, including its own script and example. Linked SVG/PNG variants update while the unrelated icon and original project stay unchanged. Skill source v0.1.0-dev.6 is published; plugin v0.1.0-dev.7 is published. Actual host-installed single-skill public cold native acceptance also passes (6.487 seconds); all 58 installed skill hashes remain unchanged. Actual npx independent installation and model dispatch remain unverified. See [architecture](docs/VectorCraft-Brand-Tokens-Architecture.md) and [evidence](docs/evidence/native-brand-token-first-use.json).

Native Chinese text revision now has a single-skill cold test: explicit object edit keeps the first style, unrelated footer and original project; missing fonts stop delivery and successful font dependencies are recorded. Skill source dev.7 and plugin dev.8 are published. Actual installed single-skill public cold native testing passes in 8.275 seconds; all 58 installed hashes remain unchanged. [Architecture](docs/VectorCraft-Chinese-Text-Architecture.md), [evidence](docs/evidence/native-chinese-text.json).

Earlier skill source dev.7 full native regression passes all 42 tests with zero skips (111.204 seconds), including nine separately copied task scenes, brand swatches and Chinese text. Native task scenes use fresh public caches; CLI discovery and baseline native workflow explicitly reuse verified caches. [Evidence](docs/evidence/dev7-full-native-suite.json).

Installed plugin dev.8 / skill source dev.7 supplementary acceptance now checks four rectangular boolean operations, native compound-hole winding, independently decoded SVG/PNG/PDF, original delivery preservation and invalid selection rejection. This does not expand support to arbitrary geometry or editor round trips. [Acceptance](docs/VectorCraft-Boolean-Geometry-Acceptance.md).

Historical fixed dev.8 first-use gap, resolved by dev.9: an unrelated artboard SVG retains off-board brand paths and changes after a brand-token revision, although its PNG/PDF remain unchanged. A maintained native runtime is published; the repaired immutable skill/plugin snapshot is pending. [Reproduction and design boundary](docs/VectorCraft-Artboard-Export-Gap.md).

A local maintained CLI candidate `0.2.0-craft.1` now passes 954 engine tests, 12 CLI integration tests and the three-artboard isolated archive-install task, including byte-identical unrelated SVG/PNG/PDF after a brand-color edit. Twelve source skill installers support its maintained version identity and provenance. This paragraph records the earlier local candidate stage; the maintained runtime is now published, with fixed skill/plugin acceptance pending. [Candidate evidence](docs/evidence/native-artboard-svg-candidate-20261006.json).

The published maintained native runtime passed working-tree single-skill HTTPS cold first use (4.970 seconds). Immutable skill/plugin release and ArtCraft integration remain pending. [Evidence](docs/evidence/public-artboard-svg-runtime-20261006.json).

Skill source dev.8 pins maintained runtime `0.2.0-craft.1` and single-artboard SVG isolation. The complete current native suite passes 46 tests without skips (86.570 seconds). Fixed plugin dev.9 host acceptance and ArtCraft bundle update remain pending. [Full native regression](docs/evidence/maintained-full-native-suite-20261006.json).

Fixed public plugin dev.9 / skill source dev.8 now passes actual Codex discovery of 58 skills and installed single-export-skill public cold native acceptance (4.985 seconds). All 58 installed skill hashes remain unchanged. OpenSpec 4.22 is verified at this domain scope; the ArtCraft bundle update and complete V1 acceptance remain pending. [Fixed installed evidence](docs/evidence/codex-vectorcraft9-artboard-first-use-20261006.json).

Skill source dev.9 pins maintained CLI craft.2 and records stable PDF dates, including hash-bound fallback dates for legacy projects. The complete native source suite passes 49 tests with no skips (91.950 seconds). Fixed plugin dev.10 and ArtCraft bundle acceptance remain pending. [Date architecture](docs/VectorCraft-PDF-Date-Architecture.md), [native regression](docs/evidence/craft2-full-native-suite-20261006.json).

Fixed ArtCraft dev.50 / VectorCraft dev.10 first use passes in isolated Codex 0.153.4: five plugins, 58 skills and zero loading errors; one cold native export test with cross-second revision passes (8.108s), two mixed brand tests pass (51.409s), and all installed skill hashes remain unchanged. [Release-bound evidence](docs/evidence/codex-release50-vector10-stable-export-first-use-20261006.json). Generic Skills CLI installation, model/GUI, complete domain and creative acceptance remain open.

All 22 updated skills pass individual public cold first use (159.811s): each is copied alone to .agents/skills and installs into an independent empty runtime, checks exact version and command contracts, and preserves its files and all host-installed hashes. This does not establish generic Skills CLI installation or every creative scenario.

Registered-asset source candidate: linked PNG, embedded SVG, JPEG/SVG replacement, native dependency collection and relocation are implemented in the independent skill workflow. [Architecture](docs/VectorCraft-Asset-Handoff-Architecture.md). The existing fixed plugin snapshot is unchanged; new release and installed-host acceptance remain pending.

Registered assets are included in skill source dev.10: linked/embedded PNG, self-contained SVG and JPEG/SVG replacements, dependency collection and relocation. This release retains maintained CLI `0.2.0-craft.2`. Fixed plugin installation and ArtCraft integration are verified separately; the source candidate evidence is not a host receipt.

Fixed plugin dev.11 / skill source dev.10 has passed actual Codex 0.153.4 public-tag installation and discovery: 58 skills, zero loading errors. Installed single asset/export skills passed two native cold-start tests without skips (4.855s and 6.743s); 12 VectorCraft skills separately cold-installed in 56.275s. Linked/embedded PNG, SVG, JPEG/SVG replacement, direct relocated native reopening and unrelated artboard preservation were checked. All 58 installed hashes stayed unchanged. [Fixed evidence](docs/evidence/codex-vectorcraft11-assets-first-use-20261006.json). ArtCraft still consumes the older Vector bundle; its distribution upgrade and mixed first use remain open.

Public-workflow reply validation is synchronized in the domain source candidates and has bounded native/Art protocol evidence. Fixed updated domain and Art distributions are still pending. [Candidate architecture](docs/VectorCraft-Complete-Commands-Architecture.md) · [Evidence](docs/evidence/public-workflow-session-candidate-20261007.json).

Failed-stage candidate: public workflows retain original native staging paths, dependency hashes, last submitted requests and completed receipts; replay is prohibited. Fixed releases and installed-host acceptance remain open. [Architecture](docs/VectorCraft-Failed-Stage-Architecture.md).

Fixed domain failed-stage first use passes: Film plugin18/source16 and other domain plugins17/source15; five plugins/58 skills without loading errors; all58 independent empty-runtime CLI starts (417.646s); actual installed24 post-save faults reopen product-retained original projects and dependencies; four healthy native creation/revision cases pass. All installed identities and16 fixed plugin CI runs pass. Source repositories have no CI runs, only local regression. Only domain OpenSpec3.12 closes; Art77 bundles older domain sources, task4.9 and fullV1 remain open. [Evidence](docs/evidence/codex-failed-stage-first-use-20261007.json).

Fixed installed scene matrix passes37 native scenarios and6 contract checks with zero skips. The Photo fixture now resolves the maintained native version from the installed skill lock; the CLI and installed skills are unchanged. [Evidence](docs/evidence/codex-failed-stage-first-use-20261007.json).


Candidate complete-command inner JSON fix: nonfinite values, overflow and duplicate keys now retain unknown receipts before binding results. All nine real post-save fault classes pass with original reopen; this is candidate-source evidence, fixed releases and installed-copy acceptance are pending. Complete per-command/GUI acceptance stays open.

Gradient and multiple appearance: source-candidate cold native creation/revision passes for 12 standalone skills; fixed installation and Art distribution are pending. [Architecture](docs/VectorCraft-Appearance-Gradient-Architecture.md).

Fixed installed gradient/multiple appearance: 12 skills pass, with control objects and original delivery preserved; updated Art distribution remains open. [Evidence](docs/evidence/codex-vectorcraft-gradient-first-use-20261007.json).

## Desktop installation component (source candidate)

The 48 standalone domain skills now have their own pinned official desktop installers. See the [installation architecture](docs/Craft-Desktop-First-Use-Architecture.md) and [48-skill installation evidence](docs/evidence/craft-desktop-source48-first-use-20261007.json). Existing release-tag skill copies do not yet contain this candidate component. Desktop startup, GUI edits/save/reopen and complete command execution remain open acceptance gates.

Source candidate now includes owned standalone desktop startup: 48/48 single-skill cold GUI save/reopen and cleanup cases passed. See [runtime evidence](docs/evidence/craft-owned-desktop-first-use-20261007.json). Fixed-release installation and complete command execution remain open.

Command-plan JSON source candidate: duplicate keys are rejected before installation and output creation. All 13 domain skills pass standalone-copy rejection and valid-plan checks. Three focused tests pass; fixed-plugin publication and installed acceptance remain NOT_RUN. [Evidence](docs/evidence/command-plan-json-candidate-20261007.json).

Fixed strict-plan installed verification passes: 64 CLI probes, 324 duplicate-key rejections across54 independently copied installed domain skills, 54 unique-plan structure checks and four cold native save/reopen/render samples. All64 installed skill hashes remain unchanged. Only the bounded strict-plan publication gate closes; generic Skills CLI, Art domain-bundle upgrade, exhaustive contexts and fullV1 remain open. [Evidence](docs/evidence/command-plan-json-fixed-first-use-20261007.json).

Six scenario directory examples were corrected across the four domains; this package’s runtime identity matches every bundled runtime lock. Native CLI archives are unchanged.

Fixed installed own-directory acceptance passes for the updated scenario skills; 64 host identities match. Complete V1 remains open. [Evidence / 证据](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/craft-scenario-paths-fixed-first-use-20261008.json).

Independent-install dependency boundary: current byte-identical cold-install records and 128 new fixed-copy bootstrap/CLI failure checks qualify four domain SK-002 requirements. Art and generic Skills CLI installation stay open. [Design and evidence](docs/Craft-Independent-Setup-Boundary-Architecture.md).

Current fixed protocol-reference release matrix (Film/Effect dev.37, Photo dev.36, Vector dev.34, Art dev.107) passes actual isolated Codex installation/discovery of 64 skills, 16 installed authority-file digest checks, and 64 independent public CLI probes using five fresh domain caches. Historical native scene proof is reused only for byte-identical skills; full V1 remains open. [Fixed release evidence](docs/evidence/craft-protocol-authority-fixed-first-use-20261008.json).

Fixed plugin dev.37/source dev.33: all13 actual installed skills independently cold-install the native CLI. Direct and gateway revisions inherit nine SVG/PNG/PDF variants over three artboards; bound colors change, unrelated and source files stay intact, and explicit-empty/tampered-plan cases pass. The other51 skills reuse historical cold records after unchanged identity verification. Art116 still bundles Vector32; full V1 remains incomplete. [Fixed acceptance evidence](docs/evidence/craft-vector37-gateway-export-fixed-first-use-20261008.json).

## Boolean transaction source candidate

The unpublished increment after source dev.36 adds retained native checkpoints, live participant/result IDs, unselected-tree checks and restoration after known partial failures. Unknown outcomes never replay. Three public entries share the guard, including linked-asset checkpoint collection. Current published plugin dev.40 continues pinning source dev.36 until a separate release. [Candidate architecture](docs/VectorCraft-Boolean-Transactions.md).

## Development release37 structural authorization

Explicit `structure` authorization enables managed group/ungroup/boolean revisions and precise selection. Subtree IDs, actual selection, result IDs and unselected model properties remain checked. Source dev.37 includes the earlier boolean transaction increment; fixed plugin acceptance is recorded separately.

Source39 adds observed SVG text modes and outlined-text editing loss, plus one explicit-ID contract for direct,gateway and complete text edits. All13 standalone resources synchronize. Native candidate mode,Chinese revision and brand non-consumer evidence are recorded separately; fixed plugin52/source39 acceptance remains a separate gate and full V1 is open.

Public fixed plugin54/source40 passes actual isolated Codex installation/discovery of13 skills, three stable-artboard mappings/four refusals and14 decoded outputs;13 skill digests unchanged. Plugin minimum implementation tasks4.10/4.11 complete; full artboard isolation/PDF acceptance4.12 remains open. [Fixed subset](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-artboard-mapping-fixed54-20261009.json).

All four current VC-DM-004 scenarios qualify at fixed54/source40 on macOS arm64; task4.12 complete,105 tasks complete/22 open.31 native boundary cases, standalone export cold first use, same-source cross-second PDF identity and unrelated SVG/PNG/PDF identity after a brand edit passed;13 installed skill digests unchanged. Unknown paint bounds exercised using an empty native sublayer with pinned source evidence for None semantics; cross-artboard groups recorded as whole dependencies. Source regressions160 passed/30 skipped out of190; GUI,model,other platforms and full V1 remain open. [Full scenario evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-artboards-fixed54-20261009.json). This change repairs QA assertions and adds evidence; production payloads and release tags are unchanged.

Source41 discloses actual SVG image local geometry, ancestor transforms and reference/payload digests; embedded raster, embedded SVG and unknown references stay distinct. Lossless vector claims blocked; retain native projects. Five red/green tests, three native reopen cases and nine independent decodes passed;195 source regressions165 passed/30 skipped. Source40 records remain historical at their original identity. [Current candidate](docs/evidence/exchange-candidate41-20261009.json); new fixed plugin acceptance remains open.

Historical subset: Public fixed55/source41 passes isolated Codex0.153.4 installation/discovery of13 skills,three installed-copy native reopen cases,nine SVG/PDF/PNG decodes and four disclosure refusals;13 digests unchanged,pinned runtime reused. Only4.13/4.14 close,107 complete/20 open.4.15 still needs automatic fallback or explicit refusal for nonexchangeable live effects and preservation of the original live-effect project. The explicit effect.expandAppearance case does not establish that behavior. [Fixed subset evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-exchange-fixed55-20261009.json).

Fixed55/source41 qualifies both current VC-DM-005-P/N scenarios: automatic freeform SVG fallback and local raster scope disclosure, independent native reopening and gradient editing, source preservation, three export decodes and seven refusals. Task4.15 closes:108 complete/19 open. GUI,models,other platforms and full V1 remain open. [Evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-exchange-qualified55-20261009.json).

Source42 candidate adds registered asset variant guards: real raster/SVG identity mappings, native instance bounds correction, unrelated object/stacking/artboard preservation and verified source export inheritance. The fixed55 nonconsumer-mutation gap is reproduced natively. Nine candidate export decodes, three unchanged unrelated outputs and dependency refusals pass. Source regression:172 passed/30 skipped of202; fixed plugin and complete VC-DM-006 qualification are separate. [Candidate evidence](docs/evidence/brand-candidate42-20261009.json).

Public fixed plugin56/source42 qualifies all six current VC-DM-006 scenarios:RGB swatch routes,registered raster/SVG multi-instance replacement,native bounds preservation,nine asset decodes and three unchanged unrelated outputs. Invalid dependencies,unknown swatches and tampered/linked plans refuse while preserving source/checkpoints;13 installed digests remain unchanged. Plugin tasks4.16–4.18 close:111 complete/16 open. GUI,models,other platforms,cross-file behavior,Art bundled distribution and full V1 remain separate. [Fixed evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-brand-variants-fixed56-20261009.json).


Source43 candidate registers digest-bound artifact lineage, stable logical IDs, execution identity, parent revisions and portable package-relative dependencies. Native create/move/reopen/revise and five integrity refusals pass on macOS arm64. Default regression:177 passed/30 skipped of207. Companion fixed57 qualification remains pending. [Evidence](docs/evidence/lineage-candidate43-20261009.json).


Companion public58/source43 passed all three artifact-lineage scenarios on actual Codex0.153.4 macOS arm64 installation. Native movement/reopen, parent-bound revisions and public seven-case integrity checks pass;13 installed skill digests remain unchanged. Tasks5.1–5.3 complete;114/127 total complete,13 open. [Fixed qualification](https://github.com/full-aigc-plugins/vectorcraft-plugin/releases/tag/v0.1.0-dev.58).


Companion public59/source43 on actual Codex0.153.4 macOS arm64 passes all three native-project/exchange-loss scenarios: independent reopening, editable native text/freeform gradients, three decoded exports and20 refusals. All13 skill digests remain unchanged;5.6 closes,115/127 complete and12 open. [Qualification](https://github.com/full-aigc-plugins/vectorcraft-plugin/releases/tag/v0.1.0-dev.59).

Companion plugin60 fixes readonly checker bundle identity and stale checked evidence.118 Node and92 Python tests pass locally; independent source43 and all13 skill snapshots remain unchanged. Task6.3 and12 total tasks remain open. [Development release](https://github.com/full-aigc-plugins/vectorcraft-plugin/releases/tag/v0.1.0-dev.60).

Companion public61/source43 qualifies all three current technical/creative separation scenarios on actual Codex0.153.4 macOS arm64:19 native boundaries,119 Node and104 Python tests pass;13 skill digests remain unchanged. Only6.3 closes;116/127 complete,11 open. Maximal-score receipts were explicit QA injections; actual creative judgment,GUI,other platforms and full V1 remain separate. [Evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-quality-fixed61-20261009.json).

Companion public62/source43 fixes exhausted-budget observation and preserves the higher-score readonly native candidate within four shared attempts. Actual isolated Codex installation confirms13 unchanged skills.122 Node and104 Python tests pass;6.6 full four-scenario qualification remains open,116/127 complete and11 open. [Evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/main/docs/evidence/vectorcraft-revision-budget-fixed62-20261009.json).

Companion plugin62/source43 adds fixed-install evidence for three native revisions: small-improvement stagnation, lower-score best retention and round-limit stopping. An owned signed desktop modifies the source; the stale proposal is refused before revision effects while preserving budget and the best copy. All114 plugin Python tests pass, including10 evidence tests;13 installed skill digests remain unchanged. Skill bytes and tag43 remain unchanged. Tasks remain116/127 complete,11 open; full6.6 qualification continues. [Evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/f9a3cc47a3b00a1806de82a6e5f7ad48880ce736/docs/evidence/vectorcraft-revision-limits-fixed62-20261009.json).

Companion public63/source43 installed on actual Codex0.153.4 macOS arm64 passes all four current VC-QA-002 scenarios:6 native revisions,15 boundary guards and one owned signed desktop source mutation. Changed-goal stopping now validates original authority and checked technical origin, reports latest issues and retains the original-goal best. All124 Node and129 Python tests pass,including15 evidence tests with14 rehashed tamper refusals;13 skill digests remain unchanged. Task6.6 completes,117/127 complete and10 open. QA scores test control mechanics;actual creative judgment,other platforms,all commands and full V1 remain separate. Skill bytes and tag43 remain unchanged. [Evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/0418c7793f8008ff2e060efb986013713c1f5fe4/docs/evidence/vectorcraft-revision-fixed63-20261009.json).

Release-repository main adds a release-owner six-layer gate for structure,skill source,runtime,host,real task and native delivery. Unchanged fixed63/source43 actual installation and native evidence are reused;this turn adds no native or model run. Documentation/OpenSpec passing in an isolated package cannot promote documentation-only attestations. All12 gate and4 evidence tests pass;the release repository passes145 Python tests. Tasks7.1–7.3 complete,120/127 complete and7 open. Marketplace eligibility remains false and full host support stays empty. All13 skills and immutable source43/plugin63 tags remain unchanged. [Evidence](https://github.com/full-aigc-plugins/vectorcraft-plugin/blob/3d6f433524ef6e543258df4249501b691990b14f/docs/evidence/vectorcraft-release-gate-20261009.json).

Development44 filters inherited native-process environments,withholds untrusted protocol diagnostics,and rejects named literal credential fields in plans and successful replies. Six targeted tests pass;183 of213 regression tests pass and30 skip. All13 standalone space-path/empty-runtime cold installs discover585 commands;actual native revision,three exports and independent reopen pass. Published companion plugin63 remains locked to source43;host secret references,complete entry-point audit and new fixed plugin qualification remain separate. Tasks7.4–7.6 and full V1/marketplace qualification remain open. This is neither arbitrary-text secret detection nor a complete filesystem sandbox. [Evidence](docs/evidence/permissions-candidate44-20261009.json).

Development45 adds macOS native file scopes to the complete gateway,workflow,raw CLI and owned signed GUI,with pre-RPC rejection for known filesystem commands and limited system-alias/Metal resources. All28 targeted tests pass,including kernel refusals without Python prechecks and actual GUI save/reopen/export. Of241 regression tests,193 pass and48 skip. All13 independent space-path,empty-runtime public cold installs discover585 commands;actual native revision,three exports and independent reopen pass. Python asset preflight authorization,real host secret references and fixed-plugin permission acceptance remain open;tasks7.4–7.6 stay unchecked. Low-level Session callers need explicit policies;this does not sandbox the Python host.[Evidence](docs/evidence/permissions-candidate45-20261009.json);[Architecture](docs/VectorCraft-Native-File-Permissions-Architecture.md).

Source46 adds trusted asset read roots, descriptor-based regular-file reads, identity/digest rechecks and safe registered-input copies. Managed CLI checks frozen authorization before hashing any asset; standalone callers bind `--read-root` or `--asset NAME=/absolute/path`. Source46 evidence covers local regression only; the source45 native/cold evidence remains historical and is not reused to qualify these changed skills. New native asset placement/rework, cold installs, host secret references and fixed-plugin qualification remain pending. [Candidate evidence](docs/evidence/permissions-candidate46-20261009.json).

## 场景技能开发候选

已增加 6 个领域场景技能及 1 个内嵌编辑器入口。详见 [场景目录](docs/scene-skills.md)。本地未发布候选，不代表全部场景的创作质量已验收。

## 矢量场景操作手册 / Vector scene playbooks

当前11条带具体方法和参数的矢量工作流（8条基础与3条0.12新增），见 [vectorcraft-scenario-playbooks](skills/vectorcraft-scenario-playbooks/SKILL.md)。包含独立对象选择、文字母版和轮廓交付；本地候选不代表宿主同步显示已验收。

Eight workflows include explicit commands, parameters, object selection and editable/outlined delivery. This candidate does not establish host UI synchronization.

## Vector production scenario candidates

Adds three independent skills: vectorcraft-clipped-illustration, vectorcraft-sticker-grid and vectorcraft-sticker-offset-border. Each includes native methods, concrete parameters, actual returned ID binding and editability checks after reopening. These additions are not released yet; real design quality and host editor synchronization remain unverified.
