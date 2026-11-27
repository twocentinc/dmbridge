# AGENTS.md

This file is the source of truth for coding agents working in the dmbridge
repository. For instructions on operating the installed CLI from another
project, use
[the agent guide](https://twocentinc.github.io/oss/docs/dmbridge/agents/).

## Purpose

dmbridge is a provider-neutral, JSON-first command-line bridge for direct
messages. It exposes XChat and Instagram Messaging through one stable CLI
contract without merging provider inboxes or hiding provider-specific
semantics.

Always spell the company name exactly as `twocents`.

## Setup and verification

- Install dependencies: `npm install`
- Type-check: `npm run check`
- Run the offline test suite: `npm test`
- Exercise the packed executable in an isolated install: `npm run test:package`
- Build, smoke-test, archive, and checksum the standalone executable:
  `npm run package:executable`
- Refresh intentional command and schema snapshots: `npm run contracts:update`
- Run the read-only production smoke suite only with explicit owner approval:
  `npm run test:live`

Do not run live mutations as part of verification. The offline suite owns
mutation coverage through mocks. Do not add a package, runtime dependency,
external service, or credential mechanism without explicit owner approval.

## Architecture and ownership

- `src/commands.ts` owns the public command catalog and generic dispatch.
- `src/protocol.ts` owns public schemas, JSON envelopes, request input parsing,
  and standardized errors.
- `src/auth.ts` owns provider-neutral secure local storage primitives.
- `src/providers/types.ts` owns the provider interface.
- Each provider owns its implementation, credentials, setup flow, state, and
  special semantics below `src/providers/<provider>/`. Keep X-specific behavior
  under `src/providers/x/`.
- `test/snapshots/` freezes the public command and schema contracts. Review the
  diff before accepting a snapshot update.

Do not create parallel command inventories or schema documentation that can
drift from the runtime registry. Generate user-visible discovery from the
registered definitions.

## CLI contract

- Preserve `--help`, `-h`, `--version`, JSON, non-interactive, timeout, quiet,
  verbosity, and dry-run behavior across appropriate commands.
- Write primary results only to stdout. Write progress, warnings, and
  diagnostics only to stderr.
- Keep JSON envelopes versioned. Treat a published schema version as immutable;
  bump `SCHEMA_VERSION` for incompatible contract changes.
- Keep ordering deterministic where dmbridge owns it. Use ISO 8601 timestamps
  and explicit unit-bearing names such as `bytes` and `timeoutMs`.
- Accept structured requests and secrets from files or stdin, never secret
  command-line flags.
- Expose `--yes` only where it bypasses a specific confirmation. Never infer
  authorization from `--no-input`.
- Every mutation must support `--dry-run`. A dry run must not modify provider
  state, local state, or destination files.
- Preserve documented exit classes and machine-readable error codes. A timed
  out or failed mutation with `retrySafety: "unsafe"` has an unknown outcome
  and must not be retried automatically.
- Prefer idempotent local operations and report whether an operation changed
  state.

## Credentials and protected data

Never print, commit, snapshot, or transfer credentials, OAuth callback values,
PKCE material, XChat passcodes, decrypted private messages, or the contents of
the user's dmbridge home. Tests must use temporary homes and fabricated data.

Keep credential directories mode `0700` and secret files mode `0600`. Reject
unsafe ownership, permissions, and symlinks rather than weakening validation.
If an XChat passcode is rejected, forget it immediately so unattended calls do
not exhaust finite attempts.

## Packaging and release

Every owner-requested repository change must update the package version using
semantic versioning and keep the root `package-lock.json` version synchronized.
Use a patch bump for backward-compatible fixes or documentation, a minor bump
for backward-compatible features, and a major bump for breaking public changes.

`npm run package:npm` creates and checksums the installable package tarball.
Installing that tarball globally exposes the Node-backed `dmbridge` executable.
`npm run package:executable` uses Deno only as a release compiler and produces,
exercises, archives, and checksums a self-contained platform binary under
ignored `artifacts/`; do not migrate the source, tests, or npm distribution away
from Node without explicit owner approval. Both packaging checks must pass
before calling their artifacts ready. Follow
[the release checklist](https://twocentinc.github.io/oss/docs/dmbridge/contributing/release/)
for the full release gate.

## Documentation site

Human documentation is maintained in `twocentinc/oss` and published at
https://twocentinc.github.io/oss/docs/dmbridge/. Keep `README.md` as a short
GitHub and npm landing page linking there; do not recreate a local docs site.
Update project documentation in `docs/content/docs/dmbridge/` of the oss
repository. When public commands or schemas change, copy the reviewed files
from this repository's `test/snapshots/` into oss's `contracts/dmbridge/` and
record the source revision there. Do not hand-author competing contracts.
Follow the oss repository's instructions to verify and deploy documentation.

GitHub Releases are created only by pushing a tag that exactly matches `v` plus
the `package.json` version. Keep release verification and executable-build jobs
read-only; grant `contents: write` only to the final publishing job. Never place
Apple signing identities, notarization credentials, provider credentials, or
personal access tokens in the workflow or repository.

Keep changes scoped and do not reformat unrelated files. Summarize the checks
actually run and explicitly call out authentication, credential-storage, or
mutation changes.

## README and documentation writing

- Use `$twocents-docs` for README and public documentation work when available.
  If the skill is unavailable, follow these rules without requiring installation.
- Keep `README.md` short: what the tool does, essential setup, useful caveats,
  and links to https://oss.twocents.com/docs/dmbridge/.
- Maintain detailed human guides in `twocentinc/oss` under
  `docs/content/docs/dmbridge/`. Do not create a competing public docs tree.
- Private OSS access is not required for README work. Use the published guides
  and this repository's public interfaces when an OSS checkout is unavailable.
- Write concise, direct maintainer prose about what readers can do. Use ordinary
  verbs and cut filler, slogans, forced contrasts, and claims without evidence.
- Do not join prose clauses with semicolons. Write one direct sentence, separate
  distinct points, or remove a redundant clause. Preserve semicolons in code.
- Explain user tasks and supported public behavior. Keep commit references,
  source-file inventories, and implementation chronology out of reader guides.
  Never present planned or unimplemented features as available.
- Preserve needed configuration, user-supplied files, file formats, limits,
  credential handling, backup guidance, and failure or recovery behavior.
- Show complete JSON on stdin when the command supports it, preferably with a
  quoted heredoc and `--request -`. Do not require a separate request JSON file.
  Include complete contents for other required input files and label placeholders.
- Check examples against supported commands and schemas. Never invent flags,
  payload fields, or capabilities, and never run example mutations as verification.
- Preserve executable code, command syntax, public contracts, and required fields
  when editing prose. Keep repository paths portable and omit personal paths.
