Agent Guidelines for CachyOSKernel-Forge


Project Overview

CachyOSKernel-Forge is a Bash-based CachyOS kernel builder and configuration validator for Arch/CachyOS systems. It clones upstream CachyOS/linux-cachyos PKGBUILDs, verifies pinned upstream PGP fingerprints, applies hardware/desktop Kconfig policies, and runs source-compatibility hooks before makepkg compilation.

Core Safety & Patching Rules

• Never weaken safety guards: If builder.sh or a compatibility hook aborts with Unrecognized ... source mismatch; refusing to rewrite, do not bypass the check or force blind replacements.
• Treat already-fixed upstream sources as a no-op: Upstream CachyOS frequently backports or updates patches (e.g., CONFIG_SCHED_BORE guards around normalized_sysctl_sched_base_slice in set_protect_slice / update_protect_slice). If upstream already contains the safe guarded form, recognize it as valid and skip rewriting while keeping the legacy rewrite path intact for older revisions.
• Verify against real upstream context: Before modifying any sed, awk, or python source-rewrite guard, inspect the actual prepared kernel/ source snippet provided in the issue or logs rather than assuming function signatures from memory.
• Preserve PGP & Kconfig strictness: Keep pinned upstream PGP fingerprint checks enabled and preserve resolved Kconfig policy assertions (CONFIG_HZ, CONFIG_SCHED_AUTOGROUP, virtualization, NVMe toggles).

Validation & Testing Workflow

Before committing or opening a Pull Request, always run:
1. Shell syntax checks (bash -n and shellcheck if installed) across builder.sh and any helper scripts.
2. All BORE and upstream compatibility regression tests in the repository.
3. Both legacy (unpatched) and modern (already-guarded) fixture cases whenever a compatibility guard is updated.

Git & PR Conventions

• Create focused fix branches rather than committing directly to main.
• Keep changes minimal and scoped to the specific upstream compatibility issue, including a regression test covering the exact upstream snippet.
