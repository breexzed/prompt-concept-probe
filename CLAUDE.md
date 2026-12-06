# CLAUDE.md (this repo)

Build `probe.py` exactly to the **Specification** section of README.md. Nothing more.

- Don't write or edit `data/pairs.json`. Breexzed writes the pairs.
- Add no features beyond the spec. If the spec is unclear or seems wrong, stop and ask.
- Every validation failure (fields, split counts, token parity, repeated wording) exits with code 1 **before** the model loads.
- Check sae-lens and transformer-lens APIs against the installed versions before relying on them. Mark anything you couldn't check with an `# unverified:` comment.
- Comments say exactly what the code does; names never imply behaviour they don't have.
- Check the validation paths with throwaway inputs. Don't commit test files unless asked.
- Done when the stage 1 command in README.md runs end to end on Breexzed's pairs.
