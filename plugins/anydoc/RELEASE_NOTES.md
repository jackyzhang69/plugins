# AnyDoc 0.3.31

- Clarified PDF text-extraction page guidance in the skill docs and updated marketplace metadata to reflect full macOS, Windows, and Linux x64 support.

# AnyDoc 0.3.30

- Nothing changes in how AnyDoc works for you today. AnyDoc is now ready for subscriptions, which are not switched on. If they are switched on later, document commands will need an AnyForm or AnyCase subscription, and AnyDoc will tell you and point you to https://jackyzhang.app/account/subscriptions. Help, version, signing in, health checks, updates and sending feedback will keep working without one.

# AnyDoc 0.3.29

- On Meta Muse, your sign-in now stays after Muse restarts, and a restart no longer uses up another device.

# AnyDoc 0.3.28

- Plan validation refusals when an output exceeds the caller's `max_file_bytes` size limit no longer emit false failure telemetry or auto bug-report signals.

# AnyDoc 0.3.27

- Intermediate files now live in AnyDoc's local runtime workspace instead of inside the client folder.
- `anydoc clean` removes the entire temporary workspace and staging files after verify passes, leaving zero intermediate files behind; abandoned workspaces auto-expire after 7 days.
- Outputs now default to a single-level `anydoc-output` folder (`anydoc-output-2`, etc. on re-runs); legacy `anydoc-output/vNNN` stays supported.

# AnyDoc 0.3.26

- Windows hard-linked installs (`bin\anydoc.exe`) now locate the packaged `pdfium.dll` and installed plugin root reliably.

# AnyDoc 0.3.25

- Completes the 0.3.24 release: 0.3.24 reached the marketplace but its GitHub
  release assets were not created. Same changes as 0.3.24. No behavior changes.

# AnyDoc 0.3.24

- AnyDoc 0.3.22 and 0.3.23 were never published: 0.3.22's release was stopped
  to move the Windows build and signing off the Windows test machine, and
  0.3.23's stopped at a Windows release check. 0.3.24 ships the changes listed
  under 0.3.22 below. No behavior changes.

# AnyDoc 0.3.22

- macOS binaries (`anydoc`, `libpdfium.dylib`) are now Developer ID signed and
  notarized, and Windows binaries (`anydoc.exe`, `pdfium.dll`) are
  Authenticode-signed. No behavior changes.

# AnyDoc 0.3.21

- Unauthenticated connect prompts now guide agents to use email/password sign-in
  or registration as well as Portal tokens.

# AnyDoc 0.3.20

- Direct email/password login and account registration are now supported right
  inside the agent, including email confirmation, alongside existing Portal
  tokens and shared single-sign-in across Jacky plugins.

# AnyDoc 0.3.19

- Packing by a saved model now shows the whole model before approval: the plan
  preview reports how many deliverables the model has, how many this batch
  writes, and every model output it does not write with the reason. The
  playbook requires the agent to name outputs that already have material but
  are left out, to judge duplicates by content and covered period, and to keep
  "not this time" as a deferral for this batch only.
- `clean` now also removes the agent's scratch folder (OCR text, review images,
  old drafts) and runs once after a pack is verified. Originals, finished
  packs, plans, receipts and the inspection are kept.

# AnyDoc 0.3.18

- AnyDoc 0.3.17 was never published: its release stopped when the Windows
  build step ran past its time limit. 0.3.18 ships the same changes listed
  under 0.3.17 below, with a longer limit.

# AnyDoc 0.3.17

- Installing or updating now leaves exactly one copy of AnyDoc: the previous
  version, stale folders and older copies in the host plugin cache are removed.
  Login and saved settings are kept.
- AnyDoc may print one short update notice on stderr when a newer version is
  published. It never delays or changes a command.
- `anydoc commands --json` now describes every command and option.

# AnyDoc 0.3.16

- AnyDoc 0.3.15 was never published: its release stopped at the final
  package check. 0.3.16 ships the same changes listed under 0.3.15 below,
  plus that fix.
