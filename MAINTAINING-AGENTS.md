# Instruction-fixture maintenance boundary

This repository intentionally tests skill discovery and foreign runtime behavior using synthetic data. Do not add a root AGENTS.md, CLAUDE.md, a real shared Skill, or a private global contract as part of fleet-wide instruction normalization: that would change the experiment's input conditions.

Keep fixtures synthetic and public-safe. Preserve the existing LICENSE and README experimental descriptions. For an intentional instruction-loading experiment, record the exact input/commit and separate its baseline from the no-extra-instruction control. Do not infer that a host capability works from static fixture contents.

This document is maintainer guidance, not an automatically loaded agent entrypoint. It does not reactivate the runtime lane, authorize API execution, or change repository lifecycle/deletion decisions.
