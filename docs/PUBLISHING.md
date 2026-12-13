# Publication checklist

The public distribution is Python. The target repository is [ivyyangxq/gq-tool](https://github.com/ivyyangxq/gq-tool).

1. Build: `python -m build`.
2. Validate metadata: `python -m twine check dist/*`.
3. Install the wheel in a new environment and run tests outside the checkout.
4. Push the reviewed source tree to the public GitHub repository.
5. Create a version tag and a corresponding GitHub Release.
6. Attach the matching wheel, source distribution and Python `SHA256SUMS.txt`. Describe the changes and validation in the release notes.
7. Inspect actual GitHub Actions results; configured CI is not evidence of a successful remote run.

Do not commit build directories, local checkpoints, raw acquisition logs, credentials or environment files. The GitHub source tree and release assets serve different purposes; release binaries do not belong in normal source commits.

PyPI publication is separate. It requires a controlled PyPI project name, an account and a suitable publishing authorization or trusted publisher. No PyPI upload is configured or claimed here. Configure that only when the owner is ready. Keep repository metadata and documentation explicit about where installation artifacts are available.

Review the [root README](../README.md) alongside the archive and verify that its documented installation files are available.