- The release package check now scans text files only, so the bundled Linux
  PDF engine no longer trips the retired-credential check.
- macOS remains Developer ID signed and notarized. The Windows binary ships
  Authenticode-unsigned under the existing owner waiver.

# AnyDoc 0.3.15

- Plan v4 contracts are documented in the installed playbook with complete
  examples, and a rejected plan now names the exact field path and expected
  value instead of a bare schema error. An omitted single-valued model
  contract is filled in automatically.
- Source paths accept equivalent spellings of the same file (`./x`, doubled
  separators, Unicode normalization, and case variants where the disk accepts
  them). Refusals name the allowed root and the corrected form, permission
  errors are reported as I/O errors, and an input root that escapes `--input`
  through a symlink is refused.
- Product signals carry redacted, content-free error diagnostics, platform
  metadata and timed steps so failures can be diagnosed without case data.
- macOS remains Developer ID signed and notarized. The Windows binary ships
  Authenticode-unsigned under the existing owner waiver.

# AnyDoc 0.3.14

- A rejected saved-rule draft now says what is missing: every draft needs
  `"contract": "anydoc-assembly-model-v2"`, and an export file is refused by
  name instead of a bare schema error.
- The installed saved-rules playbook documents the full draft shape and ships
  one minimal valid example, so a host agent can build and validate a Teach Me
  draft without guessing.
- macOS remains Developer ID signed and notarized. The Windows binary ships
  Authenticode-unsigned under an owner waiver while Azure Trusted Signing is
  unavailable, and the package manifest records that waiver.

# AnyDoc 0.3.13

- Public Guide reads now use the canonical ImmiCore guide service after the
  user's normal AccountD token exchange, so guide requests reach their owner.

# AnyDoc 0.3.11

- Guide comparisons now bind to the exact official revision, local facts, private checklist and mappings. AnyDoc presents fresh differences when the guide pin changes, retains approved plans on their original pin, and keeps case files and facts local.

# AnyDoc 0.3.10

- Accepts freshly exchanged account tokens even when the computer clock is wrong.

# AnyDoc 0.3.9

- PDF compression defaults to clarity priority. Before a file is compressed,
  the worst-case longest-edge and JPEG-quality floor is shown. AnyDoc will not
  go below that floor to hit a size target. A file that is still too big at
  the floor is delivered, and that result is not an ordinary ready-to-submit
  success.

# AnyDoc 0.3.8

- Saved packing rules can be changed in the host chat. The human states the
  rule and confirms a plain-language readback. They do not edit JSON or run
  commands.

# AnyDoc 0.3.7

- Fixes Windows health checks after official repair-install. Azure Trusted
  Signing changes `pdfium.dll` bytes, so doctor now accepts the post-sign
  SHA-256 from the published `win32-x64` release manifest instead of reporting
  `pdfium_checksum_mismatch` / `pdfium_unavailable` when the file already
  matches that manifest.

# AnyDoc 0.3.6

- Public macOS and Windows download files for this version.

# AnyDoc 0.3.5

- Host agents can open a time-boxed pair session with Jacky's assistant using
  a join code. The CLI sends inspect/assemble status only; customer files,
  paths, and continuation tokens stay on this computer.

# AnyDoc 0.3.4

- Assembly now requires a named authority: a confirmed private model, or the
  user's own document list. A Public Guide can only supply conventions for
  deliverables the user already listed; it is never the authority. Folder and
  file names are not enough. Teach Me starts only when the model is truly
  absent.
- Client intake questionnaires stay out of every assembled output by default.
  One file is included only when the user names that file, and then AnyDoc
  says it is collection material, not a submission document.
- AnyDoc no longer invents a file-size cap. Planned page-size and orientation
  changes are shown before approval. If compression still exceeds a cited cap,
  the pack is delivered with a warning instead of failing the whole job.

