# Security policy

Report vulnerabilities privately to **security@tinytoast.dev**. Please keep details out of public issues and pull requests while we investigate.

Include the affected component, version or commit, steps to reproduce with synthetic data, and the impact you observed. Remove credentials, customer records, private source code and repository identifiers. Please don’t attach raw replay bundles.

## Handling code and results

- Local comparisons execute both revisions with your machine’s permissions. Review the code before running it. Keep sensitive data and credentials out of the execution environment.
- Fixtures, replay bundles and saved expectations can contain private inputs and outputs. A redacted receipt can still identify repositories, paths, functions and commits.
- The GitHub App reads repository content and posts checks and PR comments. Reports can include failing inputs and code excerpts. Public PRs can expose those details to anyone.

See the [privacy policy](https://tinytoast.dev/privacy) for storage and deletion information.
