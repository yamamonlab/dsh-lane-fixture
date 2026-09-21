# dsh-lane-fixture — Repository Agent Contract

Public disposable fixture for an experimental external-runtime lane. This contract is self-contained and must not reference or import private workspace instructions.

- Everything committed here must remain synthetic and safe to publish or send to a third-party model API.
- Never add real Skills, proprietary text, credentials, personal/work data, private URLs, or copied content from private repositories.
- Preserve each fixture's purpose: changes should test harness discovery/compatibility behavior, not turn the fixture into a real project.
- When adding a fixture, document the exact behavior/question it isolates and keep the payload minimal.
- Verification should prove the fixture shape/marker intended by the experiment. Do not claim results from an external runtime unless that runtime was actually executed and observed.
- This repository is expected to be deleted after the experiment; archive/deletion remains a separate lifecycle decision.