# AnyDoc 0.3.3

- Uses one AnyDoc router skill with live `commands --json` discovery.
- Windows `anydoc.exe` and `pdfium.dll` are Authenticode-signed through an
  AnyDoc-only GitHub OIDC identity and Azure Trusted Signing. macOS remains
  hardened-runtime signed and Apple-notarized.
- Release hashes are recomputed after both platforms are signed, so the public
  manifest and sidecars describe the exact bytes users download.

# AnyDoc 0.3.2

- Resolves the canonical `~/.local/bin/anydoc` shim to the real installed
  executable before locating packaged Pdfium. `anydoc doctor --json` and PDF
  reading now work identically through PATH and through the package binary.

# AnyDoc 0.3.1

- Fixes the installed macOS runtime check for the signed Pdfium library. The
  release manifest binds the exact post-signing SHA-256, and Apple's hardened
  runtime remains responsible for same-Team dynamic-library validation.
- Release staging now runs the signed CLI and requires Pdfium to bind before a
  package can be published. Windows remains intentionally unsigned and keeps
  the upstream pinned hash, same-commit, x64 PE, and native acceptance gates.

# AnyDoc 0.3.0

- Assembly Model v2 represents both one combined multi-person file and one
  named file per person, with person-scoped conditions and claim ownership.
- Plan v3 separates model-pending work from present-but-unaccounted sources.
  Every current source is included, explicitly excluded, ignored system
  metadata, or pending; pending sources block approval.
- Approval receipts bind the current non-system input inventory. Added,
  removed, renamed, or same-path replaced sources invalidate execution.
- Native PDF and safe sandbox-converted Office text is read first. Host
  vision/OCR is reserved for no-text, protected, XFA-low-signal, or ambiguous
  pages; evidence basis is recorded locally.
- Working/intake documents and editable Office originals superseded by an
  included final PDF can be explicitly excluded without deleting originals.
- Official release requires both macOS arm64 and Windows x64. macOS remains
  signed and Apple-notarized; Windows is intentionally unsigned but must come
  from the same source commit, pass native Windows acceptance, and match the
  published SHA-256 manifest.

# AnyDoc 0.2.2

- Product Signals funnel: inspect, plan validate/approve, verify, render-page,
  extract-text, and doctor now emit after a real attempt. Assemble still emits
  on success and failure. Fail-open.

# AnyDoc 0.2.1

- Reports completed assemble to Product Signals.
- Fail-open: a Signals outage does not block packing.

# AnyDoc 0.2.0

- Adds accountd-hosted typed private assembly models, exact model state handling, Teach Me after authoritative absence only, and plan/receipt v2 authority binding.
- Removes the old local preference-string knowledge command without migration or fallback.
- Ships a signed and Apple-notarized macOS Apple Silicon binary with pinned Pdfium. Windows is not included in this release.

# AnyDoc 0.1.1

## User-visible

- Canonical public package now lives at `~/.jackyzhang.app/plugins/anydoc/current`.
- `anydoc doctor --repair-install` copies this marketplace package into that tree, then deletes the previous tree if the OS allows it.
- Runtime stays in `~/.jackyzhang.app/anydoc/`. Shared login stays in `~/.jackyzhang.app/token/user.json`.

# AnyDoc 0.1.0

## User-visible

- Inspect a local folder of PDFs, photos, and Office files.
- Approve a fully expanded packing list, then assemble into a new subdirectory.
- Copy/rename, unencrypted PDF page ops, image-to-PDF, Office-to-PDF when LibreOffice is present, explicit compression, photo sheets.
- Optional Portal login for Tell Jacky and Guides. Explicit manual packing stays offline.

## Package coverage

- macOS Apple Silicon: `anydoc`
- Windows x64: `anydoc.exe`
- Runtime manifest pins each artifact by SHA-256 and fails closed on unsupported platforms or checksum drift.
- Not Apple-notarized. Not Windows-signed. Pdfium is not packaged.
