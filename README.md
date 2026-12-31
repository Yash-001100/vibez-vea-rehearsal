# vibez-vea-rehearsal

## Purpose

This public synthetic application provides a fixture for rehearsing the VEA workflow from planning through human merge. Use it to practice proposing, validating, and reviewing a change with synthetic data.

## Local setup

Use Git to clone the public repository and switch to the development branch. Run the validation command from the repository root with Python available.

```sh
git clone https://github.com/Yash-001100/vibez-vea-rehearsal.git
cd vibez-vea-rehearsal
git switch development
```

## Validation

Check that the discovery fixture parses as JSON.

```sh
python -m json.tool app/discovery.json
```

GitHub Actions runs the VEA fixture check. Before requesting draft approval, independently check the README against the acceptance criteria, confirm the diff is limited to README.md, and verify that the fixture checks pass.

## Human approvals

1. A human approves the plan, then separately authorizes implementation. A proposal by itself grants no authorization.
2. After implementation and validation, a human separately approves publishing a draft pull request.
3. An independent reviewer evaluates the diff and validation results against the acceptance criteria.
4. A human decides whether to merge after review is complete and the required checks pass.
