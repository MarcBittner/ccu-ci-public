# ccu-ci-public

A public repository whose only job is to give a private test suite free GitHub-hosted Actions minutes.

The workflow is started by hand (`workflow_dispatch`) by the owner. Its inputs and outputs are age-encrypted:
the job input is ciphertext, and the test output is encrypted to the public key in `keys/results.age.pub` before it
leaves the runner. This log shows only byte counts and pass/fail counts.

This repository holds no application code, only the workflow, a pinned `requirements.lock` and a public key.
