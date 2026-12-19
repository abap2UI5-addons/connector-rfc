# AGENTS.md

Single source of truth for agents working on **rfc-connector**.

Calls abap2UI5 apps of another system via RFC: the browser talks to a consumer
system, which forwards every request through an SM59 destination to the source
system where the apps run.

## What this repository is

A **source** repository in the abap2UI5 ecosystem: humans and agents edit here,
and CI gates every change. It is installed with abapGit — on **both** systems,
consumer and source, in the same version — and depends on the
[abap2UI5](https://github.com/abap2UI5/abap2UI5) core at runtime.

## Layout

| Path | Contents |
| --- | --- |
| `src/01` | Consumer side: the ICF handler `z2ui5_cl_rfc_handler` and its SICF node `/sap/bc/z2ui5_rfc` |
| `src/02` | Source side: function group `z2ui5_fg_rfc_connector` with the RFC-enabled `Z2UI5_FM_RFC_CONNECTOR` |
| `src/` | The DDIC structures both sides exchange: `z2ui5_s_rfc_req`, `z2ui5_s_rfc_res`, `z2ui5_s_rfc_config` |

## The RFC interface is a contract between two systems

Consumer and source are updated independently, so the function module and the
three structures are a public interface:

- Never rename or remove a parameter of `Z2UI5_FM_RFC_CONNECTOR` or a field of
  the three structures. The structure NAMES are not part of the contract: RFC
  matches parameters by name and structures by their fields, and each system
  types them with its own DDIC objects - which is why `z2ui5_s_http_*` could
  become `z2ui5_s_rfc_*` (2026-11) without breaking a consumer still on the
  old names. The function module NAME is part of it: the wrapper under the
  misspelled name of the versions up to 2026-11 (one N in CONNECTOR) is
  gone, so a consumer on such a version reaches no current source - both
  systems are updated together.
- `IS_CONFIG` is reserved and unused — the source system reads its HTTP
  configuration from its own user exit. It stays because removing it breaks
  every consumer still on the previous version.
- A new field is additive, but the README asks for the same version on both
  systems for a reason: each side has to cope with the other still on the
  previous version (see the `status_code IS INITIAL` branch; a consumer
  without `PATH`/`QUERY` sends them empty, which is what it did before).

## What this depends on in the core

There is no version pin on the core — abaplint resolves it from its `main`
branch. That is why `ci` also runs on a weekly schedule: a rename
upstream breaks this repository silently, and with no pull request open nothing
else would notice.

The connector calls:

| Member | Where in the core | Status |
| --- | --- | --- |
| `z2ui5_cl_ui5_http_handler=>_main`, `=>ty_s_http_req`, `=>ty_s_http_res` | `src/02` | the entry point that runs one roundtrip without an ICF server object; protected in the core on 2026-11-28 and **public again on 2026-11-30 for this function module** (the core's `docs/agents/api-snapshot-exceptions.md` #17, recorded in its API snapshot). abaplint does not check visibility in function-group code, so only a system shows when it is not public - the core's snapshot gate is what keeps it so |
| `z2ui5_cl_ui5_http_handler=>_check_csrf_rejected` | `src/02` | released |
| `z2ui5_cl_ui5_util_http=>factory`, `->get_req_info` | `src/00/03` | not released — used **on purpose**, see below. `get_req_info` carries the raw `query` only from release 1.147.0 on; on an older core the field is simply not filled |
| `z2ui5_cl_ui5_util_context=>url_param_get_tab` | `src/00/03` | not released — the source side parses the forwarded query with it, exactly as `get_req_info` parses an ICF request |

Both systems need abap2UI5 1.143.0 or newer, the first release with
`z2ui5_cl_ui5_http_handler`. The query string is forwarded only from a consumer
on release 1.147.0 or newer; this repository compiles against either.

### z2ui5_cl_ui5_util_http stays

Going through the core's own HTTP utility instead of `if_http_server` /
`cl_http_client` directly is a deliberate maintainer decision: the connector
handles the request exactly the way the framework does. Do not rewrite it to
the kernel APIs to satisfy the linter. When the connector needs something
the utility does not offer, extend `z2ui5_cl_ui5_util_http` in the core
(abap2UI5, `src/00/03`) and use that here — never work around it with direct
kernel calls in this repository. The finding is accepted in
`abap2ui5lint-baseline.json`; the price is that a rename of that class in the
core breaks this repository, which the weekly scheduled run exists to notice.

## Build and verify

```sh
npm ci
npm run check
npm run rename
```

`npm run check` runs abaplint, the 7.02 downport (`check:702`) and the abap2UI5-linter;
`npm run rename` is the namespace rename check, CI's `check / rename` job.
This repository builds no view, so the linter runs with `allClasses` and
without the render gate; what it adds is the released-API check.

## CI

CI comes from the shared CI template of abap2UI5-addons (reusable workflows in
[rap-runtime](https://github.com/abap2UI5-addons/rap-runtime/blob/main/.github/ci/README.md),
pinned by commit in the `uses:` lines and moved by `bump-deps`):

* `ci` - on every push to `main`, every pull request, weekly and by hand,
  one job per check: `check / abaplint (./abaplint.jsonc)` and
  `check / abap2ui5lint` (render gate off). These are the required status
  checks of the branch protection. `check / rename` is the namespace rename
  check (Namespace rename, below). Also `check / npm run check:702`, the
  7.02 gate of a pull request (`.github/scripts/check-702.sh` downports a
  scratch copy of `src/` in `build/702` and lints it with
  `.github/abaplint/abap_702.jsonc`; `src/` is never rewritten).
* `ci-702` - on every push to `main` `npm run auto_downport`, a force-push
  to the branch `702`, then abaplint on that branch
  (`.github/abaplint/abap_702.jsonc`). Never commit to `702` by hand.
* `build-rename` (manual) - pushes the renamed branch `rename_<name>`.
* `bump-deps` (monthly; the template pin moves only with the
  `DEPS_TOKEN` secret).

**No ABAP Cloud lint, on purpose.** The consumer's ICF handler
`z2ui5_cl_rfc_handler` implements `if_http_extension` (the classic
ICF), which ABAP Cloud does not have - abaplint for Cloud reports 4 issues,
all of them that interface; and an RFC destination call is not ABAP Cloud
either. No ABAP Unit tests, no `.github/deps.json`.

**The /Z2UI5/ variants.** `build-namespace` builds `standard-#z2ui5#`
(from `main`) and `702-#z2ui5#` (from `702`) with abap2UI5's shared
`rename.mjs` - the copy in `.github/scripts/rename.mjs` (see Namespace
rename below). From @abaplint/cli 2.120.144 on, abaplint renames the
function group and its module, the `CALL FUNCTION` literal included; `rename.mjs` renames
the parameter types of the module's interface (the `.fugr.xml` and the
comment block of its source), which abaplint leaves. The module's SUSH
(SU22 defaults) has no renamer: `config.renameSkip` in `package.json`
leaves it out of the variants. Object names stay at 25 characters or
fewer - the handler was `z2ui5_cl_rfc_connector_handler` (30) up to
2026-12, which no prefix longer than `z2ui5_` fits.

## Namespace rename

`npm run rename` (CI: `check / rename`) and the manual `build-rename`
workflow are abap2UI5's namespace rename - `.github/scripts/rename.mjs`,
byte-identical to abap2UI5's `.github/shared/rename.mjs` (change it there,
never here): every `z2ui5_` object becomes `<name>_...` or `/<ns>/...`, and so
does every reference to abap2UI5, which is renamed along. `build-namespace`
uses the same file for the `/Z2UI5/` variants. Not complete -
`package.json` `config`, printed on every run:

- **At most 9 characters** (`renameMaxLength`), not the core's 10: the
  function group `z2ui5_fg_rfc_connector` (22) plus a 10-character name is
  27, a function group has at most 26. A namespace counts one less than it
  has, so `/ABCDEFGH/` (10 with its slashes) fits; `ZABCDEFGHI` does not.
  A shorter group name would lift it, but its module cannot sit in two
  groups: every installed source system would have to delete the old group
  before the pull - not done.
- **The SUSH is not renamed** (`renameSkip`): the SU22 defaults of the
  function module, whose name the system derives from the module - abaplint
  has no renamer for SUSH. The renamed variant has none.

Nothing offline can prove the RFC call itself, the SICF node or the round trip
through a real destination. State in the pull request what was and was not
verified in a system.

## Conventions

- ABAP object names start with `z2ui5_`; the connector's own objects carry
  `rfc`.
- Syntax level v750 with the `downport` rule, the same floor as the core.
- English for code, comments, commit messages, pull requests and issues.
- All text files are LF-only (`.gitattributes`).
- The ecosystem-wide rules — workflow and npm-script naming, toolchain versions,
  which documentation files exist, commit style — live in
  [CONVENTIONS.md](https://github.com/abap2UI5/abap2UI5/blob/main/.github/shared/CONVENTIONS.md)
  and bind this repository too.
